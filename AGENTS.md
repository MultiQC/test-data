# MultiQC test data

Example tool outputs used to test [MultiQC](https://github.com/MultiQC/MultiQC). There is no code
and no CI here: everything is tested from the MultiQC repository, which checks out `main` of this
repository in its CI.

## How MultiQC uses this repository

- `tests/test_modules_run.py` in MultiQC runs every module on `data/modules/<module_id>/` with
  `--strict`, and fails if that directory is missing or the module finds nothing in it.
  `<module_id>` is the module's entry point name in MultiQC's `pyproject.toml`.
- The integration test runs `multiqc --strict` over all of `data/modules/`. Files for one module
  must not be picked up by another module, and must not cause warnings.
- The module preview bot on MultiQC pull requests runs `multiqc -m <module_id> data/modules`.
- Other directories (`custom_content/`, `special_cases/`, `custom_configs/`, `file_search/`,
  `software_versions/` and so on) are used by specific MultiQC tests. Before you move, rename or
  delete any existing file, search MultiQC's `tests/` and `multiqc/modules/*/tests/` for its path.

Because MultiQC CI reads `main`, a MultiQC pull request that needs new files here only passes its
module tests after the pull request here is merged.

## Adding files

- Put them in `data/modules/<module_id>/`. Use subdirectories for tool versions or scenarios
  (for example `v0.12.4/`, `paired_end/`) when the module must handle more than one.
- Files for a bug in a MultiQC module are its regression test. If the bug is a crash or a
  warning, MultiQC's module run test fails on them until the fix is in; if it gives wrong
  values, the MultiQC pull request adds a test that reads them and checks the corrected values.
  Put them in a subdirectory named after the MultiQC issue,
  `issue_<number>/` or `issue_<number>_<short_description>/` (for example
  `bclconvert/issue_2290_zero_yield/`). Use the pull request number if there is no issue.
- Use real output from the tool. Do not hand-write or edit files. If a case can only be made
  synthetically, say so in the README.
- Keep files small. The repository is already large and every clone and CI run downloads it.
  Run the tool on a small input (a region of one chromosome, a subsample of reads) instead of
  committing large outputs. Never commit the inputs (BAM, CRAM, FASTQ, reference genomes).
- Include at least two samples where the module shows comparisons, so the plots compare
  something.
- No personal or patient data. Use public data (1000 Genomes, nf-core test datasets, SRA/ENA
  runs) and check outputs for absolute paths with user names, host names or credentials.
- Add a `README.md` in the new directory that says how the files were made, so they can be
  remade for a new tool version:
  - tool name, version and the container or install used (with exact tag);
  - input data and where it came from (URLs or accessions), and any subsetting;
  - the exact command lines;
  - what each output file is.
  See `data/modules/rmats/README.md` and `data/modules/riker/error/README.md` for examples.

## Checking files before a pull request

From a MultiQC checkout, with this repository at `<path>`:

```bash
multiqc --strict -m <module_id> <path>/data/modules/<module_id>
MULTIQC_TEST_DATA_DIR=<path> pytest tests/test_modules_run.py -k <module_id>
```

Then run `multiqc --strict <path>/data/modules` once and check that no other module picks up the
new files.

## Pull requests

- One pull request per module. Link the companion MultiQC pull request in the description.
- Describe the tool version, the input data and the commands, as in the README.
