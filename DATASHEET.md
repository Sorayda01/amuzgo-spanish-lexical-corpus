# Datasheet: Amuzgo–Spanish Lexical Corpus (Xochistlahuaca variant)

This datasheet follows the structure proposed by Gebru et al. (2021), *Datasheets for datasets*, Communications of the ACM, 64(12), 86–92.

**Authors:** Sorayda Casarrubias Chautla (Universidad Autónoma de Guerrero).

**Version:** 1.0

---

## 1. Motivation

**For what purpose was the dataset created?**
Amuzgo of Xochistlahuaca, Guerrero, has linguistic descriptions and lexicographic works, but no resources prepared for computational processing. The corpus was created to provide an initial, normalised and machine-readable lexical resource for natural language processing (NLP) applications for this language.

**Who created the dataset?**
The aforementioned author, as part of a master’s research project at the Autonomous University of Guerrero.

**Who funded the creation of the dataset?**
The first author received a postgraduate scholarship from the Secretaría de Ciencia, Humanidades, Tecnología e Innovación (SECIHTI).

---

## 2. Composition

**What do the instances represent?**
Each instance is a lexical entry: an Amuzgo–Spanish pair associated with a grammatical category. An entry may be a single word or a multi-word expression.

**How many instances are there?**
1822 entries, corresponding to 1783 unique Amuzgo forms and 1793 unique Spanish equivalents. Thirty-seven Amuzgo forms are homographs (76 records). 519 entries (28.5%) are multi-word expressions.

**What data does each instance consist of?**

| Field | Description |
|---|---|
| `id` | Unique numeric identifier |
| `amuzgo` | Amuzgo form as it appears in the source (Unicode NFC) |
| `amuzgo_norm` | Lower-cased Amuzgo form, tone marks preserved |
| `spanish` | Spanish equivalent as given in the source |
| `spanish_norm` | Lower-cased Spanish equivalent |
| `source_category` | Grammatical category as it appears in the dictionary |
| `normalized_category` | Category with spelling variants unified (21 labels) |
| `general_category` | Coarse-grained category for classification tasks (9 classes) |
| `amuzgo_length`, `spanish_length` | Length in graphemes |
| `amuzgo_word_count`, `spanish_word_count` | Number of words in the expression |
| `spelling_review` | Flag marking entries with atypical diacritic sequences |
| `source` | Bibliographic source of the entry |

**Is there a label associated with each instance?**
Yes, the grammatical category, at three levels: as given in the source (28 labels), normalised (21 labels) and general (9 classes: noun, proper noun, verb, adjective, adverb, pronoun, function words, other and no category).

**Distribution of general categories.**
Nouns 57.63%, verbs 20.47%, adjectives 9.00%, adverbs 7.79%, proper nouns 2.74%, function words 1.15%, pronouns 0.66%; the categories *other* and *no category* contain 6 and 4 records, respectively.

**Is the dataset self-contained?**
Yes. It derives entirely from a single published dictionary (see Section 3).

**Does the dataset contain confidential or personal data?**
No. It contains lexical entries from a published dictionary. However, it contains the linguistic knowledge of an Indigenous people, and its use is subject to the CARE principles (see Section 6).

**Are there errors, sources of noise or redundancies?**
- A manual audit of a stratified random sample of 202 entries (11.1%) against the original PDF found errors in 18 entries (8.9%; 95% CI: 5.7–13.6%), all of the same type: omission of the subscript mark U+031C. No errors were found in macrons, acute or grave accents, the superscript n, the apostrophe or base letters. The character error rate was 1.04%. The frequency of U+031C is therefore likely underestimated in version 1.0.
- Many Spanish equivalents are definitions or paraphrases rather than lexical equivalents.
- Entries with two combining diacritics on the same vowel, or with characters that occur only once (ᵐ, ë, ṁ), are flagged in `spelling_review` for later validation.

---

## 3. Collection process

