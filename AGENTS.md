# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repository is

Two independent tools for extracting individual SNPs from UK Biobank genotyping data
(field [22418](https://biobank.ndph.ox.ac.uk/showcase/field.cgi?id=22418), GRCh37) on the
UK Biobank Research Analysis Platform (UKB-RAP / DNAnexus):

- `SNP_extract/` — a DNAnexus applet (bash), the primary deliverable.
- `SNP_extract_notebook/SNP-extraction_test.ipynb` — a JupyterLab notebook that performs
  the same work interactively, run inside a UKB-RAP JupyterLab session.

There is no build system, package manifest, dependency file, linter config, or test suite.
All code is a single bash script plus a notebook of `%%bash` cells. Both tools only work
inside a DNAnexus context: they depend on `dx` CLI authentication, `$DX_PROJECT_CONTEXT_ID`,
and project-resident UKB data. Nothing meaningful runs end-to-end on a local machine.

## Setup

There is nothing to build or compile. The only installable dependency is the DNAnexus
CLI (`dxpy`). Install it into a virtual environment rather than globally:

```bash
python3 -m venv .venv
.venv/bin/pip install --no-input --quiet dxpy
```

These are the two commands the configured Warp environment runs after cloning
(image `warpdotdev/dev-base:latest`). Consequences worth knowing:

- `dx` is at `.venv/bin/dx`, not on `PATH`. Activate `.venv` or call it by path.
- Do not add a `requirements.txt` or install `dxpy` globally; the repo deliberately
  carries no Python manifest.
- PLINK is **not** installed and is not needed locally — the applet apt-installs
  `plink1.9` at run time on the platform.
- `dx build`/`dx run` additionally need interactive `dx login` credentials, so they
  cannot run in a fresh sandbox. Only editing, review, and the stub-based script
  testing below work without a real UKB-RAP session.

## Commands

Build and run the applet. These assume `dx` is on `PATH` — either activate the virtualenv
first (`source .venv/bin/activate`) or call `.venv/bin/dx` explicitly:

```bash
dx login
dx select                                  # choose the UKB-RAP project holding the genetic data
cd SNP_extract && dx build                 # MUST build from inside SNP_extract/, not the repo root
dx build -f --destination /test_applets/SNP_extract   # safer: build to a test location first
dx run SNP_extract -iSNP_list=<snps_list.txt>
dx run SNP_extract --instance-type mem1_ssd1_v2_x8 -iSNP_list=<snps_list.txt>   # override the oversized default
dx watch <job-id>
dx describe <job-id> --json                # runtime and totalPrice
```

Verify project prerequisites before blaming the code for a failed job. `$DX_PROJECT_CONTEXT_ID`
is set automatically inside a job or JupyterLab session; from a local shell, substitute the
selected project ID:

```bash
dx find data --property field_id=22418 --path "$DX_PROJECT_CONTEXT_ID"   # Bulk filesets must carry this property
dx ls "Showcase metadata/snps.tsv"                                       # downloaded unconditionally by the applet
```

## Testing

There is no test framework and no CI. The only established approach is to run
`SNP_extract/src/SNP_extract.sh` locally with the platform commands (`dx`,
`dx-jobutil-report-error`, `plink1.9`) replaced by stubs earlier on `PATH`, driving it with
small fixture inputs. Use that pattern to exercise input-format detection, chromosome
selection, the two PLINK invocations, and negative-EID filtering.

Two constraints on local runs:

- The script uses GNU `sed -i` syntax, correct for the Ubuntu 20.04 execution image but not
  runnable unmodified on macOS/BSD. Use `gsed`, a container, or patch the call when testing
  locally.
- The script is executed with `bash -e` on the platform. Reproduce that, since unguarded
  failures (notably the `snps.tsv` download) surface as a generic `AppInternalError`.

Behaviour that can only be verified on the platform: the `field_id` property and `snps.tsv`
prerequisites, the apt install of `plink1.9`, real PLINK merge/extract semantics, and cost.

## Architecture of the applet

`SNP_extract/src/SNP_extract.sh` is a single `main()` with a linear pipeline. Understanding
the order matters because each stage assumes the previous one's output filename:

1. **Normalise input.** `dx describe --name` recovers the original filename; the extension
   (`.txt`/`.csv`/`.tsv` only) selects an `awk` pass that rewrites the file to tab-separated
   `${basename}_converted.txt`. Note the conversion iterates fields on each line and does
   *not* transpose, so a CSV with several rsIDs on one line becomes one multi-column line and
   is later rejected.
2. **Infer input type.** Two `awk` regex probes over the whole file decide `input_type`:
   `^rs[0-9]+$` on every line ⇒ `SNP`; exactly 4 columns matching `[0-9XY]+`/digits/digits ⇒
   `genomic_regions`; otherwise `dx-jobutil-report-error "Unexpected input format"`. A single
   non-conforming line (header, blank line, `MT` chromosome) rejects the whole file.
3. **Discover data.** `dx find data --property field_id=$field_id` is parsed with `awk`/`grep`
   into `all_snp_files_22418.txt` (fileset prefixes under `/Bulk`). An empty result is
   reported as a permissions/field-id error, though the more common cause is Bulk files
   lacking the `field_id` property.
4. **Resolve chromosomes, then download only those filesets.** This is the cost-control
   mechanism. On the rsID path, `Showcase metadata/snps.tsv` maps rsIDs (with the `rs` prefix
   stripped) to chromosomes; on the region path, chromosomes come from column 1. Either way
   the chromosome list is rewritten to the UKB naming convention `ukb${field_id}_c<chr>_`
   and `grep -f`'d against the full fileset list to produce `files_to_merge.txt`.
5. **PLINK.** `plink1.9 --merge-list ... --make-bed` then `--recode A`, with the only
   difference between paths being `--extract <list>` (rsIDs) vs `--extract range <list>`
   (regions).
6. **Post-process and upload.** `awk '$1 > 0'` drops negative EIDs (withdrawn participants),
   producing `${basename}_SNP_results_${field_id}.raw`, which is uploaded and registered via
   `dx-jobutil-add-output extracted_snps`.

The two branches in steps 4–5 are near-duplicates; changes to one usually belong in both.
The rsID branch echoes the selected filesets to the log while the region branch does not, so
region jobs are harder to debug.

## Things that are easy to get wrong

- **`field_id` is hardcoded to `22418`** in `src/SNP_extract.sh`, not an applet input.
  Targeting WES/WGS requires editing the source *and* switching coordinates from GRCh37 to
  GRCh38 in all documentation and input expectations.
- **`dxapp.json` pins `mem1_ssd1_v2_x72`** with a 48-hour timeout, and declares
  `regionalOptions` for `aws:eu-west-2` only. Projects in other regions need an added block
  before `dx build`. The instance type is far larger than small SNP lists need.
- **`access` is `project: CONTRIBUTE` plus unrestricted `network: ["*"]`** — the network
  access exists solely so `execDepends` can apt-install `plink1.9` at run time. Do not add a
  local PLINK requirement.
- **Variants absent from the array are silently omitted** — no column, no warning. Any
  change to output handling should preserve or improve on this, and docs should keep telling
  users to diff the output header against their input list.
- **The counted allele in each output header (e.g. `rs28659788_G`) is not necessarily the
  minor or effect allele.**
- **`SNP_extract/resources/usr/bin/` contains a compiled Linux `prettify` ELF binary plus
  PLINK `toy.map`/`toy.ped` sample files.** `dx build` bundles everything under `resources/`
  into the execution image's root filesystem, so these land in `/usr/bin`. Nothing in
  `SNP_extract.sh` references them; treat them as unused leftovers rather than dependencies.

## Notebook vs applet

The notebook is not a thin wrapper — it diverges deliberately and should not be refactored
to match the applet:

- It locates data by path and filename glob (`dx find data --name "ukb22418_*.bed" --path
  "/Bulk/Genotype Results/Genotype calls/"`), not by the `field_id` property, and never
  reads `snps.tsv`.
- Chromosome selection is a hand-edited `grep` regex (`^ukb22418_c[14X]_`) that the user must
  change in two cells consistently; the comments in cell 3 exist to enforce that.
- It uses `plink` (conda/bioconda install, per the first markdown cell), not `plink1.9`.
- It demonstrates four extraction styles as alternatives — inline `--snps`, `--extract` with
  a file, `--chr/--from-kb/--to-kb`, and `--extract range` — and does no EID filtering, so
  its `.raw` outputs still contain withdrawn participants.

Cells are `%%bash`; the Python kernel is incidental. Keep them runnable independently and
keep the inline instructional comments, since users edit the code in place.

## Documentation

`README.md` is the user-facing document and is the most detailed of the three; the others are
`SNP_extract/Readme.md` (the dx-header readme surfaced in the platform UI) and
`SNP_extract/Readme.developer.md` (still largely dx-app-wizard boilerplate). It carries the
input format rules and the troubleshooting/failure-mode list. When behaviour changes, update
`README.md` first, and be honest about what was actually exercised versus assumed — do not
describe platform-only behaviour as verified when it was only reasoned about.
