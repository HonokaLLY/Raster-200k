# Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering

**📄 Paper (coming soon)** | [**🤗 Dataset**](https://huggingface.co/datasets/CNhow/Raster-200k) | [**🧪 Evaluation**](https://huggingface.co/datasets/CNhow/Raster-200k/blob/main/examples/README.md) | [**📊 Results**](#results) | [**🧠 MP-OPD**](#mp-opd)

**How much does a model lose when it has to read the question from an image?** On Raster-200k, Qwen3-VL-8B answers **47.93%** of questions correctly from the page alone. Giving it the same page alongside the original question text raises accuracy to **69.97%**.

**Raster-200k** measures this gap across languages, subjects, and page layouts. **Modality-Privileged On-Policy Distillation (MP-OPD)** uses the original text during training to improve how a model answers questions from images alone.

![Raster-200k examples, capability distribution, and paired results with and without question text](assets/dataset-overview.png)

## Results

Accuracy (%) on the **67,028** single-question examples in the V1.0 test split, from Table 1 of the paper. Both models receive the rendered page and the same instructions. MP-OPD improves overall accuracy by **10.12 percentage points**.

| Model | GQA | M | NS | HSS | PA | GVU | Overall |
| :-- | --: | --: | --: | --: | --: | --: | --: |
| Qwen3-VL-4B-Instruct | 14.27 | 34.08 | 35.95 | 37.67 | 34.08 | 78.24 | 38.29 |
| + MP-OPD | **23.64** | **54.45** | **46.76** | **48.79** | **42.89** | **81.99** | **48.41** |

GQA = General Question Answering · M = Mathematics · NS = Natural Science · HSS = Humanities and Social Sciences · PA = Professional and Applied · GVU = General Visual Understanding

The original MP-OPD training set shares 927 of its 3,070 questions with the V1.0 test split. See the [split details](https://huggingface.co/datasets/CNhow/Raster-200k/blob/main/docs/DATA_FORMAT.md) for the exact relationship between the paper and the dataset release.

## Dataset

[Raster-200k on Hugging Face](https://huggingface.co/datasets/CNhow/Raster-200k) contains **206,889 questions** in Chinese and English from **13 datasets**. Each record pairs the original question with two page layouts.

- **`one_one`** shows one question, which can span several pages.
- **`batch`** places multiple numbered questions on shared pages. The model answers the requested question number.

![How question text, mathematical notation, diagrams, and native images become rendered pages](assets/rendering-pipeline.png)

## Evaluation

The [evaluation guide](https://huggingface.co/datasets/CNhow/Raster-200k/blob/main/examples/README.md) explains how to run a model on the full test split or select individual capabilities and sources. To try five MATH questions, run the following commands from the dataset repository root with PyTorch and torchvision installed.

```bash
python -m pip install ./examples
raster-eval --capabilities M --sources MATH --limit 5 --output runs/math
```

By default, the evaluator loads Qwen3-VL-8B-Instruct with Transformers. It applies source-specific scoring rules and automatically runs a semantic grading pass for SimpleQA and Chinese-SimpleQA before reporting final accuracy.

## MP-OPD

![MP-OPD student and teacher inputs, recurrent latent steps, and answer-token supervision](assets/mp-opd.png)

1. **Read the page.** The student processes the image and feeds its last hidden state back as the next input embedding for eight recurrent steps.
2. **Generate an answer.** The student retains access to the page throughout generation.
3. **Score the answer.** A frozen teacher sees the same page plus the original question text. It scores each student-generated token given the same answer prefix.
4. **Update the student.** The teacher's token scores guide LoRA updates to the language layers, input embeddings, and output head. The vision encoder stays frozen. Training requires no reference answers.

At inference time, the student needs only the rendered page and the instructions.

## Training and Inference

Coming soon.

## Citation
