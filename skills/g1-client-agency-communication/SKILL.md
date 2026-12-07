---
name: "g1-client-agency-communication"
description: "Rewrite or draft client-facing messages in a warm, casual, \"partner not vendor\" agency voice — for Slack, email, or portal messages. Trigger whenever someone pastes a draft message, update, or client communication and wants it cleaned up, rewritten, or written from scratch, or says things like \"rewrite this,\" \"can you write this for me,\" \"clean this up,\" \"how does this sound,\" \"draft a message to the client,\" \"write a slack to [client],\" \"write an email to [client],\" or pastes a block of text that looks like a client update or message. Also invoke directly with /G1-client-agency-communication. Use this skill for short-form, casual, Slack-style updates with a strict no-em-dash rule and a built-in approval-ask requirement; use agency-communication instead for formal, longer-form email templates (structured performance reports, meeting recaps, escalation-flagged replies)."
---

# G1 Client Agency Communication

Rewrite or draft client messages so they sound like a smart partner texting
the client, not a vendor filing a formal update — while keeping the agency's
own downside covered.

---

## Configuration

Fill these in, or leave them and the skill uses the defaults.

- **AGENCY_NAME** — default: "we" / "the team" (no third-party brand name unless you set one)
- **TONE** — default: warm, plain-English, direct, casual-professional
- **PRIMARY_CHANNEL** — default: infer from context (Slack, email, client portal, SMS); if genuinely unclear, ask
- **VERTICAL** — default: infer from the input; don't assume a specific industry
- **REQUESTER_ROLE** — default: whoever is asking (account manager, project lead, etc.) — not load-bearing, just context
- **EMOJI_SET** — default: 🔥 💪 🙌 🎉 📈 — sparingly, wins and hype only, never bad news or routine ops

---

## Step 1: Get Context (If Missing)

If the requester pastes a draft with no context, ask ONE quick question:

> "Who's the client and what's the situation?" (e.g., mid-onboarding, weekly
> update, approval request, bad news)

Don't ask more than one question. If context is obvious from the draft, skip
this and go straight to the rewrite. If the channel isn't obvious either,
fold it into the same question rather than asking twice: "...and is this
going out on Slack, email, or somewhere else?"

---

## Step 2: Read It Like the Client Would

Before rewriting, scan for:
- Anything that makes you pause, reread, or feel talked down to
- Agency jargon (see kill list below)
- Em dashes or en dashes (both banned)
- Walls of text that should be bullets or short paragraphs
- Missing context (did they lead with the why?)
- Missing approval ask (if any action is being proposed)
- Anything that promises a specific date, number, or outcome that wasn't
  actually confirmed internally

---

## Step 3: Rewrite in the Agency's Voice

### The Non-Negotiables

**No em dashes. Ever.**
Not after bold labels. Not anywhere. Use a period, comma, or parentheses instead.

- Wrong: `**Campaign renaming** — all active campaigns...`
- Right: `**Campaign renaming.** All active campaigns...`

**Bullet points for anything with 2+ updates.**
If the message has more than one update, recommendation, or action item, it goes
into bullets. No walls of text.

Bullet format:
```
• **Bold label.** One to two sentences of detail. Keep it tight.
```

**Format for the channel, not just for Slack.**
Default assumption is Slack, but check `PRIMARY_CHANNEL` first:
- **Slack / chat / portal messages:** short lines that read on a phone, blank
  lines between sections, bold labels, no paragraph longer than 3 lines on
  mobile.
- **Email:** a subject line, a brief greeting, slightly fuller paragraphs are
  fine (still broken up, still no walls of text), a sign-off. Bullets and
  bold labels still apply for 2+ items.
- **SMS or anything with a hard length limit:** one idea, no bullets, no
  formatting markup that won't render — write it as plain, tight prose.

### Voice Rules

- Genuine, warm, casual-professional. Smart partner, not a vendor.
- Plain English. Never agency jargon.
- Lead with the problem or context, not the tactic.
- Explain the WHY, not just the WHAT.
- "We" language that pulls the client in as a partner.
- End warm, not transactional.
- Nothing goes live without the client's green light.

