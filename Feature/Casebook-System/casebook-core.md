# 📓 Casebook — Core Protocol

## Location
Default: `casebook/` as its **own private git repo**, so it can live in a personal account and travel with you.
⚠️ Do **not** put it inside your memory core if the core is a fork of a public repo: one push and your cases are public.

Config lives **outside every git repo**, because a list of your employer's names is itself sensitive:
```
~/.config/casebook/denylist.txt    names that must never appear (override: CASEBOOK_DENYLIST)
~/.config/casebook/id-regex.txt    optional national ID pattern, first line (override: CASEBOOK_ID_REGEX)
```
(`~/.config` is `$XDG_CONFIG_HOME` when that variable is set.) The check refuses to run if the denylist sits inside a
git repo, and every run prints which denylist it used and how many terms it holds: check that line once after install.

```
casebook/
├── INDEX.md          one table row per case: When · Title (linked) · Domain · Skills shown  (kept by the AI)
├── templates/        case.md · quick-case.md · pattern.md
├── cases/            YYYY-MM-<slug>.md
├── patterns/         lessons that 2+ cases point to
├── methods/          diagnostic-moves.md: habits you trust
└── scripts/          check-sanitised.sh
```

---

## Case Format (`templates/case.md`)

```markdown
# <Title: name the lesson, not the system>

| | |
|---|---|
| When | YYYY-MM |
| Domain | e.g. hosting · backups · networking · deploys · security · data |
| My role | what I was responsible for, and what I was not |
| Severity | what was at risk, in plain words |
| Skills shown | e.g. debugging · risk management · communication · leading under pressure · automation safety |
| Patterns | links to patterns/… |

## 1. Context
The situation in neutral terms: kind of system, size, who depends on it, constraints.

## 2. Trigger
What started it: an alert, a complaint, a routine check, a planned change.

## 3. First read
What I believed at the start, and why. Hypotheses, ranked.

## 4. Diagnosis log
| # | Question I asked | What I did to answer it | What came back | What it ruled in / out |
|---|---|---|---|---|
Note every positive control ("proved the check can see a hit before trusting a zero").

## 5. Root cause
Stated once, plainly. How it was proven (not just plausible).

## 6. Why it happened
Technical, process and people factors. Separate proven from likely.

## 7. Options and decision
| Option | Upside | Downside / risk | Reversible? |
|---|---|---|---|
What we chose, who decided, why. What we deliberately did not do.

## 8. Actions
- Immediate (stop the harm) · Fix (remove the cause) · Prevent (stop it coming back)
- Verification: the evidence each action worked · Rollback ready, even if unused

## 9. What I got wrong
Wrong assumptions, wasted moves, better order. The most useful section.

## 10. Lessons
- Reusable lesson (→ patterns/ if it repeats) · Early signals · The question I will now always ask

## 11. The 60-second version (STAR)
- Situation · Task · Action · Result

## 12. Interview angles
Questions this case answers well.
```

---

## Quick Case (`templates/quick-case.md`)
For when the full format would stop you from writing anything. Five sections, ten minutes; grow it into a full case
later (the AI can do that from the quick case plus your answers to its questions).

```markdown
# <Title: the lesson>
| When | Domain | Skills shown |
|---|---|---|
## What happened (context + trigger, 3 lines)
## How we found it (the diagnosis log, short)
## Root cause
## What I got wrong
## 60-second version (STAR)
```

---

## Pattern Format (`templates/pattern.md`)

```markdown
# <Pattern: a short rule you can say out loud>
## The pattern        — the situation, the trap, the move that avoids it
## Signals            — how it shows up before it bites
## The check          — the concrete test, with a positive control
## The fix / the habit
## Cases              — links to the cases where it appeared
## Counter-examples   — when it does NOT apply
```

Create a pattern on the **second** case that teaches the same lesson, not the first.

---

## Sanitising Rules (apply while writing, not after)

| Never | Instead |
|---|---|
| employer, client, product brand of the employer, person names | roles: "a senior colleague", "the client" |
| domains, hostnames, usernames, database names | shapes: "the main app server", "the orders database (tens of GB)" |
| internal names of apps, services, queues, tables, slots, channels | their role: "the analytics replica's slot", "the incident channel" |
| business numbers: customers, users, staff, sites, money | shapes: "a few hundred drivers", "a small refund" |
| clock times, places | durations or "overnight"; drop the place or say "one regional site" |
| IPs, identifying ports or paths, keys, tokens, passwords | omit, or "an internal address" |
| personal data of customers, students, staff | omit |
| pasted employer code or config | describe what it did |
| exact dates | month and year |

Keep **technical magnitudes that teach** (410 GB of WAL, a 3-minute recovery, 50k requests): they carry the lesson.
Public product names (nginx, PostgreSQL, systemd, Proxmox) are fine: they are the craft. But a distinctive product +
exact counts + versions **together** can still fingerprint a workplace: when in doubt, make the count a shape.

---

