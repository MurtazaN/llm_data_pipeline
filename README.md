# Streaming Language Modeling Data Pipeline

This repository contains a Jupyter Notebook (`streaming_data_pipeline_new.ipynb`) demonstrating how to build a **true streaming** language modeling (LM) data pipeline using Hugging Face `datasets` and `transformers`.

## Goal

The primarily objective of this notebook is to show how to process datasets that are too large to fit into RAM. It does this by:
1. **Streaming Data:** Processing data line-by-line without loading the entire dataset into memory.
2. **On-the-fly Tokenization:** Tokenizing the incoming stream of text efficiently.
3. **Fixed-length Blocking:** Concatenating tokenized texts and chunking them into fixed-length blocks (e.g., 128 tokens) for LM training.
4. **PyTorch Integration:** Producing batches that are ready to be directly fed into a PyTorch model for training.

## Key Concepts

- **Streaming handles web-scale corpora:** By using `streaming=True` in Hugging Face Datasets, we can process massive datasets sequentially.
- **Rolling Buffers:** Using a rolling buffer to group continuous streams of text into consistent, fixed-length batches for the model.
- **Real-world Parity:** This approach mimics the exact pipelines used in industry for large-scale language model pretraining.

## Pipeline Steps

The notebook breaks the pipeline down into the following distinct steps:

1. **Load the Dataset (Streaming Mode):** Uses `load_dataset` with `streaming=True` on a local JSONL product dataset (`meta_Appliances.jsonl`).
2. **Initialize the Tokenizer:** Uses the `gpt2` tokenizer from the `transformers` library, configuring the pad token.
3. **Tokenization Step:** A mapping function to lazily turn text (`title` in this case) into `input_ids` without aggressive padding or truncation, preserving the raw sequences.
4. **Rolling Buffer for Blocking:** Aggregates tokens from the stream into a buffer, periodically yielding chunks of exactly `block_size` tokens (e.g., 128).
5. **IterableDataset Wrapper:** Wraps the generator inside a PyTorch `IterableDataset` (`StreamingLMIterableDataset`).
6. **Collate Function:** A custom `collate_fn` to stack sequences and clone `input_ids` to create `labels` for autoregressive language modeling.
7. **DataLoader:** Integrates everything into a PyTorch `DataLoader` for easy batch iteration.
8. **Verification & Testing:** Iterates through sample batches to verify the shapes and visually decode the tokenized sequences back to human-readable text.

## Requirements

Ensure you have the following packages installed before running the notebook:

```bash
pip install transformers datasets torch
```

## Usage

Before running the notebook, you must download the dataset. You can download the `meta_Appliances.jsonl.gz` dataset from the Amazon 2023 public dataset repository and extract it into your execution directory:

```bash
wget https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/meta_categories/meta_Appliances.jsonl.gz
gunzip meta_Appliances.jsonl.gz
```

Simply open the `streaming_data_pipeline_new.ipynb` notebook and run the cells sequentially to see the streaming pipeline in action. It expects `meta_Appliances.jsonl` to be present in the execution directory.
