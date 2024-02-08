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
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.25.gz.tbi
```

3. Download for hg38

```
cd $HOME/genomes/hg38/dbsnp
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.40.gz
wget https://ftp.ncbi.nlm.nih.gov/snp/latest_release/VCF/GCF_000001405.40.gz.tbi
```

4. Process the downloaded dbSNP files to fix the chromosome naming issue mentioned above. This can be done with the script `replace_dbsnp_chrs.pl` found in this repository under `scripts`.

```
cd $HOME/genomes/hg19/dbsnp
pigz -d GCF_000001405.25.gz
perl ../../../tools/edimo/scripts/replace_dbsnp_chrs.pl \
  --map ../../../tools/edimo/scripts/refseq2ucsc_chrs.txt \
  --dbsnp GCF_000001405.25 \
  --output dbSNP155.vcf
```

## dbNSFP


## gnomAD
