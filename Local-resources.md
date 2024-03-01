# Setup of local annotation resources

This guide describes the steps required to download the local annotation resources for the EDIMO platform.

The local resources are:
* tools
* annotation databases
* genome versions

```
HOME=/media/raid/resources/edimo
mkdir -p $HOME && cd $HOME
mkdir -p genomes/hg19 genomes/hg38 tools
```

## Annotation databases

## FASTA genome files

Various annotation tools use the human reference genome for several purposes. For example, the dbSNP files described below, need to be reheaded as the VCF header does not contain contigs causing downstream errors.

1. Create the directory structure for reference genomes

```
mkdir -p $HOME/genomes/hg19/fasta
mkdir -p $HOME/genomes/hg38/fasta
```

2. Download and index for hg19

```
cd $HOME/genomes/hg19/fasta
wget ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz
pigz -d hs37d5.fa.gz
samtools faidx hs37d5.fa
```

3. Download for hg38

```
cd $HOME/genomes/hg38/fasta
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz
pigz -d GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz
mv GCA_000001405.15_GRCh38_no_alt_analysis_set.fna hg38_no_alt.fa
samtools faidx hg38_no_alt.fa
grep -vP 'chrUn|random|KI|EBV' hg38_no_alt.fa.fai | sed 's/chr//g' > hg38_no_alt_ens.fa.fai
```

## dbSNP

dbSNP is the main variant annotation resource as it matches VCF entries with known variants. While older versions of dbSNP had chromosome naming in accordance with what most tools expect (e.g. chromosome 1 as `chr1` or `1`), the latest versions of dbSNP (153 and forward) contain NCBI RefSeq entries as names. Therefore, some preprocessing is required to map RefSeq entries to canonical chromosome names. The current version is 155.

1. Create the directory structure for dbSNP

```
mkdir -p $HOME/genomes/hg19/dbsnp
mkdir -p $HOME/genomes/hg38/dbsnp
```

2. Download for hg19

```
cd $HOME/genomes/hg19/dbsnp
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.25.gz
```

3. Download for hg38

```
cd $HOME/genomes/hg38/dbsnp
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.40.gz
```

4. Process the downloaded dbSNP files to fix the chromosome naming issue mentioned above. This can be done with the script `replace_dbsnp_chrs.pl` found in this repository under `scripts`. Then the corrected file need to be sorted with `bcftools`, compressed with `bgzip` and indexed with `tabix`.

For hg19:

```
cd $HOME/genomes/hg19/dbsnp
pigz -d GCF_000001405.25.gz

perl ../../../tools/edimo/scripts/replace_dbsnp_chrs.pl \
  --map ../../../tools/edimo/scripts/refseq2ucsc_chrs_hg19.txt \
  --dbsnp GCF_000001405.25 \
  --output dbSNP155_unsorted_unheaded.vcf

bcftools reheader --fai ../fasta/hs37d5.fa.fai dbSNP155_unsorted_unheaded.vcf \
  > dbSNP155_unsorted.vcf
bcftools sort dbSNP155_unsorted.vcf -o dbSNP155.vcf -O u
bgzip dbSNP155.vcf
tabix dbSNP155.vcf.gz

rm GCF_000001405.25*
rm dbSNP155_unsorted_unheaded.vcf dbSNP155_unsorted.vcf
```

For hg38:

```
cd $HOME/genomes/hg19/dbsnp
pigz -d GCF_000001405.40.gz

perl ../../../tools/edimo/scripts/replace_dbsnp_chrs.pl \
  --map ../../../tools/edimo/scripts/refseq2ucsc_chrs_hg38.txt \
  --dbsnp GCF_000001405.40 \
  --output dbSNP155_unsorted_unheaded.vcf

bcftools reheader --fai ../fasta/hg38_no_alt_ens.fa.fai \
  dbSNP155_unsorted_unheaded.vcf > dbSNP155_unsorted.vcf
bcftools sort dbSNP155_unsorted.vcf -o dbSNP155.vcf -O u
bgzip dbSNP155.vcf
tabix dbSNP155.vcf.gz

rm GCF_000001405.25*
rm dbSNP155_unsorted_unheaded.vcf dbSNP155_unsorted.vcf
```


## dbNSFP

dbNSFP is a database developed for functional prediction and annotation of all potential non-synonymous single-nucleotide variants (nsSNVs) in the human genome. It comprises a main annotation resource for clinical genomics experiments. The latest versions contain coordinates for both hg19 and hg38 so we retrieve only one version.

1. Create the directory structure for dbNSFP

```
mkdir -p $HOME/genomes/hg38/dbnsfp
```

2. Download for hg38

```
DBNSFP_VER="4.6a"
cd $HOME/genomes/hg38/dbnsfp
wget https://dbnsfp.s3.amazonaws.com/dbNSFP4.6a.zip
```

3. Unzip the contents of the archive. These contain the dbNSFP files per chromosome, dbNSFP gene, README files and a querying utility.

```
unzip dbNSFP4.6a.zip
```

4. Concatenate and index a single dbNFSP file

You may want to put the following in a small shell script as it will take some time to complete.

```
zcat dbNSFP4.6a_variant.chr1.gz | head -1 > dbNSFP_4.6a.txt

for CHR in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X Y M
do
    echo "Attaching $CHR"
    zcat dbNSFP4.6a_variant.chr$CHR.gz | awk '(NR > 1) {print $0}' >> dbNSFP_4.6a.txt
done

bgzip dbNSFP_4.6a.txt
tabix -s 1 -b 2 -e 2 dbNSFP_4.6a.txt.gz

rm dbNSFP4.6a_variant.chr*.gz
rm *.txt try* search*
```

## gnomAD

The [Genome Aggregation Database](https://gnomad.broadinstitute.org) (gnomAD) is a resource developed by an international coalition of investigators, with the goal of aggregating and harmonizing both exome and genome sequencing data from a wide variety of large-scale sequencing projects, and making summary data available for the wider scientific community. We make use of gnomAD to enrich variant findings with frequencies of the output alleles from gnomAD populations to determine the significance of the findings based in their occurence. After version 3, gnomAD offers VCF files only for hg38. Therefore we will have to manually lift over using appropriate tools. Finally, gnomAD has exome and genome datasets. We retrieve and process both.

1. Create the directory structure for gnomAD

```
mkdir -p $HOME/genomes/hg19/gnomad
mkdir -p $HOME/genomes/hg38/gnomad
```

2. Download for hg38 first because of liftover

You may want to run the following using `nohup` as it will get some time to complete.

```
cd $HOME/genomes/hg38/gnomad

nohup wget -q https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chr{1..22}.vcf.bgz &
nohup wget -q https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chrX.vcf.bgz &
nohup wget -q https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chrY.vcf.bgz &

# The indexes are smaller, can be done interactively
wget https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chr{1..22}.vcf.bgz.tbi
wget https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chrX.vcf.bgz.tbi
wget https://storage.googleapis.com/gcp-public-data--gnomad/release/4.0/vcf/exomes/gnomad.exomes.v4.0.sites.chrY.vcf.bgz.tbi
```

3. Download for hg38

```
cd $HOME/genomes/hg38/dbsnp
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.40.gz
```
