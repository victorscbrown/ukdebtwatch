# UK Debt Watch

Live UK national debt clock — [ukdebtwatch.co.uk](https://ukdebtwatch.co.uk)

Zero-dependency static HTML. No build step, no framework, no package manager.
Netlify publishes the repository root exactly as it is.

## Pages

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Live debt counter, FAQ, methodology |
| `your-share/index.html` | `/your-share/` | UK debt calculator — personal share, tax comparison |
| `3-trillion/index.html` | `/3-trillion/` | The £3 trillion milestone |
| `uk-national-debt-by-year/index.html` | `/uk-national-debt-by-year/` | Debt by year chart and table |
| `help/index.html` | `/help/` | Mortgage arrears & repossession help (linked from social videos) |

Also tracked, and **required in every deploy**:

- `og-image.jpg` — social share card
- `google244b72129ae33294.html` — Google Search Console verification
- `robots.txt`, `sitemap.xml`

These last two were previously easy to lose in a manual deploy. Keeping them in
git is the main reason this repo exists.

## The monthly update

The ONS publishes *Public sector finances* around the 21st of each month — but
the exact day moves (21 Aug, 22 Sep, 21 Oct, 20 Nov 2026), so do not rely on a
fixed date.

Each release, update the constants block at the top of the `<script>` in **every
page that carries it**. Do not work from a remembered list of files — pages get
added, and a page left on an old baseline contradicts the rest of the site:

```sh
grep -rln "BASELINE_DEBT" --include=*.html .
```

As of October 2026 that is `index.html`, `your-share/index.html`,
`3-trillion/index.html` and `uk-national-debt-by-year/index.html`. They must
stay byte-identical — every figure on every page derives from them.

```js
const BASELINE_DATE = new Date('2026-09-30T00:00:00Z');
const BASELINE_DEBT = 3_005_000_000_000;   // PSND ex banks, latest ONS print
const PER_SECOND    = 2_907;               // 12-month rise / 31,536,000
const UK_POP        = 68_350_000;          // ONS mid-year estimate
const GDP           = 3_196_800_000_000;   // implied by the ONS debt/GDP ratio
```

Deriving each one:

- **BASELINE_DEBT** — public sector net debt excluding public sector banks, from the
  latest [ONS bulletin](https://www.ons.gov.uk/economy/governmentpublicsectorandtaxes/publicsectorfinance/bulletins/publicsectorfinances/latest).
- **BASELINE_DATE** — the last day of the month that bulletin covers.
- **PER_SECOND** — `(the twelve-month rise in net debt) ÷ 31,536,000`, using the
  year-on-year figure the bulletin states ("£X billion more than a year
  earlier"). **Not** the one-month change. Single months are far too volatile
  and the ONS revises them heavily: July 2026 was revised down £2.9bn and
  August by a further £4.4bn, which would have made a one-month rate absurd.
  This constant also drives the calculator's pension-age projection, so a noisy
  rate does visible damage.
- **GDP** — `new debt ÷ (ONS debt-to-GDP percentage ÷ 100)`.

Also refresh the static tiles that quote a specific month: borrowing financial year
to date, and monthly debt interest.

Then grep for the **previous** month's figures as literal strings (debt, percentage,
per-second rate, interest, borrowing, and the month's name) across every HTML file and
update each one. Stale duplicates in prose are the usual failure mode — these numbers
are repeated in page copy, meta descriptions, Open Graph and Twitter tags, FAQ answers,
methodology blocks, JSON-LD, tickers and screen-reader summaries. Update `dateModified`
in any JSON-LD and `<lastmod>` in `sitemap.xml`, but only for pages this release
actually changed.

`/3-trillion/` passed its milestone in September 2026, confirmed by the ONS on
21 October 2026, and its banner is now in the green confirmed state. The ONS
publishes a monthly snapshot rather than a running total, so there is no official
crossing date *inside* September — the page states the month and must not assert a day.

If a release contradicts something the site asserts, make the pages accurate to what
the ONS actually published rather than forcing the update to fit. That happened twice
running: the September release was expected to confirm £3 trillion and did not, and the
October release confirmed it a month earlier than the page had projected.

Also update the homepage **Next updates** countdown in the same commit (see "Homepage
"Next updates" countdown" below): refresh the four static fallback dates inside `#nu-list`,
and if any source in `window.UDW_RELEASES` has fewer than 3 future dates, add newly
announced official dates (never guess one).

Tax bands in `your-share/index.html` are separate and change each April, not monthly.

## Deploying

Push to the default branch. Netlify builds from git and publishes automatically.

## Analytics

Google Analytics 4 (`G-0KZHW8KQM0`), loaded on all three pages.

Custom events: `affiliate_impression`, `affiliate_click` (with `variant` and
`placement`), `calculator_used`, `calculator_share`, `30s_dwell`.

Each page has a `track(name, props)` helper that fires to `gtag` if present and
to `plausible` if present, so swapping analytics providers is a change to the
`<head>` tag only — the event calls stay as they are.

GA4 sets cookies, so a consent banner is required for UK visitors. There isn't
one yet.

## Affiliate links

Only live, approved partners belong in `AFF_VARIANTS` in `index.html`. Pending
partners sit in a comment block below it with `REPLACE_ME` references — a
placeholder that reaches production is a dead link on every impression it serves.

## Shared header, footer and cookie consent (added 11 Nov 2026)

Every page carries the same site menu, footer (About · Contact · Privacy · Sources · Articles · Help · Cookie settings) and cookie banner. They are generated by `_tools/chrome.py`: run `python3 _tools/chrome.py` from the repo root after adding a page or changing the menu. It is safe to re-run; it replaces the previous chrome.

- Google Analytics loads **only after the visitor clicks Accept** (the `udw-ga` script in each page's head). Do not paste the standard GA snippet into new pages; run the script instead.
- The homepage's `id="header-right"` status line lives inside the new header and is still filled in by the homepage JavaScript from `BASELINE_DATE` and `NEXT_RELEASE`.
- New pages (for example monthly reports) should start from an existing page so they inherit the chrome, then run the script.
- Minimum text size is 12px everywhere.

## Light reading layout (added 11 Nov 2026)

Articles, the Articles hub and the help page use the warm-white reading theme from the design system (About, Contact and Privacy are built light from the start). The theme is one `<style id="udw-reading">` block generated by `_tools/reading.py`; charts, the billionaires league table and fact strips stay dark ("dark islands"). To add a new reading page, add it to `PAGES` in that script and run `python3 _tools/reading.py`, then `python3 _tools/chrome.py`.

Each article has its own share image in `/og/` (1200×630), set in `og:image` and `twitter:image`.

## Household debt page (/household-debt/, added 13 Nov 2026)

A data page with the latest official household debt figures. Every figure on it names its source and date. Update it whenever one of its sources publishes:

| Source | What | Usual timing |
|---|---|---|
| Bank of England, Money and Credit | consumer credit net borrowing and annual growth (all, credit cards, other); effective rates on credit cards, overdrafts, new personal loans, new and outstanding mortgages | around the last working day of the month (previous month's data) |
| Bank of England, Bank Rate | current rate and date of decision | 8 MPC decisions a year |
| UK Finance, Mortgage arrears and possessions | homeowner and buy-to-let arrears, possessions, quarterly and annual change | about 6 weeks after each quarter (Feb, May, Aug, Nov) |
| Insolvency Service, Individual insolvency statistics | monthly total and by type (E&W), 12-month rate per 10,000 adults, Scotland quarter, Northern Ireland month | around the 17th–20th of the month |

When a source updates, change every place its figures appear: the six tiles, the "Latest figures" line, the section prose, the charts (bar widths are % of the largest value × 78), the arrears table, "What it means for households", "Next updates" and the sources list. Also, in the same commit, keep the homepage countdown current (see "Homepage "Next updates" countdown"): when Money and Credit updates, add the "Next release date" from its release page to `mc` in `window.UDW_RELEASES` in index.html, and refresh the static fallback dates inside `#nu-list`. The **Insight of the month** panel is rewritten once a month alongside the monthly report, from the newest figures, and names only groups that a source identifies as affected. Quote only figures read on the official release page; never estimate. Do not give advice: link people to /help/ and /debt-planner/.

## Email sign-up (UK Debt Watch Monthly, added 30 Nov 2026)

The sign-up block (one email field, posting to the Mailchimp audience "UK Debt Watch Monthly") is generated by `python3 _tools/signup.py`, which lists the pages it goes on and where. Each month, after the ONS release, set `NEXT_RELEASE` in that script to the next ONS public sector finances date and re-run it. New articles or report issues: add them to `PAGES` in the script. Submissions open Mailchimp's own confirmation page in a new tab (double opt-in); a `newsletter_signup` GA event records the location. The privacy page's "UK Debt Watch Monthly emails" section describes this; change it if the provider or practice changes.

## Homepage "Next updates" countdown (added 1 Dec 2026)

The box under the context bar counts down to the next ONS public sector finances release, Bank Rate decision, Insolvency Service individual insolvencies release and Bank of England Money and Credit release. Dates live in `window.UDW_RELEASES` in index.html as `[date, month the figures cover]`; the script skips past dates, shows "Out today" on the day and sorts the soonest first. When a source has no future date left it shows "Date to be announced", so add dates as they are announced:
- ONS and Insolvency Service: GOV.UK release announcements (search API: `https://www.gov.uk/api/search.json?filter_format=statistics_announcement&filter_organisations=office-for-national-statistics` or `insolvency-service`). Entered to the end of 2027.
- Bank Rate: bankofengland.co.uk/monetary-policy/upcoming-mpc-dates. Entered to the end of 2027.
- Money and Credit: the "Next release date" on the latest release page. Only one date is ever known, so add the next one at each update.
The static HTML inside `#nu-list` is the no-JavaScript fallback: refresh its four dates when you update the household page or ONS figures.

## Debt planner: saved plans and reminders (added 1 Dec 2026)

Nothing is sent anywhere. "Remember my plan on this device" (opt-in) keeps the debts, budget, priority ticks and the monthly balance path in localStorage key `udw_plan`; on return a welcome-back banner shows the debt-free date and roughly what would be left if the plan was kept, with "Update my balances" and "Forget my plan". "Save my plan as a PDF" builds a print-only document on the device (`#printDoc`, filled by `renderPrint()`) and opens the browser's print window; the default file name is `uk-debt-watch-plan-YYYY-MM-DD`. It holds a summary comparing avalanche and snowball, any priority debts ticked, the debts in payoff order with both methods' order and month cleared, the first 12 months then 12-month rows, what to do next, where to get help, the assumptions and limits, and a footer on each page. When the monthly amount can't cover the minimums or the interest, the stop box has its own "Save this as a PDF", which leads with the free-advice message and shows no dates. Nothing in it leaves the browser. "Remind me monthly in my calendar" downloads an .ics file (repeats monthly, links to `/debt-planner/#update`, which opens the saved plan at the balances). The planner, its FAQ schema and the privacy page (including the `udw_plan` row in the storage table) all say this; keep them in step if it changes.

## Email choices (added 1 Dec 2026)

`_tools/signup.py` can offer checkboxes for UK Debt Watch Monthly, an ONS release-day alert and (on the planner) a monthly plan reminder, as a Mailchimp group. They are live: the Mailchimp group "Email me about" (group 14 in the UK Debt Watch Monthly audience; options 1 UK Debt Watch Monthly, 2 ONS release-day alert, 4 Planner reminder) was created on 1 Dec 2026 and `GROUP_ID` is set. If the group is ever recreated, update `GROUP_ID` and re-run the script. Whoever sends the emails sends only to the group each person chose: Monthly to "UK Debt Watch Monthly", the release-day alert to "An alert the day new ONS debt figures are out", and the planner reminder to "A monthly reminder to update my debt plan", with a link to https://ukdebtwatch.co.uk/debt-planner/#update. People who signed up before the group existed have no group set and should keep getting the Monthly.

**ONS release-day alert is automated (set up 1 Dec 2026).** Thirteen plain-text emails are scheduled in Mailchimp (campaigns "ONS release-day alert YYYY-MM-DD", audience UK Debt Watch Monthly, segment "Email me about" = "ONS release-day alert"), one for each ONS public sector finances release from 22 Dec 2026 to 21 Dec 2027, each at 5pm London. The Mailchimp account runs on New York time, so they show as 12:00pm (1:00pm for 19 Mar 2027). They carry no figures: they say the new ONS figures are out and link to the homepage and the ONS bulletin, so **push the ONS update before 5pm on release day** so the clock is current when the alert lands. If the ONS moves a release date, pause and reschedule that campaign. Before 21 Dec 2027, schedule the 2028 dates the same way (replicate the last campaign, rename, reschedule).

**Planner reminder is automated too (set up 1 Dec 2026).** Twelve plain-text emails "Planner reminder YYYY-MM-DD" (subject "Time to update your debt plan", segment "Email me about" = "Planner reminder") go on the 1st of each month from 1 Jan to 1 Dec 2027 at 9am London (4:00am in Mailchimp's New York time; 5:00am on 1 Nov 2027). They link to https://ukdebtwatch.co.uk/debt-planner/#update and /help/ and carry no personal data. Schedule the 2028 set before December 2027.

## Monthly report (/reports/, added 20 Nov 2026)

UK Debt Watch Monthly is drafted each month after the ONS release, at `reports/YYYY-MM/index.html` (month of publication), and listed newest first on `reports/index.html` and the Articles hub, with both URLs in `sitemap.xml`. Each issue is a reading page: add it to `PAGES` in `_tools/reading.py`, run `python3 _tools/reading.py`, then `python3 _tools/chrome.py` (which highlights Articles in the menu for any `/reports/` path). The same month's insight replaces the **Insight of the month** panel on /household-debt/, and the "Read next" report card near the end of /household-debt/ is pointed at the new issue (link, title and `hh_next_report` hook stay the same). Every figure names its source and date; provisional figures are labelled; no advice.
