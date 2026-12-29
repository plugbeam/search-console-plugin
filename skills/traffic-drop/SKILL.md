---
name: traffic-drop
description: Use when a website's Google traffic, clicks, impressions, or rankings fell and someone wants to know why - "my traffic dropped", "nobody comes from Google anymore", "we lost our positions", "did a Google update hit us", "what happened to my site last month".
---

# Traffic drop

Find when the drop started, how wide it is, what kind of drop it is, and the most likely cause. Name the cause only after the steps below; the first explanation that fits is often season or an update, and both need checking.

## Investigate

1. **Start date.** Run `search_analytics` by `date` for the last 16 weeks. Compare weekly averages of clicks, impressions, and position separately. Name the day each one changed level. There can be more than one step, and impressions and position can break on different days: report each step with its date.
2. **Clean baseline.** Take the 28 days before the first step. Mark days with clicks at least twice the typical day. Check by `page` and `country` what produced them and whether impressions rose too. If such days exist, state how much they inflate the baseline and give the drop with and without them.
3. **Before and after.** Compare those 28 days with the last 28 final days. If there were two steps, also give the average of the weeks between them.
4. **Whole site or some pages.** Run `compare_periods` by `page`. Count how many of the 20 pages with the most impressions before the drop lost impressions, and what share of the lost clicks the top five losers hold.
5. **Kind of drop.** For each step:
   - Impressions fell, position held: people search less, or Google shows the site for fewer searches. Season fades over weeks and repeats a year earlier; a fall within a day or two is not season.
   - Position got worse: the site lost rankings. Confirm on the main queries and pages, because average position also moves when the mix of searches changes.
   - Impressions and position held, CTR fell: the search page or the snippet changed.
6. **Season.** Compare with the same 28 days a year earlier (shift by 364 days). Say which part of the drop season explains.
7. **Where.** Compare by `country` and by `device`.
8. **Technical causes.** Inspect the home page and the five biggest losers with `batch_inspect_urls`.
9. **Google updates.** Look up every update that ran within a week of each step, with start and end dates.

## Answer

About 400 words, in this order:

1. **Conclusion.** Two or three sentences: when the drop started, whether it is the whole site, the most likely cause, and how confident you are.
2. **Numbers.** One table with periods named: before, after, and between the steps if there were two. Clicks, impressions, average position.
3. **Evidence.** One line each: start date, breadth, kind of drop, baseline spikes, countries and devices, season, updates.
4. **Ruled out.** What the data speaks against.
5. **What to do.** Three to five actions in order, each tied to a finding and naming pages or settings. Say what to leave alone and when to look again.
6. **Not checked.** For example manual actions and security issues, which the user can open in Search Console.

## Rules for every answer

- **Site.** Call `list_sites`. Use the property of the site the user named; if both kinds exist, prefer the `sc-domain:` one. If the account has several sites and the user named none, ask which one and wait.
- **Connector.** If the Search Console tools are missing or need sign-in, say so in the first sentence and explain how to connect, then stop. Checks from outside can't replace this data. On claude.ai or in Cowork, open this plugin's page and connect plugbeam-google-search-console under Connectors; in Claude Code, run `/mcp`. The user signs in with the Google account that can see the site and keeps the Search Console checkbox ticked.
- **Periods.** Final data lags 2-3 days, so end every period on the latest final date the tools report. Compare periods of equal length in whole weeks: 7, 14, 28, or 84 days.
- **Small numbers.** With fewer than about 30 clicks in either period, say that the change in clicks is not reliable and rely on impressions.
- **Facts and guesses.** Every number comes from a tool result in this conversation. Mark every interpretation as likely or possible.
- **Google updates.** Look the dates up on the web, starting with status.search.google.com. Use the day an update was released: an entry there can open earlier, with the announcement. Overlapping dates are a coincidence in time, not proof. Without web access, say that you could not check and name no dates.
- **Wording.** Write in the user's language, for someone who is new to SEO. Explain a term in a few words the first time. Keep this plugin, its connector, and their maker out of the answer, except when explaining how to connect.
