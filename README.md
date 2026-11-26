# ChatGPT User Reviews & Sentiment Analysis (Excel + NLP)

Historical analysis of **196,727** raw (**194,216** deduplicated) ChatGPT app user reviews from **July 25, 2023 to August 23, 2024**, combining validated Excel data cleaning, rating distribution analysis, **TextBlob (0.20.1)** sentiment scoring, monthly trend tracking, and theme/keyword extraction to evaluate user satisfaction, key praise drivers, reliability/login pain points, and rating-versus-text sentiment disagreements.

## Video Presentation
- **MP4 in this repo:** [`ChatGPT_Review_Analysis_Upload_Ready.mp4`](./ChatGPT_Review_Analysis_Upload_Ready.mp4) (9 min 7 sec, ~63.5 MB)

---

## 1. Objective & Dataset Scope
**Goal:** Understand overall user sentiment around ChatGPT during the historical sample period, identify what drives high vs. low ratings, and highlight where lexicon-based NLP scores diverge from star ratings.

- **Timeframe:** July 25, 2023 (`15:01:35`) through August 23, 2024 (`19:30:05`) *(July 2023 and August 2024 are partial calendar months)*
- **Raw Records:** `196,727` (`4` raw fields: `Review Id`, `Review`, `Ratings`, `Review Date`)
- **Observed Rating Scale:** `1` to `5` numeric integers (`0` missing/invalid ratings; `0` unparseable timestamps)

---

## 2. Data Cleaning, Repairs & Validation (`Data Quality` & `Methodology`)
All `196,727` raw records were verified against the source CSV before cleaning so text defects never distorted counts or NLP scores.

| Step / Audit Check | Count | Details |
| --- | ---: | --- |
| **Raw imported records** | 196,727 | All imported rows matched against source CSV by ID, rating, timestamp, and restored text |
| **Exact duplicates removed** | 2,511 | Full duplicates of ID, text, rating, and timestamp removed (first occurrence kept) |
| **Analyzed records** | 194,216 | Post-deduplication population (`193,154` distinct Review IDs; `938` IDs with differing records flagged and retained, representing `1,062` additional rows) |
| **Blank review texts** | 6 | Retained in rating metrics (`Not scored`); excluded from NLP denominator |
| **Scored text records** | 194,210 | Nonblank review texts used as the sentiment percentage denominator |
| **Distinct review cells restored** | 34,434 | `34,427` UTF-8 / Mac Roman encoding repairs + `5` Excel `#NAME?` formula recoveries + `3` Excel date-coerced text restorations (`May 17`, `10 / 10`, `27 Jul 2023`), minus `1` overlap |
| **Workbook validation checks** | 7 / 7 `PASS` | Rating totals, sentiment totals, blank + scored split, polarity/subjectivity bounds, 1–5 rating bounds, error-free generated cells, and monthly totals all reconcile |

---

## 3. NLP Methodology (`Methodology`)
- **Sentiment Scoring:** Computed with **TextBlob `0.20.1`** (default sentiment analyzer), preserving negation, case, punctuation, and emojis while normalizing whitespace only.
- **Thresholds:**
  - `Positive`: Polarity `> 0`
  - `Neutral`: Polarity `= 0` *(can also reflect emoji-only text, non-English reviews, or unrecognized vocabulary)*
  - `Negative`: Polarity `< 0`
- **Subjectivity (`0` to `1`):** Measures objective vs. opinion-based phrasing rather than emotional strength, factual accuracy, or model confidence.
- **Keyword Extraction:** English-letter unigrams and adjacent bigrams preserving contractions and negations (`min_df = 20` review records; stop words and generic terms like `app`, `ChatGPT`, and `AI` excluded), counted using **binary document frequency** (at most once per review; term counts overlap across reviews).

---

## 4. Headline KPIs & Core Findings (`Dashboard` & `Summary`)

### Overall KPIs
- **Analyzed Records:** `194,216` (`194,210` scored texts)
- **Average Rating:** **4.50 / 5** (`4.5026`)
- **Four-to-Five Star Share:** **88.0%** (`87.97%`)
- **Model-Positive Text Share:** **76.3%** (`76.32%` across `194,210` scored texts)
- **Mean Polarity / Subjectivity:** `0.447` polarity (`-1` to `+1`), `0.517` subjectivity (`0` to `1`)