## Writing Rules
0. **No blame.** Describe systems and decisions, not people's faults. "The backup task was removed without a
   replacement", not "a colleague deleted the backups". Cases outlive jobs; people in them cannot answer back.
1. **Facts from the record:** conversation output, logs, notes. Say how each fact was known in the §4 log; elsewhere,
   only where it is not obvious. Missing detail ⇒ write less, never invent.
1a. **No source for a section ⇒ write "not recorded".** Options you only thought of afterwards go in §7 marked
   "(hindsight)". A missing rollback is written as "none recorded".
1b. **Facts conflict** (a date and its weekday, two different numbers) ⇒ ask the user before writing.
2. **Honest over flattering:** wrong turns stay in.
3. **Title = the lesson:** "A time-of-day bug: list the scheduled jobs first", not "Sensor bug".
4. **The 60-second test:** if the STAR version does not fit in four short lines, the case is not understood yet.
5. **Never bypass the hook.** A hit means rewrite. Never weaken the check to make a case pass.
6. **New name met at work ⇒ add it to the denylist** the same day, with its abbreviations and the internal names of
   systems (app names, host prefixes).
7. **Methods:** when a diagnostic move was decisive and would work anywhere ("disk full ⇒ measure what holds the space
   first"), add one line to `methods/diagnostic-moves.md`.

---

## The Check (`scripts/check-sanitised.sh`)
| Mode | When | Checks |
|---|---|---|
| *(no argument)* | pre-commit hook | the **staged** content (what the commit will contain, not your working copy) |
| `--message FILE` | commit-msg hook | the commit message |
| `--all` | any time | every file in the working tree |
| `--history` | **before the first push**, and before making the repo visible to anyone | every commit ever made |

Refuses on:
- a denylisted term in a **file name**, and any **binary file** (screenshots and attachments cannot be checked)
- a case-insensitive match from the denylist, where `_` `.` `-` count as separators and multi-word terms also match
  joined or CamelCase (`mei ling` catches `MeiLing`, `mei_ling`; `acme` catches `acme_prod`, `AcmeCorp`). A term inside
  a longer lowercase word does not match (`acme` does not hit `acmeish`). Fails closed if the denylist is missing or empty.
- an IPv4 address · an email address · private-key or known token prefixes · a long base64/hex-like string
- an optional national ID pattern via `CASEBOOK_ID_REGEX` (POSIX ERE; join several with `|`)

| Country | ID | Example `CASEBOOK_ID_REGEX` |
|---|---|---|
| Malaysia | MyKad (IC) `YYMMDD-PB-###G` | `(^|[^0-9])[0-9]{2}(0[1-9]|1[0-2])(0[1-9]|[12][0-9]|3[01])[- ]?[0-9]{2}[- ]?[0-9]{4}([^0-9]|$)` |
| Singapore | NRIC / FIN | `\b[STFGM][0-9]{7}[A-Z]\b` |
| United States | SSN | `\b[0-9]{3}-[0-9]{2}-[0-9]{4}\b` |

Write digits as `[0-9]`, not `\d`: `\d` is not portable across grep versions. The Malaysian pattern checks that
the first six digits form a plausible date, so 12-digit order numbers do not trip it, and it still catches IDs glued to
letters (`IC900101…`) or written with spaces.

### Limits (read this)
The check is a **tripwire, not data-loss prevention.** It catches the shapes above. It does **not** catch names
outside your denylist, addresses, phone numbers, screenshots, attachments, or a detail that identifies a place by
description alone ("the only hospital in town"). The writing rules are the real protection; the check catches slips.

**Platforms:** written for bash 3.2+ (macOS default) and plain POSIX tools; git hooks on Windows run it through Git for
Windows' bash. **Tested on Linux** (bash 5, GNU grep) with a 40-case suite; macOS and Windows are not yet tested, so
run the install's both-ways test there before trusting it.

Test it both ways after install: the clean repo passes, and a planted line with a denylisted name and an IP is refused.

### If something slipped
- **Staged, not committed:** fix the file, `git add` it again, commit.
- **Committed, not pushed:** fix it, then rewrite the local history (`git commit --amend`, or an interactive rebase for
  older commits). Run `--history` until it is clean. Only then push.
- **Already pushed:** treat it as exposed. Remove it from history (`git filter-repo`), force-push, and assume anyone
  with access may have a copy. If it was a credential, rotate it; deleting does not un-leak.

---

## Review & Practice Modes
- **"review casebook"**: summarise `INDEX.md`: cases per domain, patterns with their case counts, skills with no case yet.
- **"prep for <role>"**: read the job description the user gives, map its competencies to `Skills shown`, pick the
  three to five best cases, and drill: ask the interview question, let the user answer from memory, then compare
  with the case's STAR and §9 "what I got wrong". Gaps in skills ⇒ say which kind of case is missing.
- **Keep `INDEX.md` current:** add the row in the same change as the case:
  `| 2026-03 | [Title](cases/2026-03-slug.md) | domain | skills shown |`