**Source.**
De Jesús García, M. Z. (2012). *Diccionario ñòmndaá–ñòmtscō, amuzgo–español; ñòmtscō–ñòmndaá, español–amuzgo. Variante lingüística de Xochistlahuaca, Guerrero*. Instituto Nacional de Lenguas Indígenas (INALI). 226 pages, available in PDF format on the INALI website.

**Why this source?**
It belongs specifically to the Xochistlahuaca variant, classified by INALI (2008) as Northern Amuzgo (ñomndaa), which ensures dialectal homogeneity. It was compiled by a speaker and researcher of the variant and published by the official institution for Mexico's national Indigenous languages, with an explicit orthography that represents tone.

**Which part was used?**
Only the Amuzgo–Spanish section. A manual comparison showed that the Spanish–Amuzgo section contains the same lexical pairs, arranged alphabetically by the Spanish form, and does not add new lexical items.

**How was the data acquired?**
Entries were initially transcribed manually from the PDF. Because several tone symbols were difficult to capture, transcription was completed semi-automatically with the Claude tool (Anthropic) and exported to a Microsoft Excel spreadsheet, preserving the original orthography and all tone diacritics.

---

## 4. Preprocessing, cleaning and labelling

Cleaning was performed in Python with pandas under a conservative criterion (only formatting inconsistencies were corrected):

1. **Integrity filters:** empty rows, records without an Amuzgo form or Spanish translation, repeated headers and exact duplicates. No records were removed.
2. **Unicode normalisation:** all strings normalised to Normalization Form Canonical Composition (NFC); extra spaces removed; typographic variants of the apostrophe unified into a single character ('). No diacritics were removed.
3. **Category normalisation:** 28 source labels unified into 21 normalised labels and reduced to 9 general classes.
4. **Computational variables:** unique identifier, length in graphemes (rather than code points) and number of words.

The raw transcription is not distributed. All steps are reproducible with the notebook `Amuzgo_NLP_corpus.ipynb`.

---

## 5. Uses

**What has the dataset been used for?**
A preliminary part-of-speech classification experiment based on character n-grams (TF-IDF, n = 1–4). A linear support vector machine reached an accuracy of 0.793 and a macro-F1 of 0.566 with toned forms, compared with 0.580 and 0.105 for the majority-class baseline. Removing tone marks reduced performance significantly (McNemar's test, p < 0.001).

**What other tasks could it be used for?**
As a bilingual lexicon to support machine translation, tokenisation and morphological studies, lexical lookup tools, and educational or revitalisation materials, always with validation by speakers.

**Are there tasks for which the dataset should not be used?**
- It is not suitable on its own for training neural machine translation systems, given its size and the paraphrastic nature of many Spanish equivalents.
- It should not be used for commercial purposes.
- It should not be used to generate Amuzgo content for publication without validation by speakers of the language.

---

## 6. Distribution

**How is the dataset distributed?**
In two formats, both UTF-8 encoded and NFC-normalised: CSV and JSON Lines (JSONL), the latter compatible with the Hugging Face Datasets library.

**Is the dataset publicly available?**
No. The source work is protected with all rights reserved, so public distribution is subject to written authorisation from INALI, which will be requested. Meanwhile, the corpus may be shared for research purposes upon reasonable request to the authors and under the conditions set by the rights holder. The processing code and this datasheet are publicly available.

**Data governance.**
Distribution follows the FAIR principles (Findable, Accessible, Interoperable and Reusable) and the CARE principles for Indigenous data governance (collective benefit, authority to control, responsibility and ethics).

---

## 7. Maintenance

**Who maintains the dataset?**
The first author, Sorayda Casarrubias Chautla (Universidad Autónoma de Guerrero). 14396592@uagro.mx

**Will the dataset be updated?**
Yes. Planned updates include:
- systematic correction of the U+031C mark throughout the corpus;
- validation of flagged entries, the value of U+031C and the grammatical labels with speakers and specialists;
- expansion with examples of use in context.

Changes will be documented in new versions of this repository, each archived in Zenodo with its own DOI.
