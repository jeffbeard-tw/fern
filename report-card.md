# API Developer Docs Report Card

Generated 2026-12-28. AFDocs = `afdocs` v0.24.0 (Agent-Friendly Documentation Spec v0.6.0), run from a developer machine.

## Overall grades

The first column (developer.merchante.com) is your Fern site, scored from the local preview at localhost:3000 because the live domain did not respond.

| Criterion | developer.merchante.com (MerchantE) | merchante.com/developer-portal (MerchantE) | docs.stripe.com (Stripe) | developer.squareup.com (Square) | docs.adyen.com (Adyen) | developer.authorize.net (Authorize.Net) | developer.paypal.com/braintree (Braintree) |
|---|---|---|---|---|---|---|---|
| **AFDocs score** (agent-friendliness) | **A** (95) | **F** (39, capped) | **B** (85) | **C** (72) | **B** (81, partial: 14 of 28 checks) | **F** (59, capped: no llms.txt) | **F** (59, capped: 1-page sample) |
| llms.txt | A | F | A | A | A | F | A |
| Markdown / `.md` pages | A | F | A | F | C (.md on 4/5 pages, no content negotiation) | D | not tested |
| Server-rendered content | A | F (JS-rendered shell) | A | A | A | A | not tested |
| API Explorer / try-it | A (Fern built-in) | F (none seen) | C (test-mode snippets, Workbench; no in-page explorer) | A (API Explorer) | A (API Explorer) | D (sample requests, no live call) | C (code samples, sandbox) |
| OpenAPI spec available | A (YAML download page) | F | A (public on GitHub) | A | A (public on GitHub) | D | D |
| Guides + API reference | A (8 guides, 5 APIs) | D | A | A | A | B | B |
| Search | A | n/a | A | A | A | B | B |
| Dark mode | A | F | A | B | B | F | F |
| Copy page / "open in AI" | A (Copy page menu) | F | A | C | C | F | F |
| **Overall** | **A-** | **F** | **A-** | **B+** | **B+** | **D** | **C** |

Grade scale: A = excellent, B = good, C = adequate, D = weak, F = missing or failing. Unscored cells marked "n/a" or "not tested" were not measured, so they are not guessed.

## AFDocs category scores

| Category | developer.merchante.com (MerchantE) | merchante.com/developer-portal (MerchantE) | docs.stripe.com (Stripe) | developer.squareup.com (Square) | developer.authorize.net (Authorize.Net) | developer.paypal.com/braintree (Braintree) |
|---|---|---|---|---|---|---|
| Content Discoverability | A 97 | F 0 | C 73 | F 48 | F 0 | A+ 100 |
| Markdown Availability | A+ 100 | N/A | A+ 100 | F 22 | D 64 | N/A |
| Page Size / Truncation | B 88 | N/A | A 91 | A 96 | B 84 | N/A |
| Content Structure | A 94 | N/A | A+ 100 | A+ 100 | A+ 100 | N/A |
| URL Stability | A+ 100 | N/A | A+ 100 | A+ 100 | A+ 100 | N/A |
| Observability / Content Health | A+ 100 | N/A | F 37 | F 58 | A+ 100 | N/A |
| Auth and Access | A+ 100 | A+ 100 | A+ 100 | A+ 100 | A+ 100 | A+ 100 |

## Findings

- **Your Fern site scored highest** on AFDocs once I gave it six pages to sample (95). With only the single `/welcome` URL it was capped at 59, because AFDocs needs at least 5 pages for a fair score.
- **merchante.com/developer-portal** is a JavaScript-rendered page whose HTML body is empty, with no llms.txt or `.md` pages. Agents get no content, so AFDocs reports "no viable path" (39).
- **Authorize.Net** has no llms.txt (404), which caps it at 59 even though its other categories are strong.
- **Braintree** was capped at 59 because AFDocs found only one page to test, so its low score is a sampling limit and not a real quality verdict.
- **Stripe and Square** have real gaps: Stripe's content health scored 37, and Square's markdown availability scored 22.

## Fixes for your Fern site

