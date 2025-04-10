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
