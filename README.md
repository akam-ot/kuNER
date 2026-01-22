# KuNER: Kurdish Named Entity Recognition Dataset

## Overview

KuNER is the first publicly available Named Entity Recognition (NER) dataset for Kurmanji Kurdish. This dataset contains 7,919 annotated sentences with four entity types: Person (PER), Organization (ORG), Location (LOC), and Miscellaneous (MISC).

## Dataset Statistics

- **Total Sentences**: 7,919
- **Training Set**: 6,335 sentences (80%)
- **Development Set**: 792 sentences (10%)
- **Test Set**: 792 sentences (10%)

### Entity Distribution

| Entity Type | Count |
|-------------|-------|
| LOC (Location) | 10,280 tokens (B: 8,796 + I: 1,484) |
| ORG (Organization) | 13,222 tokens (B: 6,404 + I: 6,818) |
| PER (Person) | 8,840 tokens (B: 6,087 + I: 2,753) |
| MISC (Miscellaneous) | 4,885 tokens (B: 3,105 + I: 1,780) |
| O (Outside) | 194,754 tokens |

## Entity Types

The dataset follows the standard BIO (Begin-Inside-Outside) tagging scheme with four entity types:

- **PER**: Person names (e.g., "Leyla", "Baran")
- **ORG**: Organizations, political parties, groups (e.g., "PDK")
- **LOC**: Geographic locations (e.g., "Amedê", "Hewlêrê")
- **MISC**: Miscellaneous entities (e.g., festivals, events like "Newroz")

## File Format

The dataset is provided in **CoNLL-2003** format.

### Example

```
Leyla    O    O    B-PER
,        O    O    O
ku       O    O    O
ji       O    O    O
Amedê    O    O    B-LOC
ye       O    O    O
,        O    O    O
piştî    O    O    O
xwendina O    O    O
xwe      O    O    O
beşdarî  O    O    O
HPG'ê    O    O    B-ORG
bû       O    O    O
.        O    O    O

```

## Files

- `train.txt` - Training set (6,335 sentences) in CoNLL-2003 format
- `dev.txt` - Development set (792 sentences) in CoNLL-2003 format
- `test.txt` - Test set (792 sentences) in CoNLL-2003 format
- `train.jsonl`, `dev.jsonl`, `test.jsonl` - Alternative JSONL format

## Language Information

- **Language**: Kurmanji Kurdish (Northern Kurdish)
- **ISO 639-3**: kmr
- **Script**: Latin alphabet


## Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{hassani-2025-fine,
    title = "Fine-tuning {XLM}-{R}o{BERT}a for Named Entity Recognition in {K}urmanji {K}urdish",
    author = "Nawzad, Akam  and
      Hassani, Hossein",
    editor = "Zhang, Chen  and
      Allaway, Emily  and
      Shen, Hua  and
      Miculicich, Lesly  and
      Li, Yinqiao  and
      M'hamdi, Meryem  and
      Limkonchotiwat, Peerat  and
      Bai, Richard He  and
      T.y.s.s., Santosh  and
      Han, Sophia Simeng  and
      Thapa, Surendrabikram  and
      Rim, Wiem Ben",
    booktitle = "Proceedings of the 9th Widening NLP Workshop",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.winlp-main.8/",
    doi = "10.18653/v1/2025.winlp-main.8",
    pages = "41--45",
    ISBN = "979-8-89176-351-7",
}
```

## License

This dataset is released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

## Authors

- **Akam Nawzad**
- **Hossein Hassani**

## Acknowledgments


## Contact

For questions or issues, please open an issue on the project repository or contact the authors.

## Related Work

- [Fine-tuning XLM-RoBERTa for NER in Kurmanji Kurdish](https://aclanthology.org/2025.winlp-main.8/) - Paper describing the methodology and model trained on this dataset (F1: 0.8735)

