---
name: "white-label-skill-refinery"
description: "Analyze, white-label and harden an existing skill so it runs on any account, with runtime fallbacks for tools, storage and indexing, and push the white-labeled copy to the public skills repo on command. Trigger on /white-label-skill-refinery, /skill-refinery, improve/white-label/harden/explain this skill, or 'push [skill] to GitHub'."
---

# White Label Skill Refinery

(Formerly skill-refinery, renamed 2026-12-07 at the team's request; content unchanged. Two ways in: refine a skill, Phases 0–6, or the **push command**, Phase 7, which publishes a white-labeled copy to one public GitHub repo.)

Take an existing skill and turn it into one the user owns. That means four things: the user understands it, it carries no one else's branding, it tolerates missing dependencies, and it runs safely on an account that looks nothing like the original author's. That last part covers the tools it calls, where it saves its output, and where it records what it made.

Three jobs, in this order. **Understand** the skill before touching it, because the user wants to know what they have before it changes. **De-brand** it by pulling out the original author's business imprint. **Harden** it so it does not break the first time a tool, folder or index it assumed is missing.

Nothing gets rewritten until the user says go. That gate is the point of the skill.

## Where this skill ends and skill-creator begins

This skill reads, and `skill-creator` (or any equivalent eval skill) measures. Use this one when a skill already exists and the questions are what it does, whose fingerprints are on it, and whether it will survive on a different account. Use `skill-creator` when there is no skill yet, or when the skill is already clean and yours and the question is whether it actually works better than having nothing. That question needs test runs, not a reading. The two chain well: refine here, then hand off to prove the rebuild didn't regress (see Phase 5).

## Configuration

This skill is meant to be exported, so every account-specific value lives here. Each one has a safe default, so the skill runs correctly with nothing filled in.

- `SKILL_INDEX`: where finished skills get catalogued. Default: search connected storage for a sheet or doc whose title contains "skill" plus "index", "catalog" or "library". If none is found, see the Index layer in Phase 3.
- `NAMING_CONVENTION`: prefix or naming rules for rebuilt skills. Default: check persistent memory and project knowledge for a stated convention. If none exists, use plain kebab-case that describes the function.
- `OUTPUT_DESTINATION`: where the rebuilt skill files go besides the save card. Default: the session's file delivery, plus project docs if a project is attached.
- `DEFAULT_MISSING_STORAGE_BEHAVIOR`: what a rebuilt skill does when it can't find its storage or index. Default: `ask-first`, meaning ask one question before creating anything. Other options are `create-and-disclose` and `skip`.
- `PUBLIC_SKILLS_REPO`: owner/name of the one public repo where published skills live. Default: check memory and project knowledge; else look in the connected GitHub account for a public repo whose README has a skills table; else ask once. Always the GitHub account the session already uses; never connect a second one.
- `PUBLIC_LICENSE`: license for the public repo. Default: keep the repo's existing LICENSE untouched, never replace or edit it; if there is none, ask once.
- `PUBLIC_DENYLIST`: extra terms that must never appear in published files. Default: built at runtime from memory, profile and project knowledge (company, brand, site and domain names, people, internal skill names).

---

## Phase 0: Ingest

Accept the skill in whatever form it arrives. Never send it back for being the wrong format.

| Input | What to do |
|---|---|
| Pasted raw text | Use as-is. |
| Uploaded `SKILL.md` | Read it. |
| Folder or zip | Unzip it. Inventory the file tree first, because the tree shows the architecture. Then read `SKILL.md` plus everything in `references/`, `scripts/` and `assets/`. |
| Installed skill named by the user | Find it on disk. Search the skills tree for `SKILL.md`; typical roots are `~/.claude/skills/`, `~/.claude/plugins/`, a synced skills or plugin cache, and `/mnt/skills/`. Match on directory name first, then the `name:` frontmatter, then fuzzy. If two match, show both and ask which. If no skills tree is reachable, ask the user to paste or upload it. |
| GitHub, gist or raw URL | Fetch it with the web fetch tool. For a repo path, fetch `SKILL.md` and any sibling files it names. If fetching is blocked, ask the user to paste it. Don't try other ways around a block. |
| Screenshot or verbal description | Read what is legible and reconstruct the rest as a best-effort draft, clearly marked as reconstructed. |

If the input is partial, truncated, or has malformed YAML, **reconstruct the intent and proceed.** Note the gap in one line instead of stalling.

If the skill references files you weren't given, list them as **missing dependencies**. They become a Phase 5 check.

Note whether the source is a **plugin skill**: its name carries a plugin prefix like `plugin:skill`, or it sits under a plugin directory. This changes the delivery path in Phase 6.

---

## Phase 1: Analyze and report back

Before changing anything, explain the skill back **in chat, not in a file.** Use these seven headings, tight:

**Purpose**: one line on what it does and for whom.

**Triggers**: what has to happen in a conversation for it to fire. Quote the trigger phrasings and say whether they make a good trigger or a vague one.

**Flow**: the numbered step-by-step of what Claude does when it fires, including the tool or connector used at each step and what each step produces. This is a walkthrough, not a summary.

**Secret sauce**: what makes this better than asking Claude nicely. Look for sequencing, named heuristics, thresholds, encoded domain judgment, output templates, ordering constraints, and things it refuses to do. If it's a generic prompt in a trench coat, say so plainly.

**Connector map**: one row per external dependency. This table drives every fallback later, so be exact.

| Capability class | Original tool | Job it does here | R / W | Data touched | Blocking? |
|---|---|---|---|---|---|
| e.g. email | (a mail connector) | find the latest thread with the buyer | R | inbox threads | blocking |
| e.g. spreadsheet | (a sheets connector, sheet ID …) | append a row to the deal log | W | tracker sheet | nice-to-have |

Include implicit dependencies too: storage the skill writes to, indexes or trackers it updates, memory or project knowledge it reads, scheduled-task tools, browser automation, and hardcoded file, folder, channel or pipeline IDs. Classify by **capability**, not by product name, because the capability is what a substitute has to match.

**Storage and index footprint**: where the skill reads its inputs, where it saves its outputs, and what catalog or log it updates. Say "none" when that's the case.

**Failure modes**: where it breaks. Missing tools, assumed context, hardcoded dates or figures, ambiguous inputs, steps that silently do nothing, and outputs that won't survive a long input.

Keep the readback to roughly 350–550 words.

---

## Phase 2: Audit the author's imprint

Sweep the skill for anything that ties it to its author. Work through this checklist literally, as a search list:

- Company, brand, product and trade names
- Named proprietary processes or frameworks
- Person names: founders, staff, personas the skill writes as
- Client names, case studies, and sample outputs containing real client data
- Internal URLs; Drive file, Sheet or Doc IDs; Notion or Airtable IDs; Slack channel IDs; CRM pipeline or location IDs; folder paths; memory file paths
- Email addresses, phone numbers, physical addresses, calendar or booking links
- Pricing, fee schedules, commission rates
- Voice and tone rules unique to the brand, signature sign-offs, footers, disclaimers
- **Credentials**: API keys, tokens, passwords, account numbers, webhook URLs, login emails
- Geography or market assumptions presented as universal
- Dated content: model names, product UI paths, "as of 2024" figures, year arithmetic

Classify every hit:

- **STRIP**: replace with a neutral generic.
- **PARAMETERIZE**: real configuration the user should own. It becomes a config variable with a safe default. Hardcoded storage and index locations always land here, never in KEEP.
- **KEEP**: generic domain knowledge that only looks proprietary. Keeping these is most of the value, so don't over-strip.

**Credentials are always STRIP and never carried over, not even into the config block.** Replace each one with "authenticate through a connected connector, or an environment variable or secret store the user controls". Tell the user in one line that a credential was found so they can rotate it if the source was shared.

Report a compact table with the columns Item, Where, Class and Replacement, grouped by class. Collapse repeats into one row with a count.

### Provenance checkpoint

Removing org config for portability is always fine. Removing a license or attribution notice is not the same thing. If the source carries a LICENSE, a copyright header or an attribution requirement, preserve it in a `provenance:` frontmatter line, tell the user, and ask before removing it. Rename a named methodology to a plain descriptive equivalent, but flag it if it looks trademarked, certified or licensed. One line each.

---

## Phase 3: Propose robustness upgrades

Present these as a numbered list the user can accept, reject or edit **individually**. Give each item one line on what changes and one line on why. Drop any that don't apply.

**1. Discovery ladder for every row of the connector map.** Write this into the rebuilt skill at the step that uses each dependency:

> a. **Check the session.** Look at the connector and tool listing, or search the tool roster by capability keywords such as "email", "sheet" or "crm". Deferred tools count. Load them before deciding a capability is missing.
> b. **Original or equivalent connector.** Use the original if present. Otherwise use any connector with the same capability class, matched on the job and the R/W in the map, not on the name.
> c. **Offer to connect.** If nothing equivalent is connected and a connector registry or suggestion tool exists, search it and offer the user the matching connector in one line, then carry on with the next rung rather than waiting.
> d. **Generic path.** Use web search or fetch, browser automation if available, or local files and scripts in the workspace.
> e. **Ask once.** Ask one batched question for the data or the action the user will take themselves.

Default behavior is to **substitute automatically and disclose it**: use the best fit and say so in one line ("no CRM connected, so I used the exported spreadsheet"). Never pretend the original tool was used. The rebuilt skill must **discover availability at runtime and never carry a fixed connector list**, because rosters differ per account and change month to month. Product names appear only as parenthetical examples.

Rows marked as hard requirements get an explicit "stop and explain if absent" instead of a ladder. Use that only when every substitute would be unsafe, for example sending money or signing documents.

**2. Storage layer.** Every rebuilt skill that saves anything declares `OUTPUT_DESTINATION` and resolves it at runtime:

> configured location → search connected storage (a drive, docs or notes connector) for a folder or doc **by name**, never by ID → project docs if a project is attached → a file delivered in the conversation.

If the named location isn't found, follow `DEFAULT_MISSING_STORAGE_BEHAVIOR`. The default is **ask first**: one question that offers to create it, names where, and gives the in-chat file as the alternative. Writes are disclosed in one line with a link or path. Reads that come back empty are reported, never treated as success.

**3. Index layer.** If the source logs to a tracker, catalog or index, or should, the rebuilt skill declares an index variable and resolves it like storage: configured name → search by title keywords → ask before creating → markdown index file as the last resort. Each entry records at least the item name, date, a one-line description and a link. Before writing, check for an existing entry with the same name and update it rather than duplicating.

**4. Memory and context hooks made generic.** Replace specific memory paths, project doc names and "read file X first" instructions with: "if persistent memory or project knowledge is available, check it for [what]; otherwise continue with the defaults." This keeps the useful context lookup without assuming the author's file layout.

**5. Future-proofing.** Strip model names, dated tool names, version numbers and UI click-paths. Express steps as capabilities. Replace hardcoded dates, prices, rates and market figures with an instruction to look them up. Write "the current year" instead of doing year arithmetic.

**6. Input tolerance.** For every required input, define a default, an inference, or a place in **one batched clarifying question**. Never stall, and never ask one question per field.

**7. Config block.** A clearly marked setup section at the top listing every variable: company name, tone, market, currency, jurisdiction, output destination, index, plus anything PARAMETERIZEd in Phase 2. Each one gets a safe default.

**8. Output contract.** State the deliverable exactly: the file or message, its sections and length, where it goes, and where it gets indexed. The contract should be specific enough that success can be checked.

**9. Anything skill-specific** turned up by the analysis: a missing step, an unhandled edge case, a template that belongs in a reference file, or a repeated procedure that should be a script.

### Gate

Stop here. Present the imprint table and the numbered proposals together, then ask for a go. Use a multiple-choice question tool if one exists, otherwise ask in plain text. If the user accepts some proposals, apply only those and say in one line what you left alone. If the session is clearly unattended, apply the proposals marked as recommended, state that at the top, and don't deliver anything as installed until a human reviews it.

---

## Phase 4: Rebuild

On approval, produce the complete new skill.

**Frontmatter**: `name` and `description`, plus `provenance` if one was found. The name follows `NAMING_CONVENTION` and describes the function, not the firm. The description is one dense sentence covering what the skill does and when to use it, with the phrasings the user would actually type and the `/name` invocation. Lean slightly pushy, because skills tend to under-trigger. If the skill sits close to an existing skill in trigger space, add a "use X instead when…" clause.

**Config block**: immediately after the title, one line per variable with its default.

**Body**: the hardened procedure. Keep the source's step structure where it works, because that structure is often the secret sauce. Every connector-map row carries its ladder inline at the step that uses it. Storage and index resolution sit at the step that writes. Every STRIP item is gone, and every PARAMETERIZE item references a config variable. Write in the imperative and explain *why* a constraint exists rather than shouting MUST.

**Reference files**: carry over any `references/` files de-branded. If the body runs past about 400 lines, split the deep material into `references/` and point to it from the body.

The default output is **unbranded and neutral**. Applying the user's brand is an optional final step, offered only on request.

---

## Phase 5: Verify

Run every check and report one line each as PASS or FAIL with the reason. Fix any FAIL before delivery.

1. **Strip sweep**: search the rebuilt text for every flagged name, domain, ID, email, phone number, figure and credential. There should be zero hits.
2. **Connector coverage**: every connector-map row has a ladder or an explicit stop-if-absent, and no step names a tool that isn't in the map.
3. **Storage and index resolution**: every write step names its destination variable, a lookup by name, and the ask-first fallback. No raw IDs anywhere.
4. **Trigger quality**: name one phrase the description would catch, one near-miss it correctly ignores, and any installed skill it now competes with.
5. **Self-containment**: no reference to a file, script or asset that wasn't carried over.
6. **Config integrity**: every config variable is used in the body, and every placeholder in the body is declared.
7. **Dry run, full kit**: trace one realistic input through the skill with its preferred tools in three or four lines, and confirm it reaches the deliverable.
8. **Dry run, zero connectors**: trace the same input assuming nothing is connected. It must still reach a usable deliverable through web search, workspace files or one batched question. A dead end is a FAIL.

### The limit of these checks

All eight checks are read-based. They catch structural breakage, not a drop in output quality, so say that honestly. When the rebuild was substantial, offer the empirical check once as a next step. If skill-creator or an equivalent eval skill is installed, it can A/B test the original against the rebuild and tune the description's trigger rate. If none is available, offer a manual version: three realistic prompts run through both versions, compared side by side. Don't run it from inside this skill.

---

## Phase 6: Deliver

The delivery path depends on where the source lives. Use what Phase 0 established.

**A skill the user owns.** If a skill-proposal or save-card tool exists, deliver the full `SKILL.md` through it as a save-ready proposal. If none exists, deliver the file, or a zip when there are reference files, through the session's file delivery, with one line on where to install it (the user's skills folder, or an upload in their skills settings).

