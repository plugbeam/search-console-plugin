---
name: ai-visibility
description: Use when someone asks whether or how their website appears in Google's AI answers - AI Overviews, AI Mode, generative AI in Discover - which pages are shown there, whether it is growing, or whether AI answers are taking their clicks.
---

# Visibility in Google's AI answers

Show how often Google's AI features show the site, which pages, and whether a change is about AI or about the site's search results as a whole.

## What the data can and can't say

`scope="generativeAi"` covers AI Overviews, AI Mode, and generative AI in Discover together. It starts on 2026-05-18. It has no positions and no queries, and it does not separate AI Overviews from AI Mode. The ordinary numbers (`scope="overall"`) already include it. It says nothing about ChatGPT, Perplexity, or other assistants.

## Get the data

1. **Trend.** Run `search_analytics` by `date` for both scopes from 2026-05-18 to the latest final date. Add them up in 28-day blocks counted back from the latest date. For each block: AI impressions, AI clicks, all impressions, and the AI share of all impressions. Look for days when the level changed.
2. **Pages.** Run `search_analytics` by `page` with the AI scope for the last 28 days, and `compare_periods` by `page` against the previous 28. A list for the whole time since May mixes pages that have already disappeared with those shown now.
3. **Pages against ordinary search.** For the same 28 days get all impressions of the top AI pages, and work out the AI share for each.
4. **Discover.** Repeat the totals with `type="discover"`.
5. **Google updates**, if the level changed on a clear date.

## Read it

- AI and all impressions fall together, share stable: the site lost visibility in general. Name that as the cause to work on.
- AI falls, all impressions hold, share drops: the change is in the AI features.
- AI grows while clicks fall: AI answers may be taking clicks. This is only possible, not proven, because there is no query data.

## Answer

1. **Conclusion.** Yes or no, how many impressions and clicks in the last 28 days, growing or shrinking, and whether that is AI only or the whole search.
2. **Trend table.** The 28-day blocks with the AI share.
3. **Pages now.** Up to seven: AI impressions in the last 28 days and the previous 28, clicks, AI share of the page's impressions. Then the pages that gained and lost most.
4. **What to do.** Up to three actions tied to named pages.
5. **What the data can't show.** One or two lines from the section above that matter for this question.

## Rules for every answer

- **Site.** Call `list_sites`. Use the property of the site the user named; if both kinds exist, prefer the `sc-domain:` one. If the account has several sites and the user named none, ask which one and wait.
- **Connector.** If the Search Console tools are missing or need sign-in, say so in the first sentence and explain how to connect, then stop. Checks from outside can't replace this data. On claude.ai or in Cowork, open this plugin's page and connect plugbeam-google-search-console under Connectors; in Claude Code, run `/mcp`. The user signs in with the Google account that can see the site and keeps the Search Console checkbox ticked.
- **Periods.** Final data lags 2-3 days, so end every period on the latest final date the tools report. Compare periods of equal length in whole weeks: 7, 14, 28, or 84 days.
- **Small numbers.** With fewer than about 30 clicks in either period, say that the change in clicks is not reliable and rely on impressions.
- **Facts and guesses.** Every number comes from a tool result in this conversation. Mark every interpretation as likely or possible.
- **Google updates.** Look the dates up on the web, starting with status.search.google.com. Use the day an update was released: an entry there can open earlier, with the announcement. Overlapping dates are a coincidence in time, not proof. Without web access, say that you could not check and name no dates.
- **Wording.** Write in the user's language, for someone who is new to SEO. Explain a term in a few words the first time. Keep this plugin, its connector, and their maker out of the answer, except when explaining how to connect.
