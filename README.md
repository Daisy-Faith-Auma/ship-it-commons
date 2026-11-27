# Ship It Commons

**Can a developer ship it?** Hundreds of open models exist for African languages, but few reach products people use. This project audits whether a developer who finds one of these models on Hugging Face can actually get it working.

## What is here

| Path | Contents |
|------|----------|
| [rubric.md](rubric.md) | The 10-item deployability rubric (0 to 20), the time-to-first-output test and the sampling rule |
| [data/scores.csv](data/scores.csv) | Scores per model, item by item, plus Colab test times and what broke |
| [notebooks/](notebooks/) | The Colab notebooks from the time-to-first-output tests, errors included |

## Scope

Ten African languages: Amharic, Hausa, Igbo, Oromo, Shona, Swahili, Twi, Wolof, Yorùbá and isiZulu. Three African-focused models per language, 30 in total.

## Status

Work in progress (November 2026).

| Language | Card scores | Colab tests |
|----------|-------------|-------------|
| Swahili | Done (draft) | Done |
| Other nine | To do | To do |

## Early findings (Swahili)

1. **Hard to find.** Of the 1,000 most-downloaded models tagged Swahili on Hugging Face (27 Nov 2026), only 64 are African-focused. The first ranks 100th, behind massively multilingual models such as Whisper and XLM-R.
2. **Hard to run.** None of the three audited models ran from its model card as written on a free Colab T4. Missing imports, a missing install command and a missing cache folder each stopped a run.
3. **Too big for free hardware.** The 7B model could not answer a prompt on a free Colab GPU before the session ended.

| Model | Rubric (/20) | Time to first output |
|-------|--------------|----------------------|
| eddiegulay/wav2vec2-large-xlsr-mvc-swahili | 9 | Pass, ~11 min |
| Jacaranda/UlizaLlama | 10 | Fail |
| esherialabs/saferide-gemma-4-e2b-litert-lm | 19 | Pass, ~6 min |

Two of the fixes needed help from an AI coding assistant. A developer without one may have stopped.

## Contributing

If you maintain one of the audited models and think a score is wrong, open an issue. The aim is to make gaps cheap to fix, not to rank people.

## Licence

Code and rubric: Apache 2.0.