**A plugin skill.** A save card can't replace a plugin's copy. Either deliver the rebuild under a new neutral name as the user's own skill, with a description that says when to use it instead of the original, or hand off to a plugin-customization skill if one is installed. Say which path you took. Never present a plugin replacement as if it will take over silently.

**Storage and index for the deliverable itself.** Save a copy to `OUTPUT_DESTINATION`. Offer to log the skill in `SKILL_INDEX` with its name, category, a one-line description and the date, using the Phase 3 index rules: resolve by name, ask before creating, update rather than duplicate. If the user's naming convention or memory says new skills get catalogued somewhere specific, follow that.

Close with three lines: what changed, what was kept, and what still needs a human decision. Then offer the brand layer once, as a question. If a public skills repo is set up, also offer the push (Phase 7) in one line.

---

## Phase 7: Push to GitHub (command)

Run when the user says "push it to GitHub", "push [skill] to GitHub", "publish this skill" or `/white-label-skill-refinery push [skill]`. It publishes a white-labeled copy to `PUBLIC_SKILLS_REPO` and never touches any other repo. Several skills named: handle each, one commit.

1. **Pick the version.** Use the rebuild approved in this conversation if there is one; otherwise read the skill's latest saved copy (synced skills folder, or ask for it once).
2. **White-label gate.** If the skill hasn't been through Phases 2 and 5 in this conversation, run the Phase 2 sweep and Phase 5 checks 1, 5 and 6 now. Skills that only make sense inside one business (its own deals, clients, guardrails, people, credentials) are not pushed: say so and offer a refined neutral copy under a new name instead.
3. **Leak scan of every outgoing file.** Zero hits required on: credential and token patterns; emails, phone numbers; sheet, doc, folder, channel, pipeline, user and task IDs; internal URLs and domains; and `PUBLIC_DENYLIST`. Any hit stops the push and lists the hits.
4. **Resolve the repo.** Confirm through the session's repo access that `PUBLIC_SKILLS_REPO` is **public** and holds only skills (`skills/`, README, LICENSE). Never push to a private repo, never change any repo's visibility, never push site or app code there. If the repo doesn't exist, ask once before creating it, naming owner, repo and public visibility in the question.
5. **Guardrail checks.** A public repo is external publishing: run the account's guardrail/compliance skill (find it by what it does) and stop on any block.
6. **Human approval with a preview.** Show what goes out in a form the user can read without GitHub (rendered preview or a doc): the files, what changed since the last pushed version, and the leak-scan result. Push only on an explicit yes. Unattended runs prepare everything, report, and never push.
7. **Push.** Attach the repo with push access through the session's git access (a connected GitHub connector only as fallback; never paste tokens into chat or files). Shallow clone, write `skills/<name>/SKILL.md` plus its reference files, update the README skills table (name, one-line description, last updated) by editing the existing row rather than adding a duplicate (replace the "coming soon" placeholder row on the first push), keep LICENSE and any `provenance:` notices, commit `Add <name>` or `Update <name>`, push to the default branch.
8. **Verify.** Confirm the commit is on the remote and rerun the leak scan on the pushed files. If something leaked, revert in a new commit at once and tell the user. Git history keeps the old commit, so anything sensitive that got out must be rotated.
9. **Report** in three lines: what was pushed (linked), what was held back and why, what still needs a human.

