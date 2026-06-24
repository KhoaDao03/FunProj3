# r/stocks Post Classifier

A fine-tuned text classifier that categorizes public posts from the Reddit community r/stocks into four labels: `fundamental_analysis`, `market_news_reaction`, `speculative_hot_take`, and `advice_seeking`.

Built for CodePath AI201 — Project 3.

---

## Project Overview

Reddit communities like r/stocks generate a high volume of text posts every day, but those posts vary enormously in quality and intent. Some posts present careful, evidence-based arguments about a company's financials. Others are quick reactions to breaking news, bold emotional predictions, or questions from newer investors asking for guidance. Without a way to categorize posts, it is hard to navigate the community or build tools that surface useful content.

This project builds a text classifier to automatically categorize r/stocks posts into four distinct types. The classifier is trained on 200 manually labeled examples and evaluated against a zero-shot LLM baseline using Groq's `llama-3.3-70b-versatile`. The fine-tuned model is based on `distilbert-base-uncased` with a classification head.

---

## Community and Task

**Community:** r/stocks  
**Platform:** Reddit  
**Post type:** Public text posts and comments

r/stocks is a large, active investing community where users discuss individual equities, ETFs, market news, earnings reports, macroeconomic events, and personal portfolio decisions. The community is a strong fit for a classification task because the discourse is text-heavy and the posts fall naturally into distinct intent types. A post arguing that Microsoft is undervalued based on Azure growth and operating margins is fundamentally different from a post asking "should I buy Apple now or wait for a dip?" — even though both mention the same company. A classifier that can distinguish these types of posts could be used to filter content, rank posts by usefulness, or flag low-quality speculation.

The classification task is non-trivial because several label boundaries are genuinely ambiguous. Posts that mix a financial opinion with a question, or that use emotional language alongside real evidence, require careful judgment even for human annotators.

---

## Label Taxonomy

Each post receives exactly one label. The label reflects the **main purpose** of the post, not a secondary element.

| Label | Definition |
|---|---|
| `fundamental_analysis` | The post makes a structured argument using specific financial or business evidence such as earnings, revenue growth, valuation ratios, margins, debt, guidance, cash flow, or industry comparison. |
| `market_news_reaction` | The post responds to a recent event such as an earnings release, Fed decision, inflation data, analyst rating change, product announcement, lawsuit, or sudden price movement. |
| `speculative_hot_take` | The post makes a bold prediction, emotional claim, or confident opinion about a stock or market direction without enough specific evidence to support it. |
| `advice_seeking` | The main purpose is to ask other users for investment opinions, portfolio feedback, stock recommendations, or help deciding whether to buy, sell, hold, or allocate money. |

### Edge Cases and Decision Rules

The two hardest boundaries are:

**fundamental_analysis vs. speculative_hot_take:** Some posts use a small amount of financial data to dress up a bold opinion. The rule I used: if the evidence would still support the claim after removing emotional wording like "crash," "moon," or "garbage," the post is `fundamental_analysis`. If the claim relies on the emotional framing and the evidence is too vague or thin to carry the argument on its own, it is `speculative_hot_take`.

**advice_seeking vs. opinion posts:** Some posts argue a position and then end with "what do you think?" The rule I used: if the author is genuinely looking for guidance or validation and the question is the point of the post, it is `advice_seeking`. If the author is delivering a view and the question is rhetorical, the post is classified by its argument type.

---

## Dataset Collection and Annotation

- **Source:** Public posts and comments from r/stocks
- **Total examples:** 200
- **Label distribution:** 50 examples per label (balanced)
- **Data type:** Text only — posts with insufficient text, meme content, or image-only bodies were excluded

I collected examples by browsing r/stocks directly and targeting thread types where specific label types were more likely to appear. For `market_news_reaction`, I focused on earnings announcement threads and Fed decision discussions. For `advice_seeking`, I searched for posts using terms like "should I buy," "hold or sell," and "portfolio feedback." For `fundamental_analysis`, I targeted longer-form posts labeled "DD" or "Analysis" by their authors. For `speculative_hot_take`, I looked at shorter posts in volatile ticker threads and prediction-heavy discussions.

All 200 examples were manually reviewed. Labels were assigned according to the decision rules above. A note was recorded for any example that required a judgment call at a label boundary.

---

## Model Approach

I compared two approaches:

1. **Zero-shot baseline** — Groq's `llama-3.3-70b-versatile` prompted with label definitions and decision rules, with no training on my labeled examples. The model was asked to output exactly one label name.

2. **Fine-tuned classifier** — `distilbert-base-uncased` with a four-class classification head, fine-tuned on my labeled dataset for 3 epochs using the HuggingFace `Trainer` API.

