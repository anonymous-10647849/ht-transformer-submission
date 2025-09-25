<h1> HT-Transformer </h1>

<h4 align="center">
    <p>
        <a href="#Installation">Installation</a> |
        <a href="#Data-preparation">Data preparation</a> |
        <a href="#Usage">Usage</a> |
        <a href="#HT-Transformer">HT-Transformer</a> |
    <p>
</h4>

Experiments from the paper "HT-Transformer: Event Sequences Classification by Accumulating Prefix Information with History Tokens".

# Installation

```bash
pip install --no-build-isolation .
```

# HT-Transformer
The code for [HT-Transformer](https://arxiv.org/pdf/2508.01474v1) can be found at:
```
pretpp/nn/encoder/history_token_transformer.py
pretpp/nn/encoder/history_token_strategy.py
```

# Data preparation
To make datasets, use the following command:
```bash
cd experiments/DATASET
spark-submit --driver-memory 16g -c spark.network.timeout=100000s --master 'local[12]' scripts/make-dataset.py
```

Datasets from the paper:
- Churn: experiments/transactions-rosbank-full-3s
- AgePred: experiments/transactions-agepred-full-3s
- AlfaBattle: experiments/transactions-alfabattle-full
- MIMIC-III: experiments/mimiciii
- TaoBao: experiments/taobao

# Parameters
All configs are placed at experiments/DATASET/configs.

# Results
All results are stored in experiments/DATASET/results.

# Usage
Example training of HT-Transformer on the Churn dataset:
```bash
cd experiments/transactions-rosbank-full-3s
CUDA_VISIBLE_DEVICES=0 python3 -m hotpp.train_multiseed --config-dir configs --config-name next_item_hts_transformer
```

Example training of NTP-Transformer on the Taobao dataset:

```bash
cd experiments/taobao
CUDA_VISIBLE_DEVICES=0 python3 -m hotpp.train_multiseed --config-dir configs --config-name next_item_transformer
```
