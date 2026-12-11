# Usage Notes

## Accessing the files

QPX files are plain Parquet files and can be read by any Parquet reader, including DuckDB,
pandas and PyArrow, Polars, Apache Spark and the R arrow package. We read every view of the
benchmark dataset of Supplementary Fig. S1, as written and after relayout, and of the MaxQuant
and FragPipe conversions of the comparison with the source tool outputs, which store scores and
parameters as structures, with Polars 2.1.0, PySpark 4.2.1 and R 4.5.3 with arrow 25.0.0, and
obtained the same values as with PyArrow 25.0.0, nested columns included, with two exceptions. Spark reads files with byte-stream-split
encoded columns, which QPX writes where that encoding is smallest for floating-point values,
only with its vectorized Parquet reader turned off
(`spark.sql.parquet.enableVectorizedReader=false`), and R reads a missing structure as a
structure with missing fields. Files written by the DIA-NN, MaxQuant, FragPipe, Proteome Discoverer and
Spectronaut converters store score and parameter lists as structures with one field per name,
which a generic reader sees as structures (in DuckDB, for example,
`additional_scores.diann_cscore`); the `qpx` package reads them back as lists, and the file
metadata lists the columns stored this way. Queries over HTTP
read only the parts of a file they need: over a simulated link with 50 ms latency and 100 Mbit/s
bandwidth, reading the features of one protein from the feature view of a DIA-NN analysis took 1.1 s,
against 44 s to download the view (Supplementary Fig. S3). For analyses that read whole views or
run many queries, we recommend downloading the dataset folder first. The query below counts the
confidently identified
protein groups per run in one DIA dataset:

```sql
SELECT r.run_file_name, count(*) AS protein_groups
FROM 'PXD004701.pg.parquet' AS pg,
     unnest(pg.grouped_runs) AS r(run_file_name)
WHERE pg.is_decoy IS NOT TRUE AND pg.pg_qvalue <= 0.01
GROUP BY r.run_file_name
ORDER BY protein_groups DESC;
```

With DuckDB 2.0.0, a filter in a query that unnests a list in its `FROM` clause, as above, is not
passed to the Parquet scan, so every row group is read; for a selective lookup, such as the
protein groups of one protein, unnesting the list in the `SELECT` clause instead lets DuckDB skip
the row groups that cannot match.

The `qpx` Python package (`pip install qpx`; this paper cites version 1.4.0, also available as
the container image `ghcr.io/bigbio/qpx:1.4.0`) opens a dataset
folder as a single object, runs SQL across its views with DuckDB, converts tool outputs,
validates files and exports quantification results to MuData; its documentation is at
https://qpx.quantms.org. An example Python script in the repository of this paper
(`examples/read_dataset.py`; see Code Availability) attaches the sample of each quantification
unit to the protein-group quantities, joins feature intensities to the sample annotations and
assigns peptides to the folds described below.

## QPX Explorer

