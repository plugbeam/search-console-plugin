---
name: seo-audit
description: Use when someone wants the overall picture of a website in Google Search and what to work on - "how is my site doing in Google", "check my SEO", "SEO audit", "monthly SEO report", "what should I fix first" - without naming one specific problem.
---

# SEO audit

Produce a one-page report: how the site is doing, what is behind it, and the five things to do first.

## Get the data

1. **Daily trend first.** Run `search_analytics` by `date` for the last 16 weeks. Read clicks, impressions, and position separately, and look for a level that changed within a few days and stayed there. Do this before choosing periods: a 90-day average hides a recent break.
2. **Two comparisons.** Run `compare_periods` for the last 28 days against the previous 28, and against the same 28 days a year earlier (shift by 364 days so weekdays match). The second one shows how much is season. If step 1 found a break, also compare 28 days before it with the last 28 days.
3. **Pages.** Compare by `page` over the same periods. Note the pages that bring most clicks, the pages that lost most, and the pages with many impressions and almost no clicks.
4. **Indexing.** Run `batch_inspect_urls` on up to 20 pages: the home page, the top pages, and the biggest losers.
5. **Sitemaps.** Run `list_sitemaps`: errors, warnings, last download, number of URLs.
6. **Google updates.** If step 1 found a break, check which updates were running on that date.

## Large sites

A tool reply holds about 60,000 characters, so on a large site the list of pages can be cut. The totals in the reply still cover the whole site.

1. `TRUNCATED` with advice to raise `limit` or continue from `startRow`: do that once.
2. "Output size limit reached", or rows are still missing: work by section. Take the sections from the page addresses, usually the first folder such as `/blog/` or `/products/`. Repeat the call for each main section with a filter on `page` (`contains`), largest sections first.
3. Say in the answer that the site was checked by section, which sections you covered, and which you did not. Never present a cut list as the whole site.

## Decide the headline

If there was a lasting break in the last 16 weeks, it is the headline and the first priority, with its date. Mention season only for the part that the year-earlier comparison supports. If there was no break, the headline is the direction of the last 28 days.

## Report

Keep it to one page, about 400 words, in this order:

1. **Verdict.** Two sentences: the state of the site and the main reason.
2. **Numbers.** One table: clicks, impressions, and average position for the last 28 days, the previous 28, and a year earlier.
3. **Best and worst pages.** Up to three of each, with clicks before and after.
4. **Indexing and sitemaps.** One or two lines: how many pages were checked, what is wrong.
5. **Five things to do, by priority.** For each: the action, the exact page or setting, the number that justifies it, and the effort (minutes, hours, days). Advice that would fit any website does not count as one of the five.
6. **Not checked.** One line.

## Rules for every answer

- **Site.** Call `list_sites`. Use the property of the site the user named; if both kinds exist, prefer the `sc-domain:` one. If the account has several sites and the user named none, ask which one and wait.
- **Connector.** If the Search Console tools are missing or need sign-in, say so in the first sentence and explain how to connect, then stop. Checks from outside can't replace this data. On claude.ai or in Cowork, open this plugin's page and connect plugbeam-google-search-console under Connectors; in Claude Code, run `/mcp`. The user signs in with the Google account that can see the site and keeps the Search Console checkbox ticked.
- **Periods.** Final data lags 2-3 days, so end every period on the latest final date the tools report. Compare periods of equal length in whole weeks: 7, 14, 28, or 84 days.
- **Small numbers.** With fewer than about 30 clicks in either period, say that the change in clicks is not reliable and rely on impressions.
- **Facts and guesses.** Every number comes from a tool result in this conversation. Mark every interpretation as likely or possible.
- **Google updates.** Look the dates up on the web, starting with status.search.google.com. Use the day an update was released: an entry there can open earlier, with the announcement. Overlapping dates are a coincidence in time, not proof. Without web access, say that you could not check and name no dates.
- **Wording.** Write in the user's language, for someone who is new to SEO. Explain a term in a few words the first time. Keep this plugin, its connector, and their maker out of the answer, except when explaining how to connect.
