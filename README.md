# Business Skills for Claude

A set of 20 ready-to-use Claude skills for common business tasks. Each skill is a
self-contained `SKILL.md` file. Drop a skill folder into Claude (desktop, web, API,
or Claude Code) and Claude will use it when the task matches its description.

## How to use
1. Copy any skill folder (e.g. `proposal-writer/`) into your Claude skills location.
2. Ask Claude to do the task in plain language, or name the skill directly.
3. Claude follows the steps in that skill's `SKILL.md` and returns the result.

Each skill lists the inputs it needs at the top, so if you leave something out
Claude will ask for it before starting.

## The 20 skills

### Sales & CRM
1. **lead-qualifier** — score and triage inbound leads
2. **proposal-writer** — draft a client proposal from a brief
3. **follow-up-email** — write a sales follow-up or nudge sequence
4. **cold-outreach** — personalized cold emails that get replies
5. **crm-note-cleaner** — turn messy call notes into structured CRM entries

### Marketing & content
6. **social-post-pack** — one idea into posts for every platform
7. **blog-writer** — SEO-aware blog posts from a topic or outline
8. **newsletter-writer** — a clean email newsletter from raw updates
9. **content-repurposer** — long content into threads, clips, and snippets
10. **ad-copy** — ad variations for search and social

### Ops & admin
11. **meeting-notes** — transcript into notes, decisions, and action items
12. **sop-writer** — a clear standard operating procedure from a rough process
13. **weekly-report** — a status report from scattered updates
14. **invoice-builder** — a clean invoice from line items
15. **data-cleaner** — normalize and de-duplicate messy spreadsheet data

### Support & finance
16. **support-reply** — on-brand customer support responses
17. **faq-builder** — an FAQ from docs, tickets, or product notes
18. **review-responder** — replies to public reviews, good and bad
19. **expense-summary** — categorize and summarize expenses
20. **contract-summarizer** — plain-English summary of a contract

## Customizing
Every skill has a **Voice & rules** section near the bottom. Edit it once with a
client's tone, brand words, and do/don't list, and every output from that skill
follows it.
