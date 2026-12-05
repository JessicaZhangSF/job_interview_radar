---
name: company-research-brief
description: Write a one-page research brief about a target company for Jessica's job search. Use when Jessica asks to research a company, prepares for an interview, or the agent needs company context from the Target Companies database.
---

# Company research brief

## Inputs

- Company name (required)
- This company's row in the Target Companies database, if it exists
- Public material in notes/, if any
- Names Jessica already knows at the company, if she wrote them down

## Rules

1. Read the database row and notes/ first.
2. Attach a source link and a date to every fact. If you cannot point to a source, write "Unknown / needs confirmation".
3. Prefer the last 90 days for news and for Reddit or X posts. Older items are fine for the latest funding round, headquarters, and employee size.
4. Score each Reddit or X post on its own. Use only posts you can actually open.
   - 🟢 positive
   - 🟡 mixed, thin, or worth a second look
   - 🔴 negative
5. "People" means names on a public team or about page, plus names Jessica already supplied. Do not guess mutual connections.
6. San Francisco means the headquarters city is San Francisco. Other Bay Area cities are not San Francisco. If headquarters is elsewhere, say whether there is a real San Francisco office.
7. When two sources disagree, name both and leave the field unknown rather than picking one.
8. A headcount from PitchBook or LinkedIn is softer than a filing or a company statement. Say which kind of source it is.

## What to look up

- Stage
- Funding: latest round, amount, investors, date
- Latest news: up to 3 items
- Reddit and X mentions, each with 🟢, 🟡, or 🔴
- Headquarters city, and whether that city is San Francisco
- Employee size: a number or a range, with the date of that figure
- Hiring: open-role count when you can find it, then "hiring a lot", "hiring some", or "hiring little"

Hiring a lot means many open roles for the company's size, or a clear recent hiring push. Hiring little means a quiet careers page, a hiring freeze, or a recent layoff without a rebound.

## Where to write

Update the company's row in the Target Companies database, then put the brief on the page.

Table fields:

| Field | What to store |
| --- | --- |
| Stage | Seed, Series A, Series B, Series C, Series D, Growth, or Public |
| Funding | One or two sentences, with the date |
| HQ City | City name |
| San Francisco | Yes, No, or Unknown |
| Employee Size | Number or range, and the date of that figure |
| Hiring | Hiring a lot, Hiring some, Hiring little, or Unknown |
| Sentiment | Positive, Mixed, Negative, or Unknown. This is the overall circle. |
| Latest News | Up to 3 items, short enough to scan |
| Last Updated | The date of this pass |

The posts themselves stay on the page. They go stale faster than the row.

## Output

### One-line summary

### Stage and funding

### Headquarters

San Francisco: yes / no / unknown. Name the city. If headquarters is elsewhere, say whether they have a real San Francisco office.

### Size and hiring

Employee size. Are they hiring a lot? Include the careers-page count when you have it.

### Latest news

Up to 3 items, each with a date and a link.

### What people are saying

One line per post: 🟢 or 🟡 or 🔴, Reddit or X, one sentence, date, link. Then one overall circle for the database row. If no post was opened, the overall circle is unknown.

### People

Public names relevant to a data role, and anyone Jessica already knows. If there are none, say so.

### Sources
