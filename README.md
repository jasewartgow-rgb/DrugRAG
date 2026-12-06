# DrugRAG: Cited Answers About Medicines

**AI 301: Natural Language Processing and Conversational AI · Fall 2026 · University of Tennessee, Knoxville**
Group 8 · Track 1: Search and RAG
Gracie Burke (Data, Test Set and Evaluation Lead) · Jase Wartgow (Generation Lead) · Jack Wolf (Retrieval Lead)

DrugRAG answers questions about what a medicine is used for and which side effects it lists, using only real
drug listings, and cites the listings each answer came from. It is built for pharmacy students and caregivers
who would otherwise read dozens of listings by hand.

**Project question:** Can we answer questions about medicine uses and side effects correctly, citing the
listings, using retrieval-augmented generation (RAG) on 11,498 drug listings?

**Answer: partly.** Semantic search found the right listing in the top 5 for 14 of 16 answerable test
questions (87.5%), against 10 of 16 (62.5%) for keyword search. Our first RAG system was correct on 8 of 19
questions but cited the right listing on only 2. Adding two worked example answers to the prompt raised that to
**12 of 19 (63%) correct and cited**, with all 3 unanswerable questions refused. That beats the baseline (Qwen
with no retrieval: 8 of 19 correct, no citations), but stays below our 70% goal.

> DrugRAG is a class project. It is **not medical advice**. Ask a doctor or pharmacist.

---

## Run it

1. Open `AI301_DURAG_Final.ipynb` in Google Colab (**File > Upload notebook**).
2. **Runtime > Change runtime type > T4 GPU**.
3. **Runtime > Run all**. The full run takes about 30 minutes on a free T4.

No Kaggle key is needed: the dataset is public and downloads in Part 2. If the download fails, the cell asks
you to upload `data/drug_dataset_raw.csv` from this repository instead.

Run locally with `pip install -r requirements.txt` (a GPU is strongly recommended for Parts 8 to 16).

## What is in this repository

| Path | What it is |
|---|---|
| `AI301_DURAG_Final.ipynb` | All code, with outputs: data, test set, baselines, RAG system, evaluation, improvements |
| `requirements.txt` | Exact library versions from our run |
| `data/drug_dataset_raw.csv` | The Kaggle dataset as downloaded (11,825 rows) |
| `data/drug_listings_clean.csv` | After removing blank and duplicate listings (11,498 medicines), with our listing IDs (`D00001`...) |
| `data/test_items.csv` | The 20 test questions, their answers and gold listing IDs |
| `results/answers.csv` | Every answer from Qwen alone, RAG top 3 and RAG top 5, with its scores |
| `results/answers_improved.csv` | Every answer from the improved versions (Part 16) |
| `results/*.csv` | Results tables: main results, top 3 vs top 5, search comparison, improvements |
| `figures/` | Result charts and the demo screenshots |
| `index/` | The saved FAISS index (`drug_gte_small.faiss`) and the listing IDs in index order (`doc_ids.json`) |
| `docs/` | Final slides (`DrugRAG_Final_Slides.pptx`) and the technical brief (`.docx` and `.pdf`) |

## Notebook map

| Part | What it does |
|---|---|
| 0 | Progress note and pitch feedback |
| 1 to 3 | Setup, data loading and cleaning, one LangChain Document per medicine |
| 4 | The 20 test items and answer key |
| 5 | Baseline 1: BM25 keyword search, scored with hit rate and recall |
| 6 to 7 | gte-small embeddings in a FAISS index, compared with BM25 |
| 8 to 10 | Qwen2.5-1.5B-Instruct, the grounded RAG chain, Baseline 2 (Qwen with no listings), all 20 items run |
| 11 to 12 | Scoring, results, top 3 vs top 5, failures |
| 13 | Gradio demo (optional) |
| 14 | Fills the slide deck with our numbers |
| 15 | Hybrid search: BM25 + semantic, merged with reciprocal rank fusion |
| 16 | Improving the answers: looser citation check, example answer in the prompt, Qwen2.5-3B, reranker |
| 17 | Packages every output for this repository |

## Data

