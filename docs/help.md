ASprofile b-1.0.4-r1

Use a NEW, disposable working directory with copies of trusted input files.
Keep originals and backups outside it. Use no links. Choose a fresh prefix.
The two Perl commands can DELETE unrelated files even when they exit zero.
  summarize_as.pl may remove files named after event IDs on a gene change.
  collect_fpkm.pl may remove files named after set labels or ratio values.
Keep no numeric file names or files matching set labels. Never use paths as
set labels. Use simple labels such as a,b and copies named a.fpkm, b.fpkm.

Usage:
  taf-asprofile --help
  taf-asprofile --version
  taf-asprofile --compile extract-as t.gtf h
  taf-asprofile extract-as t.gtf h [-r mapping.tmap reference.gtf]
  taf-asprofile summarize_as.pl t.gtf events -p result
  taf-asprofile extract-as-fpkm a.gtf h result.as.nr [-W 9]
  taf-asprofile collect_fpkm.pl a,b -s fpkm

Always name the program before its input. A file in first position can be
treated as a command. The wrapper consumes a leading -- and still dispatches.
With no arguments the default extract-as prints usage and fails, as does
taf-asprofile -- --help. The tools have no separate version switch.
TAFFISH Core joins manual arguments as shell text. Spaces can split a name.
Use simple names without spaces or shell metacharacters. Inspect the
generated command with --compile.

Examples:
  taf-asprofile extract-as t.gtf h > events
  taf-asprofile summarize_as.pl t.gtf events -p result
  taf-asprofile extract-as-fpkm a.gtf h result.as.nr -W 9 > a.fpkm
  taf-asprofile collect_fpkm.pl a,b -s fpkm > comparison.tsv

Run each step separately. Check its exit status, stderr and output before
continuing. Shell redirection truncates an existing file even on failure.
Group GTF exons by transcript. Include gene_id and transcript_id and use
consistent gene names. File h lists matching FASTA headers starting with >.
Check for explicit FPKM on the first exon row of every transcript. If absent,
extract-as (column 15) and extract-as-fpkm (column 9) can silently reuse a
previous value. Discard suspect values and rerun with verified inputs.
No sequence, index, model or data download is required by these commands.
For the last example supply a.fpkm and b.fpkm from the same event catalog.

File safety and result checks
  With -p result, summarize_as.pl truncates result.as.nr and result.as.summary
  before checking inputs. Keep both paths distinct from all inputs. A clash
  can overwrite an input on exit 0. Restore lost files from an external backup.
  Check both input paths as received. A lone - for the GTF or events reads
  stdin even if a file named - exists. Rows may be missing or unrelated on
  exit 0. Rename the file or confirm the script receives ./- intact.
  An open error may name result.summary. Errors can leave headers or partial
  tables. Discard suspect outputs. Rerun on clean copies in a new directory
  with a fresh prefix. Check both outputs. Summary counts can omit X classes.
  Count .as.nr rows directly, including X classes. events_total can differ.

  extract-as writes 16 fields. With -r, missing reference coverage can yield
  16 fields under a 19-field header on exit 0. A mapped ID missing on the
  query chromosome can trigger an assertion and a nonzero exit. Check coverage
  and every row width. Even at full width, the first sorted query ID can show
  dashes in fields 17 to 19 on exit 0. Reordering does not help. Verify ref_id,
  class_code and ref_exon against the map and reference.
  Both C commands can skip rows on warnings. Use short, valid identifiers
  and verify chromosome names, event IDs, counts and column widths.

  extract-as-fpkm writes nine columns. -W sets the coordinate tolerance
  (default 0). On ARM64 it can exit nonzero even after writing a table.
  Treat this as failure. Rerun on native Linux amd64 and check the table.
  The source accepts -asv for ASV input and -j FILE for junctions, both
  absent from native usage. With -j a tenth field lacks a header and the
  first sorted junction may be missed. Avoid -j for counts or collection.
  Supply an integer to -W and a short file name to -j. Missing option
  values can crash the program. Check stderr even if a header is present.

  collect_fpkm.pl uses the first table as its model. Missing IDs or a bad
  header may cause missing values even on success. Check the headers,
  matching event IDs and row counts in all inputs before collection.
  Use unique, nonempty labels. A trailing empty label can be dropped.
  Repeated labels can duplicate columns and distort ratios even on exit 0.
  Match output headers and order to the samples, then verify the ratios.
  X classes can stop collection. Avoid mixed or incompatible tables.

Backends
  Use relative paths under the mounted working directory. Container access
  may include your home. Docker writes can belong to root on Linux.
  TAFFISH_CONTAINER_BACKEND=docker taf-asprofile extract-as t.gtf h
  TAFFISH_CONTAINER_BACKEND=podman taf-asprofile extract-as t.gtf h
  TAFFISH_CONTAINER_BACKEND=apptainer taf-asprofile extract-as t.gtf h

Upstream guide
  https://ccb.jhu.edu/software/ASprofile/
