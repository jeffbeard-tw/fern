# API Developer Docs Report Card

## Developer Documentation Feature Report Card

| # | Feature | developer.merchante | Stripe | Square | Adyen | Authorize.Net | Braintree | MerchantE.com |
|---|---|---|---|---|---|---|---|---|
|  | Overall Grade | B | A | B | B | F | F | F |
| 1 | Interactive "Try it" / API Explorer | Y | Y | Y | Y | N | N | N |
| 2 | Multi-language code snippets (curl, Python, JS, Ruby, Go, Java) | Y | Y | Y | Y | Y | Y | N |
| 3 | Downloadable OpenAPI YAML/spec | Y | Y | Y | Y | N | N | N |
| 4 | PDF export of pages | Y | N | N | N | N | N | Y |
| 5 | Copy page / "Open in ChatGPT or Claude" | Y | Y | N | N | N | N | N |
| 6 | **MCP server** | **N** | Y | Y | Y | N | N | N |
| 7 | Site search | Y | Y | Y | Y | Y | Y | N |
| 8 | Quickstart page | Y | Y | Y | Y | P | Y | N |
| 9 | Task guides next to the API reference | Y | Y | Y | Y | Y | Y | N |
| 10 | Several APIs in one portal with unified navigation | Y | Y | Y | Y | Y | P | N |
| 11 | Sandbox with test credentials | Y* | Y | Y | Y | Y | Y | N |
| 12 | **Release notes** | **N** | Y | Y | Y | N | N | N |

## AI Agent Discovery Report Card 

**AFDocs score** (agent-friendliness)

| Criterion | developer.merchante | Stripe | Square | Adyen | Authorize.Net | Braintree | MerchantE.com |
|---|---|---|---|---|---|---|---|
| **Overall Grade** | A | A | B | B | D | C | F |
| llms.txt | A | A | A | A | F | A | F |
| Markdown / `.md` pages | A | A | A | C | D | n/a | F |
| Server-rendered content | A | A | A | A | A | n/a | F |
| Content negotiation (`Accept: text/markdown`) | A | A | F | F | F | F | F |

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

- Report generated 2026-12-28. AFDocs = `afdocs` v0.24.0 (Agent-Friendly Documentation Spec v0.6.0), run from a developer machine.
- **merchante.com/developer-portal** is a JavaScript-rendered page whose HTML body is empty, with no llms.txt or `.md` pages. Agents get no content, so AFDocs reports "no viable path" (39).
- **Authorize.Net** has no llms.txt (404), which caps it at 59 even though its other categories are strong.
