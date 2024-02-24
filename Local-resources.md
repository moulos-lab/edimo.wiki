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

1. Create the directory structure for dbSNP

```
mkdir -p $HOME/genomes/hg38/dbnsfp
```

2. Download for hg38

```
cd $HOME/genomes/hg38/dbnsfp
wget https://dbnsfp.s3.amazonaws.com/dbNSFP4.6a.zip
```

3. Unzip the contents of the archive. These contain the dbNSFP files per chromosome, dbNSFP gene, README files and a querying utility.

```

```

4. Concatenate and index dbNFSP file

```
zcat dbNSFP4.3c_variant.chr1.gz | head -1 > dbNSFP_4.3c.txt

for CHR in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X Y M
do
    echo "Attaching $CHR"
    #zcat dbNSFP4.3c_variant.chr$CHR.gz | awk '(NR > 1) {print "chr"$0}' >> dbNSFP_4.3c.txt
    zcat dbNSFP4.3c_variant.chr$CHR.gz >> dbNSFP_4.3c_o.txt
done

tabix -s 1 -b 2 -e 2 dbNSFP_4.3c.txt.gz
```

## gnomAD