1. `llms.txt` has no H1 heading. Add one, as the AFDocs `llms-txt-valid` check warns.
2. Markdown pages link with root-relative URLs (`markdown-link-portability` warning). Fern controls this, so check its docs for an absolute-URL option.
3. The `llms.txt` links currently point at `merchante-preview-local.docs.buildwithfern.com`. Confirm they point at the production domain once deployed.

## Caveats

- **https://developer.merchante.com did not respond** from this machine, so the deployed site was scored only through the local preview. Re-run against it once it's reachable.
- **Adyen's full AFDocs scan hangs** (its `llms-full.txt` is about 69 MB and its llms.txt about 430 KB), even on the re-run. The 81 (B) comes from a 14-check subset on 5 pages, so it is not comparable to the full 28-check scores. It passed llms.txt, server rendering and code-fence checks. It failed content negotiation, the markdown llms.txt directive and HTML page size (one page is 3.4 MB of HTML).
- **Feature grades (everything except AFDocs) are my judgment** from quick HTTP checks and general knowledge of these sites. Spot-check them before sharing, especially Stripe, Authorize.Net and Braintree explorer ratings and the dark mode and copy-page ratings.
- I couldn't read the rendered content of merchante.com/developer-portal because the page is JS-only, so its feature grades reflect what is visible in the served HTML.
- Raw scorecards are in `C:\Users\JeffBeard\AppData\Local\Temp\afd\` (`sc_*.txt`, `*.json`).

---

# Report Card 2: Feature Availability

**This card is deliberately biased toward the Fern site.** The 16 features below were chosen mostly because they are the ones the Fern site has (confirmed in [docs.yml](fern/docs.yml), the pages and the running preview). Rows 6, 14, 15 and 16 (release notes, sandbox with test credentials, SDKs and an MCP server) were added later because Stripe has them and the Fern site does not or only partly does. A different feature list, such as webhooks tooling, versioned docs or community support, would rank the other sites higher. Don't present this card as a neutral benchmark without saying how the list was chosen.

Key: **Y** = yes (1 pt), **P** = partial (0.5 pt), **N** = not found (0 pt). `~` marks a rating based on my general knowledge, not a check I ran. Grades: A 90%+, B 80%+, C 70%+, D 60%+, F below 60%.

| # | Feature | developer.merchante.com (MerchantE) | merchante.com/developer-portal (MerchantE) | docs.stripe.com (Stripe) | developer.squareup.com (Square) | docs.adyen.com (Adyen) | developer.authorize.net (Authorize.Net) | developer.paypal.com/braintree (Braintree) |
|---|---|---|---|---|---|---|---|---|
| 1 | Interactive "Try it" / API Explorer | Y | N | P~ (test-key snippets, no in-page explorer) | Y | Y | N | N~ |
| 2 | Multi-language code snippets (curl, Python, JS, Ruby, Go, Java) | Y | N | Y~ | Y~ | Y~ | Y~ | Y~ |
| 3 | Downloadable OpenAPI YAML/spec | Y (YAML tiles) | N | Y (GitHub repo) | Y (GitHub repo) | Y (GitHub repo) | N~ | N~ |
| 4 | PDF export of pages | Y | N | N~ | N~ | N~ | N~ | N~ |
| 5 | Copy page / "Open in ChatGPT or Claude" | Y | N | P (Ask AI, markdown) | N | N | N | N~ |
| 6 | Release notes / changelog page | P (version history inside each guide, no standalone page) | N | Y (docs.stripe.com/changelog) | Y (/docs/changelog) | Y (/release-notes) | N~ (no page at the URLs I tried) | N~ (no page at the URLs I tried) |
| 7 | llms.txt | Y | N | Y | Y | Y | N | Y |
| 8 | `.md` version of each page | Y | N | Y | N (AFDocs 22) | P (4 of 5 pages) | P (AFDocs 64) | not tested (0) |
| 9 | Dark mode | Y | N | Y~ | P~ | P~ | N~ | N~ |
| 10 | Site search | Y | N | Y | Y~ | Y~ | Y~ | Y~ |
| 11 | Quickstart page | Y | N | Y~ | Y~ | Y~ | P~ | Y~ |
| 12 | Task guides next to the API reference | Y (8 guides) | N | Y~ | Y~ | Y~ | Y~ | Y~ |
| 13 | Several APIs in one portal with unified navigation | Y (5 APIs) | N | Y~ | Y~ | Y~ | Y~ | P~ |
| 14 | Sandbox with test credentials | Y (quickstart step 1 and test card) | N | Y (/testing) | Y (sandbox overview) | Y (test cards and credentials) | Y (sandbox account page) | Y (testing page) |
| 15 | Official SDKs / client libraries | N (code snippets only, no SDKs) | N | Y (/sdks) | Y (/sdks) | Y (libraries page) | Y~ (SDKs on GitHub) | Y (SDK-based guides) |
| 16 | MCP server for AI assistants | N | N | Y (/mcp) | Y (/docs/mcp) | Y (MCP server page) | N~ | N~ |
| | **Points (of 16)** | **13.5** | **0** | **14** | **12.5** | **13** | **7** | **7.5** |
| | **Score** | **84%** | **0%** | **88%** | **78%** | **81%** | **44%** | **47%** |
| | **Grade** | **B** | **F** | **B** | **C** | **B** | **F** | **F** |

## Notes

- **Row 16 (MCP) added; developer account login was tried and removed.** The Fern site has no MCP server (none is configured in [docs.yml](fern/docs.yml)), so its score fell from 90% (A) to 84% (B). Stripe is 88%, Adyen 81%, Square 78%.
- **Row 16 (MCP):** Stripe, Square and Adyen each have an MCP page (HTTP 200) and the latter two list MCP in their `llms.txt`. I found none for Authorize.Net or Braintree, but PayPal may offer a general MCP server, so those two cells are uncertain.

- **Row 15 (SDKs) added.** The Fern site has no SDKs (one guide's revision history even notes that SDK references were removed), so it scores 0 there. Its score fell from 96% to 90%, still an A but exactly at the cutoff, so one more missed feature would drop it to a B. Adyen rose from 79% to 80% and moved from C to B. Stripe went 86% to 87%, Square 75% to 77%, Authorize.Net 43% to 47%, Braintree 46% to 50%. Square stays a C.
- **SDK verification:** I confirmed Stripe, Square and Adyen SDK pages return HTTP 200 and that Braintree's docs are SDK-based. Authorize.Net's `SDK` mentions came from its site text and a GitHub `sdk-java` repo I found earlier, but I found no SDK page, so that cell is marked `~`.

- **Rows 6 and 14 added.** Adding release notes cost the Fern site 0.5 points because it has version history inside each guide but no standalone release notes page. Its score fell from 100% (A+) to 96% (A). Stripe went from 83% to 86%. Adyen rose from 75% to 79%, and Square from 71% to 75%, but none changed letter grade.
- **Verified for rows 6 and 14:** the page URLs for Stripe, Square and Adyen release notes, and the sandbox or testing pages for all five competitors, returned HTTP 200. I did not read them in detail. Authorize.Net and Braintree release notes may exist at URLs I didn't try, so those two `N~` cells are uncertain.

- **Verified in this session:** the Fern site's features, `llms.txt` on every site, Square's and Adyen's API Explorer pages, the public OpenAPI repos (Stripe, Square, Adyen), Stripe's "Ask AI", and the markdown scores from the AFDocs scans in Report Card 1.
- **Not verified (`~`):** snippet languages, dark mode, search, quickstarts and PDF export on the competitor sites. These come from my general knowledge and may be out of date, so I'd check them before sharing.
- **merchante.com/developer-portal** scores 0 because its served HTML has no content. A browser may show features that I couldn't see. Open the page and update the column if it has any.
- **Where the Fern site is genuinely ahead:** PDF export and "Open in ChatGPT/Claude" from one Copy page menu, and downloadable YAML tiles on the site itself. None of the other sites offer these in a form I could find.
- **Where it isn't:** this card ignores SDKs, sandbox accounts, webhooks tooling, versioned docs, a changelog and community support. Stripe, Square and Adyen are stronger on most of these, and your site has none of them as far as I can tell.
