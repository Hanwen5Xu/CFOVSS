# A coarse-to-fine framework for open-vocabulary semantic segmentation of remote sensing images
This repository is the official implementation of "A coarse-to-fine framework for open-vocabulary semantic segmentation of remote sensing images".

## Prepare dataset
The preparation process of the dataset refers to [OVSegmentor](https://github.com/Jazzcharles/OVSegmentor). We provide the [GID dataset] divided into 256✕256 as example data to show the preprocessing process.

1. Using [Janus](https://github.com/deepseek-ai/Janus), [Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) or other MLLMS to generate textual descriptions for remote sensing images. We provide pre-generated textual descriptions of 20 words and 50 words in length, as given in [train_caption_20words] and [train_caption_50words].
2. Using large language models such as DeepSeek, Gemini, and GPT to extract remote sensing object entities from the textual descriptions, as shown in [geo_entities.py](data_tools/geo_entities.py).



