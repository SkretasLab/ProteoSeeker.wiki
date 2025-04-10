# 3. Use
<p align="justify">It is suggested to run ProteoSeeker in a Docker container through its image than directly through the command-line, when that is possible. Running ProteoSeeker through the command-line would be necessary to perform the tests described in the evaluation section or when the same SRA sample is to be analyzed multiple times. In this case, running ProteoSeeker directly through the command-line would retain the SRA file after it is downloaded and processed, so there is no need to download and process it again in future runs. <strong>You should delete file "info.txt" from the "input" directory before providing input files from that directory directly to ProteoSeeker.</strong> In addition, you could optionally delete the following files: "results_demo.txt" from the "results" directory, "sra_files_demo.txt" from the "sra_files" directory, "info.txt" from the "installation/output_errors" directory, "demo_file.txt" from the "profile_protein_dbs/profile_dbs", "profile_protein_dbs/filtered_protein_dbs" directories and "demo_file.txt" from directories "1", "2", ..., "19" in the "parameter_files" directory, as they are not needed to install or run ProteoSeeker (they were needed to retain the proper structure of directories in the repository of ProteoSeeker).</p>

## 3.1 Parameter file
<p align="justify">In general, the easiest and suggested way to run ProteoSeeker is by using a parameter file. A parameter file should, at least, contain the parameters for the options of ProteoSeeker which are to be modified from their default values. Parameter files for different case-scenarios are offered by the installation of ProteoSeeker for utilizing it in a Docker container or directly through the command-line. The "template" parameter files contain all options. In addition, we advise that the paths used as input to ProteoSeeker (for files or databases) contain no whitespaces and are absolute paths instead of relative paths, although ProteoSeeker is designed to handle these cases.</p>

## 3.2 Options
<p align="justify">The options of ProteoSeeker as a command-line tool, their default values and their descriptions are presented below.</p>

~~~bash
ProteoSeeker Version 1.0.0

Usage:
python proteoseeker.py -pfp <parameters_file_path> [other_options]
or
python proteoseeker.py [options]

Option description:
1. Parameter type
2. Req: Required, Opt: Optional
3. Default value (shown if not empty or none)
4. Description

Terminology:
SPD: seek profile database
TPD: taxonomy profile database
SFPD: seek filtered protein database
TFPD: taxonomy filtered protein database

Options:
---------Input and output options---------
   -i/--input                     Str -Req- The path of the folder with the input files. The
                                  input files can either be single-end or paired-end FASTQ
                                  files but not both.

   -sc/--sra-code                 Str -Opt- A RUN accession code from the SRA database of
                                  NCBI.

   -c/--contigs                   True/False -Opt: False- Indicates whether the files in the
                                  input folder are (non-compressed) files with contigs or
                                  genomes in FASTA format.

   -pi/--protein-input            True/False -Opt: False- Indicates whether the input folder
                                  contains a file with protein sequences in FASTA format.

   -a/--adapters                  Str -Req: adapters.fa- Path to the file with the adapters.

   -pdp/--protein-database-path   Str -Opt- Path to the protein database file.

   -kdp/--kraken-database-path    Str -Opt- Path to the kraken database folder.

   -psp/--profiles-seek-path      Str -Opt- Path to the seek profile database with the
                                  profiles associated with one or more protein families.

   -pyp/--profiles-phylo-path     Str -Opt- Path to the phylo profile database with the
                                  profiles associated with one or more protein families.

   -pbp/--profiles-broad-path     Str -Opt- Path to the profile database with the profiles to
                                  be searched in the each protein identified with at least one
                                  profile from the seek profile database.

   -sp/--swissprot-path           Str -Opt- Path to the Swiss-Prot protein database.

   -mp/--motifs-path              Str -Opt- Path to the file with the motifs.

   -pfp/--parameters-file-path    Str -Opt- The path to the file with the parameters and their
                                  values.

   -o/--output                    Str -Opt- Path to the output folder.

