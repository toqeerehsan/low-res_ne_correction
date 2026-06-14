# Automated NER Annotation Correction for Low-Resource Languages

[![Task](https://img.shields.io/badge/Task-Named%20Entity%20Recognition-blue)]()
[![Languages](https://img.shields.io/badge/Languages-Urdu%20%7C%20Shahmukhi%20%7C%20Sindhi-green)]()
[![Dataset](https://img.shields.io/badge/Dataset-Low--Resource%20NER-orange)]()
[![Method](https://img.shields.io/badge/Method-Iterative%20Self--Training-purple)]()
[![Citation](https://img.shields.io/badge/Cite-EACL%202026-red)]()

This repository provides **iteratively corrected Named Entity Recognition (NER) datasets** for **low-resource languages**: **Urdu**, **Shahmukhi/Punjabi**, and **Sindhi**.

The datasets were created for the paper:

> **A Scalable Framework for Automated NER Annotation Correction in Low-Resource Languages**
> Toqeer Ehsan and Thamar Solorio
> Findings of the Association for Computational Linguistics: EACL 2026

## Why This Repository?

NER datasets for low-resource languages often contain **missing**, **incomplete**, or **noisy annotations**. These annotation errors reduce the performance of supervised NER models and make it difficult to build reliable NLP systems.

This repository releases the **intermediate iterative dataset versions** produced by an automated NER annotation correction framework. These datasets can support research on:

* low-resource Named Entity Recognition
* Urdu NER
* Shahmukhi / Punjabi NER
* Sindhi NER
* noisy annotation correction
* automatic dataset cleaning
* self-training for sequence labeling
* multilingual NER
* low-resource NLP
* NER dataset quality improvement

## Supported Languages and Datasets

The repository includes corrected versions of three NER datasets:

| Language            | Dataset       | Script       | Entity Types  |
| ------------------- | ------------- | ------------ | ------------- |
| Urdu                | MK-PUCIT      | Perso-Arabic | PER, LOC, ORG |
| Shahmukhi / Punjabi | Shahmukhi-NER | Perso-Arabic | PER, LOC, ORG |
| Sindhi              | SiNER         | Perso-Arabic | PER, LOC, ORG |

## Entity Labels

The datasets use three coarse-grained NER labels:

| Label | Meaning                               |
| ----- | ------------------------------------- |
| `PER` | Person names                          |
| `LOC` | Locations, cities, countries, places  |
| `ORG` | Organizations, institutions, agencies |

The data follows the BIO tagging format:

```text
B-PER
I-PER
B-LOC
I-LOC
B-ORG
I-ORG
O
```

## Method Overview

The corrected datasets were produced using an automated multi-step NER annotation correction framework.

### 1. Word Segmentation Correction

Urdu, Shahmukhi, and Sindhi are written in Perso-Arabic scripts, where inconsistent word boundaries can affect tokenization and model performance. The first step corrects word segmentation errors while preserving NER labels.

### 2. Context-Free Entity Augmentation

Frequent named entities are extracted from the datasets and used to fill missing entity annotations. This step improves annotation coverage for repeated entity mentions.

### 3. Iterative Self-Correction

The main correction step uses iterative self-training. In each iteration:

1. A multilingual NER model is trained on the current dataset version.
2. The model predicts missing entity labels in the training data.
3. High-confidence predictions are selected using probability and self-attention thresholds.
4. Candidate label sequences are validated using a multilingual NER validator.
5. A new corrected dataset version is produced.

This process generates multiple dataset versions, allowing researchers to inspect and compare annotation changes across iterations.

## Repository Structure

```text
.
├── MK-PUCIT/
│   ├── original/
│   ├── iteration_1/
│   ├── iteration_2/
│   ├── iteration_3/
│   └── ...
│
├── Shahmukhi/
│   ├── original/
│   ├── iteration_1/
│   ├── iteration_2/
│   ├── iteration_3/
│   └── ...
│
├── SiNER/
│   ├── original/
│   ├── iteration_1/
│   ├── iteration_2/
│   ├── iteration_3/
│   └── ...
│
└── README.md
```

## Dataset Format

The datasets are provided in CoNLL-style token-level format.

```text
token    label
```

Example:

```text
کراچی    B-LOC
پاکستان  B-LOC
میں      O
ہے       O
```

Sentences are separated by a blank line.

## How to Use

These datasets can be used for training and evaluating NER models with common NLP libraries such as:

* Hugging Face Transformers
* XLM-RoBERTa
* mBERT
* multilingual token classification models
* sequence labeling frameworks
* low-resource NLP pipelines

Example use cases include:

* training NER models for Urdu, Shahmukhi, and Sindhi
* comparing original vs. corrected NER datasets
* studying iterative annotation correction
* evaluating self-training for noisy sequence labeling datasets
* developing multilingual NER systems for Perso-Arabic scripts

## Keywords

`Named Entity Recognition`, `NER`, `Low-Resource NLP`, `Urdu NER`, `Shahmukhi NER`, `Punjabi NER`, `Sindhi NER`, `Perso-Arabic Script`, `Dataset Correction`, `Annotation Correction`, `Noisy Labels`, `Self-Training`, `Iterative Self-Correction`, `Multilingual NLP`, `XLM-RoBERTa`, `Sequence Labeling`, `Low-Resource Languages`, `NER Dataset Cleaning`

## Citation

If you use this repository, the corrected datasets, or the iterative dataset versions, please cite the following paper:

```bibtex
@inproceedings{ehsan2026scalable,
  title={A Scalable Framework for Automated NER Annotation Correction in Low-Resource Languages},
  author={Ehsan, Toqeer and Solorio, Thamar},
  booktitle={Findings of the Association for Computational Linguistics: EACL 2026},
  pages={4138--4151},
  year={2026}
}
```

## Plain Citation

Ehsan, T., & Solorio, T. (2026, March). A Scalable Framework for Automated NER Annotation Correction in Low-Resource Languages. In Findings of the Association for Computational Linguistics: EACL 2026 (pp. 4138-4151).

## Acknowledgment

This repository is released to support reproducibility and further research on low-resource NER, noisy annotation correction, and multilingual sequence labeling.

## Notes

The datasets are automatically corrected and may still contain some annotation inconsistencies. Users are encouraged to inspect the dataset versions and select the most suitable iteration for their experiments.
