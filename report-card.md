# API Developer Docs Report Card

## Developer Documentation Feature Report Card

| # | Feature | Stripe | **developer.merchante** | Square | Adyen | Payabli | 2Checkout/Verifone | Razorpay | Authorize.Net | Braintree | Payscout | **MerchantE.com** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | Overall Grade | A | **B** | B | B | B | B | C | F | F | F | **F** |
| 1 | Interactive "Try it" / API Explorer | Y | **Y** | Y | Y | Y | Y | N | N | N | N | **N** |
| 2 | Multi-language code snippets (curl, Python, JS, Ruby, Go, Java) | Y | **Y** | Y | Y | Y | P | Y | Y | Y | P | **N** |
| 3 | Downloadable OpenAPI YAML/spec | Y | **Y** | Y | Y | Y | Y | N | N | N | N | **N** |
| 4 | PDF export of pages | N | **Y** | N | N | N | N | N | N | N | N | **Y** |
| 5 | Copy page / "Open in ChatGPT or Claude" | Y | **Y** | N | N | Y | Y | Y | N | N | N | **N** |
| 6 | **MCP server** | Y | **N** | Y | Y | **Y** | **Y** | **Y** | N | N | N | **N** |
| 7 | Site search | Y | **Y** | Y | Y | Y | Y | Y | Y | Y | Y | **N** |
| 8 | Quickstart page | Y | **Y** | Y | Y | Y | Y | P | P | Y | N | **N** |
| 9 | Task guides next to the API reference | Y | **Y** | Y | Y | Y | Y | Y | Y | Y | Y | **N** |
| 10 | Several APIs in one portal with unified navigation | Y | **Y** | Y | Y | P | Y | Y | Y | P | P | **N** |
| 11 | Sandbox with test credentials | Y | **Y**\* | Y | Y | Y | Y | Y | Y | Y | Y | **N** |
| 12 | **Release notes** | Y | **N** | Y | Y | **Y** | **Y** | **Y** | N | N | N | **N** |

## AI Agent Discovery Report Card 

**AFDocs score** (agent-friendliness)

| Criterion | **developer.merchante** | Stripe | Payabli | Razorpay | 2Checkout/Verifone | Square | Adyen | Braintree | Authorize.Net | Payscout | **MerchantE.com** |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Overall Grade** | **A** | A | A | A | A | B | B | C | D | F | **F** |
| llms.txt | **A** | A | A | A | A | A | A | A | F | F | **F** |
| Markdown / `.md` pages | **A** | A | A | A | A | A | C | n/a | D | F | **F** |
| Server-rendered content | **A** | A | A | A | A | A | A | n/a | A | A | **F** |
| Content negotiation (`Accept: text/markdown`) | **A** | A | A | A | A | F | F | F | F | F | **F** |

## Testing needed

developer.merchante.com has three sections:
- Guides 
- Getting Started
- API reference and download

**Guides** are existing documentation from current site and accurate and up to date. (Payment Gateway API Guide was updated and republished 17 times in 2026.) (Minimum effort, minimum risk) 

**Getting started** needs real world testing by me with Postman. Then testing by an SE. (Medium effort, medium risk)

**API reference and download** OpenAPI YAML specs need more intensive testing by me and Postman. Can be released in five stages, as each file is confirmed. (High effort, High risk)



## Areas for Site Improvement from AI Site Audit
- **Add AI agent for user questions.** This is a built in feature of platform and just needs to be turned on and tested. It runs Claude and appears as side panel to users. (**Possible**)
- **Add short summaries to the top of long guides.** A three-line "what this covers and who it's for" summary with links to the main sections helps readers scan and puts key content first for agents.(**Possible**)
- **Split the longest guides into shorter pages.** The Payment Gateway guide is about 3,500 lines and AFDocs failed the site on page size, so breaking each long guide into a few focused pages helps both readers and AI agents. (**Possible**)
- **Add an MCP server page or a short "Use with AI" page.** Stripe, Square and Adyen offer an MCP server, and a short page explaining how to use the docs with an AI assistant would close that gap.  (**Possible, future release**)
- **Add Payabli card testing pages** https://docs.payabli.com/guides/test-accounts-reference (Payabli also uses Fern, so they are a good model)
- **Fix the llms.txt and markdown warnings.** The llms.txt file has no H1 heading and the markdown pages use root-relative links, both of which AFDocs flagged. ~~**Not fixable**~~
- **Darken the light-mode accent color.** The accent `#1F8F6B` measured 3.76:1 contrast on the light background, so a darker green (now `#17745A`) meets the 4.5:1 WCAG AA target for text and links. ~~**Done**~~
- **Group the guide cards.** Grouping the eight guides under short headings (Payments, Reporting and account tools, Partners and onboarding) makes the guides page easier to scan. ~~**Done**~~
- **Clarify the quickstart's first step.** Stating the 24 to 48 hour credential wait up front, with a request button, removes a dead end for new readers. ~~**Done**~~