---------Protein family options---------
   -fc/--family-code              Str -Opt- The seek protein family codes.

   -fct/--family-code-taxonomy    Str -Opt- The phylo protein family codes.

   -dn/--database-name            Str -Opt- The seek profile database (SPD) and seek filtered
                                  protein database name (sfdp).

   -dnt/--database-name-taxonomy  Str -Opt- The taxonomy profile database (TPD) and taxonomy
                                  filtered protein database name (tfdp).

   -sns/--seek-names-status       True/False -Opt: False- Determines whether the protein names
                                  used to filter the protein database and create the SFPD will
                                  be determined solely based on the protein names provided by
                                  the user (True) or solely based on protein names
                                  automatically identified with or without the addition
                                  protein names provided by the user (False).

   -spn/--seek-protein-names      Str -Opt- Protein names, divided by commas, given as input
                                  from the user and used to filter the seek protein database.
                                  If such protein names are indeed provided and -sns is False,
                                  then these protein names are added to the automatically
                                  identified ones. If such protein names are not provided and
                                  -sns is False, then only the aumatically identified ones are
                                  used for the filtering.

   -tns/--taxonomy-names-status   True/False -Opt: False- Determines whether the protein names
                                  used to filter the protein database and create the TFPD will
                                  be determined solely based on the protein names provided by
                                  the user (True) or solely based on protein names
                                  automatically identified with or without the addition
                                  protein names provided by the user (False).

   -tpn/--taxonomy-protein-names  Str -Opt- Protein names, divided by commas, given as input
                                  from the user and used to filter the taxonomy protein
                                  database. If such protein names are indeed provided and -tns
                                  is False, then these protein names are added to the
                                  automatically identified ones. If such protein names are not
                                  provided and -tns is False, then only the aumatically
                                  identified ones are used for the filtering.

   -nt/--name-threshold           Float -Opt: 0.5- The threshold used to filter the protein
                                  names associated with each protein family. Any protein name
                                  with a frequency below this threshold is omitted.

---------General options: Pipeline---------
   -sr/--seek-route               Int -Opt: 3- There are three analysis modes. The analysis
                                  mode determines the type of analysis by the seek
                                  functionality. '1': The seek functionality will only search
                                  for proteins to be annotated which include at least one of
                                  the profiles of the SPD. '2': The seek functionality will
                                  only search for proteins to be annotated that have at least
                                  one hit against the SFPD with a low enough e-value. '3': The
                                  seek functionality includes both types of analysis '1' and
                                  '2'.

   -p/--paired-end                True/False -Opt: True- Indicates whether the files in the
                                  input folder are paired-end (True) or single-end (False)
                                  files.

   -k/--compressed                True/False -Opt: True- Indicates whether the files in the
                                  input folder are compressed (True) or not (False).

   -fpd/--filter-protein-database True/False -Opt: False- Determines whether the protein
                                  database will be filtered based on protein names to create
                                  the SFPD and TFPD.

   -ps/--preftech-size            Int -Opt: 20- The maximum file size to download in KB (K for
                                  kilobytes, M for megabytes, G gigabytes).

   -as/--adapters-status          Str -Opt: 'pre'- The following options are available: ide:
                                  Adds the overrepresented sequences identified by FastQC in
                                  the file with the adapters. 'fas': The file with the
                                  adapters will include only the overrepresented sequences
                                  identified by FastQC. 'pre': The  file with the adapters is
                                  used without any modification.

   -asi/--add-seek-info           True/False -Opt: True- Determines whether the results in the
                                  TXT and the EXCEL file will only contain information for the
                                  proteins identified through the seek mode (True) or not
                                  (False). In case only the taxonomy mode is applied, this
                                  option has no effect on the results.

   -ati/--add-taxonomy-info       True/False -Opt: True- Determines whether the results in the
                                  TXT and the EXCEL file will only contain information for the
                                  proteins characterized through the taxonomy mode (True) or
                                  not (False). The latter proteins are the ones encoded by
                                  genes which are part of contigs that are grouped in bins,
                                  which bins have also been associated with at least one
                                  species. In case only the seek mode is applied, this option
                                  has no effect on the results.

   -h/--help                      None -- Displays the help message.

---------General options: FastQC---------
   -sf/--skip-fastqc              True/False -Opt: False- Determines whether the second time
                                  the FastQC analysis is applied, at the preprocessed reads,
                                  will be omitted (True) or not (False).

---------General options: BBDuk---------
   -umr/--bbduk-max-ram           Int -Opt 4: False- The maximum number of GBs of RAM that may
                                  be utilized by BBDuk.

   -cs/--clear-space              True/False -Opt: False- Determines whether the compressed
                                  preprocessed reads (if any) will be deleted (True) before
                                  the assembly or not (False).

---------General options: Megahit---------
   -kl/--k-list                   Str -Opt- A list of k-mers (e.g.,
                                  15,17,21,29,39,59,79,99,119,141) to be used by Megahit.

