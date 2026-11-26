# opportunity-rank

A personalized computer-science-related job/internship recommendation system that filters real job postings down to the ones a user is eligible for, learns their preferences from hand-labeled feedback, and ranks every posting by predicted interest.

## Why?

I am currently in the process of searching for a software engineering internship. From my experience, looking through a specific company's job postings on their career page was complicated and time-consuming. Websites that congregate job postings, such as earlycareerradar.com, are useful to some extent but are inevitably built to serve job seekers broadly. With breadth comes a cost: the more industries a search engine tries to cover, the less it can tailor to a user's specific needs or interests. I wanted to build something narrow enough to actually reflect what I was looking for.

## What it does

1. Pulls real job postings from 22 companies (including Stripe, Anthropic, Databricks, SpaceX, Anduril, Figma, and DoorDash) via the Greenhouse public API, keeping 1,818 computer-science-related roles
2. Filters those postings down to an eligible pool based on the user's stated seniority, programming language, and topic keywords
3. Asks the user to label each eligible job as "really interested" or not, showing its location, team area, and posting link (in practice, this would look more like a button next to each job posting)
4. Trains a logistic regression model on those real labels, falling back to a keyword rule for jobs the user hasn't labeled
5. Ranks *all* jobs — including ones never manually reviewed — by predicted interest

## Architecture

```
import_jobs.py   → fetches, filters, cleans real postings → data/jobs.json
models.py        → Job schema; load/save for jobs, labels, preferences
preprocessing.py → tokenization (stopwords, stemming)
search.py        → TF-IDF and cosine similarity from an earlier version with a
                   live search query; not used in the current pipeline
ml.py            → feature extraction (39 features) + logistic regression training
main.py          → orchestrates: filter → label → train → rank
evaluate.py      → train/test split, accuracy, confusion matrix, baseline comparison
```

## Results

Evaluated only on jobs the user labeled by hand (52 labels), since the fallback labels come from a keyword rule and would only test whether the model can reproduce that rule.

- **82% accuracy** on a held-out test set, vs. **64%** for a majority-class baseline that always predicts "not interested" — roughly halving the error rate
- **Precision: 100%** (every job it recommended was one the user wanted)
- **Recall: 50%** (it found half of the jobs the user wanted)

The test set is only 11 jobs, so each prediction moves accuracy by about 9 points. These numbers are directionally encouraging, not precise.

Across all 52 labels, 71% are "not interested," so this test split happened to have a below-average baseline (64%); on a more typical split, the model's improvement over the baseline would likely be smaller.

## Key design decisions

**Eligibility filtering vs. personalization are different problems.** Searching for jobs is a fairly binary process. There are hard eligibility constraints (topic, seniority, language) that bar candidates from applying at all. Early versions of opportunity-rank chose which jobs to label using a live search query, so the user was often asked to label jobs they weren't qualified for, like senior and staff roles — spending labels on decisions that were obvious. The live query was replaced with an eligibility filter, so every label goes toward a job the user could actually apply to.

**Eligibility significantly outweighs personal preferences.** Beggars can't be choosers. Candidates can't afford to be dissuaded from applying just because of preferences, because the job market — especially jobs related to computer science — is really competitive. The introduction of the eligibility filter brought on a significant design flaw: most users would mark "interested" in any job they were eligible for. This meant the regression model couldn't learn much about a user's actual preferences. But a candidate can't possibly apply to every single job posting they're eligible for in the world — so the real question was never just eligibility, it's priority. This led to a conclusion: users shouldn't label jobs based on whether they're "interested," but on whether they're "*really* interested" — reserving a "yes" for jobs worth prioritizing over other eligible options, not just ones they'd technically take.

## What I learned

I assumed job search would work like music recommendations, where people have preferences they can't easily explain, so a model would add a lot. Building it showed me otherwise. Most of what matters in an internship search — location, seniority, language — is explicit and better handled by filters than learned by a model. When I looked at my own rejections, most were simply international roles, something I could have filtered on directly. Large job sites make machine-learned ranking work because they have millions of users' behavior to learn from; for one person with a few dozen labels, the filters do most of the work.

The lesson I'm taking away is to test the core assumption cheaply before building the full system. Labeling 30 postings in a spreadsheet and checking whether my rejections were explained by things I could just filter on would have told me in an afternoon what took weeks to find.

## Current features (39 total, across five categories)

- **Topic (8):** keyword matches in the description (python, machine, learning, algorithms, mathematics, statistics, backend, frontend — "machine" and "learning" are checked as separate words)
- **Seniority (3):** entry / mid / staff+, from the title (one-hot)
- **Company (22):** one flag per company (one-hot)
- **Region (2):** US West Coast / East Coast flags
- **Team/product area (4):** payments/billing, infrastructure/platform, security/risk, data/ML/AI — keywords chosen from real word-frequency counts, non-exclusive

## Known limitations

- Real labeled data is small (52 labels), so specific learned weights should be treated as directionally suggestive, not reliable
- About 1,766 of 1,818 training labels come from the fallback keyword rule, so the model partly learns to reproduce that rule
- `evaluate.py` trains on real labels only, while `main.py` trains on real plus fallback labels, so the evaluated model isn't exactly the production model
- No US vs. international location feature, even though that is the strongest pattern in the current labels
- Team-area keywords use substring matching, so short keywords like "ai" match inside other words and the data/ML/AI flag fires on nearly every job
- Company flags make up 22 of 39 features, and many companies have only one or two labeled jobs
- Seniority is matched in descriptions as well as titles, so a senior posting that says "interns should not apply" can pass the filter
- Seniority collapses "intern" and "new grad" into one feature, despite being separate stated preferences
- No live UI — everything runs via terminal prompts
- Salary/employment_type fields exist in the schema but are almost always null from Greenhouse and unused in features

## Possible future work

- Add a US vs. international location feature
- Fix team-area matching to use whole words
- Use cross-validation and a stratified split for a more stable evaluation
- Try `class_weight='balanced'` to improve recall on the rarer "interested" class
- Richer NLP (semantic similarity instead of exact keyword matches)
- Real behavioral signals (clicks/saves/applies) instead of manual labeling
- An actual UI, so labeling and browsing aren't terminal prompts
