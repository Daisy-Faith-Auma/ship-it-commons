# Ship It Commons

**Can a developer ship it?** Hundreds of open models exist for African languages, but few reach products people use. This project audits whether a developer who finds one of these models on Hugging Face can actually get it working.

## What is here

| Path | Contents |
|------|----------|
| [rubric.md](rubric.md) | The 10-item deployability rubric (0 to 20), the time-to-first-output test and the sampling rule |
| [data/scores.csv](data/scores.csv) | Scores per model, item by item, plus Colab test times and what broke |
| [notebooks/](notebooks/) | The Colab notebooks from the time-to-first-output tests, errors included |

## Scope

Ten African languages: Amharic, Hausa, Igbo, Oromo, Shona, Swahili, Twi, Wolof, Yorùbá and isiZulu. The three most-downloaded African-focused models per language: 30 slots, 22 distinct models (some multilingual African models appear under several languages and are scored once).

## Status (December 2026)

| Step | Status |
|------|--------|
| Model card scores, all 10 languages | Done |
| Colab time-to-first-output tests | Swahili done (3 models); other languages planned |

## Findings

1. **Hard to find.** Among the 1,000 most-downloaded models tagged with each language (Nov 2026), only 43 to 135 were African-focused. The first ranked between 22nd (Oromo) and 441st (Shona), median 70th, behind massively multilingual models such as Whisper and XLM-R. Four multilingual models filled 9 of the 30 slots.
2. **Patchy documentation.** Card scores ranged from 8 to 19 out of 20 (mean 13). Most often missing: limitations (8 of 22 models), evaluation numbers (5 of 22) and runnable code (3 of 22). Three models gave only "other" as a licence and three were non-commercial, which blocks product use. Two government speech-recognition models required sign-in before download.
3. **Hard to run.** None of the three Swahili models ran from its card as written on a free Colab T4. Missing imports, a missing install command and a missing cache folder each stopped a run. Two ran after fixes; the 7B model could not answer a prompt before the free session ended.

### Results by language

| Language | Rank of first African-focused model | Card scores (/20), in download order |
|----------|------------------------------------:|--------------------------------------|
| Swahili | 100 | 9, 10, 19 |
| Hausa | 70 | 12, 8, 13 |
| Yorùbá | 70 | 12, 8, 13 |
| Igbo | 98 | 8, 13, 18 |
| Amharic | 59 | 17, 9, 17 |
| Oromo | 22 | 17, 13, 17 |
| Shona | 441 | 10, 12, 12 |
| Twi | 59 | 15, 17, 12 |
| Wolof | 68 | 14, 14, 8 |
| isiZulu | 178 | 13, 18, 12 |

Per-model names and item-by-item scores are in [data/scores.csv](data/scores.csv).

### Swahili Colab tests

| Model | Rubric (/20) | Time to first output |
|-------|--------------|----------------------|
| eddiegulay/wav2vec2-large-xlsr-mvc-swahili | 9 | Pass after fixes, ~11 min |
| Jacaranda/UlizaLlama | 10 | Fail |
| esherialabs/saferide-gemma-4-e2b-litert-lm | 19 | Pass after fixes, ~6 min |

Two of the fixes needed help from an AI coding assistant. A developer without one may have stopped.

## What would fix it

Every gap found is cheap to close: a tested five-line quickstart, a stated licence, a limitations paragraph, a per-language score table and a small variant for modest hardware. The best cards in the sample already do this.

## Contributing

If you maintain one of the audited models and think a score is wrong, open an issue. The aim is to make gaps cheap to fix, not to rank people.

## Licence

Code and rubric: Apache 2.0.
