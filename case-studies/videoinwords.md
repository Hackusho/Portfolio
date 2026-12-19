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

[Portfolio](../README.md)