---------General options: Kraken---------
   -km/--kraken-mode              True/False -Opt: True- Determines whether the taxonomy
                                  functionality will be based on the taxonomy analysis applied
                                  by kraken2 (True) or not (False).

   -kt/--kraken-threshold         Int/Float -Opt -1: False- A list with read-filtering
                                  threshold for the species reported by kraken. The list
                                  should include integers of floats separated by commads. An
                                  integer is used as an absolute read threshold and a float is
                                  used as a percentage threshold applied to the percentagies
                                  reported by kraken for each species (e.g., 100 to represent
                                  a threshold of 100 reads, 1 to represent a threshold of 1
                                  read, 1.0 to represent a threshold of 1%, 12.5 to represent
                                  a threshold of 12.5%). In addition, the values of -1 or -2
                                  can be provided, to automatically set the threshold. For the
                                  value of -1 the threshold is set specifically for non-gut
                                  metagenomes and for the value of -2 the threshold is set
                                  specifically for gut metagenomes. When kraken is selected a
                                  binning process takes place based on the filtered species
                                  from the results of kraken. The latter binning process is
                                  based on the filtering performed based on the first
                                  threshold value of the list (if not only one).

   -kmm/--kraken-memory-mapping   True/False -Opt: True- Determines whether kraken2 will use
                                  memory mapping (True) or not (False). With memory mapping
                                  the analysis performed by kraken2 is slower but is not
                                  limited by the size of the RAM available at the time of the
                                  analysis, rather than by the free memory space of the disk.
                                  Without memory mapping the analysis performed by kraken2 is
                                  faster but is limited by the size of the RAM available at
                                  the time of the analysis.

   -bl/--bracken-length           Int -Opt: 150- The ideal length of reads in the sample. The
                                  read length based on which to get all classifications. A
                                  kmer distribution file should exist for the selected read
                                  length in the Kraken2 database directory provided for the
                                  Kraken2 analysis.

   -bl/--bracken-level            Str -Opt: 'S'- Specifies the taxonomic rank to analyze. Each
                                  classification at this specified rank will receive an
                                  estimated number of reads belonging to that rank after
                                  abundance estimation. Available values for selection:
                                  'D','P','C','O','F','G','S'

   -bh/--bracken-threshold        Int -Opt: 10- Specifies the minimum number of reads required
                                  for a classification at the specified rank. Any
                                  classifications with less than the specified threshold will
                                  not receive additional reads from higher taxonomy levels
                                  when distributing reads for abundance estimation.

---------General options: Binning---------
   -bt/--binning-tool             Int -Opt: 1- Determines the binning tool to be used by the
                                  functionality of taxonomy, when kraken2 is set not to be
                                  used (-km False). '1': MetaBinner. '2': COMEBin.

   -bmr/--binning-max-ram         Int -Opt: 4- The maximum number of GBs of RAM that may be
                                  utilized by binning.

   -bc/--bin-contig-len           Int -Opt: 500- The threshold for filtering the contigs based
                                  on their lengths before binning. Any contig with length
                                  below the threshold is omitted from the binning process.

   -bk/--bin-kmer                 Int -Opt: 4- The number of kmers to be used by the binning
                                  tool (MetaBinner or COMEBin).

   -cbs/--comebin-batch-size      Int -Opt: 256- The batch size to be used for the analysis of
                                  COMEBin.

---------General options: CD-HIT---------
   -ct/--cdhit-threshold          Float -Opt: 0.99- The threshold used by CD-HIT. The value
                                  must be a float number between 0 and 1.

   -cmr/--cd-hit-max-ram          Int -Opt: 4000- The maximum number of MBs of RAM that may be
                                  utilized by CD-HIT.

---------General options: Gene prediction---------
   -ge/--gene-encoding            Int -Opt: 1- Determines whether the proteins will be
                                  provided directly from the output of FragGeneScanRs (1) or
                                  will be the output (2) from applying the genetic code
                                  indicated by option -gc to encode the predicted genes from
                                  FragGeneScanRs.

   -gc/--genetic-code             Int -Opt: 11- The genetic code to be used to encode the
                                  genes predicted by FragGeneScanRs to proteins, if such an
                                  action has been selected (-ge 2).

---------General options: HMMER---------
   -st/--score-type               Str -Opt cut_ga- The scoring method used by HMMER. 'cut_ga':
                                  HMMER will use the GA gathering cutoffs of the profile to set all
                                  thresholding. 'default': HMMER will use its default scoring
                                  method.

   -sds/--second-domain-search    True/False -Opt: True- Determines whether the screening of
                                  the proteins by hmmscan of HMMER against the Pfam database
                                  will be applied (True) or not (False) during the seek
                                  functionality.

   -ndt/--no-domains-thr          Int -Opt: 70- The negative of this number becomes the power
                                  of 10 and the result is the e-value threshold used to retain
                                  proteins during analysis mode 2 in the seek functionality
                                  for further annotation.

---------General options: Annotation---------
   -at/--add-type                 Str -Opt- A comma-separated list which includes kinds of
                                  information related to the analysis. The items of the list
                                  are added for each protein in each of the annotation files.

   -ai/--add-info                 Str -Opt- A comma-separated list which includes values for
                                  the corresponding kinds of information set by -at. The items
                                  of the list are added for each protein in each of the
                                  annotation files.

---------Threads---------
   -t/--threads                   Int -Opt: 4- The maximum number of threads to be used by any
                                  of the processes used by ProteoSeeker.

   -ft/--filtering-threads        Int -Opt: -t- The maximum number of threads to be used by
                                  the filtering process of the protein database by
                                  ProteoSeeker. If not modified, the default value is equal to
                                  the value given at -t. Otherwise, it overwrites the value of
                                  -t.

