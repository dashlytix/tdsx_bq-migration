# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

One script, `repoint_tdsx.py`, that repoints Tableau packaged data sources (.tdsx) from one BigQuery dataset to another by editing the .tds XML inside each zip. README.md is the user guide. Python 3.8 or later, standard library only, so there's no install step, build, linter or test suite.

## Running it

```
python repoint_tdsx.py --dry-run
python repoint_tdsx.py --input "<folder>" --output "<folder>" --old-schema <old> --new-schema <new>
```

Relative `--input` and `--output` paths resolve against the script's folder, not the current directory. With no test suite, check a change by running `--dry-run` over a folder of real .tdsx files, then a real run into a scratch output folder, and compare the counts and the CSV log. The exit code is 1 if any file failed.

## How it works

Everything happens in memory, with no temporary extraction to disk:

- `process()` opens each .tdsx, requires exactly one .tds at the zip root, strips and restores any UTF-8 BOM, and calls `repoint_tds()`.
- `repoint_tds()` is plain regex text substitution, not an XML rewrite, so the rest of the file stays byte for byte the same. It makes only two edits: `schema='<old>'` on `<connection>` tags whose `class` is `bigquery`, and `table='[<project>.<old>].[<table>]'` references. Afterwards it fails the file if either edit count is zero or any reference to the old dataset is left.
- The edited text is parsed with ElementTree only as a validity check. The parsed tree is never written out.
- `write_tdsx()` copies every other zip entry unchanged, streaming in chunks with the size set up front so large .hyper extracts can use ZIP64. It writes to `<name>.partial`, runs `verify_tdsx()` (CRCs, the same entry list in the same order, the .tds bytes), then renames with `os.replace`.

Two exceptions drive the per-file status: `SkipFile` gives SKIPPED (custom SQL, output already exists) and `RepointError` gives FAILED. Either way nothing is written for that file, and the run carries on to the next one.

## Rules to keep

- Never edit the originals, and keep the check that input and output folders differ.
- Files with custom SQL (`<relation type='text'>`) stay skipped. The dataset name may be inside the SQL, where a regex edit isn't safe.
- Don't widen the edits to data source names, extract file names or table names, even when they contain the old dataset name. The README promises they're left alone.
- If you change behaviour, options or defaults, update README.md and the module docstring to match.

## Public repo

This repo is public. Never commit .tdsx, .hyper, CSV logs or other extracts, .env files, BigQuery project IDs or client names. The default input and output folders are local working folders for real data sources, and `.gitignore` blocks the data file types they hold.
