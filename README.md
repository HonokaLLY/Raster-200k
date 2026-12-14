# MP-OPD

**Modality-Privileged On-Policy Distillation**

Companion project for *Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering*.

> Code is coming soon. This repository currently contains a project overview and figures from the paper. The final training and inference implementation, model adapters, and dataset instructions will be added in a subsequent release.

## What problem does this study address?

Questions in screenshots, documents, and examination pages require a multimodal model to read the page before solving the problem. The relevant information may be spread across prose, answer options, mathematical expressions, tables, and diagrams. Access to the same question as ordinary text can lead to substantially different performance.

Raster-200k studies this input-modality gap using paired question content and controlled page layouts. It supports comparisons between question images alone and images with the original question text, as well as single-question and multi-question pages.

![Dataset overview and paired input comparison](assets/dataset-overview.png)

*Overview from the paper: paired input-modality results, dataset composition, and example question pages.*

## The benchmark

The collection contains **206,889 question records from 13 source datasets**, in English and Chinese. It covers six capability categories:

- General Question Answering
- Mathematics
- Natural Science
- Humanities and Social Sciences
- Professional and Applied
- General Visual Understanding

Each question is associated with its original text, answer annotations, source metadata, and rendered views. The `one_one` view contains one question per example, potentially across multiple pages. The `batch` view places multiple numbered questions on shared pages. Native images, formulas, and diagrams provide visual evidence alongside the rendered text.

![Question-page rendering pipeline](assets/rendering-pipeline.png)

*The rendering pipeline combines question text, mathematical notation, diagrams, and native images into question pages.*

## Modality-Privileged On-Policy Distillation

**MP-OPD** adapts an image-input student using a frozen teacher that additionally receives the original question text.

1. The student reads the question image and performs recurrent computation through continuous latent tokens.
2. The student generates an answer from the image and accumulated latent states.
3. The teacher scores that same answer under the same generated answer prefixes, with access to the additional question text.
4. On-policy distillation updates the student's LoRA parameters. Standard answer annotations are not used as training targets in MP-OPD.

The final configuration uses eight recurrent latent steps, language-layer LoRA, and input/output embedding LoRA. The previous hidden state is fed directly into the next input-embedding position. The teacher is an independent frozen copy of the pretrained backbone, and the vision encoder remains frozen.

![MP-OPD architecture and token-wise supervision](assets/mp-opd.png)

*The student reads the image through latent recurrence. The text-privileged teacher supervises the student's generated trajectory at the answer-token positions.*

## Release status

| Component | Status |
| --- | --- |
| Project overview and paper figures | Available in this repository |
| Final-model training and inference code | Coming soon |
| Final model adapters | Coming soon |
| Dataset access and evaluation instructions | Coming soon |

The upcoming code release will focus on the final model's training and inference workflow. Ablation implementations, experiment outputs, and intermediate training artifacts are outside its scope.

Paper, dataset, model links, and citation details will be added when their public release locations are available.