---------Processes performed after---------
   -afp/--after-peprocessing      True/False -Opt: False- The pipeline start after the
                                  preprocessing of the reads.

   -afa/--after-assembly          True/False -Opt: False- The pipeline starts after the
                                  assembly of the reads. The files generated by the previous
                                  steps should be present in the output folder provided by the
                                  user.

   -afg/--after-gene-pred         True/False -Opt: False- The pipeline starts after gene
                                  prediction. The files generated by the previous steps should
                                  be present in the output folder provided by the user.

   -afb/--after-binning           True/False -Opt: False- The pipeline starts after binning.
                                  The files generated by the previous steps should be present
                                  in the output folder provided by the user.

   -adb/--after-after-db          True/False -Opt: False- The pipeline starts after screening
                                  against the filtered protein database in both cases of the
                                  seek and taxonomy functionalities. The files generated by
                                  the previous steps should be present in the output folder
                                  provided by the user.

   -atp/--after-topology-prediction True/False -Opt: False- The pipeline starts after the
                                  topology prediction in the case of the seek functionality.
                                  The files generated by the previous steps should be present
                                  in the output folder provided by the user.

   -afr/--after-analysis-processes True/False -Opt: False- The pipeline starts after all the
                                  analysis processes and only writes the annotation files for
                                  the proteins, both cases of the seek and taxonomy
                                  functionalities. The files generated by the previous steps
                                  should be present in the output folder provided by the user.

---------Processes performed up to---------
   -uts/--up-to-sra               True/False -Opt: False- The pipeline ends after downloading
                                  and processing the sample corresponding to the SRA code.

   -utd/--up-to-databases         True/False -Opt: False- The pipeline ends after creating the
                                  seek and taxonomy profile databases and the seek and
                                  taxonomy filtered protein databases are created.

   -utpc/--up-to-preprocessing-com True/False -Opt: False- The pipeline ends after the
                                  preprocessing of the reads.

   -utpu/--up-to-preprocessing-uncom True/False -Opt: False- The pipeline ends after
                                  decompressing the compressed preprocessed reads.

   -uta/--up-to-assembly          True/False -Opt: False- The pipeline ends after the assembly
                                  of the reads.

---------Tool environments---------
   -sen/--sra-env                 Str -Opt: ps_sra_tools- The conda environment for sra tools.
                                  'None/none': To not use an environment at all.

   -fen/--fastqc-env              Str -Opt: ps_fastqc- The conda environment for FastQC.
                                  'None/none': To not use an environment at all.

   -uen/--bbtools-env             Str -Opt: ps_bbtools- The conda environment for bbtools.
                                  'None/none': To not use an environment at all.

   -men/--megahit-env             Str -Opt: ps_megahit- The conda environment for megahit.
                                  'None/none': To not use an environment at all.

   -ken/--kraken-env              Str -Opt: ps_kraken- The conda environment for kraken2.
                                  'None/none': To not use an environment at all.

   -ren/--bracken-env             Str -Opt: ps_bracken- The conda environment for bracken.
                                  'None/none': To not use an environment at all.

   -nen/--metabinner-env          Str -Opt: ps_metabinner- The conda environment for
                                  MetaBinner. 'None/none': To not use an environment at all.

   -sen/--comebin-env             Str -Opt: ps_comebin- The conda environment for COMEBin.
                                  'None/none': To not use an environment at all.

   -ien/--cdhit-env               Str -Opt: ps_cd_hit- The conda environment for CD-HIT.
                                  'None/none': To not use an environment at all.

   -gen/--genepred-env            Str -Opt- The conda environment for FragGeneScanRs.
                                  'None/none': To not use an environment at all.

   -hen/--hmmer-env               Str -Opt: ps_hmmer- The conda environment for HMMER.
                                  'None/none': To not use an environment at all.

   -den/--dimaond-env             Str -Opt: ps_diamond- The conda environment for DIAMOND.
                                  'None/none': To not use an environment at all.

   -ten/--taxonkit-env            Str -Opt: ps_taxonkit- The conda environment for taxonkit.
                                  'None/none': To not use an environment at all.

   -pen/--phobius-env             Str -Opt: ps_phobius- The conda environment for Phobius.
                                  'None/none': To not use an environment at all.

   -ben/--bowtie-env              Str -Opt: ps_bowtie- The conda environment for Bowtie2.
                                  'None/none': To not use an environment at all.

