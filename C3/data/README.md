# Flickr8k access

[Dataset source](https://www.kaggle.com/datasets/adityajn105/flickr8k)

The full profile uses Kaggle's Flickr8k archive. Use KaggleHub or put the original flickr8k.zip under AI101_DATA_ROOT. The archive must include captions.txt and the JPEGs. For a pilot, the notebook can instead read jxie/flickr8k Parquet files named C3_train.parquet, C3_validation.parquet and C3_test.parquet in AI101_DATA_ROOT, or fetch selected rows from the mirror. The Kaggle listing identifies CC0 as its licence; check original Flickr photo rights before redistributing assets.

Set AI101_PROFILE=full before running the notebook to use its full experiment. A CUDA runtime defaults to full. CPU defaults to a reduced pilot. AI101_DATA_ROOT is optional. Keep downloaded datasets and checkpoint caches out of Git.
