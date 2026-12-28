# Sleep with the Earth — Open Sleep Research Datasets (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--1205--9189-A6CE39.svg)](https://orcid.org/0009-0004-1205-9189)

Open-access datasets from **Sleep with the Earth Research** (Daniel Bilsborough, Melbourne, Australia), auditing mobile sleep-app privacy disclosures, consumer wearable sleep-lab validation studies, and YouTube sleep audio acoustics.

All datasets are published under **CC BY 4.0** and archived with permanent DOIs on CERN Zenodo. Canonical interactive reports, methodology notes, and archival PDFs live on **[sleepwiththeearth.com](https://sleepwiththeearth.com/)**.

---

## Published Datasets (Studies #1–#5)

| # | Study | Scope | Headline Findings | Canonical Study | Zenodo DOI | Folder |
|---:|---|---|---|---|---|---|
| 1 | **2026 Sleep & White Noise App Privacy & Pricing Audit (v1.2)** | Top 25 US iOS sleep apps (5.22M ratings) + disclosed `Ref*` | 24/25 (96%) collect data; 0 of top 20 declare *Data Not Collected*; 64% declare cross-app tracking; 52% declare 3rd-party ads; identity-profiling apps carry a 4.5x higher median IAP ceiling ($89.99 vs $19.99). | [sleepwiththeearth.com/sleep-app-privacy-study-2026](https://sleepwiththeearth.com/sleep-app-privacy-study-2026) | [`10.5281/zenodo.25438141`](https://doi.org/10.5281/zenodo.25438141) | [`study-01-sleep-app-privacy-2026/`](./study-01-sleep-app-privacy-2026/) |
| 2 | **2026 YouTube White Noise Acoustic Audit** | Top 50 YouTube white/pink/brown noise sleep videos (1.01B views) | 0 of the top 15 "White Noise" videos are white noise (all measure as brown noise); 11 of 50 hide short repeating loops under 90s (down to 10s); wide autoplay loudness spread. | [sleepwiththeearth.com/youtube-white-noise-audit-2026](https://sleepwiththeearth.com/youtube-white-noise-audit-2026) | [`10.5281/zenodo.25405328`](https://doi.org/10.5281/zenodo.25405328) | [`study-02-youtube-white-noise-2026/`](./study-02-youtube-white-noise-2026/) |
| 3 | **The Sleep Score Trap (2026): Consumer Tracker Validation Meta-Dataset** | 13 hospital PSG validation studies (Apple Watch, Oura, WHOOP, Fitbit, Withings, Garmin) | 5 of 6 wrist trackers tested in 2025 miss over half of awake time (up to 71%); paired with controlled studies showing false-negative morning sleep scores trigger real daytime fatigue. | [sleepwiththeearth.com/sleep-score-trap-2026](https://sleepwiththeearth.com/sleep-score-trap-2026) | [`10.5281/zenodo.25409546`](https://doi.org/10.5281/zenodo.25409546) | [`study-03-sleep-score-trap-2026/`](./study-03-sleep-score-trap-2026/) |
| 4 | **2026 Baby White Noise Audit (Apps & YouTube)** | Top 25 US iOS baby sleep apps (284K ratings) + Top 50 YouTube baby tracks (1.11B views) | 18/25 (72%) baby apps declare cross-app ad tracking or 3rd-party ads; 10 collect location; only 1/25 declares zero data collected; YouTube baby tracks carry 18x more 2–5 kHz ear-canal energy than adult tracks; 9/9 vacuum/hair-dryer tracks carry tonal motor whine. | [sleepwiththeearth.com/baby-white-noise-audit-2026](https://sleepwiththeearth.com/baby-white-noise-audit-2026) | [`10.5281/zenodo.25545319`](https://doi.org/10.5281/zenodo.25545319) | [`study-04-baby-white-noise-2026/`](./study-04-baby-white-noise-2026/) |
| 5 | **2026 YouTube Frequency Audit (432 Hz, 528 Hz, 136.1 Hz, 7.83 Hz)** | Top 60 YouTube sleep frequency videos (810.1M views) | 72% of top 432 Hz views are not cleanly tuned to 432 Hz (all four largest 432 Hz videos run standard 440 Hz tuning); 142.1M views recycle a single backing track. | [sleepwiththeearth.com/youtube-frequency-audit-2026](https://sleepwiththeearth.com/youtube-frequency-audit-2026) | [`10.5281/zenodo.25677181`](https://doi.org/10.5281/zenodo.25677181) | [`study-05-youtube-frequency-2026/`](./study-05-youtube-frequency-2026/) |

---

## Quick Start (Python / pandas)

```python
import pandas as pd

# Example: load Study #1 (Top 25 US Sleep Apps, excluding disclosed Ref* row)
df = pd.read_csv("study-01-sleep-app-privacy-2026/sleep-app-privacy-audit-2026.csv")
top25 = df[df["Rank"] != "Ref*"]
print(top25["Privacy Tier (5-Tier)"].value_counts())
```

Every study folder includes:
- Raw UTF-8 CSV data (`*.csv`)
- Variable-level codebook (`CODEBOOK.csv`)
- Study summary, methodology, limitations, and citation (`README.md`)

---

## Conflict-of-Interest Disclosure

Daniel Bilsborough is the founder of [Sleep with the Earth](https://sleepwiththeearth.com/) (iOS App Store `id6841853457`). Where Sleep with the Earth appears in app privacy datasets (Studies #1 and #4), it is explicitly marked as `Ref*` and **excluded from all Top-25 totals, percentages, means, and medians**. All Apple App Store Privacy Nutrition Label disclosures, YouTube video IDs, and published hospital validation references are open and independently reproducible.

---

## Citation & Author

- **Author:** Daniel Bilsborough ([ORCID: 0009-0004-1205-9189](https://orcid.org/0009-0004-1205-9189))
- **Affiliation:** Sleep with the Earth Research ([sleepwiththeearth.com/about](https://sleepwiththeearth.com/about))
- **Citation metadata:** See [`CITATION.cff`](./CITATION.cff) or use GitHub's **Cite this repository** button.
- **License:** Creative Commons Attribution 4.0 International ([CC BY 4.0](./LICENSE)).
