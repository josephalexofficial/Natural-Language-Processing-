# Kisa & English NLP Analysis

A comprehensive Natural Language Processing (NLP) project exploring the transition from rule-based grammar systems for the **Kisa vernacular** to modern statistical pipelines for **English**.

## 📝 Project Overview
This repository demonstrates the application of computational linguistics on both a local dialect and a major language. It covers structural, statistical, and semantic analysis as part of a Computer Science study at **Maseno University**.

---

## 🛠️ Key Features & Experiments

### 1. Dependency Grammar (NLTK)
* **Manual Rules**: Defined specific dependency grammar rules for Kisa syntax to handle vernacular-specific sentence structures.
* **Parse Trees**: Generated visual trees representing head-dependent relationships between words.

### 2. spaCy NLP Pipeline
Using the "Analyzing and Processing Text with spaCy" framework:
* **Tokenization**: Segmenting words and sentences in both Kisa and English.
* **POS Tagging**: Identifying word functions using the `en_core_web_sm` model.
* **Named Entity Recognition (NER)**: Visualizing real-world entities like `PERSON` and `GPE` via **displaCy**.
* **Lemmatization**: Normalizing English tokens to their base dictionary forms.

### 3. Semantic Analysis
* **Word Sense Disambiguation (WSD)**: Applying the **Lesk Algorithm** to resolve word ambiguity in context.
* **Coreference Resolution**: Mapping pronouns back to their original entities to maintain narrative context.



---

## 💻 Technologies Used
* **Python 3.x**
* **NLTK** (Natural Language Toolkit)
* **spaCy** (with `en_core_web_sm` model)
* **displaCy** (Visualizer)
* **Jupyter Notebook**

---

