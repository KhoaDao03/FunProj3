# Project Planning: r/stocks Community Post Classifier

## 1. Community

I chose **r/stocks** as my community for this project. It's a large, active subreddit where users post about individual stocks, earnings reports, macroeconomic news, valuation analysis, investing strategies, and portfolio decisions. The community is a strong fit for a classification task because the discourse naturally falls into distinct types: some posts are grounded in specific financial data and evidence-based reasoning, some are direct reactions to recent market events, some are confident predictions or emotional takes without much support, and others are questions where the author is genuinely asking the community for guidance. That variety makes the classification task meaningful and non-trivial. The posts are also text-heavy, which gives a classifier enough signal to work with. Unlike communities built around memes or image content, r/stocks posts usually have enough prose to reflect the author's intent and reasoning style.

---

## 2. Labels

Each post receives exactly one label. The label should reflect the **main purpose** of the post, not a secondary element. A post that makes an argument but ends with a casual "what do you think?" is still classified by its argument type. A post that asks for advice but includes one supporting data point is still primarily advice-seeking. This mutual exclusivity is enforced at the level of intent.

### fundamental_analysis

A post is labeled **fundamental_analysis** when it makes a structured argument about a stock, company, or sector using specific evidence such as earnings, revenue growth, valuation ratios, margins, debt, guidance, cash flow, or industry comparison.

**Example posts:**
- "Microsoft looks fairly valued at its current price because revenue grew 17% year over year, Azure growth stayed above 25%, and operating margins remain strong compared to other mega-cap tech companies."
- "I am bullish on Costco long term because its membership renewal rate is above 90%, same-store sales are still growing, and the company has pricing power even during weaker consumer periods."

---

### market_news_reaction

A post is labeled **market_news_reaction** when it responds to a specific recent event such as an earnings release, Fed decision, inflation data, analyst rating change, product announcement, lawsuit, or sudden price movement, and the reaction or interpretation of that event is the core of the post.

**Example posts:**
- "Nvidia dropped after earnings even though revenue beat expectations. I think investors were expecting an even bigger guidance raise, so the selloff may be more about expectations than actual weakness."
- "Bank stocks are moving today after the Fed suggested rates could stay higher for longer. This could help net interest income, but it may also increase pressure on borrowers."

---

### speculative_hot_take

A post is labeled **speculative_hot_take** when it makes a bold prediction, emotional claim, or confident opinion about a stock or market direction without enough specific evidence to support the claim. The language is often strong or absolute, and the reasoning, if present, is too thin or vague to carry the conclusion.

**Example posts:**
- "Palantir is going to be the next Nvidia. Anyone selling now will regret it in five years."
- "The market is completely rigged. Retail investors have no chance, and every dip is just manipulation."

---

### advice_seeking

A post is labeled **advice_seeking** when the main purpose is to ask other users for investment opinions, portfolio feedback, stock recommendations, or help deciding whether to buy, sell, hold, or allocate money. The author is looking for input, not delivering an argument.

**Example posts:**
- "I am 23 and just started investing. Should I put most of my money into VOO, or should I also buy individual stocks like Apple and Microsoft?"
- "I bought Tesla at $260 and I am down 20%. Should I average down, hold, or cut my losses?"

---

## 3. Hard Edge Cases

### Edge Case 1: fundamental_analysis vs. speculative_hot_take

The hardest boundary in this project is between posts that use a small amount of evidence to dress up a bold opinion, and posts that genuinely build a structured argument. Consider this example:

> "Tesla is overvalued. Its P/E ratio is way too high, competition is increasing, and the stock will probably crash soon."

This post mentions a valuation metric and competitive pressure, which could qualify it as fundamental_analysis. But the claim ("the stock will probably crash soon") is broad, emotionally framed, and the evidence cited is not specific enough to support such a strong conclusion on its own.

**Decision rule:** If the evidence would still support the core claim after removing the emotional wording (words like "crash," "moon," "garbage," "trash," or "overhyped"), I label it **fundamental_analysis**. If the evidence is too vague, too thin, or only seems included to give the bold opinion a veneer of credibility, I label it **speculative_hot_take**. The test is whether the argument stands on its own without the emotional framing, not whether any numbers were mentioned.

---

### Edge Case 2: advice_seeking vs. fundamental_analysis or speculative_hot_take

Some posts combine a position with a question at the end. For example:

> "I think Google is undervalued compared to the rest of big tech. What do you all think?"

This could be fundamental_analysis if the poster is making an argument and only casually inviting discussion. It could be advice_seeking if the author is genuinely unsure and wants the community's judgment.

**Decision rule:** If the post primarily argues a position and the question at the end is rhetorical or inviting agreement, I label it by the type of argument (fundamental_analysis or speculative_hot_take). If the post is mainly asking whether an action or belief is correct and the author is genuinely undecided, I label it **advice_seeking**. The diagnostic question I ask myself is: *Is this person delivering a view, or looking for one?*

---

## 4. Data Collection Plan

I will collect public text posts from r/stocks using the Reddit API (via PRAW) or manual browsing. I will only collect posts that have enough text to reflect the author's intent — I will skip posts that are only a title with no body, posts that consist mainly of image links, meme posts, or posts where the text is just a pasted article with no commentary.

