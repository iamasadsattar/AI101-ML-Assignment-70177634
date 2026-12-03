# XSum access

[Dataset source](https://huggingface.co/datasets/EdinburghNLP/xsum)

The official Parquet files in data/ are loaded automatically. Alternatively place them at C2_train.parquet, C2_validation.parquet and C2_test.parquet in AI101_DATA_ROOT. The BBC text is distributed under the terms identified by the XSum maintainers. T5-small is pulled from google-t5/t5-small.

Set AI101_PROFILE=full before running the notebook to use its full experiment. A CUDA runtime defaults to full. CPU defaults to a reduced pilot. AI101_DATA_ROOT is optional. Keep downloaded datasets and checkpoint caches out of Git.
