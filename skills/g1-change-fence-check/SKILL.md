---
name: "g1-change-fence-check"
description: "Run before changing anything that already exists (content, pages, schema, docs, sheets, templates, processes, SOPs, workflows, skills, automations, Claude setups): learn why it is there, add instead of replace, flag tradeoffs, judge net impact, log the change."
---

# Change Fence Check

Chesterton's fence: don't remove a fence until you know why it was put up. This skill stops changes that fix one thing while quietly undoing something that was working (a regression): a bio that loses the facts search engines matched, a title tag that loses its keyword, a sheet column renamed out from under a formula, a template that drops a required phrase, a process step cut that was catching errors, an automation rule rewritten so an old safeguard disappears, a skill edit that drops a rule someone asked for. It covers changes in general, not only content.

It is white-label. It carries no business names, IDs or rules; it reads them from the account at run time (memory, project docs, connected tools, the conversation). It writes nothing of its own: no sheet, no log file. The change record lives where the asset's own history lives.

## When to use

Before the first tool call that edits, rewrites, renames, moves, replaces, merges, simplifies or deletes something that already exists and that people, search engines, AI tools, other automations or customers rely on. Examples (not limits): website copy, page titles and meta descriptions, headings, structured data, internal links and redirects, docs and strategy files, bios and profiles, sheets (columns, headers, formulas, tabs), email and message templates, legal pages, pricing, forms, business processes and SOPs, team workflows and hand-offs, CRM pipelines and stages, AI prompts and Claude setups (skills, project instructions, memory rules, scheduled-task prompts), automations and their rules.

Also when someone says "be careful", "don't break anything", "why was it like this", "are we worse off", "change fence" or `/g1-change-fence-check`.

**Works with (chain, don't duplicate):**
- **Skills, scheduled tasks, connectors, automations:** run this check for the "why is it like this, what would we lose" part, and also run the account's automation-change review (for example a g1-automation-framework skill) for build safety (duplicates, IDs, dependents, first-run checks). Don't repeat its checks here; merge the two results into one answer.
- **Decisions that are expensive, hard to undo, time-bound or depend on other people:** also run the account's risk/timeline analysis skill (for example g1-risk-timeline-analysis).
- **Inside a guided walk-through** (for example a g1-co-pilot-operator skill): the walk-through calls this check at any stage that changes something existing; give its result as a short block the walk-through folds into its plan.
- **Brand-new work with nothing existing to protect:** skip, unless it replaces or overlaps something that exists.

## Pick the depth (fast by default)

- **Trivial (skip with one line):** typo, spacing, a broken character, formatting that changes no words, links or data. Say "fence check: trivial, skipped" and proceed.
- **Light (default, 3 to 6 lines):** a normal edit to existing content.
- **Full:** the change touches any of these, however small it looks: rankings (titles, headings, URLs, structured data, internal links, redirects, canonical tags), legal or compliance text, prices, fees or money, a named person's voice or bio, a live page or a template that sends to customers, anything other files or automations read (sheet headers, IDs, file names), or anything that cannot be cleanly undone. In doubt, go full.

The tiers are directions, not fixed rules: raise the depth whenever the stakes call for it, never lower it below what the list above requires.

## The check

### 1. Capture what is there now (before touching it)
- Save the current version somewhere it can be restored from: copy the text, note the file ID or URL and the revision, export the code block, or rely on version history only if you confirmed it exists.
- Note what depends on it: pages linking to it, formulas, automations reading it, profiles that must match it, sources it agrees with.

### 2. Work out why it is the way it is
Guess the likely reasons, then check the ones that matter against real sources (memory, project docs, past chats, the page's search data, the requester). Common reasons, as a starting set:
- search or AI visibility (a keyword, a fact that matches other sources, structured data, a link that passes authority);
- legal, compliance or brand rules (required wording, disclaimers, things deliberately left out);
- conversion (a call to action, a form field, a proof point);
- an earlier explicit request from the team (often recorded in memory or a change log);
- a dependency (another file, formula or automation expects it);
- consistency (it must match the same fact elsewhere).
If no reason can be found, say so; "no known reason" is not the same as "no reason".

### 3. Propose the change additively
- Default to adding, not replacing: keep what earns its place and add the new thing beside it.
- Remove or replace only when the existing content is wrong, harmful, outdated, contradicts a rule, or the person explicitly asked for it to go. Even then, keep the old version in the change record.
- When a removal gives something up, say what it was there for and how that benefit can be kept another way (for example a fact dropped from a bio can still be cited in references).

### 4. Show the tradeoff before acting (light and full)
One line per item: what changes, what it was there for, what is gained, what is lost. If anything is lost that a person may care about, ask first. In an unattended run, take the additive option and list the open tradeoff in the run report.

### 5. Make the change, then compare
- Compare before and after against the reasons from step 2. For ranking-sensitive changes, check that titles, headings, structured data (run it through a validator when one is available), links and URLs survived unless changing them was the point.
- Give a verdict: **net positive**, **neutral** or **net negative**, with one line of evidence. If net negative or unclear, restore the saved version or ask.

### 6. Record it where the asset keeps its history
Date, what changed, why it was there before, why it changed, who asked. Use the asset's own history: a change-log section in the doc, the commit message for site code, a note on the sheet cell or tab, the template's version note. Never create a new sheet or log file just for this skill. Never delete earlier change-log entries.

## Output (light)

**Fence check: <asset>**
- Before: saved at <where>. Depends on: <what>.
- Why it is like this: <reason(s), or none found>.
- Change: <additive / replaces X because ...>.
- Tradeoff: <gained / lost, or none>.
- After: <net positive / neutral / net negative> - <evidence>. Logged in <where>.

Full checks use the same lines with more evidence per reason, a dependency list, and the validator or comparison results.

## Rules
- Use live data. Never claim a reason or a comparison you did not actually check.
- Business-specific rules (voice, banned words, required phrases, what must never be removed) come from the account at run time; this skill never hard-codes them.
- If a source or tool fails, try another that can read the same thing before giving up, and say which one failed.
- Before anything leaves the session (publish, send, share, change a live account), run whatever guardrail, compliance or send-check skill the account has, matched by what it does. A guardrail block always wins.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
