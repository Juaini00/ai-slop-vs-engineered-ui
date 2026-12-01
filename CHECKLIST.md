# Review gate: anti-slop checklist

Run on a rendered screenshot at 1440×900. Every "No" blocks the screen.

| # | Check | One prompt | Rebuilt slop (before) | Final (after) |
|---|---|---|---|---|
| 1 | Can you say in one sentence what this screen is for? | No | No | Yes: what happened, what to do |
| 2 | Is exactly one metric visually the most important? | No (4 equal cards) | No (4 equal cards) | Yes (Collected today) |
| 3 | Does every delta name what it compares to? | No ("bulan ini") | No ("+12.5%" on all four) | Yes |
| 4 | Does the chart have a value axis and a unit? | No | No | Yes |
| 5 | Is colour used only for brand surfaces and status? | No (gradient, neon) | No (gradient, glow, neon) | Yes |
| 6 | No decorative badges ("New", "Pro", "Beta", "AI Powered")? | No (Upgrade card) | No | Yes (only Disputes count) |
| 7 | Real icons, no emoji as UI icons? | No | Yes | Yes |
| 8 | Status shown as dot + text, not a coloured pill in every column? | No | No | Yes |
| 9 | Every action is a real button with a verb ("Submit evidence")? | Partly | No ("Explore more insights →") | Yes |
| 10 | If there is AI: grounded in data, shows sources, needs approval, states limits? | — (none) | No (generic insight card) | Yes |
| 11 | One language in the UI? | Yes (Indonesian) | Yes (English) | Yes (English) |
| 12 | Numbers in columns line up (tabular digits)? | No | No | Yes |
| 13 | Navigation follows user jobs, not database tables? | No | No | Yes |

The first two columns fail most checks for the same reason: nothing in the request told the model what the screen was for, so it produced the most common dashboard it has seen.
