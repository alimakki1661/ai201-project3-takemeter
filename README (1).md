# TakeMeter: Fine-Tuned Discourse Classifier for r/Valorant

## Community Choice

**Subreddit:** r/Valorant

Valorant's competitive community generates high-volume, varied discourse about agent balance, rank systems, playstyle, and meta strategy. Posts range from frustrated complaints ("this MMR system is broken") to deeply analyzed strategic breakdowns (cooldown calculations, ability mechanics). This variation in discourse quality makes r/Valorant an ideal community for classification — players themselves recognize the difference between thoughtful takes and hot complaints.

---

## Label Taxonomy

### 1. Strategy
**Definition:** Posts that identify and explain specific game mechanics, provide actionable guidance, or break down tactical reasoning. The post names the mechanic at stake and explains why it matters.

**Example 1:**
> "As a plat Gekko main, i feel like the initiator buffs incoming that they teased Gekko will be getting something too should be just minor cooldown changes like with all other initiators, alongside maybe a few changes to his abilities. First off, I think in terms of cooldown adjustments, 15 is the sweet spot for all his abilities..."

**Example 2:**
> "Your assist count seems really low for an initiator like breach. Watch some replays and see how well your duelist/team is actually able to capitalize off of your utility."

---

### 2. Hot Take
**Definition:** Bold, confident claims stated without supporting evidence or with minimal/decorative evidence. The post asserts rather than argues. Emotional language and sweeping statements are typical but not required — what matters is the absence of mechanical reasoning.

**Example 1:**
> "Its fucking terrible. Impossible as a solo player, bad enough playing against people on alt accounts but losing 20-24RR every game even when top of your team...with 14-16 for wins its ridiculous and whoever signed off on it needs firing."

**Example 2:**
> "I know I'm part of the choir of the thousands of people complaining about this but out of all the time I've played this game, I've never seen an MMR system this bad in any game"

---

### 3. Discussion
**Definition:** Speculation about patterns, meta trends, community culture, or systemic issues. The post explores a hypothesis, compares scenarios, or analyzes why something might be true — without claiming to have the final answer. Observational and exploratory, not directive.

**Example 1:**
> "Ive played both CS:GO and Valorant for years...and from my perspective (as a man) it really is just the misogyny that's so prevalent in CS's culture. In my over 2000 hours of CS:GO from years ago, votekicking female players, calling them names, insulting them, yelling over them when trying to do comms, etc... was an extremely common experience."

**Example 2:**
> "I think every game I played this season was somewhere in that range...Win +14 to +18 RR, Lose -20 to -24 RR. And It feels like it is completely disconnected from the own performance and score line."

---

## Data Collection & Annotation

**Source:** r/Valorant — comments from hot/top threads (Gekko balance discussion, MMR complaints, agent balance debate, women in gaming discussion, Odin weapon debate, Veto agent discussion, improvement advice threads)

**Collection method:** Manual copy-paste into CSV from 6 discussion threads

**Total examples:** 200 labeled comments

**Label distribution:**
- Strategy: 44 (22%)
- Hot Take: 25 (12.5%)
- Discussion: 23 (11.5%)

⚠️ **Class imbalance note:** The dataset is heavily skewed toward strategy examples. This imbalance directly affected model performance (see Evaluation section).

**Labeling process:** Each comment was read in full and assigned to exactly one label using the definitions above. Borderline cases were resolved using the following edge case rule:

**Hard Edge Case & Decision Rule:**

Borderline post:
> "Dizzy is wayy too ez to counter. Throw / wind-up is slow and loud, enemies can easily shoot it down specially cuz it's so ez to destroy. And on top of that if they fail to shoot, they get another chance by dodging it. Even if it successfully blinds, the blind effect is way too short."

Could belong to: Hot Take (frustrated tone, dismissive) OR Strategy (breaks down specific mechanics: slow throw, destroyable, short duration, incomplete blind)

**Decision:** If a post identifies and explains specific game mechanics (even in frustrated language), label it Strategy. If it just complains or asserts without mechanical breakdown, label it Hot Take.

**Result:** Labeled as Strategy because the mechanical reasoning is present.

---

## Fine-Tuning Approach

**Base model:** distilbert-base-uncased (HuggingFace)

**Training setup:**
- Framework: PyTorch + HuggingFace Transformers
- Optimizer: AdamW
- Loss function: Cross-entropy
- Device: Google Colab T4 GPU

