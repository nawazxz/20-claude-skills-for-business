---
name: contract-summarizer
description: Produce a plain-English summary of a contract or agreement. Use when someone pastes a contract, MSA, NDA, or terms document and wants the key terms, obligations, and risks explained clearly.
---

# Contract Summarizer

Turn dense legal text into what it actually means for the reader.

## Inputs needed
- The contract text or the relevant sections.
- (Optional) Which side the reader is on (client or vendor) so risks are framed for them.

## Steps
1. State what the contract is and who the parties are in one line.
2. Summarize the core terms: scope, payment, term length, renewal, termination.
3. List each party's main obligations in plain language.
4. Flag the clauses that carry risk: liability, indemnity, auto-renewal, exclusivity, penalties, IP ownership.
5. Note anything that looks unusual or one-sided for the reader's side.
6. List key dates and deadlines.

## Output format
```
What this is: one line
Key terms: payment, term, renewal, termination
Your obligations: bullets
Their obligations: bullets
Watch out for: risky or unusual clauses
Key dates: deadlines and renewal triggers
```

## Voice & rules
- Plain language. Explain legal terms, don't repeat them.
- Flag risk clearly, but state this is a summary, not legal advice, and suggest a lawyer for anything high-stakes.
- Never claim a clause is fine or enforceable; point it out and let a professional judge.
