# 📓 Casebook System
*Turn real work into case studies you can study, reuse and tell in an interview, without carrying your employer's secrets with you.*

> *"The fix belongs to the job. The reasoning belongs to you."*

---

## What This Feature Does

Your AI companion helps you solve hard problems every week: a misleading symptom, a risk found before a change, a
diagnosis that took six wrong turns. After the fix, the reasoning usually disappears into a chat log. The Casebook
System keeps it.

- **One case study per notable case**, in a 12-section format: context, first read, a **diagnosis log** (one row per
  move), root cause, contributing factors, options, actions, **what I got wrong**, lessons, and a **60-second STAR
  version** for interviews.
- **Patterns**: when a second case teaches the same lesson, the lesson moves into `patterns/` and both cases link to it.
  Over time you build a personal playbook, not just a pile of stories.
- **Methods**: the diagnostic habits you keep reusing ("positive control before trusting a zero").
- **Employer-neutral by design**: a sanitise check (git pre-commit hook) refuses a commit that contains names from
  your private denylist, IP addresses, email addresses, ID numbers or key-like strings. Your thinking is portable;
  your employer's systems, data and code stay where they belong.
- **Quick case when time is short**: five sections in ten minutes, grown into a full case later.
- **Interview practice**: "prep for <role>" maps a job description to your cases' *skills shown* and drills you on
  the questions, comparing your answer with the case.
- **Offer, never impose**: the AI suggests "Worth a casebook entry?" after a notable case. It never writes one unasked.
- **Not only for engineers**: a lost deal, a project rescue, a hard conversation with a client all fit the same
  format; the "diagnosis log" is just "what I tried and what it told me".

## How It Differs From Its Neighbours

| | Post-Mortem | Save Diary | **Casebook** |
|---|---|---|---|
| Covers | failures | every session | **notable cases: failures, near misses, good catches, hard decisions** |
| Depth | 6 fields | session summary | **12 sections incl. a move-by-move diagnosis log** |
| Audience | your AI (avoid repeats) | you (history) | **you, later: study, interviews, a new job** |
| Portability | stays with the project | stays with the companion | **built to leave with you: sanitised, its own repo** |
| Output | lesson + prevention | narrative | **case + reusable pattern + STAR story** |

They work together: a **Major** post-mortem is a good candidate for a case, and a case can cite what the AI learned.

## Architecture

```
casebook/                       # its own private git repo (never inside a public fork)
├── README.md                   # the rules, in one page
├── INDEX.md                    # one row per case: when · title (linked) · domain · skills shown
├── templates/
│   ├── case.md                 # the 12-section case format
│   ├── quick-case.md           # the 5-section short form
│   └── pattern.md              # the reusable-lesson format
├── cases/                      # YYYY-MM-<slug>.md, one per case
├── patterns/                   # lessons that 2+ cases point to
├── methods/
│   └── diagnostic-moves.md     # habits you trust
└── scripts/
    └── check-sanitised.sh      # pre-commit + commit-msg guard, --history before the first push

~/.config/casebook/denylist.txt # OUTSIDE every repo ($XDG_CONFIG_HOME if set). Never committed.
```

The denylist lives outside every repo on purpose: a list of your employer's names is itself employer data. The check
refuses to run if it finds the denylist inside a git repo.

The guard checks **what you are about to commit** (not your working copy), **file names** and **commit messages**,
catches names inside compounds (`acme_prod`, `AcmeCorp`), refuses **binary files** such as screenshots, which it
cannot read, and names the denylist it used on every run. It is a tripwire, not a vault: the writing rules
are the real protection.

## Example

```
You: "that was a good catch. write it up"
→ AI gathers facts from the conversation and your notes (no invented detail; "not recorded" where there is none)
→ Copies templates/case.md → cases/2026-03-garden-sensor-froze-at-night.md
→ Fills the diagnosis log, root cause, what I got wrong, the STAR version
→ Writes it in neutral terms: "the main app server", "a senior colleague", "a few hundred users"
→ Lesson already in patterns/? Link it. Second time seen? Create the pattern.
→ Adds the case to INDEX.md with its skills shown
→ Runs scripts/check-sanitised.sh --all → "sanitised: 9 item(s) clean"
→ "Case filed. Commit when you are ready."
```

An invented toy example, complete, is in [`example-case.md`](example-case.md).

## Why Employer-Neutral Matters

In many countries, work made in the course of employment belongs to the employer by default, with or without a
contract clause. Your **experience, judgment and way of reasoning** go with you. The employer's **hostnames, data,
code, configs and confidential details** do not. The Casebook keeps the first and refuses the second, which keeps a
personal casebook far safer to carry between jobs.

*This is not legal advice. Your contract, an NDA or a confidentiality duty may go further than copyright: check them
and your local law.*

## Installation
Say `"Load casebook"`. See [`install-casebook.md`](install-casebook.md).

## Files
| File | Purpose |
|---|---|
| `README.md` | This overview |
| `install-casebook.md` | Installation protocol |
| `casebook-core.md` | Case + pattern formats, sanitising rules, writing rules |
| `SKILL.md` | Auto-triggered skill (for Skill Plugin System) |
| `scripts/check-sanitised.sh.template` | The guard (pre-commit, commit-msg, `--all`, `--history`) |
| `example-case.md` | An invented toy case showing the format |
