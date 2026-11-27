# Ship It Commons

**Can a developer ship it?** Hundreds of open models exist for African languages, but few reach products people use. This project audits whether a developer who finds one of these models on Hugging Face can actually get it working.

## What is here

| Path | Contents |
|------|----------|
| [rubric.md](rubric.md) | The 10-item deployability rubric (0 to 20), the time-to-first-output test and the sampling rule |
| [data/scores.csv](data/scores.csv) | Scores per model, item by item |
| notebooks/ | Colab notebooks used for the time-to-first-output test (coming) |

## Scope

Ten African languages: Amharic, Hausa, Igbo, Oromo, Shona, Swahili, Twi, Wolof, Yorùbá and isiZulu. Three African-focused models per language, 30 in total.

## Status

Work in progress (November 2026). Swahili has draft scores from model cards; the other nine languages and all Colab timings are still to do.

## Early finding

Of the 1,000 most-downloaded models tagged Swahili on Hugging Face (27 Nov 2026), only 64 are African-focused. The first ranks 100th, behind massively multilingual models such as Whisper and XLM-R.

## Contributing

If you maintain one of the audited models and think a score is wrong, open an issue. The aim is to make gaps cheap to fix, not to rank people.

## Licence

Code and rubric: Apache 2.0.
