# Methods

## Dataset selection

The corpus comprises 103 datasets: 89 from ProteomeXchange (PXD accessions) [@Deutsch_2025], 8 from
iProX [@Chen_2021], 2 from the Proteomic Data Commons (PDC) of the Clinical Proteomic Tumor Analysis Consortium (CPTAC) [@Thangudu_2024], 1 from MassIVE, 1 named after the PubMed ID of its paper
(PMID23933261, whose runs are in the PRIDE projects PXD005942 and PXD005946) and 2 with no
repository accession [TBD: source]. By hosting
repository, 88 datasets are in PRIDE, 8 in iProX, 3 in MassIVE and 2 in the PDC (Fig. 2a). [TBD: dataset selection criteria] Eighty-two datasets include human
samples and seven mouse samples; the others cover plants, yeast, *Drosophila*, zebrafish,
other vertebrates, bacteria and viruses. The most common instruments are Orbitrap Fusion,
Q Exactive HF, Q Exactive, Orbitrap Fusion Lumos and Q Exactive HF-X (Fig. 2c,d).
The file `datasets.csv` of the deposited record [TBD: URL or data citation] lists every dataset with its accession, hosting repository and original
publication, and the deposited data of each dataset are cited individually [@ds_IPX0000937000; @ds_MSV000085836; @ds_PDC000219; @ds_PXD000561; @ds_PXD000612; @ds_PXD000672; @ds_PXD000865; @ds_PXD002137; @ds_PXD002395; @ds_PXD002767; @ds_PXD002854; @ds_PXD002899; @ds_PXD003497; @ds_PXD003539; @ds_PXD003903; @ds_PXD003947; @ds_PXD004242; @ds_PXD004452; @ds_PXD004683; @ds_PXD004684; @ds_PXD004701; @ds_PXD004732; @ds_PXD005526; @ds_PXD005942; @ds_PXD005946; @ds_PXD006225; @ds_PXD006675; @ds_PXD008333; @ds_PXD008722; @ds_PXD008840; @ds_PXD009348; @ds_PXD009449; @ds_PXD009737; @ds_PXD010154; @ds_PXD010429; @ds_PXD010595; @ds_PXD010899; @ds_PXD010957; @ds_PXD011821; @ds_PXD011896; @ds_PXD012131; @ds_PXD012174; @ds_PXD012574; @ds_PXD012636; @ds_PXD013231; @ds_PXD013658; @ds_PXD013868; @ds_PXD014145; @ds_PXD014404; @ds_PXD014414; @ds_PXD014525; @ds_PXD014877; @ds_PXD016986; @ds_PXD017199; @ds_PXD018450; @ds_PXD018830; @ds_PXD019483; @ds_PXD019643; @ds_PXD020109; @ds_PXD020192; @ds_PXD020248; @ds_PXD020252; @ds_PXD021013; @ds_PXD021394; @ds_PXD022469; @ds_PXD022992; @ds_PXD023508; @ds_PXD023662; @ds_PXD024364; @ds_PXD024742; @ds_PXD025864; @ds_PXD027008; @ds_PXD027817; @ds_PXD028251; @ds_PXD028618; @ds_PXD028735; @ds_PXD030304; @ds_PXD030348; @ds_PXD030671; @ds_PXD030983; @ds_PXD031498; @ds_PXD034656; @ds_PXD036643; @ds_PXD036826; @ds_PXD038732; @ds_PXD040266; @ds_PXD041047; @ds_PXD041268; @ds_PXD041421; @ds_PXD042233; @ds_PXD046290; @ds_PXD046320; @ds_PXD048538; @ds_PXD052856; @ds_PXD054415; @ds_PXD058009; @ds_PXD062529; @ds_PXD070780; @ds_PXD071155]. [TBD: data citations for three datasets]

According to the acquisition method annotated in their SDRF files, 60 datasets were acquired
in data-dependent mode (52 label-free, 7 TMT-labelled and 1 with both label-free and TMT
runs) and 24 in data-independent mode; 4 datasets contain both DDA and DIA runs, and 15
have no acquisition method annotated (Fig. 2e). [TBD: counts]

## Sample metadata annotation