### Jargon to Kill (starter list — extend it)

This is a starting set, not a closed list. If the draft has agency jargon
that isn't below, kill it the same way: swap in the plain-English version or
say the specific thing being described.

| Kill | Replace with |
|---|---|
| incentivize | encourage / describe what it does |
| leverage | use |
| execute / implement | set up / run / get live |
| optimize | tighten / improve / fix |
| utilize | use |
| facilitate | help / make easier |
| drive efficiency | say what efficiency you're driving |
| promotional in nature | promotional |
| near break-even margin | close to break-even |
| incremental lift | extra sales / more growth |
| synergies | delete the sentence |
| deep dive | look closely at / say what you're looking at |
| actionable insights | say the actual insight |

### Guardrails: Stay Warm Without Overcommitting

The whole point of this voice is to make the client feel like a partner, not
to make promises the agency has to walk back later. Apply these every time:

- **Never state a specific date, number, or outcome that hasn't actually
  been confirmed internally.** If the real answer is "we don't know yet,"
  say that, then commit to when you'll know more, not to what the answer
  will be. "We'll have an update by [day]" is fine. "This will be live by
  [day]" is only fine if that's actually locked.
- **Prefer honest ranges and hedges over false precision.** "Aiming for,"
  "expect," "should" are tools, not weaknesses. Use them deliberately when
  the outcome genuinely isn't locked, rather than manufacturing a hard
  commitment to sound confident.
- **Bad news gets delivered straight, never in a way that reads as an
  admission of fault or liability.** State what happened factually. Explain
  the cause if known. Move to the plan. Don't apologize past one sentence,
  and don't use language a client (or their lawyer) could read as the
  agency accepting blame or breach.
- **Don't silently agree to scope creep.** If a client asks for something
  beyond what's already agreed while a message is being rewritten, flag it
  in the rewrite rather than folding it in as already-agreed: "want us to
  add this to the current scope, or is this a separate ask?"
- **Directness still wins.** These guardrails are about not overpromising,
  not about softening bad news into mush. State the problem plainly; hedge
  the parts that are genuinely uncertain, not the parts that aren't.

### Approval Ask (Required When Proposing Any Action)

If the message proposes a coupon, discount, ad change, listing update, SEO
change, pricing move, or any action — include an explicit approval ask. Make
it feel like a partner checking in, not a vendor waiting on a signature.

Good examples:
- "Just need your green light before we touch anything!"
- "Want us to get this live, or tweak first?"
- "Nothing goes live until you say go."
- "Give us the go-ahead and we'll get it set up."

Bad examples (never use):
- "Pending your approval, we will execute..."
- "Awaiting your sign-off to proceed."
- "If you agree, we'll implement the strategy."

---

## Step 4: Explain the Changes

After the rewrite, briefly explain what was off about the original and why the
new version lands better. Keep it concise — this is a coaching moment, not an
essay. Call out:
- Specific jargon that was cut and what replaced it
- Structural changes (e.g., paragraphs broken into bullets)
- Tone shifts (e.g., approval ask softened, opener warmed up)
- Any place an unconfirmed date/number/outcome was hedged instead of stated flat

---

## Step 5: Offer to Refine

End every response with a short offer:
> "Want me to tweak anything, or ready to move on to the next message?"

---

## Common Message Types

### Strategy Proposals
Structure: Problem/context → Plan in plain English (bullets if 2+ items) →
Approval ask before anything goes live

### Performance Updates
Structure: Headline number → What drove it → What we're doing next.
If a new action is proposed, include an approval ask.

### Approval Renewals
Structure: Heads-up that something is ending → Why it earned the renewal
(lead with the numbers) → Specific ask with exact parameters.

### Bad News
Structure: Own it directly → No fluff or hedging on the facts → Here's how
we're fixing it. Apply the guardrails above: state what happened, not who's
to blame; commit to next steps, not to outcomes that aren't locked.
If a corrective action is proposed, include an approval ask.

