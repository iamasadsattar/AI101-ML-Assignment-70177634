# OPUS-100 English–Urdu access

[Dataset source](https://huggingface.co/datasets/Helsinki-NLP/opus-100/tree/main/en-ur)

Files are named en-ur/{train,validation,test}-00000-of-00001.parquet. The notebook reads them from Hugging Face or from C1_train.parquet, C1_validation.parquet and C1_test.parquet in AI101_DATA_ROOT. MarianMT is pulled from Helsinki-NLP/opus-mt-en-ur. OPUS-100 aggregates multiple source corpora with source-specific rights.

Set AI101_PROFILE=full before running the notebook to use its full experiment. A CUDA runtime defaults to full. CPU defaults to a reduced pilot. AI101_DATA_ROOT is optional. Keep downloaded datasets and checkpoint caches out of Git.
