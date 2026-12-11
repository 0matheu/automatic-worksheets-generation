# Layout-Aware and Explainable Worksheet Generation with Fine-Tuned LLMs

> 🇧🇷 Versão em português: [README.pt-BR.md](README.pt-BR.md)

Code, dataset, and evaluation artifacts for the paper
**"Beyond Text Generation: Layout-Aware and Explainable Worksheet Generation with Fine-Tuned LLMs"**
(ACM SAC 2027, AI for Education track), and for the master's dissertation of
**Matheus Lisboa Oliveira dos Santos** (PPGCC / UFCG).

We study whether a language model fine-tuned on second-grade **addition** worksheets can generate
complete worksheets that are pedagogically adequate. A complete worksheet has instructions,
descriptions of its visual elements, and a spatial layout in HTML/CSS. We also test whether this
transfers to subtraction, multiplication, and division.

---

## Repository map

### What supports the published results

| Directory | Contents |
|---|---|
| `experimento3-final/` | Final dataset construction and fine-tuning of the reported model |
| `experimento4-voluntarios/` | Evaluation with six experts and all statistical analyses |

### Historical material (does not reproduce published results)

Kept as a record of how the work evolved. **Do not use these directories as a reference for the
published numbers.**

| Directory | Contents |
|---|---|
| `dataset-generation/` | Early experiments generating examples |
| `experimento1/` | Attempts with PDF/ODT and LLaMA 2 fine-tuning |
| `experimento2/` | LLaMA 2, LLaMA 3, and GPT-3.5 (`ft:gpt-3.5-turbo-0125:ufcg::BTEw6z95`); in-house dataset with **620** examples |
| `gpt-generated-questions/` | Prompts and outputs from models **without** fine-tuning (DeepSeek V3.2, Gemini 3, GPT-5.2, GPT-3.5, Kimi K2) |

### Where each part of the paper lives

| Paper section | Directory |
|---|---|
| §3.1 Representation, §3.3 Training dataset | `experimento3-final/handmade_html_dataset/english/` |
| §3.2 Why fine-tuning (inference-only models) | `gpt-generated-questions/` |
| §3.4 Model training | `experimento3-final/01-finetuning-gpt-41.ipynb` |
| §4 Evaluation setup, §5 Results | `experimento4-voluntarios/` |

---

## Dataset

We built the dataset for this work in HTML/CSS, using worksheets from second-grade textbooks as
reference. Some variations were drafted with ChatGPT (GPT-4o, March–May 2025). Every worksheet was
reviewed by hand (see *Licensing and source material* below).

```
experimento3-final/handmade_html_dataset/english/
├── train/     615 .html files  →  614 training examples (base.html is ignored by the code)
├── test/       16 .html files  →  held-out split, never used in training
└── presentation/
experimento3-final/data/train_gpt.jsonl   614 examples — the file actually sent to OpenAI
```

**614 is the correct number of training examples.** `train_gpt.jsonl` has no trailing newline, so
`wc -l` returns 613. Count JSON objects, not lines.

### The test split

The 16 worksheets in `test/` were held out from the start. They are the **control group** of the
expert evaluation. We checked that they do not overlap with training in two independent ways:
**zero** shared file names and **zero** shared MD5 hashes.

```bash
cd experimento3-final/handmade_html_dataset/english
comm -12 <(ls train/*.html | xargs -n1 basename | sort -u) \
         <(find test -name '*.html' | xargs -n1 basename | sort -u) | wc -l   # 0
comm -12 <(md5sum train/*.html | awk '{print $1}' | sort -u) \
         <(find test -name '*.html' -exec md5sum {} \; | awk '{print $1}' | sort -u) | wc -l   # 0
```

> ⚠️ **`test/group-addition/` and `test/group-subtraction/` do not describe the worksheet content.**
> The names refer to the **two groups of raters** (eight worksheets each). All sixteen are about
> addition and counting; **none is about subtraction**.

### Language

All 614 training examples have `language: en`. The worksheets shown to the experts were generated
with `language: pt-br`, a parameter value that **never appears in training**. The paper discusses
this as the likely cause of the language errors we observed.

---

## Final model

```
ft:gpt-4.1-2025-04-14:ufcg::CikEQZns
```

Base model `gpt-4.1-2025-04-14`, fine-tuned on the OpenAI platform with:

| Hyperparameter | Value |
|---|---|
| Epochs | **4** |
| Batch size | 20 |
| Learning-rate multiplier | 6 |

You can check the number of epochs in the training curve published in the dissertation. It ends
at **step 123**. With 614 examples in batches of 20, one epoch is ⌈614/20⌉ = 31 steps. Four epochs
give 124 steps; five would give 155.

> ⚠️ The hyperparameter cell in `01-finetuning-gpt-41.ipynb` shows `EPOCHS = 5`, and the last cells
> refer to the GPT-3.5 model from `experimento2`. These are **leftovers from a later test run**. We
> kept them so the historical record stays intact, and the notebook has a note at that exact
> point. The valid configuration is the one in the table above.

---

## Expert evaluation

