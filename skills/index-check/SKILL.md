---
name: index-check
description: Use when someone doubts that Google has their pages - "is my site indexed", "my pages disappeared from Google", "new page not showing up", "crawled - currently not indexed", wrong canonical, noindex, or sitemap problems.
---

# Index check

Check up to 50 important pages, explain why any are missing from Google, and say what to fix in what order.

## Choose the pages

A page that gets clicks is in Google by definition, so a list of top pages always looks healthy. Spend most of the checks on pages that may be missing.

1. **Measure the gap.** `list_sitemaps` gives the number of submitted pages. `search_analytics` by `page` with `fetchAll` gives the pages Google has shown over the last 16 months, and over the last 28 days. A sitemap much longer than the list of shown pages means that some pages are probably missing.
2. **Fill up to 50 places:**
   - up to 10: pages the user named, the home page, and the pages with the most clicks;
   - the rest: first, pages from the sitemap that Google has never shown, taken from different sections of the site; then pages that had impressions earlier and none in the last 28 days; then pages with the fewest impressions.
3. **Sitemap closed to you?** Search the web for pages of the site, use the other two groups, and in the answer ask for the list of addresses.

Tell the user how you chose.

## Check

1. Run `batch_inspect_urls` on the list. It reports the version Google has stored, not the live page.
2. Compare the Google-selected canonical with the declared one for every page.
3. Run `list_sitemaps`, and list the child sitemaps if it is an index: errors, warnings, last download, URL counts.
4. If pages are indexed but the user says they are gone, run `compare_periods` by `page` for the last 28 days against the previous 28. An indexed page that lost positions looks missing to its owner, and the fix is different.

## Large sites

A tool reply holds about 60,000 characters, so on a large site the list of pages can be cut. The totals in the reply still cover the whole site.

1. `TRUNCATED` with advice to raise `limit` or continue from `startRow`: do that once.
2. "Output size limit reached", or rows are still missing: work by section. Take the sections from the page addresses, usually the first folder such as `/blog/` or `/products/`. Repeat the call for each main section with a filter on `page` (`contains`), largest sections first.
3. Say in the answer that the site was checked by section, which sections you covered, and which you did not. Never present a cut list as the whole site.

## Reasons and fixes

| Google says | What it means | Fix |
|---|---|---|
| Excluded by noindex | The page asks Google to stay away | Remove noindex if the page matters |
| Blocked by robots.txt | Google may not open it | Change the robots.txt rule |
| Server error, 404, soft 404 | The page fails or looks empty | Repair it, or redirect to the closest page |
| Duplicate, Google chose a different canonical | Google treats another address as the main one | Make the pages differ, or accept Google's choice and link to it |
| Crawled - currently not indexed | Google read it and did not keep it | Improve or merge the content, then add internal links |
| Discovered - currently not indexed | Google knows the address and has not read it | Add internal links and check server speed |
| URL is unknown to Google | Google never met the address | Add it to the sitemap and link to it |
| Page with redirect, alternate page with proper canonical | Normal | Nothing to fix |

Order of work: pages that had traffic and are blocked or broken; wrong canonical; crawled but not indexed; discovered or unknown; sitemap warnings.

## Answer

1. **Conclusion.** How many of the checked pages are missing, for example "7 of the 50 pages I checked are not in Google". Speak only about the checked pages, and give the size of the gap next to it. If pages also lost positions, say so here: both problems can exist at once.
2. **Not indexed.** A table: page, what Google says, what it means, clicks it used to bring. Leave out normal redirects or mention them in one line.
3. **Canonical and sitemaps.** One or two lines each, also when all is well.
4. **What to fix, in order.** Each action names its pages. The user requests indexing in Search Console with URL Inspection, after the fix.
5. **Not checked.** How many pages of the sitemap were left out. The full list is in Search Console under Indexing, Pages; offer to check more addresses from it.

## Rules for every answer

- **Site.** Call `list_sites`. Use the property of the site the user named; if both kinds exist, prefer the `sc-domain:` one. If the account has several sites and the user named none, ask which one and wait.
- **Connector.** If the Search Console tools are missing or need sign-in, say so in the first sentence and explain how to connect, then stop. Checks from outside can't replace this data. On claude.ai or in Cowork, open this plugin's page and connect plugbeam-google-search-console under Connectors; in Claude Code, run `/mcp`. The user signs in with the Google account that can see the site and keeps the Search Console checkbox ticked.
- **Periods.** Final data lags 2-3 days, so end every period on the latest final date the tools report. Compare periods of equal length in whole weeks: 7, 14, 28, or 84 days.
- **Small numbers.** With fewer than about 30 clicks in either period, say that the change in clicks is not reliable and rely on impressions.
- **Facts and guesses.** Every number comes from a tool result in this conversation. Mark every interpretation as likely or possible.
- **Google updates.** Look the dates up on the web, starting with status.search.google.com. Use the day an update was released: an entry there can open earlier, with the announcement. Overlapping dates are a coincidence in time, not proof. Without web access, say that you could not check and name no dates.
- **Wording.** Write in the user's language, for someone who is new to SEO. Explain a term in a few words the first time. Keep this plugin, its connector, and their maker out of the answer, except when explaining how to connect.
