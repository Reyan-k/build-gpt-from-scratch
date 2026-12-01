# Building GPT from Scratch

A hands-on implementation of a miniature GPT-style language model using PyTorch, following Andrej Karpathy's educational tutorial.

## Project Overview

This project explores the fundamental mechanisms behind Generative Pre-trained Transformers (GPTs).

The objective is to understand how a language model learns statistical patterns from text, processes sequential information, and generates new text through autoregressive next-character prediction.

The implementation is based on Andrej Karpathy's *Let's Build GPT from Scratch* tutorial.

## Technical Stack

- Python
- PyTorch
- Google Colab
- Deep Learning
- Transformer Architecture

## Model Specifications

| Specification | Result |
|---|---|
| Architecture | GPT-style Transformer |
| Parameters | 209,729 |
| Training iterations | 5,000 |
| Execution environment | Google Colab CPU |
| PyTorch version | 2.14.1+cpu |
| Training loss | 1.6627 |
| Validation loss | 1.8207 |
| Training dataset | Shakespeare text |

## Training Results

The model was trained for 5,000 iterations.

| Step | Training Loss | Validation Loss |
|---:|---:|---:|
| 0 | 4.4116 | 4.4022 |
| 1,000 | 2.1027 | 2.1298 |
| 2,000 | 1.8861 | 1.9957 |
| 3,000 | 1.8001 | 1.9244 |
| 4,000 | 1.7162 | 1.8623 |
| 4,999 | 1.6627 | 1.8207 |

Both training and validation losses decreased throughout the experiment.

## Text Generation

After training, the model generated Shakespeare-style text using autoregressive character-level prediction.

The generated output demonstrated recognizable vocabulary, dialogue formatting, punctuation, and linguistic patterns, although the text remained imperfect and frequently contained nonsensical sequences.

This is expected for a small model trained with limited parameters and training iterations.

## Key Learning Objectives

- Understanding tokenization and character-level language modelling.
- Understanding token embeddings.
- Exploring self-attention and Transformer architecture.
- Understanding autoregressive next-token prediction.
- Learning the role of training and validation loss.
- Implementing a basic GPT-style language model.
- Exploring text generation using trained model parameters.

## Execution

The implementation was executed using Google Colab.

To reproduce the experiment:

1. Open the notebook in Google Colab.
2. Execute the notebook cells in their original order.
3. Allow the training loop to complete.
4. Run the text-generation section.
5. Observe the generated output and training metrics.

## Learning Reference

Andrej Karpathy — Let's Build GPT from Scratch:

https://www.youtube.com/watch?v=kCc8FmEb1nY

This project is an educational implementation based on the referenced tutorial. Appropriate attribution and licensing terms should be preserved.

## Future Improvements

- Experiment with GPU-accelerated training.
- Explore different model hyperparameters.
- Compare training and validation behaviour.
- Experiment with larger model configurations.
- Study attention mechanisms in greater depth.
- Implement independent modifications to the original architecture.

---

**Project Status:** Initial implementation and training completed.

**Purpose:** Educational exploration of GPT architecture and language modelling.