The QPX Explorer of the quantms portal (https://portal.quantms.org/apps/qpx-explore) opens one
dataset version at a time and queries it with DuckDB on the server. It shows the files and
their row counts, the samples and runs, protein and peptide search and a gallery of curated
queries (Fig. 4a). [TBD: portal description]

## QPX UI

QPX UI (https://github.com/bigbio/qpxui) is an open-source desktop viewer for macOS, Windows
and Linux that opens a local dataset folder, an S3 bucket or any dataset of the quantms portal.
It queries the data with DuckDB on the user's machine, reading only the parts of remote files a
query needs, and builds a report with identification and quality control charts for each
dataset (Fig. 4b). [TBD: version cited]

## Error rates and decoys

Every `psm`, `feature` and `pg` row has an `is_decoy` flag, and the q-values are stored as the
workflow computed them: `psm.qvalue` for PSMs, `feature.precursor_qvalue` and
`feature.global_qvalue` for precursors within a run and across the dataset, and `pg.pg_qvalue`
and `pg.global_qvalue` for protein groups within a run and across the dataset. A null q-value
means that the source reported none. To use the rows at a given error rate, drop the decoys and
filter on the q-value of the level the analysis needs; the `confident()` methods of the `qpx`
package do this for PSMs and features. [TBD: export threshold and decoys of each subset]

## Quantities and missing values

A feature row holds one primary intensity per label channel (`intensities`), and a `pg` row one
primary `intensity` for its label; further quantities reported by the tool, such as normalised,
label-free quantification (LFQ) or intensity-based absolute quantification (iBAQ) values, are kept under their tool names in `additional_intensities`. Several
quantities can therefore exist for the same row, and analyses should state which one they used.
[TBD: source of the primary quantities of each subset] Missing values take three forms. A null intensity in an existing row means that the
peptide or protein group was identified in that run or channel but not quantified; a missing row
means that it was neither identified nor quantified there, as the converters add no zero or null
placeholders; and a null in any other column means that the source did not report the value.
Zeros occur in the TMT datasets, which OpenMS quantified: a channel receives an intensity
of zero when no reporter ion peak lies within the mass tolerance of its reporter m/z, or when the
correction for isotopic impurities, solved as a non-negative least-squares problem, assigns its
signal to neighbouring channels. A zero therefore marks a channel without detected signal rather
than a measured abundance, and analyses should treat it as missing before a log transformation.
The feature view keeps these zeros as the tool reported them. In PXD014145, 269,710 of the
1,391,060 feature channel intensities (19%) are zero both in the MSstats input table and in the
feature view, and they concentrate in the three channels without an annotated sample in its SDRF (99%, 75%
and 33% of the intensities of TMT126, TMT127N and TMT127C, against less than 1% in each of the
eight channels of A549 cell samples). [TBD: zeros in the pg view of TMT datasets]

## Numerical precision and identifiers

Files rewritten by `qpxc transform relayout` keep 12 mantissa bits for intensities and mass
errors and 16 for retention times, ion mobilities and collisional cross sections, a relative error
of at most 1.2 × 10^-4^ for intensities, well below the variation between repeated measurements of
a precursor; the file metadata key `qpx.mantissa_bits` lists the rounded columns. Scores, q-values
and m/z values are not rounded, so the rows that pass a threshold do not change, but intensities
should be compared with a tolerance rather than for equality. Row identifiers (`psm_id`,
`feature_id`, `pg_id`) are unique within a dataset version only: relayout renumbers them, and
older specifications derive them differently. To match records across versions or datasets, use
the content columns, such as the peptidoform, charge, run file name and protein accessions.
[TBD: whether the deposited files were rewritten with relayout]

## Reuse

The corpus suits several kinds of reuse without returning to the raw files. Protein-group
quantities from datasets with the same organism and tissue annotation can be combined into
expression atlases; feature-level intensities allow a quantification method to be applied
uniformly across datasets, which supports both meta-analyses and benchmarking of
quantification and normalisation methods; and the PSM records, with their peptidoforms,
charges, retention times and scores, provide training and evaluation data for retention
time and fragment spectrum prediction and for PSM rescoring. [TBD: HLA-binding models]

## Splits for machine learning

Models of peptide properties overestimate their accuracy when the same peptide occurs in the
training and the test data, including in another modified form or another dataset
[@Wen_2024]. We recommend assigning peptides to ten folds by sequence: take the unmodified
`sequence`, replace isoleucine by leucine, compute the MD5 digest of the upper-case string, read
it as a big-endian integer and take the remainder modulo 10. All peptidoforms and PSMs of a
sequence then fall in the same fold, in every dataset and every version of the corpus, without a
separate split file; we suggest folds 8 and 9 for validation and testing. The example scripts
implement this rule.

## Combining datasets

Datasets come from different laboratories, instruments, acquisition methods and labelling
strategies, so quantities are not directly comparable across datasets without normalisation and
correction for batch effects. Intensities are reported as produced by each workflow (for
example, DIA-NN or OpenMS label-free and TMT reporter intensities) and are not normalised across
datasets. Error rates are controlled within each dataset, at the levels and thresholds the
workflow applied, which the provenance view records where the workflow reports them; combining
datasets does not preserve these error rates.

The workflows read the enzyme, modifications and labels of each dataset from its SDRF but apply
one search and quantification strategy per route. Studies whose design calls for a specialised
analysis are represented only by what this strategy finds, which can differ from the results of
the original publication; the SDRF allows such datasets to be reprocessed with other settings. In
the corpus, these are the human leukocyte antigen (HLA) ligands of PXD019643 and PXD021013, which
need non-specific digestion; PXD030983, whose authors also ran an open modification search;
PXD009449, PXD013231 and PXD062529, whose authors searched for modifications outside the
standard set; PDC000127, PXD000561, PXD010154, PXD010899, PXD018450 and PXD024364, whose authors
searched sample-specific or variant protein sequence databases; and the metaproteomes PXD016986,
PXD046290, PXD046320 and PXD054415, whose authors searched databases built for their microbial
communities. No dataset in the corpus was designed for cross-linking or intact glycopeptide
analysis. [TBD: study design of HuiYan-E480 and HuiYanAstralMouse]

## Known issues

Known issues of individual datasets are listed in the `known_issues` column of
`datasets.csv`. [TBD: known issues and where to report them]

## Versions and citation

Each processed version of a dataset is a folder named by its content hash, added next to the
earlier versions rather than replacing them, and each file records its specification version
(`qpx_version`). Users should report the accession and version folder of every dataset they
use, cite this paper and the deposited record [TBD: DOI and versioning of the deposited record],
and cite the original data of each dataset, given in `datasets.csv`, since the results
derive from the submitters' raw files.