---------Tool paths---------
   -adp/--anaconda-dir-path       Str -Opt- The path to the anaconda installation directory.
                                  This directory includes directories like "bin" and "etc".

   -asp/--anaconda-sh-path        Str -Opt- The path to conda.sh. If provided the path to
                                  conda.sh will not be automatically determined by the path to
                                  the conda installation directory (-adp).

   -rfp/--prefetch-path           Str -Opt- The path to the prefetch executable.

   -vvp/--vdb_validate-path       Str -Opt- The path to the vdb-validate executable.

   -fdp/--fastq-dump-path         Str -Opt- The path to the fastq-dump executable.

   -fp/--fastqc-path              Str -Opt- The path to the fastqc executable.

   -gzp/--gzip-path               Str -Opt- The path to the gzip executable.

   -ctp/--cat-path                Str -Opt- The path to the cat executable.

   -bdp/--bbduk-path              Str -Opt- The path to the bbduk executable.

   -mp/--megahit-path             Str -Opt- The path to the megahit executable.

   -kp/--kraken-path              Str -Opt- The path to the kraken executable.

   -bp/--bracken-path             Str -Opt- The path to the bracken executable.

   -ap/--alpha-diversity-path     Str -Opt- The path to the alpha diversity executable from
                                  KrakenTools.

   -bfp/--binner-folder-path      Str -Opt- The path to the bin folder of MetaBiner.

   -cfp/--comebin-folder-path     Str -Opt- The path to the parent directory of "run_comebin.sh" of COMEBin.

   -chp/--cd-hit-path             Str -Opt- The path to the CD-HIT executable.

   -fgp/--fraggenescars-path      Str -Opt- The path to the FragGeneScanRs executable.

   -hp/--hmmscan-path             Str -Opt- The path to the hmmscan executable.

   -hpp/--hmmpress-path           Str -Opt- The path to the hmmpress executable.

   -hfp/--hmmfetch-path           Str -Opt- The path to the hmmfetch executable.

   -dp/--diamond-path             Str -Opt- The path to the diamond executable.

   -tkp/--taxonkit-path           Str -Opt- The path to the taxonkit executable.

   -php/--phobius-folder-path     Str -Opt- The path to the folder of phobius.

   -bbp/--bowtie-build-path       Str -Opt- The path to the bowtie build executable.
~~~

## 3.3 Command-line
<p align="justify">To run ProteoSeeker through the command-line, a parameter file facilitates the process greatly. By using one of the template parameter files, you can easily customize the values for the options of ProteoSeeker and run it. To run ProteoSeeker, at first, its environment should be activated. To run ProteoSeeker by its seek mode and type 2 or 3 analysis or by its taxonomy mode and COMEBin/MetaBinner route, the user should set the path to the protein database in the parameters file or provide it as a parameter. You can run ProteoSeeker based on certain parameter files by the seek mode and type 1 analysis or by the taxonomy mode and Kraken2 route, without the need to make any modification in the parameter file or provide any other parameter. The table below links the template parameter files with the mode and analysis type or route applied by ProteoSeeker in the run. All template parameter files are ready to be used to run ProteoSeeker by analyzing the sample with the SRA code "SRR12829170". Each parameter file is also set up to handle either FASTQ paired-end input or FASTA contig(s)/genome(s) input given that the SRA code is removed from the parameter file. The template parameter files 1, 2, 3, 4 and 5 can directly be used to run ProteoSeeker without modifications, as they do not require a protein database. Parameter file 6, needs a protein database and certain modifications to be used by ProteoSeeker (as described below).</p>

Index | Parameter File | Mode | Analysis Type | Taxonomy Route | Input
--- | --- | --- | --- | --- | ---
1 | par_seek_p.txt | seek | type 1 | - | SRA or FASTQ paired-end
2 | par_seek_c.txt | seek| type 1 | - | SRA or FASTA contigs/genome(s)
3 | par_seek_tax_k_p.txt | seek & taxonomy | type 1 | Kraken2 | SRA or FASTQ paired-end
4 | par_seek_tax_mc_p.txt | seek & taxonomy | type 1 | COMEBin/MetaBinner: MetaBinner | SRA or FASTQ paired-end
5 | par_tax_k_p.txt | taxonomy | - | Kraken2 | SRA or FASTQ paired-end
6 | par_tax_mc_p.txt | taxonomy | - | COMEBin/MetaBinner: MetaBinner | SRA or FASTQ paired-end

<p align="justify">From the main directory of ProteoSeeker, where the template parameter files should be located (after their creation from the "parameter_files.sh" Bash script), run any of them by using the commands below:</p>

~~~bash
conda activate ps_env
python proteoseeker.py -pfp par_seek_p.txt
or
python proteoseeker.py -pfp par_seek_c.txt
or
python proteoseeker.py -pfp par_seek_tax_k_p.txt
or
python proteoseeker.py -pfp par_seek_tax_mc_p.txt
or
python proteoseeker.py -pfp par_tax_k_p.txt
or
python proteoseeker.py -pfp par_tax_mc_p.txt
conda deactivate
~~~