### Supporting Information

| Company | URL |
|---|---|
| MerchantE Docs | https://developer.merchante.com/|
| MerchantE Portal | https://www.merchante.com/developer-portal |
| Stripe | https://docs.stripe.com |
| Square | https://developer.squareup.com/docs |
| Adyen | https://docs.adyen.com |
| Authorize.Net | https://developer.authorize.net |
| Braintree | https://developer.paypal.com/braintree/docs |
| Payabli | https://docs.payabli.com |
| Razorpay | https://razorpay.com/docs |
| 2Checkout/Verifone | https://docs.2checkout.com (redirected from verifone.cloud/docs/2checkout) |
| Payscout | https://developer.payscout.com (redirects to https://project.paywire.com/dbtranz/docs/OSBP/files/Development.html) |

- Report generated 2026-12-28. AFDocs = `afdocs` v0.24.0 (Agent-Friendly Documentation Spec v0.6.0), run from a developer machine.
- **merchante.com/developer-portal** is a JavaScript-rendered page whose HTML body is empty, with no llms.txt or `.md` pages. Agents get no content, so AFDocs reports "no viable path" (39).
- **Authorize.Net** has no llms.txt (404), which caps it at 59 even though its other categories are strong.

- **Payabli** (added 2026-12-30) scored 97/100 (A) on AFDocs `afdocs` v0.24.0, run from a developer machine. Its single FAIL is markdown-content-parity (2 of 50 pages differ from the HTML by about 4%). Warnings are 50K to 100K character pages and root-relative links in markdown.
- **Payabli grade notes.** Feature grade is B: 10 Y, 1 P (row 10), 1 N (row 4). Row 10 is P because it is one API reference organized by Pay In, Pay Out and Pay Ops rather than several separate APIs. Row 4 is N because no PDF export was found.
- **Payabli AI features not tested in a browser:** the "Ask questions about this page" button and the Inkeep chat widget. I confirmed they are present in the page source, but I did not run them.

- **Razorpay, 2Checkout/Verifone and Payscout** were added 2026-12-30 with the same `afdocs` v0.24.0 run from a developer machine. Scores: Razorpay 98 (A), 2Checkout 97 (A), Payscout 41 (F). None of the three is built on Fern: Razorpay uses Mintlify, 2Checkout uses GitBook, and Payscout's developer docs are a Slate page hosted by its platform Paywire.
- **Which URL was audited.** 2Checkout is audited at docs.2checkout.com, where verifone.cloud/docs/2checkout redirects. Verifone's own portal, docs.verifone.com, also scored 97 but covers hardware and terminals. Payscout is audited at developer.payscout.com, which redirects to project.paywire.com. payscout.com itself has a generated llms.txt, but it indexes blog posts and marketing pages, not developer docs.
- **Row notes.** 2Checkout row 2 is P because GitBook generates its code samples at render time and I could not confirm the languages. Payscout row 2 is P because only C# and cURL examples exist. Razorpay row 8 is P because its US docs have no page labeled quickstart (India has "Quick Integration"). Row 10 is P for Payscout because its API, hosted-page and checkout-control references share one long page.
- **Not tested in a browser:** Razorpay's AI assistant and 2Checkout's GitBook AI assistant. I saw them in the page source only. I couldn't call Razorpay's MCP tools because they need a Razorpay Dashboard login.

### Payabli Characteristics

**What the site is.** docs.payabli.com is a Fern-hosted site for an embedded payments platform (Pay In, Pay Out, Pay Ops). The sitemap lists 1,130 pages, split into Developers (778, including a large generated API reference), Guides (232), Changelog (108), release notes (4 monthly pages), cookbooks (4), plus a trust center and a vulnerability disclosure page. The top-level split is Guides, Developer tools, Changelogs and Cookbooks.