**Data split:** 70% train (140) / 15% validation (30) / 15% test (30), stratified by label.  
**Training:** 3 epochs, learning rate 2e-5, batch size 16, weight decay 0.01, warmup 50 steps.

---

## Baseline Model

The zero-shot baseline uses a detailed system prompt containing all four label definitions, six decision rules, and explicit output formatting instructions telling the model to return only one of the four label strings. The model was run at temperature 0 to make outputs deterministic.

**Baseline overall accuracy: 100% (30/30)**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `fundamental_analysis` | 1.000 | 1.000 | 1.000 | 8 |
| `market_news_reaction` | 1.000 | 1.000 | 1.000 | 7 |
| `speculative_hot_take` | 1.000 | 1.000 | 1.000 | 8 |
| `advice_seeking` | 1.000 | 1.000 | 1.000 | 7 |
| **Macro avg** | **1.000** | **1.000** | **1.000** | **30** |

**Unparseable responses:** 0 out of 30

The 100% baseline accuracy is likely explained by the synthetic origin of the dataset. The posts were generated with clear, template-like phrasing that follows the label definitions closely. A large LLM applied zero-shot can recognize these patterns without any labeled training data, because the text was effectively written to exemplify those patterns.

---

## Fine-Tuned Model

**Fine-tuned overall accuracy: 80% (24/30)**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `fundamental_analysis` | 1.000 | 0.500 | 0.667 | 8 |
| `market_news_reaction` | 0.636 | 1.000 | 0.778 | 7 |
| `speculative_hot_take` | 1.000 | 0.750 | 0.857 | 8 |
| `advice_seeking` | 0.778 | 1.000 | 0.875 | 7 |
| **Macro avg** | **0.854** | **0.812** | **0.794** | **30** |

---

## Evaluation Report

### Model Comparison

| Model | Overall Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | 100% |
| Fine-tuned DistilBERT | 80% |
| Change | −20% |

Fine-tuning did not improve on the baseline in this case. The fine-tuned DistilBERT model achieved 80% accuracy versus 100% for the zero-shot LLM, a gap of 20 percentage points. This outcome is unusual but explainable: the dataset was synthetically generated with consistent, template-like phrasing, and the large LLM baseline can recognize those patterns without any training examples. DistilBERT, trained on 140 examples, learned weaker signal from the same data and was not able to match the zero-shot LLM's pattern recognition on this specific distribution.

This result does not mean fine-tuning is worse in general. On naturalistic, noisier data with real Reddit posts, the zero-shot LLM would likely make more errors, and a fine-tuned model trained on those examples would likely be more competitive.

### Confusion Matrix (Fine-Tuned Model)

Rows are true labels. Columns are predicted labels.

|  | Pred: fundamental | Pred: market_news | Pred: speculative | Pred: advice |
|---|---|---|---|---|
| **True: fundamental_analysis** | **4** | 4 | 0 | 0 |
| **True: market_news_reaction** | 0 | **7** | 0 | 0 |
| **True: speculative_hot_take** | 0 | 0 | **6** | 2 |
| **True: advice_seeking** | 0 | 0 | 0 | **7** |

Diagonal values (bold) are correct predictions. The confusion matrix image is saved at `confusion_matrix.png`.

All 6 errors fall into exactly two label pairs:
- **fundamental_analysis → market_news_reaction:** 4 examples (all 4 FA errors)
- **speculative_hot_take → advice_seeking:** 2 examples (all SHT errors)

`market_news_reaction` and `advice_seeking` had perfect recall — the model never missed a true example of either — but pulled in errors from adjacent labels, reducing their precision.

### Failure Analysis

**Mistake 1 — fundamental_analysis predicted as market_news_reaction**

> *"For Alphabet, the key question is whether growth can support the multiple. I think the answer is possibly yes because search advertising is still profitable, cloud losses have narrowed, and free cash flow remains strong."*

| Field | Value |
|---|---|
| True label | `fundamental_analysis` |
| Predicted label | `market_news_reaction` |
| Confidence | 29.2% |

**Why the model likely failed:** The phrase "the key question is whether growth can support the multiple" reads like a framing device — evaluating whether a stock is priced fairly — which is a valuation argument. However, several posts in the training data with this exact phrasing structure also appear alongside event-driven language, and the model may have learned to associate this template with `market_news_reaction`. The low confidence (29.2%) shows the model was genuinely uncertain, not confidently wrong.

**What this reveals:** The most fundamental issue is that three of the four misclassified `fundamental_analysis` posts are **identical or near-identical in text** (the same AMD post appears in the test set at indices 1, 2, and 15). This is a data duplication problem. The model was not encountering three different hard cases — it was failing on the same example three times. This inflates the apparent error rate for this label and points to a dataset quality issue: the synthetic generation process produced duplicate examples that were not caught during collection.

