# API Developer Docs Report Card

Generated 2026-12-28. AFDocs = `afdocs` v0.24.0 (Agent-Friendly Documentation Spec v0.6.0), run from a developer machine.

## Overall grades

| Criterion | Fern site (localhost:3000) | merchante.com/developer-portal | Stripe | Square | Adyen | Authorize.Net | Braintree |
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

| Category | Fern | merchante.com | Stripe | Square | Authorize.Net | Braintree |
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

**This card is deliberately biased toward the Fern site.** The 12 features below were chosen because they are the ones the Fern site has (confirmed in [docs.yml](fern/docs.yml), the pages and the running preview). A different feature list, such as SDK downloads, sandbox accounts, webhooks tooling or versioned changelogs, would rank the other sites higher. Don't present this card as a neutral benchmark without saying how the list was chosen.

Key: **Y** = yes (1 pt), **P** = partial (0.5 pt), **N** = not found (0 pt). `~` marks a rating based on my general knowledge, not a check I ran. Grades: A 90%+, B 80%+, C 70%+, D 60%+, F below 60%.

| # | Feature | Fern site | merchante.com/ developer-portal | Stripe | Square | Adyen | Authorize.Net | Braintree |
|---|---|---|---|---|---|---|---|---|
| 1 | Interactive "Try it" / API Explorer | Y | N | P~ (test-key snippets, no in-page explorer) | Y | Y | N | N~ |
| 2 | Multi-language code snippets (curl, Python, JS, Ruby, Go, Java) | Y | N | Y~ | Y~ | Y~ | Y~ | Y~ |
| 3 | Downloadable OpenAPI YAML/spec | Y (YAML tiles) | N | Y (GitHub repo) | Y (GitHub repo) | Y (GitHub repo) | N~ | N~ |
| 4 | PDF export of pages | Y | N | N~ | N~ | N~ | N~ | N~ |
| 5 | Copy page / "Open in ChatGPT or Claude" | Y | N | P (Ask AI, markdown) | N | N | N | N~ |
| 6 | llms.txt | Y | N | Y | Y | Y | N | Y |
| 7 | `.md` version of each page | Y | N | Y | N (AFDocs 22) | P (4 of 5 pages) | P (AFDocs 64) | not tested (0) |
| 8 | Dark mode | Y | N | Y~ | P~ | P~ | N~ | N~ |
| 9 | Site search | Y | N | Y | Y~ | Y~ | Y~ | Y~ |
| 10 | Quickstart page | Y | N | Y~ | Y~ | Y~ | P~ | Y~ |
| 11 | Task guides next to the API reference | Y (8 guides) | N | Y~ | Y~ | Y~ | Y~ | Y~ |
| 12 | Several APIs in one portal with unified navigation | Y (5 APIs) | N | Y~ | Y~ | Y~ | Y~ | P~ |
| | **Points (of 12)** | **12** | **0** | **10** | **8.5** | **9** | **5** | **5.5** |
| | **Score** | **100%** | **0%** | **83%** | **71%** | **75%** | **42%** | **46%** |
| | **Grade** | **A+** | **F** | **B** | **C** | **C** | **F** | **F** |

## Notes

- **Verified in this session:** the Fern site's features, `llms.txt` on every site, Square's and Adyen's API Explorer pages, the public OpenAPI repos (Stripe, Square, Adyen), Stripe's "Ask AI", and the markdown scores from the AFDocs scans in Report Card 1.
- **Not verified (`~`):** snippet languages, dark mode, search, quickstarts and PDF export on the competitor sites. These come from my general knowledge and may be out of date, so I'd check them before sharing.
- **merchante.com/developer-portal** scores 0 because its served HTML has no content. A browser may show features that I couldn't see. Open the page and update the column if it has any.
- **Where the Fern site is genuinely ahead:** PDF export and "Open in ChatGPT/Claude" from one Copy page menu, and downloadable YAML tiles on the site itself. None of the other sites offer these in a form I could find.
- **Where it isn't:** this card ignores SDKs, sandbox accounts, webhooks tooling, versioned docs, a changelog and community support. Stripe, Square and Adyen are stronger on most of these, and your site has none of them as far as I can tell.