- **Source:** [Drug Dataset: Uses, Side Effects and User Reviews](https://www.kaggle.com/datasets/aadyasingh55/drug-dataset) by aadyasingh55 on Kaggle
- **License:** Apache 2.0, which allows redistribution with credit. The copies in `data/` are shared under the same license.
- **One record:** one medicine, with its name, composition, uses, side effects, manufacturer and review percentages. We use the first four.
- **Limits:** the collection method is not stated; the listings appear to cover mostly brands sold in India; there are no doses, prices, interactions or pregnancy information. No personal or patient data.

## Test set

20 questions written before we built the system (`data/test_items.csv`):

- 10 about one medicine ("What is Augmentin 625 Duo Tablet used for?"); the gold ID is that medicine's listing
- 7 asking which medicines match a rule ("Which medicines can I take for heartburn?"); the gold IDs are every matching listing
- 3 our data cannot answer (dose, price, pregnancy); the correct answer is "The listings do not answer this."

19 were scored: Q10's medicine (Shelcal 500) is not in the data. Q03's medicine (Dolo 650) is not in the data
either; the answer-key code fell back to a similar name, an error we discuss in the technical brief (Section 4.2).

## How it works

1. **Once:** each listing becomes one LangChain `Document` (no chunking; every listing fits gte-small's 512-token limit). gte-small turns each into a 384-number vector, stored in a FAISS `IndexFlatIP` (cosine similarity).
2. **Per question:** gte-small embeds the question, FAISS returns the 5 closest listings, and the listings are numbered `[1]` to `[5]` in a grounded prompt.
3. Qwen2.5-1.5B-Instruct answers only from those listings, cites them by number, or replies "The listings do not answer this."
   The final prompt includes two worked examples about a made-up medicine: one cited answer and one refusal.

Prompts are in the notebook (Parts 9 and 16) and in the technical brief's appendix.

## Results

**Search** (right listing in the top 5, 16 answerable questions)

| Search | Hit rate at 5 |
|---|---|
| BM25 keyword search (baseline) | 10 of 16 (62.5%) |
| gte-small + FAISS | 14 of 16 (87.5%) |
| Hybrid: BM25 + semantic, reciprocal rank fusion | 14 of 16 (87.5%) |
| Hybrid + cross-encoder reranker | 14 of 16 (87.5%) |

**Answers** (19 scored questions)

| Version | Correct | Correct and cites the right listing | Refused when it should (of 3) |
|---|---|---|---|
| Qwen2.5-1.5B, no retrieval (baseline) | 8 (42%) | N/A | 3 |
| RAG, top 3 listings | 7 (37%) | 2 (11%) | 2 |
| RAG, top 5 listings (presented) | 8 (42%) | 2 (11%) | 2 |
| RAG with hybrid search | 10 (53%) | 3 (16%) | |
| **Final: top 5 + worked examples in the prompt** | **14 (74%)** | **12 (63%)** | **3** |
| Final prompt + Qwen2.5-3B | 11 (58%) | 10 (53%) | 3 |
| Final prompt + Qwen 3B + hybrid search and reranker | 11 (58%) | 10 (53%) | 3 |

![Results for every version](figures/improvements.png)

Answers were scored by code (notebook Parts 11 and 16): see the technical brief, Section 4.1, for the rules.
We chose the final prompt after seeing results on these same questions, so its score is likely optimistic for
new questions.

## Limitations

- Without the worked examples, the model rarely cited listings and invented a child's dose for amoxicillin.
- Even the final system is correct and cited on only 3 of 9 one-medicine questions.
- "Which medicines" questions have hundreds of correct listings; 5 listings can only give a partial list.
- 19 scored questions is small (each moves a score by about 5 points), and our answer key has at least one error (Q03).
- The data's collection method is unknown, and it appears to cover mostly brands sold in India.

## Team

| Member | Role | Built |
|---|---|---|
| Gracie Burke | Data, Test Set and Evaluation Lead | Data cleaning, the test set and answer key, answer scoring and results |
| Jase Wartgow | Generation Lead | Grounded prompt, Qwen setup, the LangChain RAG chain and citations, the improvements (Parts 15 to 17), final slides |
| Jack Wolf | Retrieval Lead | BM25 baseline, gte-small embeddings and FAISS index, top 3 vs top 5 test |

## References

- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. NeurIPS 33.
- Robertson, S., and Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond.
- Johnson, J., Douze, M., and Jégou, H. (2019). Billion-scale similarity search with GPUs. IEEE Transactions on Big Data.
- Li, Z., et al. (2023). Towards general text embeddings with multi-stage contrastive learning. arXiv:2308.03281.
- Qwen Team (2024). Qwen2.5 technical report. arXiv:2412.15115.
- Alammar, J., and Grootendorst, M. (2024). *Hands-On Large Language Models*. O'Reilly Media.
- Model cards: [gte-small](https://huggingface.co/thenlper/gte-small), [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct), [ms-marco-MiniLM-L-6-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2)