**Fern features in use**
- **API Explorer:** a "Try it" button on every endpoint, with code samples in cURL, Python, TypeScript, Ruby, PHP, Go, Java, C# and Rust.
- **Page actions:** "Copy page", "View as Markdown", "Open in Claude", a "Was this page helpful?" thumbs control, and an "Ask questions about this page" button (Inkeep).
- **AI-ready output:** `llms.txt` (14.6 KB, valid structure) with every page also served as `.md` or through `Accept: text/markdown`. Both pass on all 50 sampled pages. Each page carries a one-line directive at the top that points agents to `llms.txt` and `/ai-agents.md`.
- **Fern SDKs:** eight server SDKs (C#, Go, Java, PHP, Python, Ruby, Rust, TypeScript), each with an install guide and example app.
- **Custom scripts:** the Inkeep AI widget is loaded through Fern's custom JS option.
- **Standard Fern behavior:** robots.txt disallows `/api/fern-docs/`, and the 404 handling is correct (no soft 404s).

**MCP servers (tested 2026-12-30)**
1. **Docs MCP**, hosted by Inkeep at `https://mcp.inkeep.com/payabli/mcp`. No sign-in needed. It uses streamable HTTP and is stateless.
   - `initialize` returned in about 0.35 s (server `inkeep-mcp-payabli-server` 1.12.3).
   - `tools/list` returned two tools: `search-payabli-docs` (semantic search) and `ask-question-about-payabli` (an AI support agent that also reads their SDK GitHub repo).
   - `search-payabli-docs` returned results in 2.8 s, but my query ("authenticate and make a sale with a tokenized card") ranked an AXIUM terminal quickstart first. Relevance is only so-so.
   - `ask-question-about-payabli` answered a sandbox decline-card question in 9.5 s. The answer was accurate and cited the test accounts page with links.
   - Their page has copy-paste setup for Cursor, Devin Desktop, Claude Desktop (local and remote). It has no Claude Code command, although the account MCP page does.
2. **Account MCP** at `https://mcp.payabli.com/<entry>/mcp`. It reads a customer's own payments data and needs a Payabli Portal login with MFA, so I could not test tool calls. I confirmed an unauthenticated request returns `401` with a `WWW-Authenticate` header that points to OAuth protected-resource metadata, which is the correct MCP auth handshake. The docs list about 25 read-only tools (transactions, disputes, ACH returns, payouts, bills, vendors, paypoints and more). They say it strips PII, bank details and full card numbers, defaults to the last 60 days, and sessions last up to 24 hours.

**Agent Skills.** `payabli/integration-skills` on GitHub has 18 skills (accept payments, bills, boarding, certification prep, customers, disputes, getting started, invoices, MCP setup, reporting, subscriptions, testing, tokenization, vendors, webhooks and more). The docs say it works in Claude Code, Cursor, Codex, Copilot and Gemini CLI. I did not install or run them.

**Strengths**
- AI access is documented on one page, `/ai-agents.md`, and listed in `llms.txt`.
- Scoped `llms.txt` and `llms-full.txt` files exist per section (guides, developers, changelog, cookbooks). The developer one takes `?excludeSpec=true` and `?lang=python` to cut size.
- Release notes are monthly and filterable by product area and change type, alongside separate API, Embedded Components and SDK changelogs.
- The sandbox test-cards page covers decline, insufficient funds and stored-method failure scenarios, and the MCP answered from it correctly.

**Weaknesses**
- Pages are heavy: about 925 KB of HTML for one endpoint page (86% boilerplate), and 32 of 50 sampled pages convert to 50K to 100K characters.
- 38 of 50 markdown pages use root-relative links, the same warning you have.
- The docs MCP search ranking missed on my first query, and the MCP is a third-party (Inkeep) service rather than something Fern hosts.
- No PDF export. The only multi-product structure is one API organized by product line.

**What you could adopt for your Fern site**
1. **A "Use with AI" page** at `/ai-agents` that lists `llms.txt`, per-page `.md`, section-level indexes, the OpenAPI download and MCP setup. This closes your row 6 gap and the improvement already on your list.
2. **A docs MCP server**, if you already plan to turn on the Fern AI agent. Payabli's setup is a small JSON snippet per client. Verify with Fern and Inkeep what is included in your plan before relying on it.
3. **Section-level `llms.txt` files and a `lang` filter.** This directly helps your oversized Payment Gateway guide. I could not confirm these are a built-in Fern feature, so check Fern's docs.
4. **An agent skills repo** for your API. This is a larger project, but your quickstart steps (credential wait, Postman testing) would suit it well.
5. **Release notes.** Monthly release notes plus per-surface changelogs would close your row 12 gap.
6. **A test cards page with outcome tables.** The decline and error scenarios are what make Payabli's sandbox page useful.
7. **Page actions** ("Copy page", "View as Markdown", "Open in Claude") are already on your site, so no change is needed there.
8. **An audience line on each guide** ("Applies to: Developers"), which supports your short-summary improvement.

### Razorpay Characteristics

Razorpay (razorpay.com/docs) is a Mintlify-built site for a payments, banking and payroll company. It covers India, Singapore, Malaysia and the US. Its llms.txt lists 1,753 pages across four regional indexes (India 1,474, Malaysia 573, Singapore 427, US 279, with overlap), and the US docs only cover Payments and the API reference.

**Features found**
- **Agent access:** `llms.txt` (4.3 KB) is a thin index that points to regional and per-section `/_llms/` indexes, which is why AFDocs scores 100% on discoverability. Every page also serves `.md` and `Accept: text/markdown`. Each markdown page carries a header that links to the full index.
- **Page actions:** a "Copy page" menu whose source mentions ChatGPT, Claude, Perplexity, Cursor and VS Code, a "Was this page helpful?" control, search, and an AI assistant.
- **Code samples:** the Payments capture endpoint has cURL, CLI, C#, Go, Java, Node, PHP and Python, plus success and failure response examples.
- **No in-page API explorer or OpenAPI download.** I found neither. The docs point readers to a Postman collection instead.
- **Release notes:** an API changelog table (changes since Jan 2024, most recent is the March 2026 MCP update) and separate Payments, MCP server and SDK changelogs.
- **Sandbox:** a "Sandbox setup" page, test and live keys, and a test card details page.

**MCP server (tested 2026-12-30, unauthenticated only)**
- **Hosted remote server at `https://mcp.razorpay.com/mcp`**, plus a self-hosted local server. The docs list 35+ tools (payments, orders, payment links, refunds, QR codes, settlements) and integration guides for Claude, ChatGPT, Cursor, Gemini CLI, Replit, VS Code and Windsurf.
- **Auth:** an unauthenticated request returns `401`. The OAuth discovery documents (`oauth-protected-resource`, `oauth-authorization-server` with a `/register` endpoint) respond correctly. The `WWW-Authenticate` header was a Bearer challenge with metadata for a browser-like User-Agent but a Basic challenge asking for an API key for a plain curl client. The docs say API-key auth for the remote server ended 2026-12-09, so the plain-client response looks inconsistent with the docs.
- **Scope:** the MCP docs page is marked "Available in India", and the remote server works in live mode only (test mode needs the local server). That makes it a risky first tool for developers who are trying things out.

**Strengths:** a fast, very well-structured agent index, markdown on every page with absolute links (no portability warning in AFDocs, unlike Payabli), and a documented MCP server with per-client setup pages.

**Weaknesses**
- **Soft 404s:** 8 of 44 sampled pages returned 200 for non-existent URLs.
- **Markdown parity:** 10 of 44 pages have markdown that differs from the HTML (19% missing on average).
- **Broken agent search endpoint:** each markdown page advertises a search API at `/docs/.well-known/search?q=`, but it redirected to a "Page Not Found" page when I called it.
- **Heavy HTML:** one page was 1.3 MB for 61 KB of content.
- **No "Try it" and no downloadable spec.**

**What you could adopt**
1. **A short, tiered `llms.txt`** that points to section indexes. Yours is flagged for having no H1, and this layout keeps the top file small.
2. **A regional or product scope label** such as "Available in ..." under each page title. It maps well to your guides' audience ("Merchants", "Partners").
3. **A dedicated MCP setup page per client** (Claude, Cursor, VS Code).
4. **A changelog table** with a month, product and description row per change. It is a low-effort way to close your release notes gap.

### 2Checkout/Verifone Characteristics

2Checkout (docs.2checkout.com, now owned by Verifone) is a GitBook-hosted site for a global merchant of record and payments platform. Its llms.txt lists about 42 top-level entries. The site has these sections: Get started, No-code integration, API Integration, Commerce, Growth tools, Product updates and a Help Center.

**Features found**
- **API reference:** the REST API reference is built from an OpenAPI 3 spec with a "Test it" panel on every endpoint (44 operations on the Subscription page). A "Download the full OpenAPI spec" button is on the API reference home page.
- **Page actions:** "Copy page" (as markdown for LLMs), "View as Markdown", "Open in" AI tools, and a "Was this page helpful?" control. GitBook also has an AI assistant and search.
- **Agent access:** `llms.txt` (93 KB), `llms-full.txt` (579 KB), `.md` for every page and content negotiation, all passing on 50 of 50 sampled pages. Per-section `llms.txt` files exist as nested indexes.
- **Ask endpoint:** `GET /index.md?ask=<question>&goal=<goal>` returns an AI-written answer with source links.
- **Sandbox:** a "Test your integration" section covers card, Apple Pay and Google Pay test orders. A `DOTEST=1` flag on a buy link turns a normal order into a test order.
- **Release notes:** monthly entries in GitBook's updates format (latest entry is September 2026).

**MCP server (tested 2026-12-30)**
- **Open endpoint at `https://docs.2checkout.com/~gitbook/mcp`**, with no sign-in. Initialize took 0.33 s (version 0.31.0).
- **Four tools:** `searchDocumentation`, `getPage`, `askQuestion` and `sendFeedback`. The search and page tools are marked read-only.
- **Search test:** "IPN webhook signature validation" returned the correct "Calculate the IPN HASH signature" page with the relevant section and a link. That is a better first hit than Payabli's docs MCP gave me.
- **Ask test:** a sandbox decline question returned a table of cardholder names that trigger each decline, with citations. It also said the docs don't list everything, which is honest about gaps.
- **Hosting:** the MCP server is served by the GitBook-hosted site itself. I did not verify GitBook plan requirements.

**Strengths:** the best developer-tool combination of the competitors so far (Test it, OpenAPI download, copy page, MCP, ask endpoint), and a sandbox page with outcome-by-cardholder-name decline scenarios.

**Weaknesses**
- **Raw spec in markdown:** the `.md` version of an API page is mostly a raw OpenAPI JSON block, not readable parameter docs, which is hard on agents and on people.
- **Oversized llms.txt:** 93K characters, near the 100K limit. AFDocs also warns on page weight (up to 2.1 MB of HTML for 63 KB of content).
- **Parity:** 3 of 50 pages differ between markdown and HTML.
- **Draft pages:** the index still lists draft-looking pages such as "New RN" and "Test Getting Started", which are duplicates of real content.
- **Branding:** the site is still branded 2Checkout, with Verifone pointing to it.

**What you could adopt**
1. **An `?ask=` endpoint or GitBook-style ask interface** if your platform offers one. Verify with Fern first.
2. **An outcome table for sandbox testing** (what to enter, what response you get).
3. **A "Download OpenAPI spec" button** on the API reference home page.
4. **A feedback tool in the MCP server.** `sendFeedback` gives you a way to learn which answers failed.

### Payscout Characteristics

Payscout's developer docs (developer.payscout.com) are not a docs site in the modern sense. The URL redirects to a single Slate-style page on project.paywire.com on the Paywire domain, the platform behind Payscout. I did not verify the exact business relationship. The page is 654 KB of HTML (about 260K characters of markdown) and holds the whole reference.

**What it contains**
- **Sections:** Introduction, URLs, Authentication, Common Structure, XML and JSON request/response formats, Test Cards, then roughly 35 API operations (sale, periodic sale, pre-auth, void, credit, tokens, split transactions, batch and chargeback searches, BIN validation, Level 3).
- **Other references:** OSBP (a hosted payment page), OCX (an embeddable form), error codes, convenience fees, merchant-managed periodic billing, and Apple Pay and Google Pay integration.
- **Navigation:** a left table of contents, built-in Slate search, and language tabs for C# and cURL (shell).
- **Sandbox:** test cards plus staging URLs (`dbstage1.paywire.com`).

**What is missing**
- **No agent access:** no `llms.txt`, no `.md` pages, and the server answers `Accept: text/markdown` with `406`. AFDocs scores 41/100 (F).
- **Page size:** the single page exceeds the 100K-character threshold, so an agent that fetches it gets a truncated page.
- **No interactive tools:** no OpenAPI spec, no "Try it", no Postman, no MCP server, no changelog, no quickstart, no webhooks section, and no last-updated date that I could find.
- **Encoding glitch:** headings such as "Google Pay" show a stray replacement character.
- **Marketing site:** payscout.com's llms.txt was auto-generated by an SEO plugin and indexes blog posts, not the developer docs.

**Strengths:** it is complete and fast to scan on one page with Ctrl+F, supports both XML and JSON, and is server-rendered with good caching and correct 404 handling.

**What you could adopt**
1. **Nothing structural.** It is the example of what your site avoids.
2. **One reminder from its single-page layout:** a very long page fails AFDocs on size, so keep splitting your longest guides.
3. **A "Test Cards" section near the top** is the one pattern from this page that helps new users quickly.
