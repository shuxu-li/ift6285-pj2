# Analysis of Dependency Parsing Technology (IFT6285 Project)

## 📌 Project Overview

This project investigates **dependency parsing performance** across languages using state-of-the-art NLP toolkits.  
We conduct both **quantitative and qualitative analyses** to understand what modern parsers can and cannot do, beyond simple benchmark scores.

The study is based on **Universal Dependencies (UD) treebanks** and focuses on:

- Multilingual parsing evaluation (French, English, Chinese)
- Linguistic-factor-based performance diagnosis
- Structural difficulty analysis (sentence length & relative clauses)

This project was completed as part of the IFT6285 (Natural Language Processing) course.

---

## 🧠 Research Objectives

Rather than only reporting overall accuracy, this project aims to:

1. Evaluate parser performance across multiple languages
2. Compare two major parsing frameworks
3. Analyze how linguistic characteristics affect parsing accuracy
4. Diagnose parser weaknesses on:
   - Long sentences
   - Embedded structures (relative clauses)
   - Specific syntactic constructions (e.g., French *dont*)

---

## 📊 Dataset

We use treebanks from **Universal Dependencies (UD v2.15)**:

- **French**
  - UD_French-Sequoia
  - UD_French-GSD
- **English**
  - UD_English-EWT
- **Chinese**
  - UD_Chinese-GSDSimp

All experiments are conducted on the **test splits**.

---

## ⚙️ Tech Stack

### NLP Frameworks
- **Stanza** (Stanford NLP)
- **SpaCy 3**

### Models Used
- `fr-core-news-md`
- `fr-dep-news-trf`
- `en-core-web-md`
- `en-core-web-trf`
- `zh-core-web-md`
- `zh-core-web-trf`

### Evaluation Metrics
- **UAS (Unlabeled Attachment Score)**
- **LAS (Labeled Attachment Score)**

### Programming Language
- Python 3

---

## 🔬 Experimental Design

### 1️⃣ Global Multilingual Evaluation

We compare:

- Stanza vs SpaCy
- Multiple languages
- Multiple pretrained models

This allows us to understand:
- Cross-linguistic robustness
- Impact of training data
- Differences in architectural design

---

### 2️⃣ Linguistic Feature-Based Evaluation (French)

#### 📏 Sentence Length Analysis

Sentences are grouped into:
- Short (< 10 tokens)
- Medium (10–20 tokens)
- Long (> 25 tokens)

We evaluate how parsing performance degrades as syntactic complexity increases.

Key finding:
- Transformer-based models are more robust on long sentences.
- Traditional models struggle with long-distance dependencies.

---

#### 🔗 Relative Clause Analysis

We specifically analyze `acl:relcl` relations.

We compare performance across French relative pronouns:

- **qui**
- **que**
- **dont**

Key findings:
- Relative clauses consistently reduce parsing accuracy.
- Structures introduced by **“dont”** are significantly harder.
- Transformer models show better structural generalization.

---

## 📈 Key Findings

### Stanza
- More consistent performance across languages
- Limited built-in evaluation flexibility
- Lower performance on morphologically rich languages (e.g., French)

### SpaCy
- Excellent performance on French (especially Sequoia)
- Performance strongly influenced by training data source
- Transformer models outperform medium models on complex syntax

### Linguistic Insights
- Parsing difficulty increases with structural complexity
- Morphological richness impacts dependency prediction
- Training data alignment with evaluation treebank is critical

---
## 🎓 Academic Context

Course: IFT6285 – Natural Language Processing  
Université de Montréal  
Fall 2024
