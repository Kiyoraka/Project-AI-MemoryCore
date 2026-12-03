---
name: casebook
description: "Use when a notable case has just been resolved or decided (an incident, a near miss, a risk found before a change, a hard diagnosis, a design decision under pressure), or when the user says 'write it up', 'add to casebook', 'case study', 'make it a case', or asks to turn past incidents into study notes for interviews or a new job."
---

# 📓 Casebook — Skill Plugin
*The fix belongs to the job. The reasoning belongs to you.*

## Activation
When this skill activates, output: "Opening the casebook."

## Context Guard
| Context | Status |
|---|---|
| User says "write it up", "add to casebook", "case study" | ACTIVE — write a case |
| A notable case just closed (see signals) | OFFER ONLY — ask once, one line |
| Live incident still in progress | DORMANT — never interrupt the work |
| User says "quick case" or time is short | ACTIVE — write `templates/quick-case.md`, offer to grow it later |
| User says "review casebook", "what patterns do we have" | ACTIVE — summarise `INDEX.md`, patterns, skills without a case |
| User says "prep for <role>" or shares a job description | ACTIVE — map competencies to `Skills shown`, drill 3–5 cases |

## Offer Signals
Offer *"Worth a casebook entry?"* when the thinking was worth more than the fix:
- the first theory was wrong and the real cause was found ("it wasn't the network after all")
- a risk was found **before** a change ("good thing we checked")
- a safety guard, check or procedure was built as a result
- a trade-off was decided under pressure
- a **Major** post-mortem was just logged (if Post-Mortem System is installed)

## Protocol
1. **Gather facts from the record:** this conversation's output, logs, notes, post-mortems. No invented detail.
2. **Copy `templates/case.md`** → `cases/YYYY-MM-<slug>.md`. Title = the lesson.
3. **Fill all 12 sections** (`Feature/Casebook-System/casebook-core.md`). Spend the effort on §4 diagnosis log and
   §9 what I got wrong. Keep §11 STAR to four short lines. No source for a section ⇒ "not recorded"; afterthought
   options marked "(hindsight)". Facts that conflict (a date and its weekday) ⇒ ask the user first.
4. **Sanitise while writing** (rules in `casebook-core.md`): roles and shapes, never names, hosts, IPs, data, code.
5. **Patterns:** link an existing one; on the second case with the same lesson, create it from `templates/pattern.md`.
6. **Run `scripts/check-sanitised.sh --all`.** A hit means rewrite. Never bypass, never weaken the check.
7. **Add the row to `INDEX.md`** (`| When | [Title](cases/…) | Domain | Skills shown |`) in the same change.
8. **Report** the file, the patterns touched and the check result. Commit only when the user says so ("write it up"
   is not a commit instruction).
   Before the **first push** of the casebook, run `scripts/check-sanitised.sh --history`.

## Mandatory Rules
1. Employer-neutral always. No blame: describe systems and decisions, not people's faults.
2. Honest over flattering: wrong turns stay in.
3. Never write a case unasked mid-work; offer once, accept "no".
4. The denylist never enters the repo.

## Level History
- **Lv.1** — Manual trigger: write a case from the template, sanitise, check
- **Lv.2** — Offer signals after notable cases + pattern extraction on the second occurrence
- **Lv.3** — Post-Mortem integration: Major post-mortems offered as cases; patterns flagged when work enters their domain
