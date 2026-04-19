# Ml-Assignment-4

Student Name: Pavan Kumar Reddy

Course: CS5710 Machine Learning

Semester: Spring 2026

---

Assignment Overview
This assignment implements fundamental Natural Language Processing (NLP) techniques using Python libraries. The work is divided into two parts: text preprocessing using NLTK and named entity recognition with ambiguity detection using spaCy. The objective is to understand how raw text can be transformed into meaningful structured information.

---

Text Preprocessing (NLTK)
In the first part, a complete NLP preprocessing pipeline is implemented. The input sentence is tokenized into individual words, after which common stopwords are removed. Lemmatization is applied to convert words into their base form instead of using stemming. Part-of-Speech (POS) tagging is then performed, and only nouns and verbs are retained to produce a cleaned and meaningful output.

---

Dataset Description
The input sentence used for preprocessing is:

"John enjoys playing football while Mary loves reading books in the library."

This sentence is processed step-by-step to demonstrate each NLP technique clearly.

---

Processing Steps
The preprocessing pipeline includes tokenization, stopword removal, lemmatization, POS tagging, and filtering of relevant words. These steps help reduce noise and retain only meaningful information from the text.

---

Output
The final processed output contains only important words (nouns and verbs) in their base form, such as:

['John', 'enjoy', 'play', 'football', 'Mary', 'love', 'read', 'book', 'library']

---

Named Entity Recognition & Ambiguity Detection (spaCy)
In the second part, spaCy is used to perform Named Entity Recognition (NER) on a given sentence. The model identifies entities such as persons, organizations, and locations. Additionally, a simple ambiguity detection mechanism is implemented to identify unclear pronoun references in the text.

---

Input Text
"Chris met Alex at Apple headquarters in California. He told him about the new iPhone launch."

---

Results
The model correctly identifies named entities such as Chris and Alex as persons, Apple as an organization, and California as a location. The presence of pronouns like "He" and "him" triggers an ambiguity warning, indicating unclear references.

---

Conclusion
This assignment demonstrates the importance of preprocessing in NLP and how it improves text understanding. It also shows how Named Entity Recognition can extract structured information from unstructured text. The results confirm that combining preprocessing techniques with NLP models leads to more meaningful and interpretable outputs.
