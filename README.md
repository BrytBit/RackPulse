# RackPulse: Server Factory Performance Dashboard

Hi, I'm Bryton McClintock. I learned data analysis, SQL, and Tableau early in my associate degree. That gave me a solid foundation, and I've been practicing ever since.

RackPulse is one of my practice projects. It shows how data can help a server factory find problems and decide what to fix first.

**Live dashboard:** [Overview](https://public.tableau.com/app/profile/bryton.mcclintock/viz/RackPulse_Dashboard/Overview) · [Quality](https://public.tableau.com/app/profile/bryton.mcclintock/viz/RackPulse_Dashboard/Quality) · [Downtime](https://public.tableau.com/app/profile/bryton.mcclintock/viz/RackPulse_Dashboard/Downtime) · [Story](https://public.tableau.com/app/profile/bryton.mcclintock/viz/RackPulse_Dashboard/RackPulseStory)

_Data is simulated for this project._

![Overview dashboard](images/1_overview.jpg)
![Quality dashboard](images/2_quality.jpg)

## Skills in this project
- **SQL and PostgreSQL:** table design, data cleaning, joins, CTEs, and window functions
- **Tableau:** calculated fields, interactive dashboards, and a story for presenting findings
- **Python:** generating the raw data
- **Analysis:** tracing a quality drop to one line, shift, and test station, then recommending what to check

## The question
Three plants build servers on two lines and two shifts. Where is performance being lost, and what should management look at first?

## What I found (June to November 2026)
| Plant | Units built | First pass yield | Availability | OEE |
|---|---|---|---|---|
| Plant A | 12,816 | 93.2% | 92.0% | 76.6% |
| Plant B | 12,998 | 91.1% | 91.4% | 74.3% |
| Plant C | 12,537 | 93.0% | 90.0% | 74.4% |

1. **Plant B, Line 2, night shift has a Burn-In problem.** First-attempt failures rose from 1.7% in August to 14.2% in September and 17.6% in November. The next-worst line and shift averages 2.8%.
2. **Thermal shutdown is 83% of those Burn-In failures** since September.
3. **Material shortages cost Plant C 20,190 minutes**, 74% more than Plant B, the next highest.

## What I recommend
Inspect cooling and fan installation on Plant B Line 2 nights first, and review what changed around September 1. The data shows where and when the failures happen; it does not prove the cause. For Plant C, review material staging and supplier timing.

## How it works
Python generates the raw data, PostgreSQL loads and cleans it, SQL builds the summary tables, and Tableau shows the results.

The code is private. I'm happy to share my screen and walk you through it in an interview.

## Definitions
- **First pass yield:** units that passed every station on the first attempt ÷ units built
- **Availability:** run minutes ÷ planned minutes
- **Performance:** ideal minutes for the units built ÷ run minutes
- **Quality:** first-pass units as a share of units built, weighted by ideal build time
- **OEE:** availability × performance × quality

## Assumptions
- Negative downtime values are treated as sign-entry errors and made positive.
- Failures with no defect listed are kept and labeled "Not recorded."

© 2026 Bryton McClintock. All rights reserved. Please ask before reusing anything on this page.