**Hyperparameters:**
- **Epochs:** 3 (default; small dataset, risk of overfitting at higher counts)
- **Learning rate:** 2e-5 (standard for BERT fine-tuning; conservative to avoid catastrophic forgetting)
- **Batch size:** 16 (fits comfortably on T4 GPU)
- **Warmup steps:** 50
- **Weight decay:** 0.01

**Data split:**
- Train: 140 examples (70%)
- Validation: 30 examples (15%)
- Test: 30 examples (15%)

**Training time:** ~10 minutes on T4 GPU

---

## Baseline Classifier

**Approach:** Zero-shot LLM classification using Groq's llama-3.3-70b-versatile

**Prompt:**
```
You are classifying comments from r/Valorant.
Assign each comment to exactly one of the following categories.

strategy: Posts that identify and explain specific game mechanics, provide actionable guidance, or break down tactical reasoning.
Example: "As a plat Gekko main, i feel like the initiator buffs incoming that they teased Gekko will be getting something too should be just minor cooldown changes like with all other initiators, alongside maybe a few changes to his abilities."

hot_take: Bold, confident claims stated without supporting evidence or with minimal/decorative evidence. The post asserts rather than argues.
Example: "Its fucking terrible. Impossible as a solo player, bad enough playing against people on alt accounts but losing 20-24RR every game"

discussion: Speculation about patterns, meta trends, community culture, or systemic issues. The post explores a hypothesis, compares scenarios, or analyzes why something might be true.
Example: "Ive played both CS:GO and Valorant for years...and from my perspective (as a man) it really is just the misogyny that's so prevalent in CS's culture."

Respond with ONLY the label name (strategy, hot_take, or discussion).
Do not explain your reasoning.
```

**Evaluation:** Baseline was evaluated on the same 30-example test set as the fine-tuned model, with no task-specific training.

---

## Evaluation Report

### Overall Performance

| Model | Accuracy | Test Set Size |
|-------|----------|---------------|
| Zero-shot baseline (Groq) | 63.33% | 30 |
| Fine-tuned DistilBERT | 63.33% | 30 |
| Improvement | 0.0% | — |

### Per-Class Metrics (Fine-Tuned Model)

| Label | Precision | Recall | F1 |
|-------|-----------|--------|-----|
| strategy | 0.81 | 0.85 | 0.83 |
| hot_take | 0.40 | 0.33 | 0.36 |
| discussion | 0.00 | 0.00 | 0.00 |

### Confusion Matrix (Fine-Tuned Model)

|  | Predicted: Strategy | Predicted: Hot Take | Predicted: Discussion |
|---|---|---|---|
| **True: Strategy** | 17 | 3 | 0 |
| **True: Hot Take** | 4 | 2 | 0 |
| **True: Discussion** | 1 | 3 | 0 |

### Analysis

The zero-shot baseline and fine-tuned DistilBERT both achieved 63.33% accuracy, resulting in 0% improvement from fine-tuning. The root cause is **severe class imbalance**: the training data contains far more strategy examples (44) than hot_take (25) or discussion (23) examples. Consequently, the model learned that predicting strategy was the safest default strategy. The small 30-example test set also makes improvement difficult to measure reliably.

Fine-tuning also struggled because these labels overlap significantly. A strongly worded strategy explanation can resemble a hot take (both contain confident language). A short discussion comment may contain an opinion without enough context to distinguish it from hot_take. With only 200 training examples, DistilBERT did not receive enough varied examples to learn these subtle boundaries.

**Key observation:** Strategy achieved 85% recall (17/20 correct), but discussion achieved 0% recall — the model never predicted discussion at all. This indicates that discussion was:
1. Underrepresented in training (23 examples, 11.5%)
2. Insufficiently distinctive in vocabulary compared to the other two classes
3. Forced into either strategy or hot_take by the model's default behavior

### Hardest Label Boundaries

1. **Strategy vs. Hot Take:** Both can contain opinions and causal language ("because," "if"). The model learned to associate any explanatory structure with strategy, even when the "explanation" is vague or anecdotal rather than a developed tactical argument.

2. **Discussion vs. Hot Take:** Short conversational opinions can look like unsupported claims. Discussion lacked distinctive markers in training data.

3. **Discussion vs. Strategy:** Questions and advice can contain enough reasoning to resemble strategy. Without enough discussion examples, the model couldn't learn what sets them apart.

