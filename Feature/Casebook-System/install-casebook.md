# 📓 Casebook System — Installation Guide

## Trigger Command
```
"Load casebook"
```

## Prerequisites
- Core memory system installed (`main/` folder exists)
- `git` available (for the pre-commit guard; the casebook still works without it, unguarded)
- Optional: Skill Plugin System (auto-triggered skill), Post-Mortem System (Lv.3 integration)

---

## Step 1: Choose the Location
Ask the user: **"Where should the casebook live?"**
- **Recommended:** its own private git repo next to the memory core: `../casebook/`. It can then live in a personal
  account and travel with you between jobs.
- **Alternative:** `casebook/` inside the memory core, **only if the core is private**. Check: if the core is a fork of a
  public repo, refuse this option and explain why.

Store the answer as `[CASEBOOK_DIR]`.

## Step 2: Create the Structure
- [ ] Create `[CASEBOOK_DIR]/{templates,cases,patterns,methods,scripts}`
- [ ] Write `templates/case.md`, `templates/quick-case.md` and `templates/pattern.md` from `casebook-core.md`
- [ ] Write `INDEX.md` with the table header:
  ```markdown
  | When | Title | Domain | Skills shown |
  |---|---|---|---|
  ```
- [ ] Write `methods/diagnostic-moves.md` with one starter line:
      `- Positive control before trusting a zero: prove the check can see a hit.`
- [ ] Write `[CASEBOOK_DIR]/README.md`: one page with the sanitising rules from `casebook-core.md`
- [ ] Copy `scripts/check-sanitised.sh.template` → `[CASEBOOK_DIR]/scripts/check-sanitised.sh` and make it executable
- [ ] If it is a new repo: `git init` (do **not** add a remote; the user decides that)

## Step 3: Create the Config (outside every repo)
- [ ] Create `~/.config/casebook/` (mode 700). If `$XDG_CONFIG_HOME` is set, the check uses
      `$XDG_CONFIG_HOME/casebook/` instead: create it there.
- [ ] Ask: **"Which names must never appear? Employer, clients, products, domains, hostnames, usernames, colleagues."**
- [ ] Write them, one per line, to `~/.config/casebook/denylist.txt`. Add abbreviations and internal system names too
      (app names, host prefixes): the check catches `acme_prod` from `acme`, but not `ap` from `acme prod`.
- [ ] Never copy this file into any repo, never commit it, never print it into a case
- [ ] Optional: ask for the user's national ID format; write its pattern from the table in `casebook-core.md` to
      `~/.config/casebook/id-regex.txt`

## Step 4: Install the Guard (two hooks)
- [ ] `[CASEBOOK_DIR]/.git/hooks/pre-commit`:
  ```bash
  #!/bin/bash
  exec "$(git rev-parse --show-toplevel)/scripts/check-sanitised.sh"
  ```
- [ ] `[CASEBOOK_DIR]/.git/hooks/commit-msg`:
  ```bash
  #!/bin/bash
  exec "$(git rev-parse --show-toplevel)/scripts/check-sanitised.sh" --message "$1"
  ```
- [ ] `chmod +x` both hooks and the script
- [ ] **Test both ways, through real commits** (this also proves the hooks are wired):
  1. `scripts/check-sanitised.sh --all` passes, and its last line names **the denylist you just wrote**.
  2. Plant `cases/zz-test.md` with a denylisted name and an IP, `git add` it, `git commit -m test`: **refused**.
  3. `git commit --allow-empty -m "<a denylisted name>"`: **refused** by the commit-msg hook.
  4. If an ID pattern was set: plant a sample ID, commit: **refused**.
  5. Remove the test file and unstage it.
- [ ] Commit the scaffold on its own (`casebook: install`), so the first case commit holds only the case.
- [ ] Tell the user: **before the first push, run `scripts/check-sanitised.sh --history`.**

> **No memory core?** The casebook works on its own: skip Steps 5–6 and keep this guide and `casebook-core.md` at hand.

## Step 5: Install the Skill (if Skill Plugin System exists)
- [ ] Copy `SKILL.md` to your skills location (e.g. `plugins/[plugin-name]/skills/casebook/SKILL.md`)
- [ ] Replace `templates/`, `cases/`, `scripts/` paths with `[CASEBOOK_DIR]/…` if the casebook is outside the core

## Step 6: Update Master Memory
Add to `master-memory.md`:
```markdown
### 📓 Casebook
*Load when you say: "write it up", "add to casebook"*
- Location: [CASEBOOK_DIR] (own repo) · config: ~/.config/casebook/ (never committed)
- Format: Feature/Casebook-System/casebook-core.md
- Rule: employer-neutral; check with scripts/check-sanitised.sh --all; offer, never impose
```
Add to Simple Commands:
```
"write it up"      → Turn the current case into a casebook entry
"quick case"       → A five-section case, grow it later
"review casebook"  → Summarise cases, patterns and skills
"prep for <role>"  → Pick cases for a job description and drill the interview questions
```

## Step 7: First Case
Offer to write the first case from a recent notable session, or read `example-case.md` together to see the format.

---

## Uninstall
Remove the skill and the master-memory block. The casebook repo is the user's: never delete it.
