Welcome to the NOMIS-Pipelines wiki!

# 1. 16s Amplicon pipeline

## 1.1 Import

To create a paired-end manifest based on a read folder:
- https://github.com/Mass23/Stream-biofilms/blob/master/create_manifest.py

To import paired-end fastq files in Qiime2, based on the manifest file:
``` 
qiime tools import 
    --type 'SampleData[PairedEndSequencesWithQuality]'
    --input-path ID_manifest.csv
    --output-path ID_raw.qza
    --input-format PairedEndFastqManifestPhred33
```

To visualise the raw fastq file (quality / number of sequences / length of sequences):
```
qiime demux summarize
    --i-data ID_raw.qza
    --o-visualization ID_raw.qzv
```

## 1.2 Denoising (dada2)
```
qiime dada2 denoise-paired
    --i-demultiplexed-seqs ID_raw.qza
    --p-n-threads N_CORES
    --p-trim-left-f 19
    --p-trim-left-r 20
    --p-trunc-q QUALITY_THRESHOLD(20)
    --p-trunc-len-f 0
    --p-trunc-len-r 0
    --o-table ID_dada2_table.qza
    --o-representative-sequences ID_dada2_seqs.qza
    --o-denoising-stats ID_dada2_stats.qza
```

```
qiime metadata tabulate
    --m-input-file ID_dada2_stats.qza
    --o-visualization ID_dada2_stats.qzv
```

```
qiime feature-table tabulate-seqs
    --i-data ID_dada2_seqs.qza
    --o-visualization ID_dada2_seqs.qzv
```

```
qiime feature-table summarize \
  --i-table table.qza \
  --o-visualization table.qzv \
  --m-sample-metadata-file sample-metadata.tsv
```

```
qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv
```
## 1.3 Taxonomy

## 1.4 Phylogeny


# 2. New Zealand

python3 create_manifest.py -i NZ

qiime tools import 
    --type 'SampleData[PairedEndSequencesWithQuality]'
    --input-path NZ_manifest.csv
    --output-path NZ_raw.qza
    --input-format PairedEndFastqManifestPhred33

qiime demux summarize
    --i-data NZ_raw.qza
    --o-visualization NZ_raw.qzv

qiime dada2 denoise-paired 
    --i-demultiplexed-seqs NZ_raw.qza 
    --p-trim-left-f 19 
    --p-trim-left-r 20 
    --o-table NZ_dada2_table.qza 
    --o-representative-sequences NZ_dada2_seqs.qza 
    --o-denoising-stats NZ_dada2_stats.qza 
    --p-trunc-len-f 0 
    --p-trunc-len-r 0
    --p-n-threads 28

qiime metadata tabulate
    --m-input-file NZ_dada2_stats.qza
    --o-visualization NZ_dada2_stats.qzv

qiime feature-table tabulate-seqs
    --i-data NZ_dada2_seqs.qza
    --o-visualization NZ_dada2_seqs.qzv