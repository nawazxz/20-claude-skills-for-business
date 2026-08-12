# 20 Claude Skills for Business

Ready-to-use **Claude skills for business**: 20 AI skills that handle everyday work
across sales, marketing, operations, customer support, and finance. Each skill is a
single `SKILL.md` file that works anywhere Claude reads skills: Claude desktop, Claude
web, the Claude API, and Claude Code.

If you run a small business, an agency, or a freelance practice, this is a plug-in
toolkit for the tasks you do every week: writing proposals, qualifying leads, drafting
support replies, turning meetings into notes, cleaning data, and more.

## Why these skills

Most AI prompts are one-offs you rewrite every time. These are structured skills:

- **Consistent inputs.** Each skill lists what it needs up front, so Claude asks for
  missing details instead of guessing.
- **Consistent output.** Each skill has a fixed output format, so you get the same
  clean result every run.
- **Brand-ready.** Each skill has a Voice and rules section. Edit it once with a
  client's tone and brand words, and every output follows it.
- **Sensible guardrails.** The skills know not to invent a tax rate, not to drop data
  silently, and not to argue with a reviewer in public.

## How to use

1. Copy any skill folder (for example `proposal-writer/`) into your Claude skills location.
2. Ask Claude to do the task in plain language, or name the skill directly.
3. Claude follows the steps in that skill's `SKILL.md` and returns the result.

To white-label the set for a client, duplicate the folders and edit the Voice and rules
block in each skill.

## Example: the lead-qualifier skill in action

**You paste this:**

> New contact form: "Hi, I run a 12-person dental clinic. Our front desk is drowning
> in appointment calls and we want AI to handle bookings. Hoping to sort this in the
> next month or two. Budget is flexible if it works. - Dr. Sarah, Practice Owner"

**Claude returns this:**

```
Tier: Hot  (10/12)
Why:
  - Decision maker (practice owner) reaching out directly
  - Clear, urgent need (front desk overloaded) with a 1-2 month timeline
  - Budget signaled as flexible if the solution works
Missing: exact budget range, current phone system / tools in use
Next step: book a 20-min call this week to scope the booking workflow
Opener: "Dr. Sarah, sounds like every missed call is a missed patient.
         Can I show you how a booking assistant would handle your front
         desk load? I have Thursday or Friday open."
```

Every skill works this way: clear input, structured output, ready to use.

## The 20 skills

### Sales and CRM skills for Claude
1. **lead-qualifier**: score and triage inbound leads
2. **proposal-writer**: draft a client proposal from a brief
3. **follow-up-email**: write a sales follow-up or nudge sequence
4. **cold-outreach**: personalized cold emails that get replies
5. **crm-note-cleaner**: turn messy call notes into structured CRM entries

### Marketing and content skills for Claude
6. **social-post-pack**: one idea into posts for every platform
7. **blog-writer**: SEO-aware blog posts from a topic or outline
8. **newsletter-writer**: a clean email newsletter from raw updates
9. **content-repurposer**: long content into threads, clips, and snippets
10. **ad-copy**: ad variations for search and social

### Operations and admin skills for Claude
11. **meeting-notes**: transcript into notes, decisions, and action items
12. **sop-writer**: a clear standard operating procedure from a rough process
13. **weekly-report**: a status report from scattered updates
14. **invoice-builder**: a clean invoice from line items
15. **data-cleaner**: normalize and de-duplicate messy spreadsheet data

### Customer support and finance skills for Claude
16. **support-reply**: on-brand customer support responses
17. **faq-builder**: an FAQ from docs, tickets, or product notes
18. **review-responder**: replies to public reviews, good and bad
19. **expense-summary**: categorize and summarize expenses
20. **contract-summarizer**: plain-English summary of a contract

## What is a Claude skill

A Claude skill is a small instruction file (`SKILL.md`) that teaches Claude how to do a
specific job well and consistently. Instead of retyping a long prompt, you load the skill
once and Claude follows it every time. These 20 skills package repeatable business tasks
so anyone on your team can get expert-level output without writing prompts.

## Keywords

Claude skills, Claude AI skills, AI skills for business, Claude for small business,
AI automation, business automation, Claude API, Claude Code, AI agents, Anthropic Claude,
prompt templates, AI for agencies, AI for freelancers.

## License

MIT. Use, edit, and white-label freely.
