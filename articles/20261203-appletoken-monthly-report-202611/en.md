# AppleToken November 2026 Report Data Archive: Formulas, Approximate Daily Reconstruction, and Reconciliation

About nine-tenths of minimax-h3 completions outside the campaign fell on four days, November 9 to 12 (read from the report's chart, approximate). This archive lays out every figure we calculated or read from a chart, with formulas and reconciliation gaps, so anyone can recompute them.

## README: source, verification time, definitions

- Source: the AppleToken November 2026 platform report (the original monthly report, four language pages), published 2026-12-02 19:44 Taipei time.
- Verified: 2026-12-03 02:00 JST, by reading all four language pages.
- Period: November 1–30, 2026, Taipei time.
- Measurement: AppleToken platform side, internal platform accounts excluded. Success rate counted from November 2.
- Who we are: this archive is compiled by the AppleToken team. AppleToken is operated by 株式会社和心. This is one month of data from our own platform, not a third-party audit.
- Labels: Class A is the report as published. Class B is "calculated from the report". Class C is "read from the report's chart, approximate".

## Class A: figures as published

| ID | Item | Report figure |
|---|---|---|
| A1 | Completed generations | 13,415 |
| A2 | Tokens processed by text models | 309.1 million |
| A3 | Models live | 306, with 68 added this month |
| A4 | Success rate | 98.5%; text 99.9%, image 99.5%, video 98.4%, voice 98.3%. Definition: completions per 100 generations; cases where the service was temporarily at capacity and asked the user to try again later are not counted |
| A5 | Share of completions by use | Video 85%, text 6%, image 5%, voice 4% |
| A7 | Top text model | gpt-6-sol 47% |
| A8 | Top image model | Dola-Seedream-5.5 73% |
| A9 | Top video model | minimax-h3 85% (9,679 completions) |
| A10 | Top five voice models | voai-tts-neo 25%, minimax-speech-2.8-hd 19%, voai-tts-mosa 18%, voai-tts-sota-plus 15%, minimax-speech-2.8-turbo 10% |
| A11 | 68 new models | Text 3, image 24, video 35, voice 6 |
| A12 | HappyDay campaign | 2026-11-04 21:40 to 11-06 23:59 Taipei time; 6,749 campaign completions, 69.7% of the month's minimax-h3 completions; 2,927 outside the campaign; daily average 0 before the campaign (Nov 1–3); daily average 122 after it (Nov 7–30, outside the campaign) |

Each model percentage uses completions in its own category as the denominator. Categories are not compared with each other. The designated model was available at no charge during the campaign.

## Class B: formula table (calculated from the report)

| ID | Inputs | Formula | Result | Rounding |
|---|---|---|---|---|
| B1 | 6,749; 13,415 | 6,749 ÷ 13,415 | 50.31% | Written as about 50.3% |
| B1 | 13,415; 6,749 | 13,415 − 6,749 = 6,666; 6,666 ÷ 13,415 | 49.69% | Written as about 49.7% |
| B1 | 50 h 20 min | 50.33 ÷ 24 | 2.097 days | Written as about 2.1 days |
| B2 | Video 85% (rounding range 84.5%–85.5%); 13,415; 6,749; 6,666 | (13,415 × 84.5% − 6,749) ÷ 6,666 to (13,415 × 85.5% − 6,749) ÷ 6,666 | 68.8%–70.8% | Written only as "about 70%" |
| B3 | 6,749; 50 h 20 min | 6,749 ÷ 50.33 | About 134 per hour | 3,600 ÷ 134 ≈ one every 27 seconds |
| B4 | 33; 68 | 33 ÷ 68 | 48.53% | Written as about 49% |
| B4 | Models used, by category | Voice 6/6, video 19/35, image 8/24, text 0/3 | Total 33 | None |
| B6 | 25%, 18%, 15% | 25 + 18 + 15 | 58% | Published percentages added directly |
| B7 | Top-model share per category | Sorted low to high | Voice 25%, text 47%, image 73%, video 85% | None |
| B8 | 68; 306 | 68 ÷ 306 | 22.22% | Written as about 22% |
| B8 | 35; 68 | 35 ÷ 68 | 51.47% | Written as about 51% |
| B10 | Video success rate 98.4%, text success rate 99.9% (cases where the service was temporarily at capacity and asked the user to try again later are not counted) | (100 − 98.4) × 10; (100 − 99.9) × 10 | About 16 and about 1 not completed per 1,000 | Whole numbers |

Assumption in B2: every campaign completion is a video completion.

Caveat on B4: of the three new text models, the two qwen3.8-27b models from zaoseq were listed late in November (fp8 on Nov 25, nvfp4 on Nov 28), so they had very little time in use. 0/3 should not be read as no demand.

### List readings (not formulas)

| ID | Reading | Basis |
|---|---|---|
| B5 | The top image model, Dola-Seedream-5.5, and the top voice model, voai-tts-neo, are on this month's new-model list. The top video model, minimax-h3, and the top text model, gpt-6-sol, are not | Each category's top five checked against the report's new-model list |
| B9 | The new video models include six vcube video-processing models, and all six were used in their first month | Function read from model names only: frame-interpolation, enhance-fast, enhance-standard, restore-pro, old-film-restore-pro, sdr-to-hdr-pro. Usage is read from the bold frame on the list. Names are described, results are not |

## Class C: daily reconstruction (read from the report's chart, approximate)

Method: read the y coordinate of the SVG line on the report page, then apply (142 − y) ÷ 128 × 4000. Each value may be off by about 3. Everything in this table is a chart reconstruction, not an exact published figure. The chart assigns about 31 campaign completions to Nov 7, although the stated campaign end is Nov 6 at 23:59, Taipei time; that date assignment remains unresolved.

![“122 a day” hides a four-day spike. minimax-h3 completions per day, outside the campaign: 11/9 430, 11/10 720, 11/11 830, 11/12 680. Nov 9–12: about 90% of the total. The other 20 days averaged about 13 a day](img/MB-en.png)

| Date (Taipei) | Campaign | Outside campaign |
|---|---|---|
| 11/1 | 0 | 0 |
| 11/2 | 0 | 0 |
| 11/3 | 0 | 0 |
| 11/4 | 53 | 0 |
| 11/5 | 3725 | 6 |
| 11/6 | 2938 | 0 |
| 11/7 | 31 | 0 |
| 11/8 | 0 | 3 |
| 11/9 | 0 | 434 |
| 11/10 | 0 | 722 |
| 11/11 | 0 | 825 |
| 11/12 | 0 | 678 |
| 11/13 | 0 | 13 |
| 11/14 | 0 | 0 |
| 11/15 | 0 | 0 |
| 11/16 | 0 | 16 |
| 11/17 | 0 | 0 |
| 11/18 | 0 | 0 |
| 11/19 | 0 | 22 |
| 11/20 | 0 | 59 |
| 11/21 | 0 | 0 |
| 11/22 | 0 | 0 |
| 11/23 | 0 | 0 |
| 11/24 | 0 | 0 |
| 11/25 | 0 | 0 |
| 11/26 | 0 | 0 |
| 11/27 | 0 | 47 |
| 11/28 | 0 | 53 |
| 11/29 | 0 | 25 |
| 11/30 | 0 | 22 |
| Total | 6,747 | 2,925 |

What the table gives (approximate):

- Nov 9 about 430, Nov 10 about 720, Nov 11 about 830, Nov 12 about 680. The four days sum to 2,659, written as about 2,660.
- 2,659 ÷ 2,925 = 90.9%, written as about nine-tenths (91%).
- Nov 7–30 minus those four days leaves 20 days totaling 260 (2,925 − 6 on Nov 5 − 2,659). 260 ÷ 20 = about 13 per day.
- The report gives a post-campaign daily average of 122. Four peak days pull that average up, so read it alongside the daily curve.
- Cause of the four-day peak: unknown. The report does not explain it and we do not speculate.

## Reconciliation

| Item | Report figure | Reconstruction or sum | Gap | Status |
|---|---|---|---|---|
| Campaign completions | 6,749 | 6,747 (Class C total) | 2 | Within chart-reading error |
| Completions outside the campaign | 2,927 | 2,925 (Class C total) | 2 | Within chart-reading error |
| minimax-h3 completions for the month | 9,679 | 6,749 + 2,927 = 9,676 | 3 | Open, to be checked |

The third row is 9,679 − 6,749 − 2,927 = 3. The report does not account for these 3. We list the gap as it is and do not guess at the cause.

### Run the same check on your own data

Example: the array below is the approximate "Outside campaign" column from the table above. To check your own data, replace both daily_counts and reported_total with your daily counts and the matching published total.

```python
# Example: replace daily_counts with your own daily completions
daily_counts = [0, 0, 0, 0, 6, 0, 0, 3, 434, 722, 825, 678, 13, 0, 0,
                16, 0, 0, 22, 59, 0, 0, 0, 0, 0, 0, 47, 53, 25, 22]
reported_total = 2927  # the published figure you reconcile against

total = sum(daily_counts)
top4 = sum(sorted(daily_counts, reverse=True)[:4])

print(total, reported_total - total)     # 2925 2
print(top4, round(top4 / total * 100) if total else 0)  # 2659 91
```

Checklist:

1. Is the gap between the reconstructed total and the published figure within chart-reading error?
2. What share of the total sits in the top few days? If it is high, do not quote the average alone.
3. If components do not add up to the total, list the gap and mark it open.

## Class D: what must not be inferred

- D1: The report's "requests sent per day" chart includes requests that did not complete, so it runs higher than completions. This archive does not derive a completion rate from it.
- D2: The H3 two-region usage record published on 2026-11-24 states 9,738 clips for Nov 4–12, Japan time. It cannot be compared directly with the report's 9,679 minimax-h3 completions for November. The report uses Taipei time, counts completions, and excludes internal platform accounts. The definitions differ, and we do not speculate on the gap.
- D3: Completions are not user counts, revenue, or a model quality ranking. The 13,415 completions are a one-month sample from one platform.
- D6: The report does not publish user counts, regions, a comparison with the previous month, the number of at-capacity cases left out, or per-model quality.
- D7: The two 85% figures have different denominators. Video is 85% of all platform completions. minimax-h3 is 85% of video completions.

## Changelog

- 2026-12-03: First version, built from the four language pages of the report as verified at 2026-12-03 02:00 JST.

Full data and method (KM source page): https://km.idaeo.ai/post/ai/appletoken-monthly-report-202611?lang=en&utm_source=github_news&utm_medium=article&utm_campaign=monthly-202611&utm_content=ATM-github_news-en

Original monthly report: https://appletoken.app/announcements/10002

AppleToken is operated by 株式会社和心. Contact: appletoken@washinmura.jp

ATM-github_news-en
