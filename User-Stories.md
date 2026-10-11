# User Stories

Eighteen of the 45 issues in the original backlog have somebody outside the team who benefits from them. Those are written as stories here. The rest are engineering work that holds these stories up: index formats, test harnesses, release tooling. They are not written up as stories, because a story with no user is a task with extra words.

Acceptance criteria stay on the issues rather than being copied here, so there is one version to keep current. Each story links to the issue that carries its criteria.

All eighteen are delivered, each marked with the pull request that closed its issue. The last three, US-16 to US-18, are the app's, and merged between 5 and 11 October.

## Personas

- **Research analyst** — answering a specific question about a company, and needing evidence solid enough to put in their own note.
- **Auditor** — checking that a disclosure exists and says what it should, then pointing at where it is.
- **Investor doing due diligence** — comparing companies, mostly after reported figures and how they moved.
- **Junior analyst** — the day-to-day user. Runs the most queries, and has the least patience for a system that hands back fifty results.
- **Evaluator** — deciding whether the system is trustworthy enough to use, and which configuration to run.

## Finding the right passage

**US-01 · Right company, right year** · [#22](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/22) · research analyst · **delivered in [#74](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/74)**
> I want every search restricted to the company and fiscal year I named, so that I am never shown last year's risk factors, or a peer's near-identical paragraph, as though it were this company's.

**US-02 · Found by meaning, not by wording** · [#19](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/19) · research analyst · **delivered in [#71](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/71)**
> I want a passage found when I describe what I am looking for in my own words, so that I do not have to guess the filing's exact phrasing to find it.

**US-03 · Exact terms still work** · [#16](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/16) · auditor · **delivered in [#65](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/65)**
> I want an exact term like "material weakness" to return the passages that contain it, so that a checklist item I must confirm word for word does not depend on a model's sense of similarity.

**US-04 · Both searches, no choosing** · [#20](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/20) · research analyst · **delivered in [#73](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/73)**
> I want keyword and meaning-based search run together and merged, so that I do not have to decide in advance which kind of search my question needs.

**US-05 · A shortlist worth reading** · [#21](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/21) · junior analyst · **delivered by hybrid retrieval's top 16; the reranker built for it in [#93](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/93) was measured and removed in [#113](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/113)**
> I want the handful of passages most likely to answer the question, not the fifty that were considered, so that checking the evidence takes a minute rather than an afternoon.

**US-06 · The whole passage is searchable** · [#9](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/9) · research analyst · **delivered in [#54](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/54)**
> I want the full text of a section searchable, including long financial tables, so that an answer sitting in the second half of a passage is not invisible to the system.

**US-07 · Peers, five years deep** · [#11](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/11) · investor doing due diligence · **delivered in [#55](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/55)**
> I want the same set of tech companies covered for every year in scope, so that "how do these firms compare on X in FY2024" returns all of them rather than whichever happened to be indexed.

## Trusting the answer

**US-08 · A citation I can check** · [#31](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/31) · auditor · **delivered in [#91](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/91)**
> I want every claim to carry a citation naming the company, form, fiscal year, item and filing date, so that I can open the filing and confirm it before the claim goes into my own work.

**US-09 · Told when the answer is not there** · [#33](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/33) · auditor · **delivered in [#98](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/98)**
> I want the system to say the filings do not answer my question, so that silence in the source is reported as silence rather than filled in with something plausible.

**US-10 · Figures checked before I see them** · [#32](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/32) · research analyst · **delivered in [#94](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/94)**
> I want any number in an answer checked against the passage it came from, so that a misread figure is flagged to me instead of being presented with the same confidence as a correct one.

**US-11 · Reported figures, exactly** · [#34](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/34), [#17](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/17) · investor doing due diligence · **delivered in [#66](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/66) and [#100](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/100)**
> I want a question about a reported figure answered from the company's own filed financial data, with the supporting table cited, so that the number is the one the company filed rather than one inferred from prose.

## Asking the question

**US-12 · Plain English, and I can see what it understood** · [#28](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/28) · research analyst · **delivered in [#76](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/76)**
> I want to type a question the way I would ask a colleague, and see which company and year the system took from it, so that I can correct a misreading before reading the answer.

**US-13 · One question, several parts** · [#35](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/35) · research analyst · **delivered in [#102](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/102)**
> I want a question that spans two years and two companies answered in one go, so that I am not decomposing my own question into four separate searches and reassembling the result myself.

**US-14 · An answer, not a pile of passages** · [#30](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/30), [#29](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/29) · junior analyst · **delivered in [#77](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/77) and [#78](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/78)**
> I want a short written answer built only from the retrieved passages, so that I get a usable paragraph instead of a reading list.

## Using the system

**US-15 · Somewhere to ask** · [#38](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/38), [#37](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/37) · junior analyst · **delivered in [#110](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/110) and [#119](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/119)**
> I want a web page where I can ask, narrow by company and year, and expand any citation to read the passage behind it, so that using the system needs no setup and no code.

**US-16 · Evidence while the answer is still being written** · [#42](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/42) · research analyst · **delivered in [#150](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/150), without the one-second promise: evidence shows as soon as retrieval finishes, which depends on index loading**
> I want the retrieved passages on screen about a second in, with the answer streaming above them, so that I am reading evidence instead of watching a spinner for fifteen seconds.

**US-17 · See what is actually in the corpus** · [#40](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/40) · auditor · **delivered in [#125](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/125)**
> I want to browse by company, year and item, so that I can tell the difference between "the filings do not say this" and "this filing is not loaded".

**US-18 · Compare two configurations** · [#39](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/39) · evaluator · **delivered in [#151](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/pull/151)**
> I want the same question run through two configurations side by side, so that I can judge which one to trust from its answers rather than from a metrics table.

## Issues with no user story

These are tracked as tasks. Each supports the stories above, but no analyst, auditor or investor asks for them.

| Group | Issues |
|---|---|
| Contracts and interfaces | [#13](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/13), [#14](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/14), [#15](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/15), [#23](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/23), [#27](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/27), [#36](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/36), [#43](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/43) |
| Index construction | [#18](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/18) |
| Benchmark and evaluation | [#24](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/24), [#25](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/25), [#26](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/26), [#44](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/44), [#45](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/45), [#46](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/46), [#47](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/47), [#48](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/48) |
| Reporting for the team and the panel | [#41](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/41) |
| Repository hygiene, tests, release | [#10](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/10), [#12](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/12), [#49](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/49), [#50](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/50), [#51](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/51), [#52](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/52), [#53](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/53) |

The evaluation issues and [#41](https://github.com/niclow236/bt4103-team8-sec-filing-assistant/issues/41) (Results page) produce the comparative findings the report is built on. No end user asks for them, and they are still the ones that decide the grade.
