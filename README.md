
# Quark1-4.8M  (From-scratch Transformer model for English poetry generator)


This project was created solely to gain experience.\
A Transformer model implemented from scratch in Pytorch. Trained to generate English poetry 
Model trained using GPU T4 using Google Colab

---

## Dataset
=== [poetry.txt](https://drive.google.com/file/d/1JX5oUo9bSYQcdHsv-vQAEurtNClKzBiO/view?usp=sharing)

**Dataset got from (Hugging Face)**:
* suayptalha/Poetry-Foundation-Poems
* shahp7575/poems
* jxm/poetry
* biglam/gutenberg-poetry-corpus
* zhangqiaobit/chinese_poetrys
* PoetryMTEB/MultilingualPoetryRetrieval
* google-research-datasets/poem_sentiment
* Mitraankit/gutenberg-poetry-corpus-llama2

---

## Model Configuration

| Hyperparameter| Value |Description |
| :--- | :--- | :---
|`DIM_MODEL `    | `256`        |
|`N_HEADS`       | `8`          |
|`BLOCKS`        | `6`          |
|`SEQ_LEN`       | `256`        |
|`BATCH_SIZE`    | `64`         |
|`DROPOUT`       | `0.15 / 0.1` | MultiHeadAttention = 0.15 while 0.1 on others
|`LEARNING_RATE` | `1e-3`       |
|`MAX_STEPS`     | `30000`      |

---

## Model Informations

Parameters counts       : `4,817,060` (~4.82M)\
  ├─ Trainable Params   : `4,817,060`\
  ├─ Matrix Weights     : `4,817,060` (100.0%)\
  └─ Bias & LayerNorm   : `0` (0.0%)

---

## Training Diagnostics

Got the best validation loss on step `22500` / `30000`\
(`MAX_STEPS` is `30000` but I only trained with `23200` steps)
|  | Value |
| :--- | :---
|`Best val loss `    | `1.3160`        |
|`Step`       | `22500/30000`          |
|`Train loss`        | `1.2497`          |



![Training and Validation Loss](assets/history.png)


**Model Checkpoint:** [GPT](https://drive.google.com/drive/folders/12gfPtcc1sSrqcCzXAnrLeHrM-jT68168?usp=sharing)


---


## Sample Generation
**Prompt:** `I loved you`
```
I loved you, pretty means at their name,
And Love had many souls deep forever done,
And to their souls and hearts were alone.
And picture had I dry, as if I said,
Like that I cry, when others did not lead
Thy constancy should conflict my praise.
And conquering o'er the mindels fall,
And there thy coldness stoo
```


## Inspired by

[
I Built an LLM from Scratch - Green Code](https://www.youtube.com/watch?v=s9w3gtgvNSU&t=226s)