My target is at least **200 labeled examples total**, aiming for roughly **50 examples per label**. If I find that one label is underrepresented during collection, I will search more deliberately for threads where that type of post tends to concentrate:

- **market_news_reaction:** I will look at earnings announcement threads, CPI/inflation data threads, and Fed meeting discussion threads, where reaction posts are dense.
- **advice_seeking:** I will search for posts using terms like "should I buy," "should I sell," "hold or sell," "portfolio advice," or "new investor." The weekly "What are your moves" or "Advice" megathreads are also a good source.
- **fundamental_analysis:** I will look for longer-form posts that are labeled as "DD" (due diligence) or "Analysis" by the author, or posts with high-effort flair if the subreddit uses it. These are more likely to contain specific metrics and structured reasoning.
- **speculative_hot_take:** I will look for short posts in volatile ticker threads or "unpopular opinion" style threads, where emotional predictions are more common.

I will store each example with the post text, my assigned label, and a short note if the classification required a judgment call.

---

## 5. Evaluation Metrics

Accuracy alone is not enough for this task, for two reasons. First, if the dataset is even slightly imbalanced toward one label, a model could achieve decent overall accuracy by over-predicting that label while completely failing on others. Second, some label boundaries are genuinely harder than others, and overall accuracy hides which specific distinctions the model struggles with.

I will use the following metrics:

- **Overall accuracy:** The percentage of examples the model labels correctly. This gives a quick baseline.
- **Per-class accuracy (per-label recall):** For each of the four labels, what fraction of true positives did the model catch? This shows whether the model is failing on a specific label even if it looks fine overall. If the model gets fundamental_analysis right 90% of the time but only catches 40% of speculative_hot_take examples, that matters.
- **Confusion matrix:** A full confusion matrix will show which pairs of labels are being confused most often. For example, I expect the model will most often confuse fundamental_analysis with speculative_hot_take, and I want to see that clearly so I can investigate why.
- **Macro-average accuracy / macro-F1:** Since my target is approximately 50 examples per label, class balance should be reasonable. But if there is any imbalance, macro-averaging treats all four classes equally, which better reflects how well the classifier handles the full label space rather than just the majority class.

Together, these metrics give me a complete picture of where the model works well, where it struggles, and which label boundaries need more attention.

---

## 6. Definition of Success

I consider the classifier successful if it meets all of the following criteria:

- **Overall accuracy of at least 75%** on the held-out evaluation set.
- **Per-class accuracy of at least 65% for every label.** A classifier that gets 90% overall but completely fails on speculative_hot_take (say, 30% recall) is not useful. Every label needs to be reasonably covered.
- **No label pair accounts for more than 40% of all errors.** If one specific confusion (for example, speculative_hot_take being labeled as fundamental_analysis) dominates the error distribution, that suggests a systematic failure that should be addressed before deployment.

These thresholds are specific enough that I can make a clear pass/fail judgment after evaluation without rationalizing an ambiguous result.

For a real community tool — something that would actually be deployed to categorize posts on r/stocks — I would want to see **80–85% overall accuracy** with similarly strong per-class performance, plus a manual review layer for borderline or low-confidence predictions before any label is shown to users. The thresholds I set above are appropriate for a course project and a first working prototype, not for a production system.

---

## 7. AI Tool Plan

### Label Stress-Testing

Before I begin annotation, I will use an AI tool (such as Claude or GPT-4) to generate 5–10 borderline r/stocks-style posts that sit on the boundary between my label pairs. I will specifically ask for posts that mix elements of fundamental_analysis and speculative_hot_take, and posts that mix advice_seeking with a clear opinion. I will then try to classify each generated post using my definitions as written. If I cannot classify them cleanly or confidently, I will treat that as a signal that my definitions need refinement, and I will revise them before I start labeling real posts. This step happens before any data collection.

### Annotation Assistance

I may use an LLM to pre-label some examples as a first pass, which can speed up the annotation process for a 200-example dataset. However, I will manually review every single label myself before it goes into the final dataset. I will keep a column in my spreadsheet or notebook to track whether a given example was AI-pre-labeled or labeled by me directly from scratch. This lets me disclose the AI assistance accurately and also lets me check later whether AI-assisted labels had different error rates than my own.

If I decide that manual labeling gives me better control and a cleaner understanding of my own label boundaries — especially given how subtle some of the edge cases are — I will skip AI pre-labeling entirely and note that decision here. In that case, the tradeoff is slower annotation but a dataset I understand more deeply and can defend more confidently.

### Failure Analysis

After evaluation, I will take the set of wrong predictions and provide them to an AI tool along with my label definitions. I will ask it to identify any patterns in the errors — for example, whether most mistakes involve posts with a specific structural pattern, a type of language, or a specific topic (like macro predictions vs. individual stock analysis). I will then verify those patterns myself by re-reading the misclassified posts and comparing them against my definitions. The AI analysis is a starting point for identifying patterns, not a conclusion. If the AI suggests a pattern that does not hold up when I check the posts myself, I will discard it.
