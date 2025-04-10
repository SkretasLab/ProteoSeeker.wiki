![](https://github.com/SkretasLab/ProteoSeeker/blob/main/images/ProteoSeeker_Logo.png)

<br>
<br>

## [<ins>Installation Summary</ins>](https://github.com/SkretasLab/ProteoSeeker/tree/main)

<br>
<br>

# 1. Overview
## 1.1 Field of utilization
<p align="justify">ProteoSeeker is a feature-rich metagenomic analysis tool for accessible and comprehensive metagenomic exploration. It allows for the identification of novel proteins originating from metagenomes. These proteins may be part of specified protein families or/and may be subjected to a taxonomic analysis.</p>

![](https://github.com/SkretasLab/ProteoSeeker/blob/main/images/Figure_1.png)

1. <p align="justify"><strong>Sampling Site Documentation:</strong> Specific characteristics of the sample's environmental source, including factors such as location, habitat, sampling conditions and collection method are documented.</p>
2. <p align="justify"><strong>Sample Collection:</strong> The metagenomic material is collected from the environmental niche of interest.</p>
3. <p align="justify"><strong>DNA Isolation and Preparation:</strong> Following DNA extraction, the metagenomic material is prepped for sequencing.</p>
4. <p align="justify"><strong>Next-Generation Sequencing (NGS):</strong> NGS is performed to generate the dataset(s) with the reads derived from the sample.</p>
5. <p align="justify"><strong>NGS Data Processing:</strong> Datasets and metadata are shared in open-access databases, facilitating collaborative research and data reuse. Such files can be provided directly to ProteoSeeker for analysis, forming the exploration ground for the tool. Users may download these datasets for input into ProteoSeeker or, for samples from the NCBI's SRA database, simply input the SRA accession number directly. For example, Proteoseeker may be utilized for the discovery of novel proteins/enzymes originating from environments of interest, thereby enhancing the scientific community's ability to explore microbial ecosystems. </p>
6. <p align="justify"><strong>ProteoSeeker Analysis:</strong> The selected dataset(s) or SRA accession are submitted to Proteoseeker. The tool identifies putative proteins derived from the reads.</p>
7. <p align="justify"><strong>Functional Analysis:</strong> ProteoSeeker offers two core functionalities through its "seek" and "taxonomy" modes, purposed in discovering proteins/enzymes from specific protein families and performing taxonomic assignment of the identified proteins, respectively.</p>
8. <p align="justify"><strong>Protein Family Profiling:</strong> Protein family profile Hidden Markov Models (pHMMs) from the Pfam database form the basis for the discovery of novel proteins/enzymes from specific protein families, thus with specific functionalities.</p>
9. <p align="justify"><strong>Taxonomic Assignment:</strong> ProteoSeeker also supports the assignment of one or more taxa to identified proteins, aiding in the understanding of microbial community composition.</p>

## 1.2 Pipeline
<p align="justify">The pipeline implemented by ProteoSeeker in the "seek" and "taxonomy" modes is illustrated in the images below. ProteoSeeker offers two main functionalities with a multitude of options, catering to both beginners and advanced users. For those unfamiliar with metagenomic analysis tools, ProteoSeeker provides pre-defined options, while more experienced users have the flexibility to modify the behavior of specific tools within the pipeline. The first functionality is the 'seek' mode, which identifies proteins that may belong to selected protein families. The second functionality is the 'taxonomy' mode, which determines the taxonomic classification of proteins discovered through sample analysis. The seek mode offers three types of analysis: 'Type 1,' 'Type 2,' and 'Type 3. The 'taxonomy' mode can be applied via two routes: the "Kraken2 route", which is based on the taxonomy classification of the reads by Kraken2, or the "COMEBin/MetaBinner route" which is based on binning the contigs through COMEBin or MetaBinner and searching for the taxonomy of the proteins, through the "taxonomy filtered protein database".</p>

<p align="justify"> ProteoSeeker offers two main functionalities applied through the seek mode (blue) and the taxonomy mode (green). Each stage is colored based on the mode it belongs to. The taxonomic analysis can be performed by either of two routes. The first one is based on Kraken2 (orange) and the second one is based on COMEBin or MetaBinner (purple). Each stage is colored based on the mode and taxonomy route it belongs to. The possible types of input for ProteoSeeker include an SRA code, reads in FASTQ files, contigs or genomes or proteins in FASTA format. If an SRA code is provided, the corresponding SRA file and FASTQ file(s) are generated.</p>

### 1.2.1 Seek mode
![](https://github.com/SkretasLab/ProteoSeeker/blob/main/images/Figure_4.png)

The steps of the seek mode of ProteoSeeker:

1. The selected protein families are determined based on their input codes and their profiles are collected. Type **1, 2, 3** analysis.
2. The "seek profile database" (SPD) is created. Type **1, 2, 3** analysis.
3. The protein names associated with the selected families are collected. Type **2, 3** analysis.
4. The protein database is filtered based on the collected protein names and the "seek filtered protein database" (SFPD) is created. Type **2, 3** analysis.
5. The reads in the FASTQ files undergo several quality control checks by FastQC. Type **1, 2, 3** analysis.
6. The reads are preprocessed by BBDuk and reanalyzed by FastQC. Type **1, 2, 3** analysis.
7. The preprocessed reads are assembled into contigs by Megahit. Type **1, 2, 3** analysis.
8. Protein coding regions (pcdrs) are predicted in the contigs by FragGeneScanRs. Type **1, 2, 3** analysis.
9. CD-HIT is used to reduce the redundancy of the pcdrs. Type **1, 2, 3** analysis.
10. The pcdrs are screened against the SPD through HMMER. Any pcdr with at least one hit from this screening is retained (set 1). Type **1, 2, 3** analysis.
11. The rest of the pcdrs are screened against the SFPD through DIAMOND, retaining only those with at least one hit with an e-value lower than the threshold (set 2). In addition, set 1, if not empty, is screened against the Swiss-Prot protein database through DIAMOND. Type **2, 3** analysis.
12. Both sets are screened against all the profiles of the Pfam database through HMMER. Type **1, 2, 3** analysis.
13. Topology prediction is performed by Phobius. Type **1, 2, 3** analysis.
14. Motifs provided by the user are screened against each protein. Type **1, 2, 3** analysis.
15. The protein family of each protein is predicted. Type **1, 2, 3** analysis.
16. Annotation files are written. Type **1, 2, 3** analysis.

### 1.2.2 Taxonomy mode
<p align="justify">

![](https://github.com/SkretasLab/ProteoSeeker/blob/main/images/Figure_5.png)

The steps of the taxonomy mode of ProteoSeeker based on the common, Kraken2 route-specific and COMEBin/MetaBinner route-sepcific stages of the pipeline.

Common stages:
1.	The SRA file is downloaded and converted to FASTQ files.
2.	The reads of the FASTQ files undergo several quality control checks by FastQC.
3.	The reads are preprocessed by BBDuk and reanalyzed by FastQC.
4.	The preprocessed reads are assembled into contigs by Megahit.
5.	Protein coding regions (pcdrs) are predicted in the contigs by FragGeneScanRs.
6.	CD-HIT is used to reduce the redundancy of the pcdrs.
7.	Bowtie2 maps the reads to the contigs.
8.	Annotation files are generated.

Kraken2 route stages:

1.	Species are assigned to the reads based on Kraken2. Bracken then provides the abundances of these species.
2.	Through the read-contig mapping, each species is quantified for each contig. Species are assigned to the contigs.
3.	The contigs are binned based on their species.
4.	Species are assigned to the bins.
5.	Species are assigned to the genes and proteins of the bins.

COMEBin/MetaBinner route stages:

1.	The selected “taxonomy” protein families are determined based on their input codes and their profiles are collected.
2.	The "taxonomy profile database" (TPD) is created.
3.	The “taxonomy” protein names associated with the selected families are collected.
4.	The protein database is filtered based on the collected protein names and the “taxonomy filtered protein database” (TFPD) is created.
5.	The contigs are binned based on COMEBin or MetaBinner.
6.	The pcdrs are screened against the TPD through HMMER.
7.	Any pcdr with at least one hit against the TPD is screened against the TFPD through DIAMOND.
8.	Taxon names are converted to TaxIds, and the latter are used to query taxonomic lineages, based on TaxonKit. Taxa are assigned to the bins and to their genes and proteins.
9.	Each bin, along with any taxa assigned to it, is quantified based on the reads mapped to its contigs.

# 4. Test Cases
<p align="justify">All tests for the evaluation were run based on the ProteoSeeker version 1.0.0 and the tool versions described in it, which refer to the "v1.0.0" release of ProteoSeeker (in the current repository). The collection dates for the databases used in the evaluation can be found below. In addition, we also note the download date of the flat file of the reviewed proteins from the Swiss-Prot/UniprotKB database, which was used to collect the information about its proteins in relation to their protein families, Pfam profiles, protein names and protein lengths. <strong>All commands provided below to run the taxonomy evaluation tests require that you are in a conda environment which contains any installation of Python version 3.0 or higher.</strong></p>

1. Pfam database: 29/05/2024
2. Swiss-Prot/UniprotKB database: 29/05/2024
3. GTDB taxonomy taxdump files: 29/05/2024
4. Kraken 2/Bracken Refseq indexes: Collection Standard-8: 05/06/2024 (prior to the update)
5. Kraken 2/Bracken Refseq indexes: Collection Standard-16: 05/06/2024 (prior to the update)
6. Kraken 2/Bracken Refseq indexes: Collection Standard: 05/06/2024 (prior to the update)
7. Non-redundant (nr) database: 27/06/2024
8. Reviewed proteins - Swiss-Prot/UniprotKB flat file: 04/08/2023

<p align="justify"><strong>Caution! The results generated by the analysis of certain test-case samples, even for individual samples, for the taxonomy mode evaluation and the seek and taxonomy mode evaluation take up a lot of memory space, in the range of 100-200 GB. If memory space is a limiting factor for you then run the test cases for the different taxonomy routes one at a time and delete the files not associated with the taxonomy classification results.</strong></p>

## 4.1 Taxonomy mode evaluation
<p align="justify">To run ProteoSeeker on the 19 benchmark datasets which correspond to the gold standard samples/populations that were used to evaluate the taxonomy mode of ProteoSeeker, the following steps must be followed. More information for the samples can be found in [manuscript under review].</p>

1. <p align="justify">In the Bash script "setup.sh" in the directory "parameter_files", modify the paths to the directory that will include the total of the results generated by ProteoSeeker (the results associated with the taxonomy analysis will remain to the directory set in the parameter files which is in the "results" directory), the Kraken2 Collection Standard-8, Standard-16, Standard databases and to the protein database, using their full paths based on your system. The latter paths are already set as for ProteoSeeker to be able to run properly including a protein database that is a small part of the nr database used for testing purposes only. Therefore, your modifications are required in order to utilize a proper protein database and advised to ensure that the paths are set correctly. The option to select another directory to contain all the results exists because the total size of the results is too big and might be suitable for you to store them in another directory or even completely delete them after the analysis is completed. The variables storing the latter paths are the following:</p>

~~~bash
RESULTS_ALL_PATH="${PS_PATH}/Benchmark"
KRAKEN_8_DB_PATH="${PS_PATH}/ps_tools/kraken2/kraken2_databases/kraken2_8st_db"
KRAKEN_16_DB_PATH=""
KRAKEN_72_DB_PATH=""
PROTEIN_DB_PATH="${PS_PATH}/parameter_files/docker/nr_part.fasta"
~~~

2. <p align="justify">Move in the "parameter_files" directory, give the proper permissions to the "setup.sh" Bash script and run the following Python script which will create the parameter files needed to run the taxonomy analyses. It will also create Bash scripts which automate the whole process of calling ProteoSeeker for each analysis and collecting the output specifically associated with the taxonomy analysis in a separate directory than the output directory used to collect all of the results. Before creating the parameter files one can modify the "par_demo.txt" file which is used as the basis to create all parameter files. To perform the analysis based on identical factors regarding the runs of ProteoSeeker as the ones used in the taxonomy evaluation described in [manuscript under review] you should provide the name of an environment where COMEBin is able to run with a GPU at the option "comebin_env" and the path of the parent directory of "run_comebin.sh" at the option "comebin_bin_path", set the option "kraken_memory_mapping" equal to False and set "thread_num" equal to 24. If none of these modifications are made the results of the tests compared to the results from the evaluation described in the [manuscript under review] will be the same. These modifications were done to the parameter files to allow for any user without a GPU or with low RAM or few CPUs available to run the evaluation.</p>

~~~bash
chmod 755 setup.sh
python tax_par_files.py
~~~

3. **This step can be skipped.**

<p align="justify">From the main directory of ProteoSeeker, at first, give the proper permissions to the "sra_process" directory and then run the following Bash script, to set up paths related to the conda installation in the parameter files described below.</p>

~~~bash
chmod -R 755 parameter_files/sra_process
./parameter_files/sra_process/set_sra_par_paths.sh
~~~

<p align="justify">The first parameter file run for any of the samples will collect and process the SRA file associated with that sample. This process will not be repeated for other parameter files of the same sample. Similarly, the first parameter file run for COMEBin or MetaBinner for any sample will create the protein database needed for their analyses, a process that will not be repeated for any other parameter file for an analysis of COMEBin or MetaBinner. You have the option to run each process of collecting and processing the SRA file of each sample, separately from the rest of the analysis by running the Bash scripts in the "parameter_file/sra_process" directory. <strong>Each of the latter Bash scripts should be run by the main directory of ProteoSeeker.</strong> For example, to run ProteoSeeker only for the SRA-related processes of samples 19, 4, 1 or for all of the samples, from the main directory of ProteoSeeker, run one the following:</p>

~~~bash
conda activate ps_env
./parameter_files/sra_process/run_sra_19.sh
or
./parameter_files/sra_process/run_sra_4.sh
or
./parameter_files/sra_process/run_sra_1.sh
or
./parameter_files/sra_process/run_sra_all.sh
conda deactivate
~~~

4. <p align="justify">The test runs of ProteoSeeker for a sample demand to run the Kraken2 analyses at first. The stages up until and including the assembly (Megahit) from the run of ProteoSeeker for the Kraken2 Collection Standard-8 database, are not performed again for the rest of the analyses for a sample. Each other analysis starts after the stage of the assembly. To run all the analyses for a sample use the "run_X_all.sh" script where X is the number of the sample. To run the analyses specifically associated with the Kraken2, COMEBin or MetaBinner method run the "run_X_kraken.sh", "run_X_comebin.sh" or "run_X_metabinner.sh" Bash script respectively. The latter two scripts demand that the first one has been run already, for the same sample, in order for them to be run without an error. <strong>Each of the latter Bash scripts should be run by the main directory of ProteoSeeker.</strong> For example, one can run the tests provided below. <strong>Caution! The results generated by the analysis of certain test-case samples, even for individual samples, take up a lot of memory space, in the range of 100-200 GB.</strong> Running a taxonomy route test (Kraken2, COMEBin or MetaBinner) for a sample deletes the corresponding directory of that route in the directory which contains all the results from a run where it also recreates the directory as empty to store the new results and it deletes the corresponding directory of that route which contains only the results associated with the taxonomy classification.</p>

~~~bash
conda activate ps_env
./parameter_files/run_19_all.sh
./parameter_files/run_5_kraken.sh
./parameter_files/run_5_metabinner.sh
./parameter_files/run_9_kraken.sh
./parameter_files/run_9_comebin.sh
./parameter_files/run_8_all.sh
conda deactivate
~~~

<p align="justify">There is a chance for the process of writing the results in the "xlsx" file to fail and the "proteoseeker.py" program to exit, due to insufficient RAM. This is the last process of the pipeline. Even in the case of failing to write the results in the "xlsx" file the results will already be collected and written in the "txt" file. No other process of the pipeline follows writing the results of the run, therefore all the other results will properly be stored in the directory with the results of the run except for the input and output log files and the "time_analysis.tsv" file.</p>

5. <p align="justify">Move to the "tests/tax_results_analysis" directory. Create the environment to run the the analysis of the results by giving the proper permissions to a Bash script and running it by following the commands below:</p>

~~~bash
chmod 755 set_result_analysis_env.sh
./set_result_analysis_env.sh
~~~

6. <p align="justify"><strong>At first, rename the directory "results" which contains the taxonomy classification results from the taxonomy mode evaluation (based on the steps followed above) as "results_tax_eval" or copy the contents of the "results" directory to a new directory named "results_tax_eval". The "results_tax_eval" directory should contain only results generated as output from the taxonomy mode evaluation.</strong> To extract plots and statistics from the results of ProteoSeeker for the taxonomy evaluations run the Bash script below which will analyze and provide output (plots, statistics etc.) for any number of samples analyzed. To give the proper permissions to the script and run it go to the directory "tests/tax_results_analysis" and run the following:</p>

~~~bash
chmod 755 analyze_tax_results.sh
./analyze_tax_results.sh
~~~

## 4.2 Seek and taxonomy modes evaluation
<p align="justify">The seek and taxonomy modes of ProteoSeeker can be tested on specific samples which have been analyzed by our lab in the process of discovering novel enzymes with desirable characteristics. The following SRA codes for the latter samples were used for these tests: "SRR3961740", "DRR163688" and "SRR17771278". For ProteoSeeker to utilize Phobius in the test runs described below you must follow the instructions for installing and using Phobius provided in section "2" about Phobius (at the last part of the section) and in section "3.4.1".</p>

1. <p align="justify">In the Bash script "setup.sh" in the directory "parameter_files", modify the paths to the Kraken2 Collection Standard-8, Standard-16, Standard databases and to the protein database, using their absolute paths based on your system. The latter paths are already set as for ProteoSeeker to be able to run properly including a protein database that is a small part of the nr database used for testing purposes only. Therefore, your modifications are required in order to utilize a proper protein database and advised to ensure that the paths are set correctly. The variables storing these paths are the following:</p>

~~~bash
KRAKEN_8_DB_PATH="${PS_PATH}/ps_tools/kraken2/kraken2_databases/kraken2_8st_db"
KRAKEN_16_DB_PATH=""
KRAKEN_72_DB_PATH=""
PROTEIN_DB_PATH="${PS_PATH}/parameter_files/docker/nr_part.fasta"
~~~

2. <p align="justify">Move in the "parameter_files" directory and run the following script, which will create the parameter files needed to run the seek and taxonomy analyses. Before creating the parameter files, you can modify any of the files in the "cas_als/ca_run/SRR3961740", "cas_als/ca_run/DRR163688 and "cas_als/al_run/SRR17771278" directories which are used as the basis to create the same parameter files with the right paths, according to the host system. To perform the analysis based on identical factors with the ones set for the seek and taxonomy evaluation described in the [manuscript under review], certain modifications are needed in the parameter files associated with these samples. Firstly, set an environment to use COMEBin with a GPU. Secondly, make ProteoSeeker skip the screening of proteins without any of the seek domains against the SFPD searching for hits of low enough e-value. Thirdly, do not allow memory mapping for Kraken2. Fourthly, set the number of threads equal to 24. If none of these modifications are made, the results of the evaluation regarding the three documented and studied enzymes, which are described in the [manuscript under review], will be the same. These modifications were done to the parameter files in order for any user without a GPU or with low RAM or few CPUs available to be able to run the seek and taxonomy evaluation tests and skip the screening against the SFPD as each enzyme of interest contains at least one seek domain, thus saving time on each analysis. To make these modifications, you should provide the name of an environment where COMEBin is able to run with a GPU at the option "comebin_env" and the path of the parent directory of "run_comebin.sh" at the option "comebin_bin_path", set the option "create_nr_db_status" equal to False (or provide no value) for the parameter files regarding the Kraken2 taxonomy route (meaning not the files containing the "cnr" or "mnr" or "sra_dbs" phrases in their names), set the option "kraken_memory_mapping" equal to False and set "thread_num" equal to 24.</p>

~~~bash
python seek_tax_par_files.py
~~~

3. <p align="justify">There are three samples used to test the seek and taxonomy modes. For each sample, at first, you must run ProteoSeeker to download its SRA and create the filtered protein database. To do this go to the main directory and run:</p>

~~~bash
conda activate ps_env
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/SRR3961740/parameters_SRR3961740_sra_dbs.txt
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/DRR163688/parameters_DRR163688_sra_dbs.txt
python proteoseeker.py -pfp parameter_files/cas_als/al_run/SRR17771278/parameters_SRR17771278_sra_dbs.txt
conda deactivate
~~~

4. <p align="justify">You can now run any of the parameter files associated to any of the samples. The latter files are located at the directories "SRR3961740", "DRR163688" and "SRR17771278". For example:</p>

~~~bash
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/SRR3961740/parameters_SRR3961740_k8_ca.txt
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/SRR3961740/parameters_SRR3961740_mnr_ca.txt
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/DRR163688/parameters_DRR163688_k72_0c01_ca.txt
python proteoseeker.py -pfp parameter_files/cas_als/ca_run/DRR163688/parameters_DRR163688_cnr_ca.txt
python proteoseeker.py -pfp parameter_files/cas_als/al_run/SRR17771278/parameters_SRR17771278_k72_0c01_al.txt
python proteoseeker.py -pfp parameter_files/cas_als/al_run/SRR17771278/parameters_SRR17771278_k8_al.txt
~~~

5. <p align="justify">You can then run the "analyze_seek_tax_results.sh" script in the "tests/seek_tax_results_analysis" directory to automatically analyze the results from the seek and taxonomy evaluation tests, for any number of samples analyzed, for the three experimentally validated enzymes described in [manuscript under review]. The latter script uses an input file which contains information about the species of the best hit from the results of screening each of the evaluated proteins against the nr database through BLASTP. The best hit is identified as the one with the lowest e-value among all the hits. Therefore, you can move to the "tests/seek_tax_results_analysis" direcotry and run:</p>

~~~bash
./analyze_seek_tax_results.sh
~~~

# Publication
[https://doi.org/10.1002/advs.202414877](https://doi.org/10.1002/advs.202414877)

# Citation
G. Filis, D. Bezantakou, K. Rigkos, D. Noti, P. Saridis, D. Zarafeta, G. Skretas, ProteoSeeker: A Feature-Rich Metagenomic Analysis Tool for Accessible and Comprehensive Metagenomic Exploration. Adv. Sci. 2025, 2414877. https://doi.org/10.1002/advs.202414877

# Website
<p align="justify">General information about ProteoSeeker, including part of the installation and usage instructions found in this repository, can be found at the link below:</p>

https://skretaslab.gr/proteoseeker

# References
[1] Anaconda Software Distribution. Computer software. Vers. 2-2.4.0. Anaconda, Nov. 2016. Web. <https://anaconda.com>.

[2] Sayers EW, Bolton EE, Brister JR, Canese K, Chan J, Comeau DC, Connor R, Funk K, Kelly C, Kim S, Madej T, Marchler-Bauer A, Lanczycki C, Lathrop S, Lu Z, Thibaud-Nissen F, Murphy T, Phan L, Skripchenko Y, Tse T, Wang J, Williams R, Trawick BW, Pruitt KD, Sherry ST. Database resources of the national center for biotechnology information. Nucleic Acids Res. 2022 Jan 7;50(D1):D20-D26. doi: 10.1093/nar/gkab1112. PMID: 34850941; PMCID: PMC8728269.

[3] https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

[4] sourceforge.net/projects/bbmap/

[5] Bushnell B, Rood J, Singer E. BBMerge - Accurate paired shotgun read merging via overlap. PLoS One. 2017 Oct 26;12(10):e0185056. doi: 10.1371/journal.pone.0185056. PMID: 29073143; PMCID: PMC5657622.

[6] Li D, Liu CM, Luo R, Sadakane K, Lam TW. MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph. Bioinformatics. 2015 May 15;31(10):1674-6. doi: 10.1093/bioinformatics/btv033. Epub 2015 Jan 20. PMID: 25609793.

[7] Wood DE, Salzberg SL. Kraken: ultrafast metagenomic sequence classification using exact alignments. Genome Biol. 2014 Mar 3;15(3):R46. doi: 10.1186/gb-2014-15-3-r46. PMID: 24580807; PMCID: PMC4053813.

[8] Wood DE, Lu J, Langmead B. Improved metagenomic analysis with Kraken 2. Genome Biol. 2019 Nov 28;20(1):257. doi: 10.1186/s13059-019-1891-0. PMID: 31779668; PMCID: PMC6883579.

[9] Wang Z, You R, Han H, Liu W, Sun F, Zhu S. Effective binning of metagenomic contigs using contrastive multi-view representation learning. Nat Commun. 2024 Jan 17;15(1):585. doi: 10.1038/s41467-023-44290-z. PMID: 38233391; PMCID: PMC10794208.

[10] Wang Z, Huang P, You R, Sun F, Zhu S. MetaBinner: a high-performance and stand-alone ensemble binning method to recover individual genomes from complex microbial communities. Genome Biol. 2023 Jan 6;24(1):1. doi: 10.1186/s13059-022-02832-6. PMID: 36609515; PMCID: PMC9817263.

[11] Van der Jeugt F, Dawyndt P, Mesuere B. FragGeneScanRs: faster gene prediction for short reads. BMC Bioinformatics. 2022 May 28;23(1):198. doi: 10.1186/s12859-022-04736-5. PMID: 35643462; PMCID: PMC9148508.

[12] Fu L, Niu B, Zhu Z, Wu S, Li W. CD-HIT: accelerated for clustering the next-generation sequencing data. Bioinformatics. 2012 Dec 1;28(23):3150-2. doi: 10.1093/bioinformatics/bts565. Epub 2012 Oct 11. PMID: 23060610; PMCID: PMC3516142.

[13] Camacho C, Coulouris G, Avagyan V, Ma N, Papadopoulos J, Bealer K, Madden TL. BLAST+: architecture and applications. BMC Bioinformatics. 2009 Dec 15;10:421. doi: 10.1186/1471-2105-10-421. PMID: 20003500; PMCID: PMC2803857.

[14] Buchfink B, Reuter K, Drost HG. Sensitive protein alignments at tree-of-life scale using DIAMOND. Nat Methods. 2021 Apr;18(4):366-368. doi: 10.1038/s41592-021-01101-x. Epub 2021 Apr 7. PMID: 33828273; PMCID: PMC8026399.

[15] http://hmmer.org/

[16] UniProt Consortium. UniProt: the Universal Protein Knowledgebase in 2023. Nucleic Acids Res. 2023 Jan 6;51(D1):D523-D531. doi: 10.1093/nar/gkac1052. PMID: 36408920; PMCID: PMC9825514.

[17] Boutet E, Lieberherr D, Tognolli M, Schneider M, Bansal P, Bridge AJ, Poux S, Bougueleret L, Xenarios I. UniProtKB/Swiss-Prot, the Manually Annotated Section of the UniProt KnowledgeBase: How to Use the Entry View. Methods Mol Biol. 2016;1374:23-54. doi: 10.1007/978-1-4939-3167-5_2. PMID: 26519399.

[18] Poux S, Arighi CN, Magrane M, Bateman A, Wei CH, Lu Z, Boutet E, Bye-A-Jee H, Famiglietti ML, Roechert B, UniProt Consortium T. On expert curation and scalability: UniProtKB/Swiss-Prot as a case study. Bioinformatics. 2017 Nov 1;33(21):3454-3460. doi: 10.1093/bioinformatics/btx439. PMID: 29036270; PMCID: PMC5860168.

[19] Pedruzzi I, Rivoire C, Auchincloss AH, Coudert E, Keller G, de Castro E, Baratin D, Cuche BA, Bougueleret L, Poux S, Redaschi N, Xenarios I, Bridge A. HAMAP in 2015: updates to the protein family classification and annotation system. Nucleic Acids Res. 2015 Jan;43(Database issue):D1064-70. doi: 10.1093/nar/gku1002. Epub 2014 Oct 27. PMID: 25348399; PMCID: PMC4383873.

[20] Käll L, Krogh A, Sonnhammer EL. A combined transmembrane topology and signal peptide prediction method. J Mol Biol. 2004 May 14;338(5):1027-36. doi: 10.1016/j.jmb.2004.03.016. PMID: 15111065. 

# Contacts and bug reports
Feel free to send questions or bug reports by using one of the following email addresses:
1. ProteoSeeker Team: proteoseeker@fleming.gr
2. Georgios Filis: filis@fleming.gr
3. Dimitra Bezantakou: bezantakou@fleming.gr
4. Dimitra Zarafeta: zarafeta@fleming.gr
5. Georgios Skretas: skretas@fleming.gr

# License
This project is licensed under the GPLv3 License. See the [LICENSE](LICENSE) file for details.
