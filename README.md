# Beloved Eniola 

Backend and prompt engineer, in my fourth year (400 level) of Computer Engineering at Obafemi Awolowo University.

I use language models where judgment helps, with strict output schemas and guardrails, and deterministic rules where a decision has to be provable. Between semesters I've built two award-winning hackathon projects, a health AI and an auditable crypto market engine, product-managed a team fintech build and placed top 10 nationally in PLC programming.

[Portfolio](https://portfolio-gules-kappa-ojq9t9knsb.vercel.app) · [CV](https://portfolio-gules-kappa-ojq9t9knsb.vercel.app/Eniola-Akingbade-CV.pdf) · [LinkedIn](https://linkedin.com/in/eniola-akingbade-b39291416) · [Email](mailto:akingbadeeniola2020@gmail.com)

Open to internships, freelance work and collaborations.

## Projects

### [Bizi](https://www.usebizi.app)

**A money assistant for small businesses, built for Zenith Bank's Zecathon 6.0.**

Owners import their bank statements, count their stock and log cash and credit sales, and Bizi tells them what they made, who paid and what they can safely spend.

- Product manager and ideator on a three-day team build
- Only confirmed money reaches the totals, and an ambiguous match stays a question for the owner instead of becoming a decision
- Ask Bizi answers spending questions in English or Pidgin, and every naira figure it gives must trace back to the business's own records

`Team build` · `3 days` · `60 Nigerian banks and fintechs recognised` · `Live`

[Live](https://www.usebizi.app)

### [Twinstate](https://github.com/Bel-enie/twinstate)

**A living model of your body, built from what you take. Award-winning at the 2026 Ontomorph AI Hackathon.**

Log prescriptions, painkillers, energy drinks and sleep, and Twinstate checks the combination for interactions and shows where it adds up on a 3D body.

- Five engineered prompts; the four that drive the interface must return one JSON object in a fixed schema, and every response is validated and clamped before it renders
- The model never produces a clinical score: the numbers come from a rule engine, and the AI may only raise a severity, never lower it
- Every flag opens its rule, its sources and the records behind it; urgent symptoms are routed to real care

`Solo` · `7 days` · `5 engineered prompts` · `41 tests`

[Live](https://twinstate.vercel.app) · [Source](https://github.com/Bel-enie/twinstate)

### [Basis](https://github.com/Bel-enie/Basis)

**Crypto market intelligence you can audit, where every call comes with a receipt. Award-winning at the 2026 RYO-CHAN Hackathon, Dashboards & Interfaces track.**

Live market signals go through a deterministic rule engine and come back as one stance, Add, Hold, Trim or Wait, with a receipt holding the evidence and the rule that fired. Anyone can replay the receipt and check the answer without trusting me.

- No language model anywhere in the decision path, which is what makes the replay meaningful
- One engine serves all three hackathon tracks: a practice agent, a briefing and two standalone skills
- An exhaustive sweep of every decision state caught a real defect: an unreadable input turned a Hold into an Add

`Solo` · `14 ordered rules` · `488 tests` · `61,440 decision states verified`

[Live](https://basis-peach-nu.vercel.app) · [Source](https://github.com/Bel-enie/Basis)

### [Cinch](https://usecinch.vercel.app)

**Spending limits for apps and AI agents on the Fiber Network: a capped, time-boxed, revocable session instead of the wallet's keys.**

A study rebuild. I took an open-source, MIT-licensed wallet project, worked through how it fits together, renamed it Cinch and put the website live. The policy engine, signing and SDK came with the codebase; my work was understanding, reviewing and shipping it.

- Renamed every package, setting, page and document (958 references) with all 178 tests still passing
- A code review that found two real issues: a payment that times out can have its allowance refunded while still in flight, and the origin check trusts a header the caller sets
- Claims that belonged to the original deployment, such as its award, demo video and live server, removed rather than carried over

`Solo` · `Study rebuild` · `1 day` · `178 tests passing`

[Live](https://usecinch.vercel.app)

## Recognition

| Result | Event | Year |
| --- | --- | --- |
| Award-winning, for Twinstate | Ontomorph AI Hackathon | 2026 |
| Award-winning, for Basis (Dashboards & Interfaces track) | RYO-CHAN Hackathon | 2026 |
| Social Media Winner, one of five from 450+ applications | RYO-CHAN Hackathon | 2026 |
| Top 10 nationwide | Naija Automation PLC Programming Competition | 2025 |

## Tools

**Core:** Prompt engineering, OpenAI API, Anthropic, TypeScript, JavaScript, React, Node.js, Python, Flask, PostgreSQL

**Also used:** Next.js, Express, FastAPI, MongoDB, Tailwind CSS, Vitest

**Industrial automation:** Siemens TIA Portal, PLC programming, ladder logic
