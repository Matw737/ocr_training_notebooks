# Synthetic OCR

This notebook explores building an OCR model using synthetically
generated text images.

It creates a text dataset from Polish legal and structured-text
examples, renders samples with varied fonts and visual augmentations,
and prepares variable-width image batches for training. The model
combines dual-kernel residual CNN blocks with a bidirectional GRU and an
attention layer, trained using CTC loss.

Evaluation includes greedy CTC decoding, character error rate (CER), and
exact-match accuracy. The notebook documents the experimental
development of the model and its training pipeline.
