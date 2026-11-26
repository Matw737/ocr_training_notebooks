# OCR Fine-Tuning

This notebook explores adapting an OCR model to document-specific text,
with particular attention to structured content such as dates,
identifiers, and reference numbers.

It prepares word-level image crops and text labels from PDFs with a text
layer, applies image augmentation, and fine-tunes a pretrained OCR model
using CTC loss. Evaluation uses CER and exact-match accuracy. The
notebook also experiments with output normalization and rule-based
correction for common OCR confusions, including capitalization and
letter--digit ambiguity.

The experiments showed that fine-tuning did not consistently restore
error-free recognition of structured text. An attention-based variant
and additional post-processing were explored, while some recognition
errors remained.