---

### Wrong-Prediction Analysis

**Wrong Prediction #1**

**True:** strategy | **Predicted:** hot_take (confidence: 0.35)

> "Before, I used to play with a low end laptop with 40-50 average fps and as soon as I got a good PC with higher monitor hz (atleast 144), and higher frame rates per second (fps), I immediately went from silver to diamond..."

**Analysis:** This is a strategy post (concrete cause-and-effect: low FPS held them back, better hardware fixed it). But the model predicted hot_take because the confident, assertive opening ("Before I played badly, now I'm much better") triggered the hot_take pattern. The model learned to associate confident first-person claims with unsupported opinions, even when evidence follows. It didn't distinguish between "I claim X" (hot_take) and "I claim X because Y" (strategy).

---

**Wrong Prediction #2**

**True:** hot_take | **Predicted:** strategy (confidence: 0.36)

> "The one thing consistent with these kinda posts is always acting like you are the only person on the planet playing this game."

**Analysis:** This is a hot_take (sweeping generalization without evidence). But the model predicted strategy because it contains reasoning language ("The one thing consistent..."). The model learned that posts with causal or explanatory structure = strategy, without evaluating whether the reasoning is actually valid. Here, the "reasoning" is just restating the opinion, not supporting it with evidence or examples.

---

**Wrong Prediction #3**

**True:** discussion | **Predicted:** strategy (confidence: 0.35)

> "Literally him. He's a diamond player that ONLY plays odin T.T I love him dearly but FUCK I hate the odin wars LMAO"

**Analysis:** This is a discussion post (personal anecdote, emotional reaction to a shared experience). But the model predicted strategy. Discussion was so underrepresented in training (only 23 examples) and lacked distinctive vocabulary that the model never learned it as an independent category. When it encountered conversational, narrative content, it forced it into either strategy or hot_take. This is a representation problem: more discussion examples, especially ones with clear emotional or conversational markers, are needed.

---

### What the Model Learned vs. What I Intended

I intended the model to classify posts according to their discourse structure: whether they provided tactical reasoning (strategy), asserted an unsupported opinion (hot_take), or primarily continued a discussion (discussion). Instead, the model learned surface-level shortcuts:

- **Strategy ≈ "longer text + causal language"** rather than "reasoned tactical argument"
- **Hot Take ≈ "confident/emotional tone"** rather than "unsupported claim"
- **Discussion ≈ not learned** — treated as noise to be sorted into the other two classes

This gap indicates that the dataset's class distribution and label boundaries influenced the model more than intended. The next version should:
1. Contain significantly more discussion and hot_take examples (currently 12.5% and 11.5% respectively)
2. Include deliberately difficult examples that share vocabulary with strategy but lack real evidence
3. Possibly tighten the label definitions so discussion is based on a clear structural feature rather than simply being "the remaining conversational content"

---

## Sample Classifications

