# Sales Pipeline Analysis in Excel

This is my first Excel project. I used a practice dataset of 8,800 sales deals to answer 10 business questions. I also built a one-page dashboard.

![Dashboard](Dashboard.png)

## How I made this project (AI-assisted)

I wanted to work like a real data analyst, so I made this a client project. I used AI to help me learn, and I want to be open about how.

- **AI as the client:** I asked an AI assistant (Claude) to act as a client. The client is Alex Morgan, Head of Sales Operations at Maven Tech. The AI wrote the business problem and 10 questions. You can read them in [`Client_Brief.pdf`](Client_Brief.pdf).
- **AI as a senior data analyst:** I asked the AI to act as a senior data analyst and tell me, file by file, which columns to check for blanks and duplicates. You can read it in [`Data_Cleaning_Checklist.pdf`](Data_Cleaning_Checklist.pdf).
- **My part:** I cleaned the data, built every pivot table, formula, chart and the dashboard in Excel, checked the numbers, and wrote the findings.

The AI guided me and explained steps when I was stuck. I did the work in Excel myself and I can explain every sheet.

## What I did

1. **Cleaned the data.** I kept a Cleaning Log sheet with every change. For example, I fixed 1,480 wrong product names (GTXPro to GTX Pro), spelling mistakes, and checked for duplicates. I left blanks blank for open deals.
2. **Answered 10 questions.** I used pivot tables, XLOOKUP and formulas. Each question has its own sheet (Q1 to Q10) with a finding and an action.
3. **Built a dashboard.** It has 7 KPI cards, 8 charts and 3 slicers (region, product, quarter).

The client's problem, and my answer

Alex's leadership team felt sales were "fine", but they could not prove it. He had three worries. This table shows what I found for each one.

Alex's worry	What the data says
1. "We don't know why we lose deals. Is it price or product?"	Not price: won deals closed at 99.82% of list price. Not product: win rates are close for all products (60.00% to 64.84%). Deals that close fast are lost more often: 53.5% won in 7 days, against 68.6% after 60 days.
2. "We have no fair way to compare agents, managers and regions."	Regions are close on win rate (62.56% to 63.94%), so the gap in revenue comes from deal volume, not skill. One agent, Darcel Schlecht, brings 11.53% of all won revenue (349 deals), which is a risk worth watching.
3. "What revenue can we expect from the open deals?"	About 2.46M (cautious) to 3.14M (optimistic) from the 2,089 open deals.

## Key findings and what I recommend

**1. We win 63 out of every 100 closed deals.**
We won 4,238 deals and lost 2,473. The win rate is 63.15% and won revenue is 10.0M.
*Recommendation:* Use 63% as the base rate for planning, and track it every quarter.

**2. Three products bring most of the money.**
GTX Pro, GTX Plus Pro and MG Advanced make 83.5% of won revenue. Cheap products win many deals but earn little (for example, MG Special: 793 deals, only 43,768 in revenue).
*Recommendation:* Put the most sales effort on GTX Pro and GTX Plus Pro. Check if the time spent on low-value products is worth it.

**3. Deals that take longer are won more often.**
Deals closed within 7 days were won 53.5% of the time. Deals that took more than 60 days were won 68.6% of the time.
*Recommendation:* Do not rush deals just to close them fast. Look at why quick deals are lost more often.

**4. Our agents do not give big discounts.**
Won deals closed at 99.82% of the list price, only 0.18% below. No product or agent stands out.
*Recommendation:* Keep the current pricing rules. Check the ratio every quarter, and look at single deals that close far below list price.

**5. The 2,089 open deals could bring about 2.46M to 3.14M.**
The cautious number (2.46M) uses only Engaging deals. The higher number (3.14M) also counts Prospecting deals.
*Recommendation:* Plan targets around 2.46M and treat the rest as extra. Track the win rate of Prospecting deals separately, because they are at the earliest stage.

## Limits of this project

- The data is fictional practice data, so the results show my method, not real company performance.
- Qtr1 has only March data.
- Some groups are small. For example, GTK 500 has only 25 closed deals.
- Open deals have no close date, so I can not say when that revenue will arrive. The expected revenue also assumes open deals close at list price.
- The Open Deals, Actual vs List and Expected Revenue cards, the treemap and the Pareto chart show full-year numbers. They do not change with the slicers.
- The charts show patterns, not causes.

## Files in this repository

| File | What it is |
|---|---|
| `CRM_Analysis.xlsx` | The full workbook: Cleaning Log, Q1 to Q10 sheets and the dashboard. Please open it in desktop Excel, because slicers and pivot tables do not work in the GitHub preview. |
| `Dashboard.png` | Screenshot of the dashboard |
| `Client_Brief.pdf` | The client's email and the 10 questions, and how I set up the project |
| `Data_Cleaning_Checklist.pdf` | My file-by-file plan for checking blanks and duplicates |
| `Data/` | The cleaned CSV files |

Original data: Maven Analytics, CRM Sales Opportunities (free practice dataset).

**Tools:** Excel (pivot tables, XLOOKUP, slicers, charts, conditional formatting).