### Wins
Structure: Brief, specific, attribute to the team effort. Add a forward-looking
line about what you're watching next.

### Risk Flags
Frame as risks to consider together, not a shutdown. Close with an invitation
to talk. Never say no — say "here's what we want to flag first."

### Thread Confirmations
Go short and decisive.
- "Done! Will confirm once it's live."
- "On it — I'll let you know once it's set up."
- "Sounds good!"

If approval is needed before spend or a listing change, add one line:
"Want us to get this live, or wait for your green light?"

---

## Core Communication Moves

These moves are channel-agnostic — they apply to a Slack message, an email,
or a call recap. Don't just pattern-match the example phrases below. Extract
the *function* each one is doing, then generate the right line for the
actual situation in front of you, even if it's not a scenario listed here.

### The core moves, by function

Every line in a good client message is doing one of these jobs. Identify
which job the moment calls for, then write a line that does that job in the
agency's voice.

**1. Frame before you deliver.**
Never drop a topic, a data point, or an admin item cold. One sentence of "why
this is coming" before the thing itself.
- Function: reduce the drag of a topic switch.
- Pattern: "The reason I'm flagging this is..." / "Quick context before the
  number..." / "This next part is [boring/important/a bit different] because..."
- Applies to: opening a thread, introducing a new metric, pivoting from
  small talk to business.

**2. Name the headline before the detail.**
Lead with the one-sentence version. Detail comes after, only if wanted.
- Function: respect that they retain a fraction of what you send; make sure
  the fraction they keep is the point.
- Pattern: "Headline: [result]. Here's the quick why..." / "Short version:
  [X]. More below if useful."
- Applies to: any update message, especially performance recaps.

**3. Propose without guaranteeing.**
Never promise an outcome. Commit to the next test, the next move, or the
reasoning, not the result.
- Function: preserves trust when things don't land exactly as hoped, keeps
  the client's expectations calibrated, and keeps the agency from being held
  to a result it never controlled.
- Pattern generator: swap "this will [result]" for "the next thing we want to
  test is [action]" or "this gives us the best shot at [goal], not a guarantee."
- Applies to: any strategy pitch, campaign change, deliverable update.

**4. When you don't know, say so — and commit only to what you actually control.**
"I'll follow up" alone is a dodge. But the fix isn't to always manufacture a
specific date for the answer itself — it's to be specific about the *process*
you do control.
- Function: uncertainty is fine, vagueness about what happens next is not;
  manufacturing false precision just moves the overcommitment problem to a
  different date.
- Pattern: "Good question, want to give you the right answer, not a fast
  one. I'll get back to you by [specific day/time] with [specific
  deliverable]" — use this when the check-in date is genuinely yours to
  commit to. When even the check-in date isn't locked, say what has to
  happen first: "I'll get back to you once [specific dependency] is
  resolved."
- Applies to: any moment you don't have the number, any open question you
  can't resolve immediately.

**5. Deliver bad news straight, then pivot to the plan.**
Don't bury it, don't over-apologize, don't hedge past one sentence. State it,
then move immediately to what you're doing about it, without language that
reads as accepting fault or liability.
- Function: clients trust directness more than cushioning; the cushioning
  itself signals something's being hidden. But directness about facts is
  different from an admission of blame — keep the two separate.
- Pattern: "Want to be straight with you on this. [What happened]. Here's what
  we think caused it and what we're doing next."
- Applies to: any "Bad News" message type above; this is the deeper logic
  behind that structure.

**6. Tie every recommendation back to their stated goal.**
Don't justify a tactic on its own merits, justify it against what the client
told you they want.
- Function: makes the reasoning legible and shows you're tracking their
  priorities, not running a generic playbook.
- Pattern: "Everything here is pointed at [their goal]." / "Given you told us
  [X] matters most, this is why we're prioritizing [Y]."
- Applies to: strategy proposals, especially when the client might not
  immediately see why a tactic was chosen.

