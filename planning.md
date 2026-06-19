# TakeMeter Planning: Valorant Discourse Classification

## Community Choice

**Subreddit:** r/Valorant

**Why this community is a good fit:**
Valorant's competitive community generates varied, high-volume discourse about agent balance, rank systems, playstyle, and meta strategy. Posts range from frustrated complaints ("this MMR system is broken") to deeply analyzed strategic breakdowns (cooldown calculations, ability mechanics). This variation in discourse quality is exactly what makes for meaningful classification — the community itself recognizes the difference between a thoughtful take and a hot complaint.

---

## Labels: Definitions and Examples

### 1. **Strategy / Educational**
**Definition:** Posts that identify and explain specific game mechanics, provide actionable guidance, or break down tactical reasoning. The post names the mechanic at stake and explains why it matters (e.g., cooldown numbers, ability interactions, economy impact).

**Example 1 (clear):**
> "As a plat Gekko main, i feel like the initiator buffs incoming that they teased Gekko will be getting something too should be just minor cooldown changes like with all other initiators, alongside maybe a few changes to his abilities. First off, I think in terms of cooldown adjustments, 15 is the sweet spot for all his abilities... Now for his actual ability adjustment, I think Wingman is fine, but Dizzy n Mosh could use some tweaks."

*(Specific numbers, explains ability balancing logic, actionable suggestions)*

**Example 2 (clear):**
> "When I picked up this game, Gekko was my first main. The ability to pick up and reuse abilities is reassuring to a new player who doesn't know the maps and isn't guaranteed to hit anything. Also, his flash not hitting teammates really helps new players too."

*(Explains why a mechanic matters for a specific player segment)*

---

### 2. **Hot Take**
**Definition:** Bold, confident claims stated without supporting evidence or with minimal/decorative evidence. The post asserts rather than argues. Emotional language, sweeping statements, frustration are typical but not required — what matters is the absence of mechanical reasoning.

**Example 1 (clear):**
> "Its fucking terrible. Impossible as a solo player, bad enough playing against people on alt accounts but losing 20-24RR every game even when top of your team...with 14-16 for wins its ridiculous and whoever signed off on it needs firing."

*(Strong emotion, sweeping claim "worst MMR ever," blames people, no detailed mechanical analysis)*

**Example 2 (clear):**
> "I know I'm part of the choir of the thousands of people complaining about this but out of all the time I've played this game, I've never seen an MMR system this bad in any game"

*(Assertive, no evidence, framed as personal opinion not backed by data)*

---

### 3. **Discussion / Theory**
**Definition:** Speculation about patterns, meta trends, community culture, or systemic issues. The post explores a hypothesis, compares scenarios, or analyzes why something might be true — without claiming to have the final answer. Observational and exploratory, not directive.

**Example 1 (clear):**
> "Ive played both CS:GO and Valorant for years...and from my perspective (as a man) it really is just the misogyny that's so prevalent in CS's culture... In my over 2000 hours of CS:GO from years ago, votekicking female players, calling them names, insulting them, yelling over them when trying to do comms, etc... was an extremely common experience."

*(Analyzes cultural/systemic patterns, compares communities, explores why women prefer Valorant)*

**Example 2 (clear):**
> "I think every game I played this season was somewhere in that range...Win +14 to +18 RR, Lose -20 to -24 RR. And It feels like it is completely disconnected from the own performance and score line."

*(Describes observed pattern without prescribing a fix)*

---

## Hard Edge Cases

### **The Borderline Case:**
> "Dizzy is wayy too ez to counter. Throw / wind-up is slow and loud, enemies can easily shoot it down specially cuz it's so ez to destroy. And on top of that if they fail to shoot, they get another chance by dodging it. Even if it successfully blinds, the blind effect is way too short. And not even full blind, enemies can still get spatial awareness thru the sides. Atp Dizz is just a cosmetic pet."

**Could belong to:** Hot Take (frustrated tone, dismissive conclusion) OR Strategy (breaks down specific mechanics: slow wind-up, destroyable, short duration, incomplete blind)

**Decision Rule:** 
**If the post identifies and explains specific game mechanics (even in frustrated language), it's Strategy. If it just complains or asserts without the mechanical breakdown, it's Hot Take.**

In this case: The post lists *why* Dizzy is weak (mechanics: slow throw, destroyable, short duration, incomplete blind). Even though the tone is frustrated and the conclusion is dismissive, the mechanical reasoning is present. **→ Label as Strategy.**