### Rating Breakdown (`194,216` records)
| Rating | Records | Share | Mean Polarity |
| --- | ---: | ---: | ---: |
| **5 Stars** | 148,255 | 76.3% | 0.499 |
| **4 Stars** | 22,603 | 11.6% | 0.425 |
| **3 Stars** | 8,046 | 4.1% | 0.304 |
| **2 Stars** | 3,346 | 1.7% | 0.158 |
| **1 Star** | 11,966 | 6.2% | 0.013 |

### Text Sentiment Distribution (`194,210` scored texts)
- **Positive:** `148,219` (**76.3%**)
- **Neutral:** `37,922` (**19.5%**)
- **Negative:** `8,069` (**4.2%**)
- **Not scored:** `6` blank texts (excluded from sentiment percentages)

### Rating vs. Text Sentiment Disagreement
- While **80.7%** of 5-star reviews scored Positive, **31.4%** (`3,762`) of nonblank 1-star reviews and **49.9%** (`1,668`) of 2-star reviews also received Positive modeled polarity—often due to polite framing (`"good app, please fix..."`) or mixed feedback before describing a bug or math error.
- **Key Insight:** **4.2% modeled-negative text does not equal 4.2% dissatisfaction** (**7.9%** of analyzed records gave 1–2 stars). Star ratings, keyword themes, and verbatim review examples must be interpreted together.

### Praise vs. Complaint Keywords (`Keywords`)
- **High-Rated Cohort (`4–5` stars, `170,855` nonblank reviews):**
  - Top single terms: `good` (`34,344`), `best` (`16,816`), `nice` (`12,645`), `helpful` (`10,934`), `great` (`10,832`), `amazing` (`8,258`), `love` (`8,079`), `useful` (`7,103`), `excellent` (`6,003`)
  - Top phrases: `good app` (`5,325`), `best app` (`4,635`), `nice app` (`3,077`), `great app` (`2,861`), `helpful app` (`1,010`), `user friendly` (`523`)
- **Low-Rated Cohort (`1–2` stars, `15,309` nonblank reviews):**
  - Notable issue words: `error` (`757`), `bad` (`701`), `login` (`619`), `answer` (`592`), `wrong` (`578`)
  - Top phrases: `not working` (`493`), `doesn't work` (`290`), `does not` (`258`), `not good` (`152`), `phone number` (`146`), `worst app` (`123`), `can't login` (`116`), `wrong answer` (`89`), `stopped working` (`88`), `network error` (`85`)

### Monthly Trends (`Monthly Trends`)
- Full-month review volume scaled strongly over the 14-month window, rising from **August 2023** (`6,801` records, `4.33` average rating, `72.4%` positive text) to peak months in **May 2024** (`25,814` records, `4.53` average rating, `76.5%` positive) and **July 2024** (`25,259` rated / `25,258` scored texts, `4.54` average rating, `78.2%` positive). *(July 2023 with `8,283` records and August 2024 with `20,162` records are partial boundary months.)*

---

## 5. Workbook Architecture Covered in the Video (9 Tabs)
1. `chatgpt_reviews` — Preserved raw import (`196,727` records)
2. `Dashboard` — Executive KPI cards, editable visual charts, and takeaway summary
3. `Summary` — Rating & sentiment counts, shares, and rating-by-sentiment cross-tabulation
4. `Review Analysis` — Deduplicated & restored `194,216`-row table with polarity, subjectivity, dynamic Excel sentiment label formula, rating tier, review length, and repeated-ID flag
5. `Keywords` — Top high-rated (`4–5`) vs. low-rated (`1–2`) single terms and two-word phrases
6. `Monthly Trends` — Monthly volume, average rating, mean polarity, and sentiment split (`Jul 2023 – Aug 2024`)
7. `Data Quality` — Text repair audit (`34,434` restored cells), duplicate checks, and `7` `PASS` reconciliation checks
8. `Review Examples` — Curated qualitative examples across *Practical usefulness*, *Study and learning*, *Login and access*, *Reliability*, *Answer quality*, and *Rating/text disagreement*
9. `Methodology` — Coverage boundaries, cleaning rules, TextBlob assumptions, formula refresh behavior, and limitations

---

## 6. Key Recommendations
1. **Audit confirmed login and reliability failures first:** Focus engineering triage on verifiable technical evidence behind `login`, `not working`, `network error`, and voice/crash reports rather than treating overlapping keyword mentions as root-cause volume.
2. **Protect core learning and practical-assistance workflows:** Praise around `helpful` and `useful` use cases (study, writing, coding support) anchors `4–5` star satisfaction and should be safeguarded during releases.
3. **Keep human review in NLP sentiment pipelines:** Pair automated polarity scores with star ratings and qualitative inspection of examples—especially on `1–2` star reviews that score TextBlob-positive.