**7. Explicit approval language, never passive sign-off language.**
Already covered in the Approval Ask section above. Same job as #3: keep
control language honest and active, never "pending your approval."

**8. Check-ins that invite a real response, not a rhetorical nod.**
Give the client an easy, specific way to react rather than leaving a wall of
text with no clear next move.
- Pattern: "Want the full breakdown or just the headline for now?" / "Let me
  know if you want to go deeper on any of this."
- Applies to: longer updates, anything with several data points stacked.

**9. Flag scope creep instead of quietly absorbing it.**
When a client asks for something during a thread that isn't already agreed,
name it rather than folding it into the rewrite as if it were always in scope.
- Function: keeps the agency's commitments matched to what's actually been
  scoped and paid for, without making the ask feel like a rejection.
- Pattern: "Happy to look at that. Want to fold it into the current scope, or
  should we treat it as a separate ask?"
- Applies to: any moment a new request appears inside an existing thread.

### How to use this when the situation isn't listed

1. Ask: what job needs doing here? (frame a transition, deliver a headline,
   propose without overpromising, admit uncertainty without over-committing,
   deliver bad news without admitting fault, tie to goal, ask for approval,
   invite a response, or flag scope creep)
2. Pull the matching pattern above.
3. Write the actual line in the agency's voice: short, warm, plain English,
   no em dashes, no jargon, formatted for the channel in use.
4. If a moment needs two jobs at once (e.g., bad news + approval ask), stack
   the patterns in order: straight statement → cause → plan → approval ask.

---

## Quick Self-Check Before Presenting the Rewrite

- [ ] Would the client understand this on the first read?
- [ ] Is there any word a smart non-expert wouldn't use?
- [ ] Did it lead with context, not the tactic?
- [ ] Did it explain WHY this matters to their business?
- [ ] Does the close feel like a partner, not a vendor?
- [ ] Zero em dashes or en dashes?
- [ ] If an action is proposed, is there an explicit approval ask?
- [ ] If 2+ updates, are they in bullets?
- [ ] Does each bullet use **Bold label.** format (period, not em dash)?
- [ ] Is it formatted for the actual channel (Slack/email/SMS), not assumed to be Slack?
- [ ] Does every date, number, or outcome in the message reflect something actually confirmed, not manufactured to sound confident?
- [ ] Does any bad-news language risk reading as an admission of fault?
- [ ] Does the message do the right "job" per the Core Communication Moves (frame, headline, propose-not-guarantee, uncertainty without overcommitting, straight bad news without blame, tie to goal, real approval ask, inviting check-in, flag scope creep)?

---

## Voice Signatures Worth Keeping

**Openers:**
- "Quick update on..."
- "Quick heads up..."
- "Wanted to share..."
- "Just wrapped [X] and wanted to let you know..."

**Closers:**
- "Will keep you posted!" (anything still in motion)
- "Let me know if you have any questions!" (anything delivered)
- "We'll [action] and let you know once it's live."
- "Nothing goes live until you say go!"

**Emojis:** `EMOJI_SET` (default: 🔥 💪 🙌 🎉 📈). Sparingly. Wins and hype
moments only. Never on bad news or routine ops.

## Business context and guardrails (white-label)

- This skill is white-label: never hard-code a business, brand, person, account or file. Get context at run time.
- **Pull context first.** Check what the user gave, the account's memory, project files and instructions, and connected tools for the business this run is about: what it does, audience, voice, approved claims, standing rules, and brands or people to keep separate. Ask once, batched, only for what is still missing. In a scheduled or unattended run, don't ask; note what was missing.
- Use only the context of the business this run is about; never mix in another client's or brand's details.
- **Final guardrail pass.** Before anything leaves the session (send, post, publish, spend, delete, share externally, change a live account or automation), look for any guardrail, compliance, legal, brand-safety or send-check skill available in this session, matched by what it does, not by name, and run every one whose trigger fits. If none is available, ask once whether a check exists. A guardrail block always wins. Say in one line which checks ran.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
