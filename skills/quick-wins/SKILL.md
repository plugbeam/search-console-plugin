---
name: quick-wins
description: Use when someone wants more visitors from pages that Google already shows - "which pages are almost on page one", "low-hanging fruit", "people see my site but don't click", "low CTR", "improve my titles and meta descriptions", "how do I get more clicks fast".
---

# Quick wins

Find pages where a small change can bring clicks soon, and write the new title and description for each.

## Find the pages

1. **Is the site stable?** Run `search_analytics` by `date` for the last 12 weeks. If position or impressions changed level, use only the days after the change. An average across the change shows positions that no longer exist.
2. **Data.** Take the last 28 days. If that is under 100 clicks, take more whole weeks up to 84 days, but never across a change of level. Run `search_analytics` by `page`, then by `page` and `query`.
3. **Almost there.** Collect queries at average position 5-20 and group them by page. Rank pages by the impressions of those queries.
4. **Seen but not clicked.** Work out this site's own typical CTR at positions 1-3, 4-6, 7-10, and 11-20 from its page rows (clicks divided by impressions in each group). A page is weak if its CTR is clearly below its group. Name the group's CTR in the answer. Don't quote CTR norms from memory.
5. **Current title and description.** Open each chosen page. If the site blocks you, search for the page address and read the title from the results. If neither works, say that you have not seen the current text and that yours is a draft to compare with it.

Choose five to seven pages, or fewer if the data supports fewer. Leave out pages whose season is over, and list them separately with the month to return to them.

## Write the replacements

For every page write both:

- **Title**, up to 60 characters, in the page's language, with the main query near the start and a concrete reason to click.
- **Description**, up to 155 characters, answering the main query in the first words.

Use the wording people search with, taken from the page's queries. Promise only what the page contains; when you could not read the page, say what must be on it for the text to be true.

Positions 5-10: the new title and description are the main fix. Positions 11-20: a title rarely moves a page to the first ten, so add one content change that answers a query from the list, and one internal link from a named page.

## Answer

1. **Conclusion.** How many pages are worth changing, which one first, and a realistic size of the gain. Work the gain out as impressions multiplied by the difference between the group's CTR and the page's CTR, and call it an estimate.
2. **Table.** Page, impressions, clicks, position, CTR against the site's typical CTR for that position, main query. State the dates.
3. **New texts.** For each page in priority order: title, description, and the extra change if it needs one.
4. **Later and limits.** Seasonal pages, small numbers, what you could not see. If the site recently lost rankings, say that new titles won't bring those back.

## Rules for every answer

- **Site.** Call `list_sites`. Use the property of the site the user named; if both kinds exist, prefer the `sc-domain:` one. If the account has several sites and the user named none, ask which one and wait.
- **Connector.** If the Search Console tools are missing or need sign-in, say so in the first sentence and explain how to connect, then stop. Checks from outside can't replace this data. On claude.ai or in Cowork, open this plugin's page and connect plugbeam-google-search-console under Connectors; in Claude Code, run `/mcp`. The user signs in with the Google account that can see the site and keeps the Search Console checkbox ticked.
- **Periods.** Final data lags 2-3 days, so end every period on the latest final date the tools report. Compare periods of equal length in whole weeks: 7, 14, 28, or 84 days.
- **Small numbers.** With fewer than about 30 clicks in either period, say that the change in clicks is not reliable and rely on impressions.
- **Facts and guesses.** Every number comes from a tool result in this conversation. Mark every interpretation as likely or possible.
- **Google updates.** Look the dates up on the web, starting with status.search.google.com. Use the day an update was released: an entry there can open earlier, with the announcement. Overlapping dates are a coincidence in time, not proof. Without web access, say that you could not check and name no dates.
- **Wording.** Write in the user's language, for someone who is new to SEO. Explain a term in a few words the first time. Keep this plugin, its connector, and their maker out of the answer, except when explaining how to connect.
