# CCAR-F Study Notes: Claude Certified Architect – Foundations

How I prepared for and passed Anthropic's **Claude Certified Architect – Foundations (CCAR-F)** exam, plus the cheat sheet I revised from.

> Unofficial study notes. Not affiliated with or endorsed by Anthropic. No real exam questions are included: the exam content is covered by an NDA.

## Result

- **Passed in December 2026 with a scaled score of 837** (pass mark: 720 on a 100–1,000 scale).
- Taken online from home through Pearson VUE (OnVUE).
- Finished in about 1 hour 10 minutes of the 2 hours allowed.

## Exam at a glance

| | |
|---|---|
| Format | 60 multiple-choice / multiple-response items, built around 4 of 6 scenarios |
| Time | 120 minutes |
| Domains | Agentic Architecture & Orchestration 27% · Tool Design & MCP 18% · Claude Code Configuration 20% · Prompt Engineering & Structured Output 20% · Context Management & Reliability 15% |

Check the [official exam page](https://anthropic-partners.skilljar.com/) and exam guide for current details. They change.

## How I prepared (about 5 weeks, starting Nov 7)

1. **Official Skilljar prep courses:** the starting point for the concepts and the exam guide.
2. **Udemy: *Ultimate Anthropic Claude Certified Architect – Foundations (CCAR-F)*:** an 8.5-hour video course covering every domain, plus 2 practice exams. Ideal if you learn better from visuals than from reading theory.
3. **Udemy: *Claude Certified Architect Foundations – 6 Practice Exams*:** I completed 4 of the 6.
4. **The cheat sheet in this repo** for final revision.

## Exam-day tips

- The questions feel similar in style to good practice exams, but **the answer options are trickier**.
- Several options look nearly identical, and **one or two words** make an option wrong. Read every option slowly.
- The time is generous, so use what's left to re-read the items you flagged.
- Most items reward the most **proportionate, reliable** fix: code or hooks for rules that must always hold, and better descriptions or prompts for judgment calls. Avoid over-engineering.
- If you test from home, run the OnVUE system test beforehand and clear your desk completely.

## The cheat sheet

Two printable PDFs:

- [**1 · Domain-wise cheat sheet**](cheatsheet/1_DomainWise_CCAR-F_Cheat_Sheet.pdf) (about 70 pages): the full notes, domain by domain. [Markdown version](cheatsheet/CCAR-F_Cheat_Sheet.md)
- [**2 · Quick review**](cheatsheet/2_QuickReview_CCAR-F_Cheat_Sheet.pdf) (11 pages): for the night before. Decision rules, confused pairs, flags and paths, wrong-answer patterns, scenario playbooks and a task-statement checklist.

What's in the domain-wise sheet:

- Organized by the five official domains and the 30 task statements.
- For each topic: what it is, what it's used for, key facts, exam catches, and a "question says X → pick Y, avoid Z" table.
- Priority tags (HIGH / MED / LOW) for each topic.
- Quick-review pages: decision rules, commonly confused pairs, flags and paths, wrong-answer patterns, and a playbook for each scenario.
- Heads-up notes where current product docs differ from the exam guide. **Answer the way the guide does.**

Built from the official exam guide, Anthropic's documentation and engineering posts, and my own notes from the courses above. Spotted an error or something outdated? Open an issue or a PR.

## License

Notes licensed under [CC BY 4.0](LICENSE). Claude and Anthropic are trademarks of Anthropic.