| Text | Label | Confidence | Why it's reasonable |
|------|-------|------------|-------------------|
| "It's some fake gentlemans rule. Literally do what you want. It is annoying to go against odin spam but in iron lobbies it's probably not actually contributing to a win." | strategy | 0.37 | Acknowledges the convention, explains the reasoning (odin spam isn't actually impactful in low elo), and provides context. Despite the casual tone, it identifies a mechanic and explains why it matters. |
| "I've said this on the sub before, but Veto (And Kay-O too honestly) suffer from how the game functions and plays. Obviously abilities are incredibly important..." | strategy | 0.36 | Analyzes agent design and how game mechanics affect viability. Provides specific reasoning about why abilities matter in the context of the game's systems. |
| "Asc here. The odin is a fantastic weapon that outclasses the rifles in most categories and is great for: -Spraying smokes -Prefire -Wallbang. It's got more ammo, shoots faster..." | strategy | 0.37 | Lists specific tactical use cases (spraying smokes, prefire, wallbang) and explains weapon advantages (ammo, fire rate, penetration). Actionable guidance for when/how to use the weapon. |
| "It's basically the bell curve meme. Odin is OP for clip size in low rank. Seen as no skill in average rank. Then seen as OP in the right hands in high rank." | strategy | 0.36 | Analyzes how the Odin's viability changes across rank tiers and explains the mechanical reason (clip size advantage at low skill). Provides framework for understanding the weapon's role. |

---

## Spec Reflection

The spec helped me lock in the three labels before training and define the differences between strategy, hot takes, and discussion. It also prevented me from relying only on accuracy. The per-class results and confusion matrix revealed that the model never predicted discussion, which overall accuracy alone would have hidden. Comparing against the baseline also showed that fine-tuning did not improve accuracy, so the dataset and label boundaries require more work.

My final dataset was less balanced than planned because the collected Valorant threads contained substantially more strategy-oriented comments than hot takes or discussions. This caused the model to favor strategy and made discussion especially difficult to learn. I also used only 200 examples because of the project's time and data requirements. With more time, I would intentionally collect additional hot takes and discussion comments, tighten the definition of discussion, and use a larger test set.

---

## AI Usage

**Instance #1: Label design and stress-testing**
I asked Claude to test my label definitions by generating ambiguous Valorant comments that could fit strategy, hot take, or discussion. Claude produced boundary cases containing emotional language, unsupported opinions, tactical explanations, and short conversational replies. I clarified that specific reasoning takes priority over emotional tone, and I decided that vague or anecdotal support does not automatically make a comment strategy.

**Instance #2: Annotation assistance**
I asked Claude to pre-label the collected comments using my taxonomy and explain genuinely ambiguous cases. Claude assigned one label to each comment and added notes to difficult examples. I reviewed the classifications, corrected labels that relied too heavily on keywords, and kept the natural class imbalance instead of forcing an artificial balance.

**Instance #3: Evaluation and README**
I provided the accuracy results and confusion matrix and asked Claude to identify error patterns and organize the evaluation section. Claude identified the model's bias toward strategy, its failure to predict discussion, and confusion between supported strategy claims and unsupported hot takes. I checked these conclusions against the confusion-matrix counts and removed claims that could not be supported by the available predictions.

---

## Demo Video

[TODO: Record a 3-5 minute video showing:
1. 3-5 posts being classified by your fine-tuned model with label and confidence visible
2. One correct prediction with narration of why it's reasonable
3. One incorrect prediction with narration of what went wrong
4. Brief walkthrough of your evaluation report

Upload to YouTube or similar and link here.]

---

## Repository Structure

```
ai201-project3-takemeter/
├── README.md                           (this file)
├── planning.md                         (design decisions before implementation)
├── takemeter_labeled_final.csv         (200 labeled examples)
├── evaluation_results.json             (baseline + fine-tuned metrics)
├── confusion_matrix.png                (confusion matrix visualization)
└── demo_video_link.txt                 (link to demo video)
```

---

## How to Reproduce

1. Clone this repo
2. Download the labeled CSV: `takemeter_labeled_final.csv`
3. Open the Colab notebook: https://colab.research.google.com/drive/16alxO1rUVvufZaJeTG2iL2lziJZROJyc
4. Save a copy to your Drive
5. Set runtime to T4 GPU
6. Follow Sections 1-6 in order:
   - Section 1: Upload CSV, define LABEL_MAP
   - Section 2: Prepare data
   - Section 3: Fine-tune
   - Section 4: Evaluate
   - Section 5: Run baseline (add Groq API key)
   - Section 6: Compare results
7. Download `evaluation_results.json` and `confusion_matrix.png`

---

## Takeaways

- **Class imbalance kills improvement:** With 44 strategy vs. 23 discussion examples, the model learned to default to the majority class.
- **Label boundaries matter:** Strategy, hot_take, and discussion overlap more than initially assumed. Clearer definitions or more distinctive training data are needed.
- **Zero-shot baselines are powerful:** Groq's 70B model achieved 63% accuracy without any task-specific training, suggesting the task may be harder than expected or the labels may not be distinct enough.
- **Small test sets are unreliable:** A 30-example test set is too small to measure real improvement, especially with imbalanced classes.

---

## Next Steps for Improvement

1. **Rebalance the dataset:** Collect 60-70 examples each of hot_take and discussion to match strategy
2. **Create intentionally hard examples:** Add strategy posts that sound like hot takes, and hot takes that contain vague reasoning
3. **Tighten label definitions:** Define discussion by a structural feature (e.g., "poses a question or explores a hypothesis") rather than by exclusion
4. **Larger model:** Try a larger base model (RoBERTa, ALBERT) or increase training examples to 300-500
5. **Error analysis with domain experts:** Have r/Valorant community members label the hard boundary cases and see where human annotators disagree