<p align="justify">To use any of the template parameter files to run ProteoSeeker by the seek mode with the type 2 or type 3 analysis or the taxonomy mode with the COMEBin/MetaBinner route of ProteoSeeker make the following necessary modifications:</p>

1. seek_route="2" or seek_route="3"
2. create_nr_db_status="" or create_nr_db_status="True"

<p align="justify">Then, provide a suitable protein database. Any file with protein sequences in FASTA format can be used to run the seek mode, type 2 or type 3 analysis of ProteoSeeker. For the taxonomy mode and COMEBin/MetaBinner route of ProteoSeeker the file used as the protein database should contain headers (for its protein sequences) which contain information about the taxon/taxa associated with their protein sequences, in a style identical to the one used by the non-redundant (nr) database of NCBI or the Uniref100/90/50 databases of UniprotKB. For example, the template parameter files will contain the absolute path to the nr database, as shown below, if the latter was installed through the "nr_install.sh" Bash script. To use another protein database modify the path below to that of your protein database.</p>

protein_db_path="path_to_ProteoSeeker-main/ProteoSeeker-main/nr_database/nr"

<p align="justify">where "path_to_ProteoSeeker-main" is the absolute path to the "ProteoSeeker-main" directory in your system.</p>

### 3.3.1 Utilizing Phobius
<p align="justify">When ProteoSeeker is run by the command-line, in order to utilize Phobius, you should download and extract Phobius in a directory and modify the value of "phobius_path" in the parameter file or the value of the corresponding option of "proteoseeker.py" to that of the path of the Phobius directory.</p>

## 3.4 Docker
<p align="justify">ProteoSeeker can run in a container created from its image based on a bind mount or volume. The version of Docker used to create the images and test the containers is that of "27.1.1". The bind mount or volume is primarily used to provide input files, parameter files, databases, an output directory and the phobius installation, from the host system to the container. We advise using a bind mount over a volume, due to its fewer requirements in providing the proper privileges in order to access the shared files. In both cases (bind mount and volume), the protein database provided as an example is a small part of the nr database with additions of proteins associated with RNA polymerases. It is used to test that the functionality of the seek mode through type 2 analysis and the taxonomy mode through the route of COMEBin/MetaBinner function properly in ProteoSeeker. You should provide your own protein database, ideally the decompressed nr database, in order to use properly the seek mode through the type 2 analysis and the taxonomy mode through the COMEBin/MetaBinner route of ProteoSeeker. To use any other type of analysis and route of the modes of ProteoSeeker, the protein database is not necessary. ProteoSeeker will detect and utilize Phobius for the topology prediction, if Phobius is installed in the proper directory ("phobius") of the shared directory (bind mount or volume), otherwise no topology predictions will take place for the proteins. In addition, you must modify the following line of "phobius.pl" (should be line 25) by changing the name of the file "decodeanhmm" with "decodeanhmm.64bit" for Phobius to work properly in the container:</p>

Modify the line from:

~~~bash
my $DECODEANHMM =      "$PHOBIUS_DIR/decodeanhmm";
~~~

To:

~~~bash
my $DECODEANHMM =      "$PHOBIUS_DIR/decodeanhmm.64bit";
~~~

<p align="justify">For both cases of bind mounts and volumes, you can perform a test based on a template parameter file (located at the "parameter_files" directory in the bind mount or volume) each of which runs a different analysis. The test is selected with a number based on one of the scripts "docker_bindmount_run_proteoseeker.sh" and "docker_vol_run_proteoseeker.sh" as described in sections "3.3.1" and "3.3.2". All template parameter files are ready to be used to run ProteoSeeker by analyzing the sample with the SRA code "SRR12829170". Each parameter file is also set up to handle FASTQ paired-end input. Furthermore, the light_v1.0.0 Docker image may be used to run a container for ProteoSeeker for the Kraken2 taxonomy route only if you provide a path to a Kraken2 database in the shared directory (bind mount or volume). The selections are described below:</p>

Selection | Parameter File | Mode | Analysis Type | Taxonomy Route | Input
--- | --- | --- | --- | --- | ---
1 | par_seek_tax_k_p.txt | seek & taxonomy | type 3 | Kraken2 | SRA or FASTQ paired-end
2 | par_seek_tax_m_p.txt | seek & taxonomy | type 3 | COMEBin/MetaBinner: MetaBinner | SRA or FASTQ paired-end
3 | par_seek_tax_c_p.txt | seek & taxonomy | type 3 | COMEBin/MetaBinner: COMEBin | SRA or FASTQ paired-end
4 | par_seek_p.txt | seek | type 3 | - | SRA or FASTQ paired-end
5 | par_tax_k_p.txt | taxonomy | - | Kraken2 | SRA or FASTQ paired-end
6 | par_tax_m_p.txt | taxonomy | - | COMEBin/MetaBinner: MetaBinner | SRA or FASTQ paired-end
7 | par_tax_c_p.txt | taxonomy | - | COMEBin/MetaBinner: COMEBin | SRA or FASTQ paired-end

