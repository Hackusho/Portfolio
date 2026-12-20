# VideoInWords — Multimodal AI

**Evidence:** [Public notebook and architecture](https://github.com/Hackusho/VideoInWords).

## Approach

Explores detailed image captioning through BLIP fine-tuning on ImageInWords and frame-based video descriptions. The notebook uses PyTorch, Transformers, Hugging Face Datasets and OpenCV. The baseline and fine-tuned model can be selected for caption generation.

```mermaid
flowchart LR
 A[Image-caption dataset] --> B[BLIP fine-tuning]
 C[Video] --> D[Frame sampling]
 B --> E[Caption inference]
 D --> E
 E --> F[Description aggregation]
```

**Next evidence:** reproducible environment, licensed sample data, seeded split, quantitative comparison, and a packaged inference demo. No independently reproduced model improvement is claimed.

## Offline reproducibility addition (December 20, 2026)

A new standard-library Python manifest utility validates synthetic JSONL annotations and partitions by exact image key using a seeded hash ordering. The synthetic demonstration has five annotation rows, four distinct image groups and a disjoint three-group train / one-group validation split. Seven unit tests passed locally on Python 3.13.5; the remote utility, fixture and test blob hashes matched the tested files. This is a new helper, not a reproduced model benchmark; integration into the original notebook and image-level near-duplicate checks remain pending.

[Run the public demo](https://github.com/Hackusho/VideoInWords#run-the-lightweight-verification)

[Portfolio](../README.md)

## Windows checkout verification — December 20, 2026

User-provided Windows PowerShell 5.1 transcript records commit `67b2bc1`, all 7 manifest utility tests passing in 0.093 seconds and exit code 0. The file-exists message is expected in the no-overwrite test. This corroborates the offline helper on Windows, not model training or inference.
