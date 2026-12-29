---
title: "farrashaykar/not-just-x"
owner: "farrashaykar"
name: "not-just-x"
fullName: "farrashaykar/not-just-x"
description: "Anti-slop and humanizer skill for every medium, in English, Indonesian and Mandarin (beta). Detects machine-made habits, keeps facts and voice. No frontier model required."
sourceUrl: "https://github.com/farrashaykar/not-just-x"
stars: 640
forks: 1
language: "JavaScript"
topics: ["agent-skills", "ai-writing", "anti-slop", "chinese", "claude-code-plugin", "claude-skills", "developer-tools", "humanizer"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-29"
pushedAt: "2026-12-29T06:26:07Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English &middot; Bahasa Indonesia &middot; Bahasa Melayu &middot; Español &middot; 日本語 &middot; 简体中文


# not-just-x

An anti-slop and humanizer skill for every medium, in English, Indonesian and Mandarin Chinese.

It finds the habits that make text sound machine-made, explains why, and rewrites them so they read like a careful person wrote them. Facts stay where they are. It works on prose, captions, product pages, career documents, papers, code comments and developer text, UI strings, documentation, prompts and data narratives. One skill folder, plain Markdown references, small Node scripts, zero dependencies.

The name comes from the sentence every model loves: "It's not just X, it's Y."

**You don't need a frontier model to avoid AI slop or write like a person.** The rules, checks and rewrite guidance live in plain files and small scripts, so they work alongside the model you already use.

## See it on a real edit


**Before**

> Failure isn't the opposite of success, it's part of it. Last year I launched a course that sold just 7 seats. It taught me the real value of listening to your audience. Most creators skip this step. Don't be most creators.

**After**

> Last year I launched a course and sold 7 seats. I should have listened to my audience first. [fill in: what they told you afterwards]

The gap at the end is on purpose. The draft does not say what the audience told them, so the skill asks instead of making it up.

## What it does

**Detect.** It marks weak sentences with reasons and gives a 0 to 100 slop score. Every point traces to a rule and a sentence.

**Transform.** It checks, edits, writes from notes, or retells machine-shaped sentences while keeping the writer's good lines, jokes, sign-offs, paragraph breaks and register.

**Guard.** It compares numbers, units, dates, names, quotes, links, citations and hedges before and after. Missing facts become `[fill in: ...]` gaps, not inventions.

**Match and check.** It profiles a voice from two or three samples, checks citations and p-values for papers, and keeps English, Indonesian and Mandarin Chinese separate instead of translating one from the other.

## What it handles

Every request starts from the universal contract core.md, the language files (english.md, indonesian.md, chinese.md, register.md, voice.md), one domain core and the closest sub-medium file. The manifest lists all 11 domains and 39 sub-mediums, and `route.mjs` reads it to suggest a domain and sub file.

| Medium | Status | Sub-mediums |
|---|---|---|
| **Content** | Ready | caption, email, long-form, ads, script |
| **Product** | Ready | landing, listing, pricing-support |
| **Career** | Ready | cv, cover-letter, profile, reviews |
| **Academic** | Ready | abstract, paper, citations-stats |
| **Code** | Ready | comments, commits-pr, readme-docs, errors-logs |
| **UI/UX** | Beta | errors, microcopy, notifications-a11y |
| **Docs** | Beta | readme-api, runbook-adr, changelog-release, guide |
| **Prompts** | Beta | system, tools, rag-structured |
| **Data** | Beta | dashboard, charts, metrics-dictionary |
| **Education** | Beta | feedback, rubric-lesson, quiz |
| **Formal** | Beta | letters, notices, policy-sop, speech |

## Install

Claude Code plugin:

```
claude plugin marketplace add farrashaykar/not-just-x
claude plugin install not-just-x@not-just-x
```

For other agents, copy the folder `skills/not-just-x` to your agent's skills directory, for example `.claude/skills/`, `.opencode/skills/` or `.agents/skills/`. The skill is plain `SKILL.md`, Markdown references and Node scripts, so any agent that reads skills can use it. Scripts need Node 20 or newer and no packages. Without Node the skill still works from the reference files.

**Stay updated.** In Claude Code, turn on auto-update for the `not-just-x` marketplace in `/plugin` (Marketplaces), or run `claude plugin marketplace update not-just-x` and then `claude plugin update not-just-x`. In a copied skill folder, `node scripts/update.mjs` checks GitHub for a newer release and `--apply` updates it in place; in a git clone, `git pull` works too. Releases are listed in CHANGELOG.md.

You can also run the scripts directly:

```
node skills/not-just-x/scripts/slop.mjs draft.md
node skills/not-just-x/scripts/check.mjs --start draft.md
node skills/not-just-x/scripts/check.mjs draft.md
node skills/not-just-x/scripts/facts.mjs before.md after.md
node skills/not-just-x/scripts/voice.mjs mine1.md mine2.md --draft new.md
node skills/not-just-x/scripts/paper.mjs thesis.md --lookup
node skills/not-just-x/scripts/route.mjs "bikinin caption ig"
```

`check.mjs` and `slop.mjs` also accept `--fail-on `: the process exits with code 2 when the score reaches that threshold, so a CI step can stop on it.

Everything runs on your computer. Only `paper.mjs --lookup` (sends the DOI) and `scripts/update.mjs` (checks GitHub for a new release) use the network. You can ask in your own words:

```
this sounds like ChatGPT, fix it but keep the numbers
rapihin caption ini dong, jangan kaku, tetep pake gue
does this read as AI? don't change it, just tell me where
rewrite this error message and keep the error code
humanize these three prompts without making them vague
```

## How it works

The skill first decides whether you want a check, an edit, a new text from notes or a voice match. It loads the matching language and medium reference, uses deterministic rules when Node is available, then does a second pass for what editing breaks: a lost fact or qualifier, a deleted joke or sign-off, merged paragraphs, flattened wording, a register shift or a run of choppy sentences. More detail is in docs/ARCHITECTURE.md.

## How well it works

### Evaluation overview

| Evaluation | Scope | Latest result | Details |
|---|---|---|---|
| Unit and rule tests | `tests/`, no model | 201 tests pass | `npm test` |
| Trigger cases | 20 prompts (10 should start, 10 should stay quiet) | Claude Code 20/20, default OpenCode 20/20 | docs/MODELS.md |
| Behaviour cases | 46 cases (23 English, 23 Indonesian) | Checks passed: Claude Code 98% English / 96% Indonesian, default OpenCode 99% / 94% | docs/MODELS.md |
| Peer comparison | 24 held-out tasks, 7 English and 9 Indonesian arms, 3 judge readings | `not-just-x` mean rank 4.3/7 English and 4.6/9 Indonesian; facts kept 100% / 99% | evals/compare/RESULTS.md |
| Detector benchmark | 7 open detectors, 5% false-alarm threshold | greyscope 96.0% at 5% FPR (AUC 0.991); desklib rerun on the new set: 41.7% to 8.3% before/after (12 pairs); larger detectors need GPU | evals/detectors/README.md |
| Model and harness matrix | Claude Code, OpenCode, 7 models | trigger and behaviour results per model | docs/MODELS.md |
| Routing and classifier experiments | BM25 router, TF-IDF classifier | router applied as an optional helper; classifier rejected after the confound audit | experiments/README.md |

### Peer comparison

The comparison had 24 held-out drafts, 12 English and 12 Indonesian. A plain prompt, not-just-x and the peer skills edited each draft, and a judge who did not know which arm made which version ranked every version three times. This is the 28 December 2026 run with editor `deepseek/deepseek-v4.1-flash-1214` and judge `deepseek/deepseek-v4.1-flash-1214`.

| English arm | Mean rank | Indonesian arm | Mean rank |
|---|---|---|---|
| humanizer | 2.6 | avoid-ai-writing | 3.7 |
| avoid-ai-writing | 3.8 | humanizer-id | 4.4 |
| plain | 4.2 | humanizer | 4.4 |
| no-ai-slop | 4.2 | **not-just-x** | **4.6** |
| anti-slop | 4.2 | plain | 4.7 |
| **not-just-x** | **4.3** | anti-slop | 5.3 |
| stop-slop | 4.7 | humanizer-indonesia | 5.9 |
| | | no-ai-slop | 6.0 |
| | | stop-slop | 6.1 |

`not-just-x` kept 100% of listed facts in English and 99% in Indonesian, with 0.0 statements added per text and 0.2 changed statements in English, 0.0 in Indonesian. Its strongest scores were clarity (4.5/5 English, 4.9/5 Indonesian) and keeping the meaning (4.5/5 English, 4.3/5 Indonesian). The plain prompt was ahead in English (4.2 against 4.3); in Indonesian not-just-x was fourth of nine arms. Full tables, intervals and judge reasons are in evals/compare/RESULTS.md. A summary is in docs/BENCHMARKS.md.

The skill has changed since that run through tuning on a separate practice set, which never counts as a result, and its reference files were reorganised after it.

### Detectors

Detectors are a secondary measure, not proof of authorship. On the 96 English texts of the 28 December held-out comparison, desklib was rerun on CPU: the share above its 5% threshold moved like this:

| Detector | Before | After not-just-x | Plain prompt |
|---|---|---|---|
| desklib | 41.7% | 8.3% | 25.0% |

Four of the 12 pairs crossed down and none crossed up (exact McNemar p=0.125), with a median score change of -4.14 (95% interval -5.57 to -2.83). The larger English detectors still need a GPU for this set; in the earlier Claude Code comparison, not-just-x moved desklib from 41.7% to 25.0%, tropa-mini from 50.0% to 41.7% and greyscope from 91.7% to 83.3%. English calibration on 200 human and 200 machine texts found greyscope 96.0% at 5% false alarms (AUC 0.991), tropa-mini 80.0% (0.945), desklib 56.5% (0.870) and fast-detectgpt 12.0% (0.533, left out of before/after). No Indonesian detector reached the 50% bar. Full tables and limits are in evals/detectors/README.md.
### Tested models and harnesses

The skill has been tested in Claude Code (`claude-sonnet-5-6`) and in OpenCode (`deepseek-v4.1-flash-1214`, `kimi-k3`, `deepseek-v4-pro`, `particle-1:free`, `flint-v1.1:free`, `intellect-4:free`). On the 20-prompt trigger suite, Claude Code and the default OpenCode model both passed 20/20. On the 46-case behaviour suite, checks passed at 98% English and 96% Indonesian for Claude Code, and 99% English and 94% Indonesian for the default OpenCode model. Full numbers and failures are in docs/MODELS.md.

## Data and evidence

Shareable texts in `data/texts/` hold 1,057 human and 1,592 machine texts in English, and 1,751 human and 232 machine texts in Indonesian: human journalism, Wikipedia, blogs, Wikipedia discussions from 2022 to 2026, curated IndoNLU reviews, 29 Karya spoken transcripts and machine texts across genres. Every source and licence is listed in data/README.md.

The rules number 109, split into 19 shared, 44 English, 35 Indonesian and 11 Mandarin Chinese. The references are a universal core, language files and 11 domains with 39 sub-mediums, all listed in `references/manifest.json`. On held-out texts the score reaches AUC 0.795 in English and 0.920 in Indonesian. Per-rule tables are in docs/evidence.md. The suite has 201 tests and runs on Linux, Windows and macOS in CI.

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| 0 | Rebrand, README visuals, repo hygiene, release | Done |
| 1 | Harden Content, Product, Career, Academic, Code and evaluation reliability | In progress |
| 2 | New mediums: UI/UX, Docs, Prompts | Beta |
| 3 | New mediums: Data, Education, Formal | Beta |
| 4 | CLI package, GitHub Action, MCP server, multilingual | Ongoing |

Read the itemised plan in docs/ROADMAP.md.

## What it cannot do

| Limit | What it means |
|---|---|
| It does not prove who wrote a text | The score counts habits. People have some of these habits, and careful machine text has few. Do not use it to accuse a student or an applicant. |
| It does not promise to pass an AI detector | We test on detectors and publish what we find, but we do not tune the skill to them. |
| It does not know your story | Where a detail is missing, it asks or leaves a gap. Thin notes give a short text. |
| It does not replace your reading | Compare the facts yourself before something important goes out. |
| It is less proven in casual text | We have few human-written casual texts with a licence that lets us share them. See data/README.md. |

If your school or journal asks you to say that you used AI, say so. The skill never removes such a note.

## In this repository

| Folder | What is in it |
|---|---|
| skills/not-just-x | The skill: instructions, references per language and medium, rules, scripts |
| data | Human and machine texts in English and Indonesian (no Mandarin corpus yet), with the licence of each source |
| docs | Roadmap, architecture, benchmarks, evidence, FAQ and assets |
| evals | Behaviour and trigger cases, comparison with other skills, detector benchmark |
| tests | Checks without a model; every rule carries its own examples |
| tools | Data fetching, generation, measurement, repository metadata, routing, updates and visual generation |
| agents | Subagent workflow for collecting and curating licence-clear social media data |
| experiments | Classifier and reference-retrieval experiments, with run scripts and results |

## Contributing

Reports of false alarms help most: send the sentence and why it is fine. Rule ideas, new examples, data with a clear licence and new medium references are welcome. Read CONTRIBUTING.md first. Security reports go through SECURITY.md.

## Licence and credits

Code and instructions are under the MIT licence. Texts in `data/` keep the licence of their source. CREDITS.md names the skills, papers and data sets this work learned from. Citation metadata is in CITATION.cff.
