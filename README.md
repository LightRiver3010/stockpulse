# StockPulse

An S&P 500 stock news summarizer that pulls recent coverage, tracks 5-day sentiment shifts with Claude Haiku 5.5, and turns obnoxious financial headlines into quick, plain-English takeaways. Built on DeepSpace, SQLite, Exa, and Claude Haiku; made by Jimmy Savaryn.

**[Try StockPulse Live](https://stockpulse.app.space)** *(includes a read-only Guest demo mode—no account needed)*

## Motivation
As a CS major with an Econ minor, I wanted to get more involved with stocks and investing. From everyone I talked to, however, the main sentiment seemed to be "you have to keep up with the news." As a CS major, I don't always have time to read articles with conflicting opinions and reason what's valuable and what's not. So, I created StockPulse.

## Summary
StockPulse searches for news about stocks users select (within the S&P 500) and summarizes the sentiment with Claude Haiku 5.5. It gives a general overview of what's going on without hours spent searching for articles—plus a 5-day view of whether a company's outlook is improving, steady, or worsening. The information might not be sufficient for day traders, but StockPulse is designed for people like me who want to start investing without getting overwhelmed by trying to stay "up to date;" it's something I can actually see myself using.

## Data Engineering & Pipeline
Under the hood, StockPulse runs a scheduled ingestion and summarization pipeline designed to stay cheap and reliable in SQLite:

- **48-Hour News Scraping & Highlight Extraction —** Pulls up to 5 recent articles per ticker from the past 48 hours using the Exa search API, grabbing relevant text highlights instead of full web pages.
- **85% Lower Monthly Search Spend —** Instead of fetching news per user, the pipeline deduplicates tickers across every user's watchlist, skips anything already summarized within a 4-hour freshness cache in SQLite, and runs on a weekday-only post-market cron (since the market isn't open on weekends anyways).
- **Claude Haiku 5.5 with 5-Day Rolling History —** Passes today's article highlights alongside up to 5 prior dated summaries from SQLite for Claude Haiku 5.5 to compare today's news against recent context and classify sentiment (`negative` to `positive`) and 5-day trend (`improving`, `steady`, or `worsening`).
- **5-Key JSON Validation & Per-Ticker Isolation —** Every Haiku response is validated against a 5-key JSON contract (`summary`, `sentiment`, `trend`, `keyTopics`, `sourceCount`) before adding to SQLite so incorrect output never corrupts the stored data. Each ticker also runs inside its own `try/catch` block so one failing stock never crashes the rest of them.

## DeepSpace Tools Used
I built StockPulse using several of DeepSpace's tools:
1. **Records & Schemas (SQLite)** - Typed schemas to define stored data (`summaries` and `watchlist`) with row-level permissions (`userBound` ownership on watchlists, shared read access on summaries).
2. **AI (`Claude Haiku 5.5`)** - The core of the pipeline, it's the model that summarizes all the news highlights. Without it, the project wouldn't be overly useful.
3. **Cron** - Weekday post-market schedule (`30 17 * * 1-5`, `America/New_York`) to run the Exa + Haiku pipeline automatically after trading hours end.
4. **User Auth & Roles** - Handles OAuth logins for personal watchlists, including a read-only **Guest** role so visitors can explore a live demo without signing up.
5. **DeepSpace CLI** - Simple, but obvious. Used the commands to run locally and deploy straight to production. I appreciate how simple the commands were; I didn't need to have a reference sheet to cross-reference.

## Agent Usage
I used Google Antigravity (Hydrogen) mainly on the TypeScript/React syntax I wasn't familiar with. I planned out the product, data schemas, API pipeline, and caching logic myself, while letting the agent handle frontend styling and boilerplate.