Each dataset is described by an SDRF-Proteomics file [@Dai_2021], which lists one row per MS
run and label channel and records the organism, tissue or cell type, disease, instrument,
labelling, enzyme, modifications and other experimental factors using ontology terms. SDRF
files are curated in the community repository of annotated datasets
(https://github.com/bigbio/sdrf-annotated-datasets) and validated with sdrf-pipelines
(https://github.com/bigbio/sdrf-pipelines). [TBD: SDRF curation and review] The SDRF drives
both the processing workflows, which read search parameters and the experimental design
from it, and the QPX sample and run views, which keep the curated values as text; the run view also stores the
ontology terms of run-level values such as the instrument, and the ontology view maps the
columns of each view to controlled vocabulary terms.

## Data processing workflows

Datasets were processed with Nextflow workflows that follow nf-core practices
[@Di_Tommaso_2017; @Ewels_2020] and run every tool from a versioned container, which fixes the
software version of each step and lets the same workflow run on a laptop, a cluster or the cloud.

DDA datasets were processed with quantms [@Dai_2024], which is built on OpenMS
[@Pfeuffer_2024]. [TBD: search and quantification parameters and quantms versions] DIA datasets were processed with the DIA-NN-based quantms
workflow (quantmsdiann) [@Demichev_2019]. [TBD: DIA-NN versions and search settings] The identification-only datasets were produced with the
`quantms-msnet` recipe. [TBD: MSNet and how these datasets were searched] [TBD: immunopeptidomics datasets (nf-core/mhcquant [@Bichmann_2019; @Scheid_2025])]

Each dataset records its processing chain in the QPX provenance view: the tools and, where
the source provides them, their versions, parameters and false discovery rate (FDR) thresholds.

## The QPX format

QPX organises the results of one dataset into views (Table 1). Data views hold identification
and quantification results: `psm` holds peptide-spectrum matches with scores and, optionally,
fragment peak arrays; `feature` holds identified and quantified peptide features per run, with
a quantity for each label channel and the origin of each identification (direct, transferred
between runs, or secondary, from a co-fragmenting peptide of a chimeric spectrum); `pg` holds
protein groups and their quantities; `pepmap` is a deduplicated peptide-to-protein map and
`protein` annotates the proteins from the sequence database; `site` and `proteoform` hold
modification-site claims and claims of protein isoforms, variants and processed chains from
peptide evidence, each with its own error control; `prsm` and `proteoform_composition` hold the
proteoform-spectrum matches and intact proteoforms of top-down analyses; `fragment` and `xic` hold
fragment ion quantities and extracted ion chromatograms of DIA analyses; and `mz` holds survey (MS1) and
tandem (MS2) spectra, for example from mzML files [@Martens_2011]. Metadata views describe the samples
(`sample`), the MS runs and their link to samples and channels (`run`), the project and its
publication (`dataset`), the controlled vocabulary terms of its columns and scores (`ontology`)
and the processing chain (`provenance`). Absolute and differential expression results are
stored as AnnData files (`.h5ad`) [@Virshup_2024], and the quantification results of a dataset
can be exported as a single MuData file (`.h5mu`) [@Bredikhin_2022]. `qpxc convert` copies the
SDRF next to the views as `{PREFIX}.sdrf.tsv`. Parquet views are named `{PREFIX}.{view}.parquet`, for example
`PXD014414.feature.parquet`.

Each view has a schema, shipped with the QPX package as a YAML definition, that fixes the
column names and types, including nested types: a feature's intensities, for example, are a
list of (label, intensity) pairs that join to the label channels declared in the run view, and
a channel that was identified but not quantified has a null intensity. Peptidoforms are written
in a canonical ProForma 2.0 form [@LeDuc_2022], with fixed modifications and labels written
inline and modifications as Unimod accessions, so the same peptidoform has the same string
whichever tool reported it. Scores and tool-specific parameters are name-value pairs,
and the ontology view maps their names to PSI-MS and other controlled vocabulary terms where a
mapping exists [@Mayer_2013]. The schema distinguishes three kinds of column: required columns
must be present and, unless declared nullable, non-null, nullable columns must be present but may be null, and optional
columns may be left out of a file. Each Parquet file stores the specification version
(`qpx_version`) and the writing software in its file-level metadata, and every column carries
its description in the field metadata, so a file can be interpreted without the specification
at hand. The file `data_dictionary.csv` of the deposited record [TBD: URL or data citation], generated from the schemas, lists every column of every view with
its type, requirement and description.

The specification uses a `{major}.{minor}` version. During the current stabilisation period on
the 1.x line, a minor version may change the data model; readers check the `qpx_version` of
each file. This paper describes specification 1.4, written by QPX 1.4.0; all files in the
deposited record follow it. Specification 1.4 adds the top-down views and includes the changes
of specification 1.3, which no release wrote on its own: the canonical peptidoform described
above and a new derivation of the row identifiers. The peptidoform strings and row identifiers
of the deposited files can therefore differ from those of older versions of the same dataset on the
quantms portal, and these columns cannot be used to join the two. [TBD: migrated datasets and the information they lack] The `qpxc validate`
command checks a dataset against the schemas: column presence and types, nulls in required
columns and nested fields, primary-key uniqueness, value ranges, file metadata and references
between views; on request it also checks consistency across views and derives the row
identifiers again.

## Storage layout and query performance

QPX files are laid out so that a query reads only the parts it needs. Parquet stores each column
separately, so counting PSMs by charge reads the charge column and none of the peptidoforms or
scores. Converters write row groups of at most 131,072 rows, fewer when rows are large so that a
row group takes at most 256 MiB in memory, and the statistics of each row group and the page
index record the minimum and maximum of every column, so that a reader skips the row groups and
pages whose values cannot match a filter. Columns are compressed with Zstandard at level 9, and
each takes the encoding that is smallest on its first row group (dictionary, plain,
byte-stream-split for floating-point values or delta for integers), since the smallest encoding
depends on the data and not only on the column. Lists keep in one row what is read together,
such as the channel intensities of a feature and the runs of a quantification unit. The
converters for DIA-NN, MaxQuant, FragPipe, Proteome Discoverer and Spectronaut, whose outputs
have a fixed set of scores and parameters, store these name-value lists as structures with one
field per name, so that each score is a column of its own that a reader can select and filter on;
the file metadata lists the columns stored this way, and the `qpx` package reads them back as
lists.

Statistics let a reader skip data only where similar values are stored together. Before
publication, `qpxc transform relayout` can therefore sort the views by the columns of common
lookups, recording the order in the file metadata: `psm` by peptidoform, charge, run and scan,
and `feature` and `pg` by protein. As these two views are read by run as often as by protein,
relayout first cuts their runs, in name order, into batches of about eight row groups of rows,
then sorts each batch by anchor protein and further `feature` by peptidoform, charge and run and
`pg` by runs and label. The rows of one protein then lie in about one row group per batch, and
those of one run in the row groups of its batch. The DIA-NN converter itself writes `feature`
and `pg` in batches of runs sorted by protein. Neighbouring rows share peptidoforms and
proteins, which also makes the files smaller. Relayout numbers the feature, protein-group and PSM identifiers in the
new row order: converters derive them as 64-bit hashes of the identity columns, which no
encoding compresses, whereas consecutive numbers take almost no space under delta encoding. It
also rounds measured values,
keeping 12 mantissa bits for intensities and mass errors and 16 for retention times, ion
mobilities and collisional cross sections (a relative error of at most 2^-13^ and 2^-17^), while
scores, q-values and m/z values are left untouched. Each step is recorded in the file metadata.
Supplementary Fig. S1 compares
the size, query times and memory use of the resulting files with those of the text outputs of the
same analysis.

## Conversion from third-party tools

[TBD: converter and QPX release of each subset] The `qpxc convert` commands of QPX 1.4.0 read the outputs of MaxQuant,
FragPipe, DIA-NN, Spectronaut [@Bruderer_2015], Proteome Discoverer [@Orsburn_2021], OpenMS
(consensusXML), the CPTAC Common Data Analysis Pipeline [@Rudnick_2016], mzIdentML [@Vizcaino_2017] and the quantms MSstats
input table [@Kohler_2023], as well as the top-down results of TopPIC [@Kou_2016] and mzIdentML. Converters map each tool's columns to QPX fields, rewrite
modification notation into the canonical ProForma form, convert units such as retention time in
minutes to seconds, and take the sample and run metadata from an SDRF where one is given. When
the source does not report a value, the field is left null rather than estimated: DIA-NN
reports, for example, have no PSM-level table, so DIA-NN conversions have no `psm` view. Values
that a converter derives are labelled as such: when a consensusXML file reports no protein
abundance, the protein-group intensity is the sum of its unique peptides and is marked with
that quantification method. Supplementary Table S1 lists the views that each converter writes,
and the documentation lists where each field comes from.

## Quality control

[TBD: quality-control metrics from pmultiqc [@Yue_2026], a MultiQC [@Ewels_2016] plugin]

## Ethics statement

This study reanalysed only data that the original studies had deposited in public
repositories; it collected no new samples and performed no experiments on humans or animals.
Ethical approval and informed consent for the human samples, and approval of the animal
experiments, are those of the original studies, which describe them in their publications.
[TBD: approvals and consent for HuiYan-E480 and HuiYanAstralMouse, which have no repository record]