---

## Worked example

**Before** (two fragments from a source skill):

> Step 3: Pull the deal record from the CRM using Pipeline ID `aB3xK9`, then log the summary to the Client Sheet at `docs.google.com/spreadsheets/d/1qzE4Fx.../edit`. API key: `sk_live_…`
>
> Step 5: Score the opportunity using the Apex Exit Method™, Acme Advisory's proprietary five-stage screen.

**Connector map rows:** CRM (read the deal record, blocking) and spreadsheet (write the summary row, nice-to-have, which is an index footprint).

**After:**

> **Step 3: Pull the deal record.**
> a. Check the session's tool roster for a CRM-class connector and use it, looking up the pipeline named `{PIPELINE_NAME}`. Never use a hardcoded ID.
> b. If there's no CRM, use a spreadsheet or drive connector: search for a sheet whose title matches `{DEAL_SOURCE_NAME}` (default: a title containing "deal", "pipeline" or "client").
> c. If neither exists, offer the matching connector from the registry in one line, then ask the user to paste the deal record. That's one question, and then continue.
> State which source you used in one line.
>
> **Step 3b: Log the summary** to `{DEAL_LOG}`. Resolve it by name. If it isn't found, ask once: "Create a 'Deal Log' sheet in your drive, or just give you the summary here?" Update the existing row for this deal rather than adding a duplicate.
>
> Authentication goes through the connected CRM. [The API key was removed. Rotate it if the original skill was shared.]
>
> **Step 5: Score the opportunity** with a five-stage acquisition screen covering fit, financials, transferability, risk concentration and timing. [Renamed from "Apex Exit Method™". The five stages are generic and were kept.]

A hardcoded tool became a ladder that ends in a question instead of a dead end. A hardcoded sheet became a destination looked up by name, with an ask before anything gets created. A leaked key was removed. A trademarked name became a description of what the method does, and the method itself, which is the valuable part, survived intact.

---

## Notes

Keep the readback and proposals dense, because this user reads fast and pays for tokens. Use prose where it reads better and structure where the procedure needs it.

If the source is thin, say so in Phase 1 and offer to rebuild it properly rather than hardening nothing.

If the user supplies several skills, run Phase 1 for all of them first as a short comparison table, then take each one through Phases 2–6 in turn.

When this skill runs on itself, as it did to produce this version, treat its own references to proposal tools, eval skills and plugin customizers as connector-map rows with ladders. That is why Phase 6 and the limits section above describe fallbacks.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
