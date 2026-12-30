# Sweep: open jobs in India that fit your résumé

**Live:** [sweep-beta.onrender.com](https://sweep-beta.onrender.com), free and without an account · Built by [Kartik Verma](https://portfolio-three-eta-4d4bmrxyb3.vercel.app)

You upload a résumé, or type in a job title, your years and a few skills. Sweep shows what it understood, you correct it, and it lists the open jobs that fit, best first, with a link to each company's own page. It isn't only for software: nurses, accountants, teachers and branch managers get their own lists too.

It searches more than 61,000 open jobs in India, read from over 2,000 company job boards and feeds.

> **The code here is older than the site.** This repository is a snapshot from November 2026, with private data removed. The live site has been rebuilt since, in a private repository. This page describes the live site. The snapshot has its own guide in [docs/scraper.md](docs/scraper.md).

## How it works

1. **Reading the résumé.** A self-hosted Qwen3-8B answers two questions about the text, held to a JSON Schema at temperature 0. Any value that doesn't stand in the résumé is thrown away.
2. **Counting in Python, not in the model.** Asked for years of experience, the model was off by three years or more on 12 of 52 test résumés. Now it only returns the dates, and Python does the counting. That got all 52 right.
3. **Searching a local copy.** A timer reads all the boards every four hours into SQLite, and the busiest ones every hour. A search reads that copy, so no visitor waits for 2,000 websites.
4. **Ranking.** Rules score skills, job titles, years and place. A small embedding model (Qwen3-Embedding-0.6B) also compares the meaning of the profile with each job.

## Where it runs

| Part | Where | Why there |
|---|---|---|
| Website (Flask) | Render, free tier | Pages, sessions and limits |
| Résumé reader (Qwen3-8B, Ollama) | Modal GPU, off when idle | Reading takes seconds on a GPU and minutes without one |
| Search server, job queue, embedding model | Oracle Cloud, 2 cores, 12 GB | A search goes on when the visitor closes the tab |

Everything fits into free tiers. No source is paid, and the site has no ads and no tracking script. The PDF is deleted right after reading. The [privacy page](https://sweep-beta.onrender.com/privacy) says what is kept and for how long.

## How I check if it's any good

A change to the ranking has to pass a test whose rules are written down before the results are in. Raters score the jobs without knowing which version found them. They are AI raters and the people are made up, so the numbers compare versions. They don't promise anything to a real person.

| Question | Result |
|---|---|
| Does comparing by meaning help? | For 7 test people, bad jobs in the first 20 fell from 64 to 39 in total, and good ones rose from 46 to 54 |
| Is a "Strong match" a good job? | In 62 of 100 cases, over 5,952 rated jobs and 205 résumés. For the lowest group it's 17 of 100 |
| Is the right job title taken from a résumé line? | 136 of 150 everyday titles, up from 89 |

Changes that fail usually come out again. Two attempts to show people more jobs were built, failed their check and never went live.

**What's still weak:** Sweep works best for software. In other fields a "Strong match" is no better than a "Good match" yet, and some trades still get poor lists.

## In this repository

- `sweep/`: the website
- `sources/`, `scraper.py`: reading job boards and scoring
- `auto-apply/`: turning a résumé into a search profile
- `bench/`: the test harness
- `deploy/`: the services on Modal and Oracle Cloud

The names in example profiles and tests are made up. A few tests need the private repository's environment and fail in a fresh clone.