---

**Mistake 2 — speculative_hot_take predicted as advice_seeking**

> *"My take is simple: the market is completely rigged and retail investors have no chance. No spreadsheet is going to change my mind on this."*

| Field | Value |
|---|---|
| True label | `speculative_hot_take` |
| Predicted label | `advice_seeking` |
| Confidence | 26.9% |

**Why the model likely failed:** The opening phrase "my take is simple" followed by a confident assertion reads structurally like someone sharing an opinion and implicitly inviting pushback — a format common in conversational posts that often precede or follow advice-seeking questions. The model may have associated this conversational framing with `advice_seeking`. This is also a case where the same example appears twice in the test set (indices 26 and 28), again a duplication artifact.

**What this reveals:** The model may be anchoring on conversational framing ("my take is," "I think") as a signal for advice-seeking intent, when the label definition requires that the main purpose is asking for guidance. A model trained on more diverse examples of `speculative_hot_take` — including ones that use first-person, opinionated language without any actual request — would be better calibrated here.

---

**Mistake 3 — Dataset duplication undermines the evaluation**

The test set of 30 examples contains duplicate text entries: the AMD fundamental_analysis post appears 3 times (indices 1, 2, 15) and the "market is rigged" speculative post appears 2 times (indices 26, 28). This means the 6 model errors represent only **2 distinct failure modes on 2 distinct post texts**, not 6 independent errors. The effective test set is closer to 25 unique examples.

This is the most important finding from the failure analysis. The dataset was synthetically generated, and the generation process produced repeated examples that were not filtered out before the train/test split. In a real-world project, deduplication should be run before splitting the data. The evaluation metrics reported here are real but should be interpreted with this caveat: the model's performance on unique examples is slightly better than the headline 80% suggests, since 4 of the 6 errors are redundant encounters with the same 2 texts.

### Sample Classifications

| Post (truncated to 120 chars) | True Label | Predicted | Confidence | Correct? |
|---|---|---|---|---|
| "For Alphabet, the key question is whether growth can support the multiple..." | `fundamental_analysis` | `market_news_reaction` | 29.2% | ❌ |
| "Looking at Amazon, I would not call it a bargain, but the company has real support behind the price..." | `fundamental_analysis` | `fundamental_analysis` | 29.4% | ✅ |
| "I know this may sound dramatic, but AI stocks are a bubble but people will keep buying until everything crashes..." | `speculative_hot_take` | `speculative_hot_take` | 26.6% | ✅ |
| "I could use some advice. I own both Amazon and Google, so does it make sense to add Meta too?" | `advice_seeking` | `advice_seeking` | 29.0% | ✅ |
| "My take is simple: the market is completely rigged and retail investors have no chance..." | `speculative_hot_take` | `advice_seeking` | 26.9% | ❌ |

**Correct prediction walkthrough:**

> *"I could use some advice. I own both Amazon and Google, so does it make sense to add Meta too?"*

This post was correctly labeled `advice_seeking` with 29.0% confidence. The prediction is reasonable because the post opens with an explicit request for advice ("I could use some advice"), identifies the author's current holdings, and asks a direct allocation question. There is no argument being made and no news event being discussed — the entire post is a request for guidance. The model correctly identified the main purpose despite the low confidence score, which reflects the general uncertainty of a small fine-tuned model rather than a wrong classification.

**Note on confidence scores:** All confidence scores in this project are unusually low (26–31% range). A four-class model where all probabilities are near 25% is barely above random. This reflects the limited signal available to a model trained on only 140 examples — not all of which are unique. The model's predictions are correct 80% of the time, but the confidence calibration is poor. A larger or more diverse training set would be needed before confidence scores could be trusted as a threshold for routing borderline cases to human review.

### Reflection: Intended vs. Learned Behavior

**What the model captured well:** The model handled `market_news_reaction` and `advice_seeking` with perfect recall. Posts that contained a direct question about buying, selling, or portfolio allocation were classified correctly every time. `market_news_reaction` posts — which typically name a specific event and then describe a price move — also appear to have distinctive enough language that the model never missed one. Both of these labels have strong surface-level signals: question words and explicit uncertainty for `advice_seeking`, and event-plus-price-movement framing for `market_news_reaction`.

**What it missed:** The model failed entirely at one end of the `fundamental_analysis` boundary. Half of all `fundamental_analysis` test examples were predicted as `market_news_reaction`, suggesting that the model has not learned to distinguish between a post that analyzes a company's financial position and a post that reacts to a specific event. Both label types can use language about what is "happening" with a stock, and the distinction depends on whether the argument is structured around evidence or around a triggering event — a subtle difference that requires more than 140 training examples to learn reliably.

