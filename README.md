# Text Cleaner for Legal Peruvian Documents

A CL/NLP pipeline for automated formatting standardization of Spanish-language Peruvian legal documents (.docx), developed as a term project for the Applied Language and Text Processing course at Georg-Augustus-Universität Göttingen (WiSe 2024/25).

---

## What this project is

Peruvian legal documents suffer from inconsistent formatting: erratic capitalization (ALL-CAPS headings in body text), uneven whitespace, and structural irregularities across court jurisdictions. This pipeline automates cleaning while preserving legal document integrity — fixing what matters without touching what shouldn't be touched.

The system processes Word documents through a three-step pipeline: ingestion → normalization → output generation. It achieves **accuracy: 0.67 / Macro F1: 0.67** on a 6-document test corpus of anonymized Peruvian court cases.

---

## Files

| File | Description |
|---|---|
| `cleaner.ipynb` | v1 notebook — initial text cleaner implementation |
| `cleaner_02.ipynb` | v2 notebook — improved pipeline with train/test split and saved outputs |
| `KPIs.ipynb` | Model evaluation notebook — accuracy and Macro F1 metrics |
| `KPI_02.ipynb` | Evaluation v2 with bar chart visualization |
| `Text_Cleaner_for_Legal_Peruvian_Documents_(...).pdf` | Full term paper (12 pp.) |

---

## Pipeline

```
input_documents/          ← 6 anonymized Peruvian court cases (.docx)
        ↓
  load_documents()        ← reads all .docx, extracts paragraph text
        ↓
  train_test_split()      ← 4 train / 2 test (random_state=42)
        ↓
  process_paragraph()     ← strips whitespace, normalizes case
  fix_case()              ← converts ALL-CAPS body text to Title case
                             preserves headers, acronyms (PNP, PER)
        ↓
output_documents/
  ├── train/              ← 4 cleaned training documents
  └── test/               ← 2 cleaned test documents
```

---

## Key normalizations

**Intelligent case conversion**
- Body text ALL-CAPS words → Title case (e.g. `RESOLUCION NUMERO TRES` → `Resolucion Numero Tres`)
- Section headers (fully uppercase lines under 150 chars) → preserved as-is
- Protected acronyms: `PNP`, `PER` excluded via negative lookahead regex

**Whitespace normalization**
- Multiple consecutive spaces → single space
- Intentional indentation at line start → preserved (legal citations require it)
- Leading/trailing paragraph whitespace → stripped

**Structure preservation**
- Original paragraph styles retained via `python-docx` style copying
- Error recovery: failed paragraphs fall back to original text with logging

---

## Evaluation

Evaluated on 2 held-out test documents using `sklearn.metrics`:

| Metric | Score |
|---|---|
| Accuracy | 0.6667 |
| Macro F1 | 0.6667 |

Consistent scores across both metrics indicate no class bias. Main failure case: complex page layouts with nested bullet points. 12% of proper nouns in dense text blocks were incorrectly lowercased — addressable with NER.

---

## Stack

- Python 3.11
- `python-docx` 1.1.2 — .docx manipulation
- `pyspellchecker` 0.8.2 — spelling (prepared for future integration)
- `scikit-learn` 1.4.0 — train/test split, evaluation metrics
- `matplotlib` — evaluation visualization
- `re`, `os`, `logging` — standard library

---

## How to run

```bash
pip install python-docx pyspellchecker scikit-learn matplotlib
```

Place your `.docx` files in `input_documents/`, then run `cleaner_02.ipynb` cell by cell. Cleaned files appear in `output_documents/train/` and `output_documents/test/`.

---

## Future improvements

- Named Entity Recognition (NER) to protect proper nouns from case normalization
- Larger training corpus for more robust pattern detection
- Transfer learning / fine-tuning on Legal Spanish
- Support for scanned PDFs via OCR pre-processing
- Domain glossary for Peruvian legal abbreviations

---

## Course context

**Course:** B.Inf.1903 — Applied Language and Text Processing  
**Instructor:** Stefan Ziehel  
**Programme:** M.A. Digital Humanities (Computational Social Sciences)  
**Institution:** Georg-Augustus-Universität Göttingen · WiSe 2024/25  
**Submitted:** March 24, 2025

---

## Author

**Rocío Castro Pinto**  
M.A. Digital Humanities (Computational Social Sciences)  
Georg-Augustus-Universität Göttingen  
[linkedin.com/in/rociocastropinto](https://linkedin.com/in/rociocastropinto)
