# Amuzgo–Spanish Lexical Corpus (Xochistlahuaca variant)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25172988.svg)](https://doi.org/10.5281/zenodo.25172988)

Code and documentation for the article:

> Casarrubias Chautla, S., Ochoa Zezzatti, A., & Arana Llanes, J. Y. *Construction of an Amuzgo–Spanish Lexical Corpus for Natural Language Processing Applications*. International Journal of Combinatorial Optimization Problems and Informatics (IJCOPI). [Volume, pages and DOI to be added upon publication]

This repository contains the Python code used to clean, normalise, structure, analyse and evaluate a bilingual Amuzgo–Spanish lexical corpus of 1822 entries for the Xochistlahuaca, Guerrero variant (ñomndaa), derived from the bilingual dictionary published by the Instituto Nacional de Lenguas Indígenas (INALI).

## Contents

|File|Description|
|-|-|
|`Amuzgo_NLP_corpus.ipynb`|Jupyter/Google Colab notebook with the full pipeline: integrity filters, Unicode NFC normalisation, category normalisation, export to CSV and JSONL, descriptive statistics, non-parametric tests, part-of-speech classification experiment and McNemar's test.|
|`DATASHEET.md`|Datasheet describing the origin, composition, construction process, intended uses and limitations of the corpus (following Gebru et al., 2021).|
|`README.md`|This file.|

## Corpus availability

**The corpus files are not included in this repository.** The source dictionary is protected with all rights reserved, so public distribution of the corpus is subject to written authorisation from INALI. In line with the CARE principles for Indigenous data governance, the corpus may be shared for research purposes upon reasonable request to the authors and under the conditions set by the rights holder.

Source work:

> De Jesús García, M. Z. (2012). *Diccionario ñòmndaá–ñòmtscō, amuzgo–español; ñòmtscō–ñòmndaá, español–amuzgo. Variante lingüística de Xochistlahuaca, Guerrero*. Instituto Nacional de Lenguas Indígenas. https://site.inali.gob.mx/publicaciones/diccionario_amuzgo.pdf

## How to run the notebook

1. Open `Amuzgo_NLP_corpus.ipynb` in Google Colab (**File → Upload notebook**) or in Jupyter.
2. Run all cells (**Runtime → Run all**).
3. When prompted, upload the transcribed dictionary as an Excel file with three columns: `Español`, `Amuzgo` and `Categoría`. Outside Colab, place the file in the working directory as `diccionario_amuzgo_espanol.xlsx`.
4. The notebook produces the corpus files (`corpus_amuzgo_espanol.csv`, `corpus_amuzgo_espanol.jsonl`), the tables and figures reported in the article, and a zip file with all results.

All random processes use a fixed seed (42), so results are reproducible.

## Computing environment

The results reported in the article were obtained on Google Colaboratory with a standard CPU runtime (AMD EPYC 7B12, 2 virtual cores, 12 GB of RAM, no GPU), using:

* Python 3.13.18
* NumPy 2.4.6
* pandas 2.2.3
* SciPy 1.16.3
* scikit-learn 1.6.1
* Matplotlib 3.10.0
* statsmodels

## Main results

|Condition|Model|Accuracy|Macro-F1|
|-|-|-|-|
|—|Majority class (baseline)|0.580 ± 0.022|0.105 ± 0.002|
|A. Amuzgo with tones|Linear SVM|0.793 ± 0.019|0.566 ± 0.091|
|B. Amuzgo without tones|Linear SVM|0.767 ± 0.010|0.542 ± 0.052|
|C. Spanish (reference)|Linear SVM|0.843 ± 0.020|0.625 ± 0.058|

Preserving tone marks yields a statistically significant improvement (McNemar's test with continuity correction on pooled out-of-fold predictions: χ² = 12.98, p < 0.001).

## Licence

The code in this repository is released under the [MIT Licence](https://opensource.org/licenses/MIT). This licence applies only to the code and documentation, not to the corpus or to the source dictionary.

## Citation

If you use this code, please cite the article above.

## Contact

Sorayda Casarrubias Chautla (corresponding author), Universidad Autónoma de Guerrero, Mexico. 14396592@uagro.mx

## Acknowledgements

This work was made possible by funding from the Secretaría de Ciencia, Humanidades, Tecnología e Innovación (SECIHTI) through its postgraduate scholarship programme.

