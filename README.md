# BuildU Data Starter

A sample dataset plus an analysis notebook for BuildU Data Analytics tickets.
Use this as the starting point — click "Use this template" on GitHub to get
your own copy, then open a PR with your work.

## What's here

- `data/sample_activity.csv` — 90 days of synthetic activity events (signup,
  login, transaction, support_request) across four regions. Realistic in
  shape, entirely synthetic — no real customer data.
- `notebooks/analysis.ipynb` — a notebook with three questions written out
  as markdown cells, each followed by an empty code cell. That's the work.

## The three unanswered questions

1. **Which event type moved the most, and in which direction?** Compare
   volume across the full 90-day window and say which `event_type` grew or
   declined the most.
2. **Is there a real regional difference?** Compare the four regions on a
   metric of your choice and say whether the difference looks meaningful or
   like noise — and how you'd tell the difference.
3. **What's driving the change?** Something in this data shifts partway
   through the window. Find it, narrow down where and when, and propose (not
   necessarily confirm) a plausible cause — then say what you'd check next
   to confirm it.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

## Submitting your work

Push your branch and open a PR against this repo — BuildU pulls the PR's
title, description, and diff straight into the ticket for review.
