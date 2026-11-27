# Deployability rubric (v0.1)

Each model is scored 0, 1 or 2 on ten items, for a maximum of 20. Score only what a developer can see on the model page and in the repo files.

| # | Item | 0 | 1 | 2 |
|---|------|---|---|---|
| 1 | Licence | No licence stated | Licence implied (for example inherited from a base model) but not stated | Licence stated in the card metadata |
| 2 | Intended use | No description of what the model is for | Short description only | Clear intended use and out-of-scope use |
| 3 | Languages | Language not named | Named in text only | Named with ISO codes in metadata |
| 4 | Quickstart | No code to run the model | Code present but incomplete or known to break | Copy-paste code that runs as written |
| 5 | Size and hardware | No size or hardware information | Size or hardware, not both | Parameter count and hardware or memory needs |
| 6 | Per-language evaluation | No results | One metric, no detail | Results per language with the test data named |
| 7 | Limitations and risks | None | Brief mention | Dedicated section |
| 8 | Data provenance and consent | Training data not named | Data named, no consent or collection detail | Data named with collection, licensing or consent detail |
| 9 | Maintenance | No update in 2+ years and open questions unanswered | Updated in the last 2 years, or questions answered | Updated in the last 12 months and questions answered |
| 10 | Small or offline variant | Only a large model | Quantised or smaller variant exists elsewhere | Small, quantised or on-device variant from the authors |

## Time to first output

Separately from the rubric, we time how long a developer takes to get a correct output on a free Google Colab T4 runtime, following only the model card. Missing packages may be installed. The test stops at 30 minutes and counts as a failure, with the last error recorded.

## Sampling

For each language we take the three most-downloaded African-focused models: models tagged with the language whose card lists only African languages, plus English or French at most. Massively multilingual models (Whisper, XLM-R and similar) and quantised re-uploads of the same model are excluded.