### 3.4.1 Bind mount
<p align="justify">A bind mount is a directory located in the local host and not run by Docker. The data stored in the bind mount are retained after the container is stopped or exits, may be used by different containers and are also accessible by the local host. From the main directory of ProteoSeeker run the Bash script below (should not be run with sudo) which performs the following actions:</p>

1. Creates the "proteoseeker_bindmount" directory in the home directory of the user.
2. Creates directories in the bind mount ("proteoseeker_bindmount") which are needed to run ProteoSeeker  and collect the results in the host system.
3. Copies the parameter files used as templates to run ProteoSeeker in the bind mount ("proteoseeker_bindmount").

~~~bash
./installation/docker_bindmount_setup.sh
~~~

<p align="justify">Then, run ProteoSeeker in a Docker container based on one of the parameter files. The following script will run ProteoSeeker, in a Docker container of the <strong>main_v1.0.0</strong> image, in interactive mode so you can observe the stages of the pipeline being run. To run one of the commands of the file below for the light_v1.0.0 image, change "proteoseeker:main_v1.0.0" to "proteoseeker:light_v1.0.0" in the same command. The analyses to be performed by ProteoSeeker based on the template file corresponding to your selection are explained above in the table.</p>

~~~bash
./docker_bindmount_run_proteoseeker.sh
~~~

<p align="justify">You should change the permissions of the output directory in the "results" directory of the bind mount by providing read and write permissions to all its contents, because the output directory generated as output from ProteoSeeker in the Docker container (and in the bind mount) will be missing these permissions.</p>

~~~bash
sudo -E chmod -R a+rw "${HOME}/proteoseeker_bindmount/results"
~~~

<p align="justify">In this case, the output directory shared between the local host and the container will be located at "${HOME}/proteoseeker_bindmount/results". You can also run the same analysis command from the Bash script by adding the "-d" option which runs the container in the background. You can always attach to the container to monitor the progress of the pipeline. In addition, in both cases of bind mounts and volumes, you can use "/bin/bash/ as the command to run the container in interactive mode, then run ProteoSeeker from the container (as one would directly from the command-line of the host) and then transfer the results to the host through the shared bind mount or volume.</p>

### 3.4.2 Volume
<p align="justify">Volumes are completely managed by Docker. Volumes can be found in the "volumes" directory of your Docker installation (e.g., "/var/lib/docker/volumes"). The data of the volume is stored in the "_data" directory of the volume. This data is retained in the volume after the container is stopped or exits, may be used by different containers and is also accessible by the local host. Any directory or file placed in the "_data" directory will be accessible from the local host and the container to which the volume has been added. From the main directory of ProteoSeeker, run the Bash script with sudo (mandatory) which performs the following actions:</p>

1. Creates the "proteoseeker_vol" Docker volume.
2. Finds the full path of the Docker volume.
3. Creates directories in the volume ("proteoseeker_vol") which are needed to run ProteoSeeker in the image and collect the results in the host system.
4. Copies the parameter files used as templates to run ProteoSeeker in the Docker volume ("proteoseeker_vol").

~~~bash
sudo ./installation/docker_vol_setup.sh
~~~

<p align="justify">Then, run ProteoSeeker in a Docker container based on one of the parameter files. The following script will run ProteoSeeker, in a Docker container of the <strong>main_v1.0.0</strong> image, in interactive mode so you can observe the stages of the pipeline being run. To run one of the commands of the file below for the light_v1.0.0 image, change "proteoseeker:main_v1.0.0" to "proteoseeker:light_v1.0.0" in the same command. The analyses to be performed by ProteoSeeker based on the template file corresponding to your selection are explained above in the table.</p>

~~~bash
./docker_vol_run_proteoseeker.sh
~~~

<p align="justify">In this case, the data shared between the local host and the container will be located at "/var/lib/docker/volumes/ps_vol/_data". To find the results of the run, check in the directory "/var/lib/docker/volumes/ps_vol/_data/results". Similarly, you can run ProteoSeeker based on a custom parameters file. After ProteoSeeker has terminated, the container stops and exits, hence, the results cannot be found in that container. You can also run the same command of the script by adding the "-d" option, which runs the container in the background. You can then attach to the container to observe which stage of the pipeline is currently being run. In addition, you can use "/bin/bash/" as the command to run the container in interactive mode, then run ProteoSeeker from the container (as you would directly from the command-line of the host) and then transfer the results to the host through the shared bind mount or volume.</p>

