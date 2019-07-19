Welcome to the NOMIS-Pipelines wiki!

# 1. 16s Amplicon pipeline

## 1.1 Import and denoising 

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

## 1.2 Taxonomy

## 1.3 Phylogeny