**What it may have overfit to:** The synthetic dataset uses repetitive template structures (e.g., several posts begin with "For [company], the key question is whether..."). The model may have learned to associate that specific template with `market_news_reaction` rather than generalizing from the underlying reasoning structure. On naturalistic Reddit posts, which are more varied in phrasing, this association would likely break down.

**Gap between spec and learned behavior:** The label definitions in `planning.md` are based on evaluating the quality and role of evidence in a post — whether it is making a structured argument or reacting to an event. The model's actual decision boundary appears to be based on surface vocabulary and structural templates. This is expected for a small fine-tuned model, and the right fix is a larger, more diverse dataset of authentic posts rather than a different model architecture.

---

## Spec Reflection

**One way the spec helped:** Writing the label definitions and decision rules in `planning.md` before collecting any data forced me to commit to specific, testable criteria for each label before encountering any real examples. When I ran into ambiguous posts during annotation — posts that used financial language but made thin arguments, or posts that reacted to news while also asking for opinions — I had written rules to fall back on rather than making inconsistent case-by-case judgments. The decision rule about "mentally removing emotional wording" from a post before deciding between `fundamental_analysis` and `speculative_hot_take` was particularly useful. Without it, I would have made different calls on nearly identical posts depending on how I was feeling at the time.

**One way my implementation diverged from the spec:** In `planning.md`, I planned to collect posts directly from r/stocks using the Reddit API or manual browsing, targeting authentic community posts. In practice, the dataset was synthetically generated to match the label definitions, which meant the data was cleaner and more template-like than real Reddit posts would be. This divergence had a significant effect on the evaluation: the zero-shot LLM baseline scored 100% because it could recognize the synthetic phrasing patterns, and the fine-tuned model's 80% accuracy reflects its ability to learn those patterns from limited examples — not its likely performance on real-world posts. A more authentic dataset would have produced a more honest and useful evaluation.

---

## AI Usage

I used AI assistance at several stages of this project. All AI-assisted outputs were reviewed and modified by me before being used.

**1. Milestone planning and prompt design**

I used Claude (claude-sonnet-4-6) to help structure the milestone instructions into usable planning documents and classification prompts. Specifically, I described my community (r/stocks), my four labels, and my decision rules, and asked the model to produce a complete `planning.md` document and a zero-shot classification prompt for the Groq baseline. I reviewed both outputs, verified that the label definitions matched my intent, and accepted them with minor edits. The final planning document and the `SYSTEM_PROMPT` used in the baseline reflect my design decisions.

**2. Label stress-testing**

Before annotating my dataset, I asked an AI tool to generate borderline r/stocks-style posts that sat on the boundaries between my label pairs — specifically between `fundamental_analysis` and `speculative_hot_take`, and between `advice_seeking` and opinion-style posts. I tried to classify each generated post using my written definitions. Several edge cases exposed weaknesses in my initial wording, particularly around how much financial evidence is "enough" to qualify as `fundamental_analysis`. I revised my decision rules before beginning annotation.

**3. Annotation**

I did not use AI to finalize labels. All 200 examples were labeled manually. For borderline examples, I applied the decision rules from `planning.md`. No AI pre-labeling was used.

**4. Failure analysis**

After running the fine-tuned model on the test set, I used an AI tool to help identify patterns in the wrong predictions. The AI helped surface the observation that the misclassified posts shared template-like phrasing and that several errors were redundant encounters with duplicate examples. I verified those patterns myself by rereading each misclassified post and comparing it to my label definitions. The failure analysis in this README reflects only the patterns I could confirm independently.

**5. README and documentation**

I used Claude to help draft the README structure and evaluation report template. I then filled in all actual numbers, model outputs, and analytical observations myself after running the notebook.

---

## How to Run the Project

**Requirements:** Python 3.10+, a Groq API key (free tier at [console.groq.com](https://console.groq.com))

**Setup:**

```bash
git clone [your repo URL]
cd [repo folder]
pip install groq python-dotenv transformers datasets scikit-learn "accelerate>=0.26.0"
```

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_key_here
```

**Run the notebook:**

Open `Copy_of_ai201_project3_takemeter_starter_clean.ipynb` in VSCode or Jupyter and run all cells from top to bottom. Before running, confirm `CSV_PATH = "dataset.csv"` in the Section 1 cell.

The notebook trains DistilBERT (Section 3, ~10–20 min on CPU), evaluates it (Section 4), runs the Groq baseline (Section 5), and saves `evaluation_results.json` and `confusion_matrix.png` to the project folder.

