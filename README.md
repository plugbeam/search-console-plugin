# Google Search Console SEO by Plugbeam

Ask Claude about your website's Google traffic in plain language and get an answer you can act on: what happened, how sure we can be, and what to do first.

The plugin has two parts:

- **A read-only connector** to your Google Search Console data.
- **Five skills** that tell Claude how to analyze that data: which periods to compare, what to rule out, and how to report the result.

You don't need to know the skill names. Ask a question and Claude picks the right one.

## What you can ask

| Skill | Example question |
|---|---|
| `seo-audit` | "How is example.com doing in Google, and what should I fix first?" |
| `traffic-drop` | "My Google traffic fell last month. What happened?" |
| `quick-wins` | "Which pages are almost on page one? Suggest better titles." |
| `ai-visibility` | "Does Google show my site in AI Overviews and AI Mode?" |
| `index-check` | "Are my important pages indexed? What is blocking the rest?" |

Claude answers in the language you write in.

## Set up

1. Install the plugin.
2. Connect the bundled **plugbeam-google-search-console** connector. On claude.ai and in Cowork, open the plugin's page and connect it under **Connectors**. In Claude Code, run `/mcp` and choose the server.
3. Sign in with a Google account that has access to your site in Google Search Console, and keep the Search Console checkbox ticked on Google's consent screen.

Your site has to be added to and verified in [Google Search Console](https://search.google.com/search-console) first.

## What it can't do

- It can't change anything. It doesn't edit your site, submit sitemaps, or request indexing.
- Search Console data covers about the last 16 months, and final numbers arrive 2-3 days late.
- Data on Google's AI answers starts on 2026-05-18 and has no positions or search queries.
- On sites with little traffic, many conclusions are only hints. Claude is told to say so.

## What data goes where

- **Claude to the connector:** the inputs of each request, such as your site's address, dates, filters, and page addresses to inspect. They go to `gsc.plugbeam.com`, which asks Google's Search Console API for the data.
- **The connector to Claude:** search performance, indexing status, and sitemap status for your sites. Search Console data is not stored by the connector.
- **Kept by the connector:** your Google account ID in pseudonymized form, your email address, encrypted Google sign-in tokens, and usage records (which tool was called, when, and whether it worked).
- **Web search and page fetches:** if web access is on in Claude, the skills may ask Claude to look up Google's published update dates or to open pages of your site. That uses Claude's own web tools, not the connector.

The skills are plain text. The plugin contains no scripts, hooks, or programs.

To stop access, remove the connector in Claude and revoke it in your [Google account permissions](https://myaccount.google.com/permissions). The full policy is at [plugbeam.com/privacy](https://plugbeam.com/privacy/).

## Who makes it

Plugbeam is a product of Spriteforce LLC. It is an independent product and is not affiliated with or endorsed by Google. Google and Google Search Console are trademarks of Google LLC.

Questions: support@plugbeam.com

## License

MIT. See [LICENSE](LICENSE).