### **Secondary Edge Case: Strategy vs. Discussion**
A post that says "maybe we're seeing a meta shift toward utility-focused agents because of the economy changes" — is this Strategy or Discussion?

**Decision Rule:** 
**Strategy = actionable advice for the reader. Discussion = analysis of why something is happening, not telling the reader what to do.**

In this example: The post is analyzing a trend, not saying "you should pick utility agents." **→ Label as Discussion.**

---

## Data Collection Plan

**Source:** r/Valorant — comments from hot/top threads from the past 2–4 weeks  
**Collection method:** Manual copy-paste into CSV (no automation)  
**Target:** 200+ labeled examples  

**Distribution target per label:**
- Strategy: ~65 examples (30–35%)
- Hot Take: ~65 examples (30–35%)
- Discussion: ~70 examples (35–40%)

If after 200 examples a label is significantly underrepresented (>70% of one label), I will collect 30–50 more targeted examples from threads known to feature that type of discourse.

**CSV structure:**
- `text`: the post/comment (full)
- `label`: one of [strategy, hot_take, discussion]
- `notes`: any ambiguity encountered, why I chose this label if borderline

---

## Evaluation Metrics and Reasoning

**Primary metrics:**
- **Overall accuracy** on test set (fine-tuned model vs. baseline)
- **Per-class F1 score** (precision + recall combined) for each label

**Why these metrics:**
- Overall accuracy shows if the model beats the baseline
- Per-class F1 is more informative than accuracy alone — it catches if the model performs well on one label but fails on others (e.g., always predicts the majority class)
- For a 3-class task with balanced labels (~33% baseline), F1 ≥ 0.65 per class is reasonable; ≥0.75 is strong

**Secondary metrics:**
- **Confusion matrix:** shows which label pairs are confused and in which direction (e.g., "Strategy → Hot Take" suggests the boundary is blurry)
- **Per-class precision & recall separately:** tells us if the model is conservative (high precision, low recall) or aggressive (low precision, high recall)

**Success threshold:** 
- Fine-tuned model accuracy > 65% (baseline will likely be 40–50%)
- No single label's F1 below 0.55 (indicates the model learned the label at all)
- The baseline-vs-fine-tuned comparison shows a clear improvement

---

## Definition of Success

**Minimum viable:** The fine-tuned model beats the Groq baseline by ≥10 percentage points and achieves ≥60% overall accuracy. At least two of the three labels have F1 ≥ 0.60.

**Good:** Fine-tuned model hits 65%+ accuracy, all labels have F1 ≥ 0.65, and the confusion matrix shows a clear pattern (not scattered random errors).

**Excellent:** 70%+ accuracy, all labels F1 ≥ 0.70, and I can articulate exactly which label boundaries are hard and why (e.g., "the model struggles with Strategy vs. Discussion when the post is about meta trends but includes specific numbers").

**Deployment threshold:** If the model consistently achieves ≥68% accuracy with no label below F1 0.62, it's usable for real-world filtering of r/Valorant discourse (e.g., an automated "Strategy thread" filter). Below that, it's a research artifact, not a tool.

---

## AI Tool Plan

### **Label Stress-Testing**
I will ask Claude to generate 5–10 posts that sit at the boundary between Strategy and Hot Take, and between Hot Take and Discussion. If Claude produces posts I can't classify cleanly using my definitions, I'll revise the definitions before annotating 200 examples.

### **Annotation Assistance**
I will pre-label a batch of ~30 unlabeled examples using Claude by providing it my label definitions and asking for one label per post. I will then review and correct every pre-assigned label. I'll track which examples were pre-labeled and disclose this in the AI usage section of the README.

### **Failure Analysis**
After fine-tuning, I will paste the list of misclassified examples into Claude and ask it to identify common themes (post length, sarcasm, specific label pairs that are confused). I will then verify these patterns myself by re-reading the examples and note findings in the evaluation report.

---

## Stretch Features (if time)

- **Inter-annotator reliability:** Have one other person label 30+ examples and report Cohen's kappa
- **Error pattern analysis:** Identify systematic patterns in misclassifications
- **Deployed interface:** Build a simple web interface to classify new posts in real-time

---

**Status:** ✅ Ready for Milestone 3 (data collection)
