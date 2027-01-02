# ASprofile

ASprofile identifies alternative splicing events in assembled transcript annotations and compares them across samples.

ASprofile is developed by the [ASprofile project](https://ccb.jhu.edu/software/ASprofile/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `asprofile` · `b-1.0.4-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/asprofile/b-1.0.4-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/asprofile) and [GHCR](https://github.com/taffish/asprofile/pkgs/container/asprofile).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

ASprofile b-1.0.4 includes four commands. Name the program after the launcher.

- **Splicing events** — `extract-as` is the default. `summarize_as.pl` summarizes events.
- **Expression** — `extract-as-fpkm` extracts event expression and `collect_fpkm.pl` combines tables.

**Both Perl scripts can delete unrelated files even on success.** Use a fresh disposable directory with copies of inputs only. Event IDs, set labels and numeric values can match filenames.

On ARM64, `extract-as-fpkm` can fail on valid input even when it writes plausible output. The same tests passed on native Linux amd64.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

> **Protect your files before running either Perl script.** Both scripts can delete unrelated files even when they finish successfully. Use a new disposable directory containing only trusted copies, no links and no files named after event IDs, sample labels or numeric ratios. Keep originals and backups outside it. For collection use labels such as `a,b` with local files `a.fpkm` and `b.fpkm`. Never put paths in the labels. A container can see mounted host files, including your home.

```sh
taf update
taf install asprofile b-1.0.4-r1
```

## Quick Start

In a fresh directory, use copies of `t.gtf` and the matching FASTA header file `h`. Check for explicit `FPKM` on each transcript’s first exon and keep `events` unused.

```sh
taf-asprofile-vb-1.0.4-r1 extract-as t.gtf h > events
```

Check `events` for a header and 16 tab-separated fields per event. Check the exit status and warnings as well.

## Usage

### Install and run

Install this release with TAFFISH and use the versioned command to pin it.

```sh
taf install asprofile b-1.0.4-r1
taf-asprofile-vb-1.0.4-r1 --version
taf-asprofile-vb-1.0.4-r1 --help
```

The examples use `taf-asprofile` with that version selected. You can also use `taf install --from .` in a local checkout with the matching image available. Image acquisition needs network access unless it is already cached. The ASprofile programs need no network service, reference download, index or model.

Always name the executable before positional inputs. A filename in command position can be treated as a program. A leading `--` ends wrapper option handling and retains command dispatch. The default is `extract-as`. No arguments or `taf-asprofile -- --help` elicit native usage and a nonzero exit. Use `--help` for the installed guide and `--version` for the package.

TAFFISH Core 0.13.0 joins manual arguments as shell text. A filename with spaces can split into several arguments even if quoted in your shell. Use simple names without spaces or shell metacharacters. Inspect the generated command with `--compile extract-as t.gtf h`.

#### Files and examples

Copy your inputs to a clean working directory visible to the container. Put consecutive exon rows for each transcript in tab-separated GTF files. Use consistent gene identifiers across samples. Include quoted `gene_id` and `transcript_id` attributes. Verify that the first exon row of every transcript includes an explicit `FPKM` before using values from either C program. Keep identifiers short. The header file `h` can contain just the corresponding FASTA header lines beginning with `>`, one per chromosome. No sequence is required. Use trusted, well-formed records.

Run each example separately with fresh output names. Inspect status, diagnostics, row counts and contents before copying an output into the next step. The host shell truncates a redirected file before it starts the program, even on failure.

| Command | Inputs and output |
| --- | --- |
| `taf-asprofile extract-as t.gtf h > events` | Outputs a header and 16 tab-separated fields per event record. Repeated IDs can occur. |
| `taf-asprofile extract-as t.gtf h -r mapping.tmap reference.gtf > annotated.tsv` | Uses a matching transcript map with a header and reference GTF. Check each row against the 19-column header and verify all three reference fields. |
| `taf-asprofile summarize_as.pl t.gtf events -p result` | Reads the extraction output with its header. Reserve two unused paths for the eight-column catalog `result.as.nr` and the per-gene table `result.as.summary`. |
| `taf-asprofile extract-as-fpkm a.gtf h result.as.nr > a.fpkm` | Uses one sample and the catalog. Adds an FPKM column on stdout. Coordinate tolerance defaults to zero. |
| `taf-asprofile extract-as-fpkm a.gtf h result.as.nr -W 9 > window.fpkm` | Changes the coordinate tolerance to 9. Check the ARM64 caveat before using either quantification example. |
| `taf-asprofile collect_fpkm.pl a,b -s fpkm > comparison.tsv` | Use distinct labels for aligned nine-column files `a.fpkm` and `b.fpkm` from the same catalog. Compares ratios in sample order. The comparison provides no statistical significance test. |

The Perl scripts retain their original names and shebangs. They are executable on PATH. The published guide uses abbreviated names for some scripts. Use the names in the table.

<details>
<summary>Upstream limitations and recovery</summary>

* **Missing FPKM.** If the first exon row of a transcript lacks `FPKM`, `extract-as` (column 15) and `extract-as-fpkm` (column 9) can silently reuse a previous value. Discard suspect numbers and rerun with verified inputs.
* **Reference coverage.** If the reference GTF lacks records for a query chromosome, `extract-as -r` can exit 0 and write 16 fields under a 19-field header. If a mapped reference ID is missing on that chromosome, the program can also fail an assertion and exit nonzero. Check chromosome coverage, mapped IDs and every row width. Discard failed output and rerun with matching files.
* **First mapping.** Even in a full-width `extract-as -r` row, a valid match for the first query ID in sorted map order can appear as three dashes in fields 17–19 (`ref_id`, `class_code`, `ref_exon`) with status 0. Reversing input rows does not correct it. Check against the map and reference yourself. Avoid relying on these fields if complete annotation matters.
* **Summary files.** With `-p result`, `summarize_as.pl` opens and truncates `result.as.nr` and `result.as.summary` before checking the inputs. Either path can overwrite an input even on exit 0. Keep both paths distinct from every input. After a collision, restore from an external backup and rerun with a fresh prefix. A missing input or an open error may leave an empty, header-only or populated partial result. An error naming `result.summary` can refer to either actual output. On a gene change, the script can delete files named after the previous group's event IDs.
* **Summary input paths.** Check the GTF and event table paths that `summarize_as.pl` actually receives. A lone `-` in either position reads standard input (stdin) even when a file named `-` exists. Quoting the name alone does not help. Empty stdin for the event table can leave only headers in both outputs. Unrelated rows from stdin for the GTF can enter the summary. Both cases can exit 0. Both outputs are still at risk of truncation. Rename the file or verify that `./-` reaches the script intact. If the path is shortened to `-` or you cannot verify it, rename the file. Discard suspect outputs, rerun with clean copies and a fresh prefix in a new directory, and check both tables against the intended files.
* **Summary counts.** X classes can appear in the catalog even when the summary omits them. Count records and check IDs directly in `.as.nr`. The `events_total` field can differ from the row count.
* **Quantification.** On ARM64 the native `extract-as-fpkm` and launcher both returned 152 on a small valid input despite the expected nine-column table, with and without `-W 9`. No particular failure code is guaranteed. Treat nonzero exit as failure. Rerun on native Linux amd64, where the same checks returned 0, and verify the table. The C entry point ends without an explicit status. This observation does not establish a signal or a precise cause.
* **Input validation.** Both C programs can skip rows with warnings. Check chromosome names and event IDs. Quantification can write a header before failing to open the catalog. Avoid malformed inputs, long names and missing option values. Supply an integer to `-W`. The source also accepts `-asv` for ASV records and `-j FILE` for junctions, absent from the native usage line. Use short paths. With `-j`, the first sorted junction can be missed and a tenth field is added under a nine-field header. Avoid that mode for counts and for collection.
* **Sample labels.** Give `collect_fpkm.pl` unique, nonempty labels in sample order. The script can drop a trailing empty label. Repeating a label can duplicate columns and silently distort ratios on exit 0. In a small test, `a,a` produced two ratios of 0.5 where `a,b` gave 1 for each sample. Check the output headers and order against the actual samples, then verify the ratios.
* **Collection.** The script can delete paths equal to set names or stringified ratio values. It takes the first file as the model. A bad header may only produce a warning. Missing IDs can leave empty values even on success. Some X classes cause an error after output has begun. Check matching headers, IDs, grouping and row counts across files before comparing. Avoid incompatible tables.

After any failure, leave the suspect files aside and start over with new copies in an empty directory. If a name collision occurred, restore affected files from backup. For the six main modes above with simple filenames, the launcher reproduced the upstream diagnostics, side effects and exit codes.

</details>

### TAFFISH help

```sh
taf-asprofile-vb-1.0.4-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/asprofile/b-1.0.4-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Group consecutive GTF exon rows by transcript. The matching header file needs only one FASTA header line per chromosome. Keep copies in a disposable directory: the Perl scripts can delete unrelated files, even on success.

## Technical Details

Release: [vb-1.0.4-r1](https://github.com/taffish/asprofile/tree/vb-1.0.4-r1) · [Package manifest](https://github.com/taffish/asprofile/blob/d84d5250b76522f7fdad3e6bea1acd9faf2a0bcc/taffish.toml) · Image: `ghcr.io/taffish/asprofile:b-1.0.4-r1`

<details>
<summary>Package overview</summary>

This package runs [ASprofile b-1.0.4](https://ccb.jhu.edu/software/ASprofile/) through one launcher. The four upstream programs read local text files. They extract alternative splicing events from transcript annotations, build a catalog, report FPKM values and compare samples.

</details>

<details>
<summary>Platforms and local checks</summary>

| Native Linux image | Backends exercised | Scope |
| --- | --- | --- |
| amd64 | Docker, Podman, Apptainer with a read-only SIF | Four commands, both extraction modes, both quantification modes and failure cases. The mapping and file safety limitations apply. |
| arm64 | Docker, Podman | Same command checks. Quantification returned nonzero as detailed above. |

Choose an installed backend with `TAFFISH_CONTAINER_BACKEND=docker`, `podman` or `apptainer` before the command. Use relative paths in the mounted working directory. Docker on Linux may write root-owned files. Select a suitable local UID and GID where necessary. A read-only mount protects files there, but output prefixes need a writable directory.

The local checks used TAFFISH 0.13.0, fresh offline smoke commands, separate read-only non-root checks for Docker and Podman, and paired direct and launcher runs with small synthetic text records. These are software regression tests. No biological interpretation or production dataset validation is implied.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-or-later.

### Source, license and citation

The image `ghcr.io/taffish/asprofile:b-1.0.4-r1` uses the [official archive](https://ccb.jhu.edu/software/ASprofile/ASprofile.tar.gz), SHA-256 `d65107aeaf55aaa3ef9d11c2a26052edd4c69fb8b6a3524d6e390a15c55c8879`. The directory and first CHANGELOG entry identify b-1.0.4. The programs have no separate version switch. Release 1 identifies this packaging revision.

The [Dockerfile](docker/Dockerfile) uses the upstream makefile to compile both C programs on Debian 12 for the target architecture. It installs the original Perl scripts with execute permission. The image includes the corresponding sources, makefile, build instructions, notices and GPL text under `/usr/local/share/asprofile`. It omits upstream example datasets, old binaries and build tools. Runtime Perl comes from the pinned Debian base.

[Apache-2.0](LICENSE) applies to the TAFFISH packaging. ASprofile is copyright Liliana Florea and distributed under GPL-2.0-or-later. See the packaged COPYRIGHT and source notices. Debian package notices are under `/usr/share/doc`.

Florea L, Song L, Salzberg SL. [Thousands of exon skipping events differentiate among splicing patterns in sixteen human tissues](https://pubmed.ncbi.nlm.nih.gov/24555089/). F1000Research 2013, 2:188. The [project page](https://ccb.jhu.edu/software/ASprofile/) cites [version 1](https://doi.org/10.12688/f1000research.2-188.v1). PubMed indexes [version 2](https://doi.org/10.12688/f1000research.2-188.v2).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
