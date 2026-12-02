*Read this in [Português](TOOLS.pt.md) · [Español](TOOLS.es.md).*

# Tools and skills used on this project

A record of what this project has actually installed and uses, not just what it cites. A project about harness engineering that did not instrument its own creation would just be a nice-sounding argument. This document is the instrumentation.

Updated 5 October 2026. It grows with every new skill that enters use, it is never rewritten wholesale.

A machine-readable form of this same installed-skill list, generated from this file and `sources/inventory.md`, lives at `toolkit.json`, see `AGENTS.md`.

---

## Third-party collections installed

Nine collections, thirty-seven skills, all MIT. One of them, the Karpathy-inspired guide, declares MIT only in its README and has no LICENSE file; the licence of each collection as read from its origin is in the provenance table below. Installed locally in `.claude/skills/`, outside version control (see `.gitignore`): they run in this environment, but the third-party code does not enter this repository's public history. All nine are cited as entries in the [compact guide](harness-toolkit.html): the first five from 30 August 2026, the four most recent since the round of 10 to 11 September 2026. Add `intake-briefing` and `milestone-loc-tokens-ai-ledger`, the project's own skills covered in the next section, and the environment has 39 active skills in total.

| Collection | Origin | Skills installed | Why it made the cut |
|---|---|---|---|
| superpowers | [github.com/obra/superpowers](https://github.com/obra/superpowers) | 15, the whole collection (the fifteenth, `diagnosing-superpowers`, was added on 5 October 2026) | It is the non-negotiable-rule-plus-red-flags pattern that `STANDARDS.md` already adopts as this project's skill-writing standard |
| mattpocock/skills | [github.com/mattpocock/skills](https://github.com/mattpocock/skills) | 12, curated selection | Writing, clarification and session-handoff skills. The collection's software-engineering set (TDD, code architecture, merge conflicts, TypeScript) was left out as not applicable to a content project, see the full list below |
| c4-skills | [github.com/muthub-ai/c4-skills](https://github.com/muthub-ai/c4-skills) | 2, the whole collection | The C4 model and architecture decision records, relevant to the Part 3 research round |
| Karpathy-inspired guide | [github.com/multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 1 | A behavioural guide against common LLM mistakes. Not actually by Karpathy, see the full caveat in `sources/inventory.md` |
| ai-slop-cleaner | [github.com/yeachan-heo/oh-my-claudecode](https://github.com/yeachan-heo/oh-my-claudecode) | 1 | The real source of the five-rule cleanup matrix cited in Part 2's Reinforce section |
| humanizer | [github.com/blader/humanizer](https://github.com/blader/humanizer) | 1, the whole collection | Strips AI-sounding prose patterns from an English draft before it branches into Portuguese and Spanish. None of the other eight collections on this page reaches that level of detail, phrase and paragraph shape, not vocabulary. Added 10 September 2026 from a reader-submitted list of candidate skills |
| Agent Skills for Context Engineering | [github.com/muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 3, out of 18 | A reader flagged agent-harness architecture as a real gap in this page. `harness-engineering`, `multi-agent-patterns` and `tool-design` close it directly; the other 15 skills (context optimisation, memory systems, evaluation and more) address adjacent problems this project does not have, see the full list below |
| ai-act-skill | [github.com/morellid/ai-act-skill](https://github.com/morellid/ai-act-skill) | 1, the whole collection | A versioned, task-by-task checklist for EU AI Act obligations, already current with the Digital Omnibus (Regulation (EU) 2026/1744). Part 3 and 4 already cite Articles 12, 14 and 26 in prose; this is the first tool in this project's own toolkit that turns that citation into a runnable check |
| threat-modeling | [github.com/rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | 1, out of a larger personal collection | STRIDE-based threat modelling scoped to agent architecture and security review, not per-change diff review. Scoped install: only the one skill folder came in, not the rest of the repository |

---

## The thirty-seven skills, by collection

**superpowers:** brainstorming, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills, diagnosing-superpowers.

**mattpocock/skills:** claude-handoff, grill-me, handoff, research, retro, teach, to-questionnaire, wait-what, writing-beats, writing-for-agents, writing-fragments, writing-shape.

**c4-skills:** adr-scribe, c4-model (the origin folder calls this skill `c4designer`, but `SKILL.md`'s own internal header declares the name `c4-model`; we renamed the local folder to match the declared name).

**Karpathy-inspired guide:** karpathy-guidelines.

**ai-slop-cleaner:** ai-slop-cleaner.

**humanizer:** humanizer.

**Agent Skills for Context Engineering:** harness-engineering, multi-agent-patterns, tool-design. **Scoped install, stated honestly:** the upstream collection has 18 skills under `skills/` (17 when this installation was made); we copied only these three folders (`SKILL.md` plus their own `references/` and `scripts/`), because the other 15 (context-fundamentals, memory-systems, evaluation, self-improvement-loops and more) solve problems this project does not have. `multi-agent-patterns` and `tool-design` each carry a small local Python helper (`coordination.py`, `description_generator.py`); both are standard-library only, audited below.

**ai-act-skill:** ai-act-skill. Full install: `SKILL.md`, the six task files under `tasks/`, and the reference extracts and worked examples that back them. The upstream repository's own `install.sh`, `uninstall.sh`, release scripts and cross-tool adapters were left out, they serve the author's packaging process, not this skill's function inside this environment.

**threat-modeling:** threat-modeling. **Scoped install, stated honestly:** this skill lives inside `rjmurillo/ai-agents`, a much larger personal collection; only the `threat-modeling` folder (`SKILL.md`, `references/`, `scripts/`, `templates/`) was copied. The three bundled scripts (`generate_threat_matrix.py`, `generate_mitigation_roadmap.py`, `validate_threat_model.py`) are standard-library only, audited below.


**Provenance, read from each origin on 2 December 2026.** None of the nine origins is archived. The installed copies never recorded the commit they came from, so each skill's `SKILL.md` was compared with the origin's default branch that day (`build/check_upstream.py`, result in `sources/upstream.json`). "Differ" means the origin changed after the skill was installed here; how far behind the copy is cannot be known. On 5 October 2026, after the reinstall logged below, all 39 installed skills (the 37 third-party skills and the project's own two) were identical to their origins. On the first reading of 2 December, 23 were identical and 16 differed: in the terms of `AGENTS.md`, those 16 copies were *behind*. On the operator's confirmation they were reinstalled the same day (see the real usage log below), and a second reading at 18:37 UTC found all 39 identical. One origin changed licence: `rjmurillo/ai-agents`, home of `threat-modeling`, moved from MIT to Apache-2.0 on 24 November 2026 (commit `161cf5a`). The copy installed here until 2 December was taken while the repository was MIT; the reinstall of 2 December came from the relicensed origin, so the copy in use is now under Apache-2.0.

| Collection | Licence at the origin | Last commit at the origin | Installed SKILL.md against the origin's |
|---|---|---|---|
| superpowers | MIT | 2026-11-03 | 15 identical |
| mattpocock/skills | MIT | 2026-11-30 | 12 identical |
| c4-skills | MIT | 2026-04-26 | 2 identical |
| Karpathy-inspired guide | MIT declared in the README only, **no LICENSE file** | 2026-04-20 | 1 identical |
| ai-slop-cleaner | MIT | 2026-12-01 | 1 identical |
| humanizer | MIT | 2026-11-19 | 1 identical |
| Agent Skills for Context Engineering | MIT | 2026-11-27 | 3 identical |
| ai-act-skill | MIT | 2026-10-18 | 1 identical |
| threat-modeling | Apache-2.0 since 24 November 2026 | 2026-12-02 | 1 identical |
---

## The project's own skills

`intake-briefing` is not installed from a third party, it is created by this project. It lived as a subfolder in here until 30 August 2026, when it gained its own public, MIT repository the same day: [github.com/tecosodreaboutdigital/intake-briefing](https://github.com/tecosodreaboutdigital/intake-briefing) (renamed from `levantando-briefing` later that same day, as part of the English-primary restructuring). harness-medir no longer holds its content, only points to it, the same pattern it uses to point at the other collections on this page.

It also was not active in this environment until this round: `.claude/skills/`, which is where this harness discovers project skills, only had the thirty third-party ones. Fixed: a copy of it lives at `.claude/skills/intake-briefing/`, outside version control, pulled from its own repository.

**Risk accepted, stated honestly:** this local copy can fall behind if the skill's repository is edited without updating the copy here. It is the same kind of risk we accept for the thirty-six third-party skills, now also for our own. It already happened once: the repository gained `AGENTS.md`, `llms.txt`, `.claude-plugin/` and `briefings/`, plus a rewritten multi-tool `Installation` section, on 31 August 2026, while this local copy still held the 30 August snapshot. Resynced the same day; see `README.md`'s own `Installation` section for the multi-tool detail that came out of that round.

**`milestone-loc-tokens-ai-ledger`**, the second of the project's own skills, closes `NEXT-STEPS.md` item 5: generalising this repository's own diary engine (`build/generate_logbook_metrics.py`) into an installable Agent Skill, reused by any project, not only this one. Built 13 to 14 September 2026 from two research rounds and a design specification (`docs/research-logbook-skill-extraction.pt.md`, `docs/research-agent-skill-install-paths.pt.md`, `docs/design-milestone-loc-tokens-ai-ledger.pt.md`), then a fourteen-task implementation plan that grew, with real gains along the way, to 34 commits: a live, editable price panel, a dated multi-source cost ledger, a sources-consulted panel, and self-hosted thumbnails, none of it in the original plan. Public, MIT, at [github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger](https://github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger), same pattern as `intake-briefing`: `AGENTS.md`, `llms.txt`, `.claude-plugin/`, a multi-tool installation matrix verified against each vendor's own documentation. A copy lives at `.claude/skills/milestone-loc-tokens-ai-ledger/`, outside version control, same risk accepted as above.

**The design question the original item 5 raised, closed rather than assumed:** should such a skill also draft the milestone prose, or only compute the numbers? Answered by what actually shipped, not by a separate decision memo: the engine computes one row per git commit (words, lines, tokens, cost), never a curated, multi-commit narrative milestone. A decision note is optional and one line, written by hand into `notes.json`, never auto-drafted. This keeps the no-inflation discipline this project's own diary already holds itself to, and it is also why this skill's per-commit table is a different, complementary artefact from `docs/logbook.html`'s hand-curated milestones, not a drop-in replacement for it.

**A correction to the design specification's own closing checklist, found while integrating.** `docs/design-milestone-loc-tokens-ai-ledger.pt.md` section 12 named a `sources/inventory.md` entry as part of "integrating back." Checked against the actual precedent it cites, `intake-briefing`, before adding one: `intake-briefing` has never had an entry in `sources/inventory.md`, that file's "Tools and skills" table is scoped to third-party citations only, see the table's own rows. No entry added for `milestone-loc-tokens-ai-ledger` either, to stay consistent with the real pattern rather than the plan's unchecked assumption.

---

## Audit before installing

We applied the compact guide's own checklist, the "Before installing anything" section: read the content, look for an instruction telling the system to fetch something from an external network, check the licence before deciding.

A scan for network or execution patterns (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`) across the five sources found no automatic external-fetch instruction. The only hits were a didactic code example (a mocked `fetch` in a mattpocock/skills test skill) and legitimate local execution (superpowers' `execFileSync`, to render a Mermaid diagram to SVG, no network involved). None of the five sources required an undeclared external dependency to function as a standalone skill.

**Second audit round, 10 September 2026.** A reader sent a list of eight candidate skill repositories and asked for a comparison against this page, plus a search for anything this project was missing on software architecture, data privacy and information security. Five background agents read each candidate directly (raw file content, not marketing README) and cross-checked it against what was already installed here. Two of the eight turned out to already be covered: the karpathy-inspired guide was already this exact source, and a UI-design skill in the list matched something already active globally on the operator's machine but out of scope for this project. Four were read and set aside as citation-only or a poor fit, including one, Understand-Anything, that installs itself with a `curl | bash` one-liner and ships a hook whose own instructions tell the agent not to ask the user for confirmation before acting, exactly the pattern this checklist exists to catch. The remaining four, humanizer, three skills out of Agent Skills for Context Engineering, ai-act-skill and threat-modeling, passed the same scan run on the first round (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`, plus `requests`, `urllib`, `subprocess` and `os.system` for the three sources that ship Python). The scan found one match: `sandbox.exec()` inside a case-study code sample in `tool-design`'s `references/architectural_reduction.md`, quoting a third party's own sandboxed benchmark, not an instruction this skill executes. No source in this round required an undeclared network call to function.

**Citation in the compact guide, done in the same round.** The first five collections were installed and cited in `harness-toolkit.html` in the same sitting. This round separated the two steps on purpose, so the operator could decide on installation first, and then wrote the six-field entries, in three languages, with the `build/` mirror synced: `humanizer` in Reinforce, the context-engineering bundle in Equip, `threat-modeling` in Secure and `ai-act-skill` in Govern. This paragraph kept saying the citation was pending for nine days after it was done, since it was committed in the same commit as the entries themselves; it was corrected on 20 September 2026, by checking every published document against the repository.

**Third audit round, 5 October 2026.** `build/check_upstream.py` scans the installed copies for signals and found scripts in seven skills. Two of them are flagged for network-related calls and need reading, not trust: superpowers' `brainstorming` runs a small local HTTP server for its visual companion (`scripts/server.cjs`), and `milestone-loc-tokens-ai-ledger`'s `engine/scrub.py` calls `socket.gethostname()` and nothing else on the network. No installed skill registers hooks or declares dependencies through a manifest. The scan finds signals; it does not prove their absence.

---

## Retired

**impeccable**, retired on 20 September 2026 at the operator's request. It entered on 30 August 2026 as a documentation-only install (`SKILL.md` and `reference/`, no `scripts/`) and as the compact guide's eighteenth entry, in Inspect. Its entry is now out of the compact guide, `sources/inventory.md` and `toolkit.json`, and its local copy is out of `.claude/skills/`. The adoption record in `NEXT-STEPS.md` and in the project log stays as written: those are history, not current state.

---

## A note on the environment

Two of these collections, superpowers and the Karpathy-inspired guide, were already globally available in this environment before this installation, likely via a plugin already configured on the machine. We installed the project's local copy anyway, on purpose: the goal is for this project's work to stay reproducible on any machine that clones the repository and installs the same skills, without depending on what is configured globally on one specific machine.

---

## Real usage log

This section is what separates "installed" from "used", and it is the one that will grow the most. Every entry names the skill, the artefact it helped produce, and the date.

*No usage logged for the first day beyond the installation itself, done on 30 August 2026. All of this project's work up to that point (the repository, the compact guide rewrite, Part 2's translation, the English-primary restructuring across both repositories) was done with the harness's native tools, without any of these thirty skills.*

**`research`, 31 August 2026.** Used directly, repeatedly, at real scale, across the day's two rounds of citation correction and the later adversarial research pass on Parts 3 and 4: researching a claim against real primary sources and saving the findings as a markdown file, rather than a chat summary that disappears when the session ends. It held up well every time, consistently well-sourced output, saved to a sensible location. One real inefficiency logged rather than hidden: its own instruction to spin up a background agent adds one redundant layer of delegation when it is invoked from a call that is already a background agent. Now cited on its own in the compact guide's Inspect section, closing the gap `NEXT-STEPS.md`'s item 4 named: installed and audited at the collection level is not the same claim as individually verified and cited.

**`milestone-loc-tokens-ai-ledger`, 20 September 2026.** Its newer engine (`--enrich` and the `--dry-run` preview, merged that day) was brought to the projects that use it, and `--enrich --dry-run` was run against one of them: 14 of 38 milestones would be enriched, none refused, recorded cost US$97.7252 to US$101.7446, nothing written. This is the one real use of the skill logged here, and it was on another project. This repository's own log does not run the skill's engine, since its pipeline predates it and keeps its own `docs/assets/logbook-metrics.json`; what was ported into `build/generate_logbook_metrics.py` the same day, freezing tokens per model and cache TTL, an audited `--enrich`, counts frozen per commit, is the skill's principle re-implemented, not the skill executed. The two are kept apart on purpose, so this entry does not claim more use than there was.

**Reinstall of twelve skills and one new skill, 5 October 2026.** Classification stated before any change, from a live read of each origin: all four origins active and not archived, MIT, and the installed copies *behind* them (obra/superpowers last push 27 September 2026, mattpocock/skills 5 October, blader/humanizer 28 September, rjmurillo/ai-agents 5 October). On the operator's explicit confirmation, twelve skills were brought back to the origin's text (eight from superpowers, `retro` and `wait-what` from mattpocock/skills, `humanizer`, `threat-modeling`) in `~/.claude/skills` and in this repository's `.claude/skills` wherever each existed, and `diagnosing-superpowers`, the fifteenth skill of superpowers, was installed in both. Behaviour changes worth knowing: `executing-plans` now means executing the plan inline in the current session, no longer a separate session with checkpoints, and `using-superpowers` gains references for other tools. The previous copies were saved to a temporary folder outside the repository before the change. None of these is logged as used here, and `diagnosing-superpowers` has not run on any session.

**Reinstall of sixteen skills, 2 December 2026.** Classification stated before any change, from a live read of each origin through the GitHub API the same day: all seven origins active and not archived, and the sixteen installed copies *behind* them (obra/superpowers last commit 3 November 2026, mattpocock/skills 30 November, Yeachan-Heo/oh-my-claudecode 1 December, blader/humanizer 19 November, morellid/ai-act-skill 18 October, rjmurillo/ai-agents 2 December, this project's own milestone-loc-tokens-ai-ledger 5 November). One licence changed at the origin: rjmurillo/ai-agents moved from MIT to Apache-2.0 on 24 November 2026. On the operator's explicit confirmation, fifteen skills were brought back to the origin's text, in this repository's `.claude/skills` and, for the seven superpowers skills that also live there, in `~/.claude/skills`, and `milestone-loc-tokens-ai-ledger` was fast-forwarded from `2b6b07a` to `faaeab2`. Each origin was downloaded to a temporary folder outside the repository and read before anything was copied, the previous copies were saved there, and every copy was an overlay (every origin file written, then the files the origin dropped removed), not a delete, because Dropbox can hold a folder in the middle of a swap. The install scope stayed what it was: `humanizer` is its `SKILL.md` only, not the repository's plugin manifests, `package.json` or validation script; `ai-act-skill` is `SKILL.md`, `references/` and `tasks/`, not its `install.sh` or release scripts; `threat-modeling` comes from `.claude/skills/threat-modeling`, the same path as before, one of seven identical copies in that repository (the eighth, under `src/hermes`, differs). What the audit read in the new content: `brainstorming`'s `server.cjs`, which already opened a local server, changed one line (a safer string replacement), nothing new on the network; `subagent-driven-development` gained seven reference files and `scripts/sdd-repo`, a short shell helper that only asks git for the working tree's top directory; the URLs new in `threat-modeling`'s `generate_threat_matrix.py` are reference links in the text it writes. Behaviour changes worth knowing: `writing-skills` moved its supporting files under `references/`, `systematic-debugging` dropped its creation log and four pressure-test files, and `brainstorming` replaced its spec-document reviewer prompt with a builder-check prompt. A second read at 18:37 UTC found all 39 installed skills identical to their origins. None of these is logged as used here yet.

---

## Where this shows up

Footer of `harness-p1.html`, `harness-p2.html` and `harness-toolkit.html`, in all three languages where the piece is trilingual. And in the [project log](docs/logbook.html), trilingual, with the per-milestone detail, generated from git and the session's real usage log, never edited by hand.