Six volunteers with mathematics teaching degrees rated 24 worksheets each, using a ten-item
questionnaire on a five-point Likert scale.

```
experimento4-voluntarios/evaluations/<rater>/<operation>/<worksheet_id>/
├── form.csv          10 answers
├── parameters.json   generation parameters (temperature = "N/A" ⇒ textbook worksheet)
└── example.png       screenshot of the worksheet as shown to the rater
```

Raters are identified by pseudonym: **`A1`–`A3`** form Group A and **`B1`–`B3`** form Group B.
Each group rated 24 of the 48 worksheets. The 16 textbook worksheets were split between the two
groups, so textbook worksheets appear in both.

- **48 unique worksheets**: 32 generated (4 operations × 2 temperatures × 4 task types) and 16 from textbooks
- **3 ratings per worksheet** → 144 records → **1,440 answers**, no missing data
- `random.seed(42)` fixed when sampling the evaluated set

---

## Reproduction

### Runs at no cost and without credentials

**`experimento4-voluntarios/evaluation_statistics.ipynb`** reproduces **every statistical table**
from the raw `form.csv` files. Notebook section names are in Portuguese; the English name of each
analysis is on the left:

| Analysis | Notebook section |
|---|---|
| Descriptive statistics | *Estatísticas descritivas* |
| Cronbach's alpha | *Alpha de Cronbach* |
| Inter-rater ICC | *ICC — Concordância entre avaliadores* |
| Q2: Mann-Whitney, textbook vs. model (Holm-corrected) | *Mann-Whitney* |
| Q3: Kruskal-Wallis across operations (Holm-corrected) | *Kruskal-Wallis* |
| Q4: central tendency by temperature | *Impacto da temperatura* |
| Q4: dispersion (Fligner-Killeen, Brown-Forsythe) | *Q4 pela via da DISPERSÃO* |
| Spearman correlation between items (produces the published PNG) | *Correlação entre perguntas* |
| Training set composition | *Distribuição das categorias…* |
| Performance by task type | *Desempenho das atividades geradas por tipo de tarefa* |
| Q5: P7 proportions with Wilson CIs and Fisher tests | *Proporção de avaliações positivas em P7* |

```bash
cd experimento4-voluntarios
jupyter nbconvert --to notebook --execute --inplace evaluation_statistics.ipynb
```

A separate script reads the same raw `form.csv` files and draws the Likert distribution figures:

```bash
cd experimento4-voluntarios
python3 gerar_figuras_dissertacao.py
```

Dependencies: `pip install -r requirements.txt` (at the repository root) installs the versions
the notebooks were last run with. Dependencies of the historical experiments (1 and 2) are
commented out in the same file.

> `matplotlib` must be 3.10.9 or newer. Older versions recurse forever on Python 3.12+ when copying
> `Path` objects, which breaks every plot.

### Does NOT run without credentials, and costs real money

| Notebook | Why |
|---|---|
| `experimento3-final/01-finetuning-gpt-41.ipynb` | **Starts a real fine-tuning job** on OpenAI. The reported training cost about US$95. |
| `experimento3-final/02-generate-dataset-evaluation-persons.ipynb` | Calls the generation API and uses Selenium to render the worksheets. |

Both need `OPENAI_API_KEY` in a `.env` file (not versioned). **Do not run them to check numbers.**
The published results are already saved in the cell outputs.

---

## Licensing and source material

The repository holds different kinds of material under different licenses:

| Content | License |
|---|---|
| Code (notebooks, scripts) | **MIT**, see `LICENSE` |
| Worksheet dataset, generations, and evaluation data | **CC BY-NC-SA 4.0**, see `LICENSE-DADOS` |

The dataset worksheets were **rebuilt in HTML/CSS and reviewed by hand** for this research. Some
variations were drafted with ChatGPT from the extracted worksheets. We used second-grade
mathematics textbooks as reference (Ápis/Ática, Caderno do Futuro/IBEP, Bons Amigos/FTD).
Copyright of the original works remains with their authors and publishers, and no image from them
is reproduced here. See `LICENSE-DADOS` for details.

The evaluation data come from research participants. The study was approved by the Research Ethics
Committee of the Alcides Carneiro University Hospital, UFCG (CAAE 88802224.3.0000.5182). The data
are pseudonymized, and re-identification is prohibited.

## Citation

If you use this repository, please cite the paper:

```bibtex
@inproceedings{santos2027worksheets,
  author    = {Santos, Matheus Lisboa Oliveira dos and Campelo, Cl{\'a}udio Elizio Calazans and Silva, Rute Pereira da and Sousa, Matheus de Oliveira},
  title     = {Beyond Text Generation: Layout-Aware and Explainable Worksheet Generation with Fine-Tuned {LLMs}},
  booktitle = {Proceedings of the 42nd ACM/SIGAPP Symposium on Applied Computing (SAC '27)},
  year      = {2027},
  address   = {Gwangju, Republic of Korea},
  publisher = {ACM},
  doi       = {10.1145/3863959.3873284}
}
```

The repository also accompanies the master's dissertation in Computer Science at the Federal
University of Campina Grande. The dissertation gives the full description of the method, research
questions, and limitations.