### 3.4.3 Utilizing Phobius in the Docker container
<p align="justify">The "phobius" directory in the bind mount or volume can be used to store the files of the Phobius installation. If done so, ProteoSeeker will detect and use Phobius when running in the Docker container. It is possible to store the Phobius installation in another directory and set ProteoSeeker to utilize it by modifying the value of "phobius_path" in the parameter file or by providing it as a parameter directly to "proteoseeker.py".</p>

### 3.4.4 Omitting the stages up to the preprocessing stage in the Docker container
<p align="justify">We note that currently the "after_preprocessing" parameter in the parameters files does not affect the function of ProteoSeeker when running it through a Docker container from its Docker image. To omit the stages prior to the preprocessing stage as well as the preprocessing stage provide the value "True" to the respective option of the command-line tool of ProteoSeeker: "-afp/--after-preprocessing".</p>

## 3.5 Utilizing ProteoSeeker as a module
<p align="justify">ProteoSeeker can be run as a Python module by importing the function "enzannmtg" and utilizing it in another script. The latter script should be run in the conda environment "ps_env" or any other user-defined suitable environment for running "proteoseeker.py". The easiest way of utilizing ProteoSeeker as a module is to run it by providing as input a parameter file, similarly to running it through the command-line. In this case, providing the parameter file as an input means providing as an argument the path of the file in the corresponding parameter of ProteoSeeler's module. Each option of ProteoSeeker provided through the command-line is also available as a parameter when utilizing ProteoSeeker as a module. The order of the options of ProteoSeeker as a command-line tool is the same as the order of its parameters as a module. An example of utilizing ProteoSeeker as a module is provided based on the Python script "ps_mod.py". The latter script utilizes ProteoSeeker based on the parameter file "par_seek_tax_k_p.txt", which should be present in the same directory as "ps_mod.py". As in the case of running ProteoSeeker through the command-line, the values provided for the options/parameters of ProteoSeeker in the parameter file overshadow the arguments provided for its parameters when utilized as a module in a script.</p>

## 3.6 Providing a pre-built profile or filtered protein database
<p align="justify">You can create your own profile or filtered protein database and provide them directly to ProteoSeeker.</p>

### 3.6.1 Profile database
<p align="justify">To create a profile database, move in the "profile_protein_dbs/profile_dbs" directory and create a new directory for your profile database with the prefix "phmm_db_", for example "phmm_db_custom_pd". Also, create a TXT file with the Pfam names of the Pfam profiles you want to add in the database, for example "profile_names.txt". Each line of the file should include one Pfam name. In addition, you need the "Pfam-A.hmm" database, which is downloaded when ProteoSeeker is installed and it is located at the "pfam_database" directory of the ProteoSeeker main installation directory. Then, move in your profile database directory (e.g., "phmm_db_custom_pd") and run the following:</p>

~~~bash
conda activate ps_hmmer
hmmfetch -o profiles -f path_to_pfam/Pfam-A.hmm profile_names.txt
hmmpress profiles
conda deactivate
~~~

<p align="justify">You can use this profile database based on its name, in this case "custom_pd", in a ProteoSeeker run by providing that name to the "db_name" or "db_name_phylo" parameter in the parameters file, based on whether it is an SPD or TPD respectively. Similarly, can you use its name as a value to the options "-dn/--database-name" or "-dnt/--database-name-taxonomy".</p>

### 3.6.2 Filtered protein database
<p align="justify">A filtered protein database may be a protein database which already contains the protein sequences you are interested in or is narrowed down to a group of proteins of interest. You can provide this database as the protein database to be filtered (parameters file: "protein_db_path", command-line option: "-pdp/--protein-database-path") or build the database and provide it as a pre-built database without the need for filtering and to be built. To build the database create a directory for your filtered protein database in the "profile_protein_dbs/filtered_protein_dbs" directory with the prefix "fpr_", for example "fpr_custom_fpd". Place in the latter directory your file with the protein sequences of interest in FASTA format, for example "custom_prs.fasta". Move in the latter directory and run the following:</p>

~~~bash
conda activate "ps_diamond"
diamond makedb --threads 4 --in custom_prs.fasta --db custom_prs_database
conda deactivate
~~~

<p align="justify">You can use this "filtered" protein database based on its name, in this case "custom_fpd", in a ProteoSeeker run by providing that name to the "db_name" or "db_name_phylo" parameter in the parameters file, based on whether it is an SFPD or TFPD respectively. Similarly, can you use its name as a value to the options "-dn/--database-name" or "-dnt/--database-name-taxonomy".</p>

<p align="justify">If you want to use both a pre-built profile and filtered protein database for the seek or the taxonomy mode, make sure to use the <strong>same suffix</strong> for both directories for the respective databases, for example "profile_protein_dbs/profile_dbs/phmm_db_cas" and "profile_protein_dbs/filtered_protein_dbs/fpr_cas".</p>