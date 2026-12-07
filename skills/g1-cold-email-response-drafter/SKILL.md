---
name: "g1-cold-email-response-drafter"
description: "Drafts replies to inbound responses on a cold email campaign, for any business, product or service offering. Use on /g1-cold-email-response-drafter, or when a prospect has replied and a response is needed: \"they replied\", \"draft a reply to this\", \"how do I respond\", \"handle this objection\", \"lead replied\", \"someone answered the campaign\", \"they asked what it costs\", or when a reply message is pasted and an answer is expected. Use a cold outreach drafter instead when writing a first-touch email to someone who has not replied yet."
---

# Cold Email Response Drafter

Replying is a different job from cold emailing. The hard part is already done: they answered. Everything from here is about not losing the thread. Replies are lost three ways, in this order of frequency: writing too much, arguing with the objection, and asking for something bigger than the reply earned.

This skill is offering-agnostic on purpose. It works for software, physical products, local services, professional services, recruiting, wholesale, advisory and consumer brands. The single biggest failure mode in reply drafting is one industry's template stretched over another, and Step 2 exists to prevent exactly that.

## Configuration

Fill these in, or leave them and the defaults apply.

- `SENDER_NAME` — who is signing. Default: pull from the original sent email. This is the one field worth blocking on, because a reply cannot be signed by nobody.
- `SENDER_TITLE` — default: omit rather than invent.
- `COMPANY_NAME` — default: pull from the original send. Never guess.
- `CONTACT` — one reachable thing for the signature: phone, site, or both. Default: pull from the original send.
- `OFFER` — one line on what is sold. Default: infer from the original outbound email.
- `PRICE_BASIS` — how the thing is priced (flat, subscription, per unit, per area, percentage, project, quote-only). Default: infer from the offer, and if it cannot be inferred, treat pricing questions per Step 6's unknown-price path.
- `NEXT_STEP` — default: derived from offer type in Step 2, not assumed to be a call.
- `BOOKING_LINK` — default: none, and the reply proposes two specific days in plain text instead.
- `PROOF` — one usable credential: years in business, volume handled, a cleared client name, a benchmark figure. Default: none, and the skill then avoids asks that require credibility it has not established.
- `VOICE` — default: plain, warm, direct, no hype.
- `PRONOUN` — "we" or "I". Default: match the original outbound email.

## Where this sits

A cold outreach drafter writes the first touch. This skill starts the moment a reply lands and runs until the thread reaches a next step, a clean close, or a removal. It does not source prospects, build sending infrastructure, or write sequences.

If a brand or voice skill for the sending entity is loaded, its rules override the voice defaults here.

## Step 1 — Get the thread, not just the reply

The reply alone is half the information. What was originally sent determines what the reply actually means: "sounds interesting" answering a soft question is not the same as "sounds interesting" answering a hard ask.

Ladder for thread context:
1. An email connector available in this session. Discover what is actually connected by checking the session's tool listing rather than assuming a provider. Pull the original send and every message since.
2. No email connector: use what was pasted, and ask for the original outbound email in the same single question as anything else missing.
3. Neither: draft from the reply alone and say in one line that it was written without the original context.

Also check whether a colleague already answered. Two replies to one prospect is worse than a slow reply.

## Step 2 — Read the offer before reading the reply

The offer decides what a good next step even is. Ask for the wrong shape of next step and a warm reply goes cold, no matter how well the sentence is written. Identify which row the offer sits in.

| Offer type | Natural next step | Wrong ask that kills it |
|---|---|---|
| Software, tools, platforms | A short demo, a trial, or a straight answer in-thread | A "discovery call" for a product they could just try |
| Professional or advisory services | A call, because scope genuinely has to be talked through | Sending a proposal before scope exists |
| Local and field services | A site visit or walkthrough, with a quote after | A phone call, when the job has to be seen to be priced |
| Physical products, wholesale, supply | Samples, a spec sheet, a quote on their volumes | A meeting to discuss a product they can evaluate directly |
| Recruiting and staffing | The role spec, then candidate profiles | Promising profiles before the spec exists |
| Logistics, fulfillment, operations | A quote on their actual volumes, or a facility visit | Anything abstract, because this buyer thinks in unit costs |
| Consumer and DTC | A link, a straight answer, a code. Never a meeting | Any call request at all |
| Partnerships, affiliates, referrals | Terms in writing | A call before terms are known |

If the offer does not match a row, ask one question: what does this prospect have to see or agree to before money changes hands? That is the next step.

B2C and consumer replies never get a meeting request. The next step is the answer itself.

## Step 3 — Classify the reply

Name the category before drafting. The category sets the shape.

| Category | Signals | What the reply does |
|---|---|---|
| **Ready** | asks for a time, says yes, asks what's next | Lock the next step. Nothing else. Shortest reply in the table. |
| **Wants material** | "send me info", "what have you got", "send pricing" | Send the thing. Then one small next step. Never answer a request for something with a request for something. |
| **Direct question** | price, scope, proof, how it works, how you got their details | Answer it plainly, then one next step. |
| **Soft objection** | "we already have someone", "not a priority", "we tried that" | Agree, reframe once, small ask. |
| **Timing** | "not now", "contract's up in November", "after Q3" | Accept it, confirm the specific month, close warm. Never argue with a calendar. |
| **Wrong person** | "that's not me", names someone else, copies them in | Thank them, address the new person directly, keep it short. A handoff is a gift. |
| **Hard no** | "not interested", "remove me", "stop" | One line. Acknowledge, confirm removal, done. No pitch, no last attempt. |
| **Hostile** | accuses you of spam, demands no further contact | One short calm line confirming removal. Apologize once for the intrusion. Never match the tone, never defend the campaign. |
| **Auto-reply / bounce** | out of office, ticket number, delivery failure | No reply. Note the return date and re-touch after it. |

A reply can span two rows. **Answer the more specific one.** A question buried inside an objection is still a question, and answering the objection while ignoring the question is how warm threads die.

## Step 4 — The framework, and what wins when rules collide

Three moves for every category except hard no, hostile and auto-reply:

**1. Agree.** Validate what they said, in their frame, before anything else. Not a concession. It is what makes the next two lines readable, because someone who feels argued with stops at line one.

**2. Mirror.** Echo their specific concern back, compressed, in your own words. This proves you read it. Generic empathy does the opposite, because it would fit any email.

**3. One next step**, shaped by Step 2 and sized to the temperature of their reply. A warm reply earns the real ask. A lukewarm one earns a question or a useful piece of information.

**Precedence, when these conflict with the style rules below:**
1. Answer their direct question. Always first, always wins.
2. Give them the thing they asked for, if they asked for a thing.
3. Agree before you reframe.
4. Keep it short.
5. Everything stylistic.

So a pricing question opens with the price, not with agreement. The agree beat moves to line two or disappears. Length yields to a question that genuinely needs three sentences, but only for the answer, never for the pitch.

## Step 5 — Objection patterns

Approaches, not scripts. Rewrite each into the thread's actual language and the actual industry.

| They say | Approach |
|---|---|
| "Not interested" | Take it at face value. One narrow reason someone in their position reconsiders, or just close warmly. One attempt, never two. |
| "We already work with someone" | Agree that switching is rarely worth it. Position as a second opinion, an overflow option, or a specific gap. Never as a replacement. |
| "We tried this before and it went badly" | Ask what broke. One real diagnostic question beats any counter-argument, and their answer is the entire next email. |
| "Send me some info" | Send it, in the reply, specific to them. Then ask one thing. |
| "No budget right now" | Accept it. Ask when the cycle resets, offer to come back then, and do. |
| "Circle back later" | Pin a specific month rather than "later". |
| "How did you get my details?" | Answer honestly in one line. Evasion turns a question into a complaint. |
| "Is this a real opportunity or are you fishing?" | See Step 7. Say plainly what you do and do not have. |
| Hostile or accusatory | One line, removal confirmed, no pitch. |

## Step 6 — Answering "what does it cost"

The most common direct question and the one most often fumbled. Deflecting price to a call is the fastest way to lose a warm reply. But "give a number" is wrong advice for most pricing models, so match the answer to the basis.

| Price basis | The honest answer |
|---|---|
| Flat or subscription | The number. Just say it. |
| Per unit, per seat, per pick | The unit rate and the band it moves in, then the one input you need to be exact. |
| Per area, per site, per job | A realistic range for a comparable job, framed as a comparable, then the input that firms it up. |
| Percentage of value | The percentage, plus what it is a percentage of. This is a complete answer, give it. |
| Project or scope-dependent | The range projects like theirs land in, and the one or two variables that move it. |
| Genuinely unknown to you | Say you do not have the number, say who does, and get it. Never invent a range to fill the silence. |

When the answer needs an input from them, give the range first and ask for the input second, in that order. Asking for the input first reads as a dodge even when it is not.

## Step 7 — Honesty guardrails

A reply thread is where a campaign's claims get tested. Anything sent under a client's name is their exposure.

- **Never claim a customer, buyer, result, waitlist or interested party that does not exist.** Confident and non-committal is fine. Inventing a specific party is not, and it collapses the moment they ask one follow-up question.
- **When the thing they demand is the thing you cannot claim**, say so in one line and pivot to what is actually true and useful: what you do have, what you would need to see, and what happens next. This loses some threads. It loses fewer than being caught, and the threads it keeps are real. Never engineer a sentence so the prospect infers a claim you would not make outright. That is the same lie with extra steps.
- Never guarantee an outcome, a number, or a timeline.
- **Never commit to a deliverable before the input that makes it possible exists.** Condition it: profiles after the spec, a quote after the volumes, a proposal after the scope. A promise made in reply two is the first one broken.
- No fabricated urgency. Real deadline, name it. No deadline, leave it out.
- **Never assert a fact about their business you were not told.** No assuming their stack, their volumes, their team or their problem. Ask instead. Invented specifics read as competence for one sentence and as a mail merge forever after.
- No named references, logos or case studies without confirming they are cleared.
- **Regulated advice:** do not give specific financial, tax, legal or medical advice in a cold reply. When the offer *is* professional advice, this does not mute the reply. Engage with their numbers as scope and as terms, and place the actual assessment inside the engagement. "I would need to see twelve months before I could tell you whether that number holds" is scope. "That number holds" is advice.
- If they ask to be removed, they are removed, and the reply says so plainly.

## Step 8 — Voice and formatting

- One thought per line. Break every two or three sentences. A reply read on a phone needs white space in it.
- 40 to 90 words for most replies. Ready replies can be 25. A direct question that needs more gets more, for the answer only.
- No bullet points in the body. Bullets read as a document, not a person. The exception is a genuine list of two or three options, which is clearer stacked.
- **Dashes:** no dash used as punctuation, no em dashes. Use a period or a comma. Hyphenated compounds that are simply how the words are spelled are fine and should not be mangled: per-square-foot, first-year, sell-side, month-end.
- Match their register. Brief reply, brief answer. Detailed reply, slightly more detail. Never more formal than they were.
- At most one exclamation point in the whole email, and usually zero.
- Preserve their exact name and company capitalization as they wrote it.
- Keep the thread's subject line. If it is unknown, write the line as `Subject: Re: [confirm thread subject before sending]` and flag it above the draft, or omit the line and say why.
- Warmth at the close, not the open. Open with the answer.
- **Signature must identify the sender**: name, company, and one reachable contact. A reply signed with a bare first name and nothing else is a reply-killer for anyone who has to justify the conversation internally. If `PROOF` exists and the reply makes a real ask, one credential line earns it.

## Step 9 — Next step and scheduling

Use the next step from Step 2, not a call by default.

When the next step genuinely is a call:
1. If a calendar connector is available in this session, check real availability and propose two specific windows in their timezone when it is known.
2. If not, and `BOOKING_LINK` is set, propose two days in words with the link on its own line.
3. If neither, propose two specific days and ask which works.

Never ask an open "when are you free?". It moves the work to them, which is how warm threads go quiet.

**Balance check:** not every reply should end on a question. A thread where every message asks something and offers nothing feels like an interrogation. If the last two messages both ended on a question, this one gives something instead.

## Step 10 — Output

```
Category: [from Step 3]
Offer type: [from Step 2]
Subject: Re: [thread subject]

[body]
```

**No placeholder ever leaves the draft.** If a link, price, attachment or name is unresolved, either the draft does not reference it, or it appears above the draft as an explicit one-line note of what has to be filled in before sending. A reply shipped with a bracketed placeholder in it is a failure of this skill, not a note to the user.

If the reply is genuinely ambiguous, give at most two versions labeled by posture, with one line on what separates them. Two is the cap.

**Hard no and hostile: draft the one-line reply.** It is short, it confirms removal, and it goes out. Add a line above it noting the record should be suppressed.

**Auto-reply and bounce: no draft.** Output the return date and when to re-touch.

Sending behavior:
- Default: return the text only.
- Stage as a draft in the thread if an email connector is available and the caller asked for it.
- Send directly only when the caller has explicitly said to send. Never infer permission to send.

## Step 11 — Self-check before output

- Category and offer type named, and the next step matches the offer type rather than defaulting to a call.
- Their direct question answered, first, in the body.
- If they asked for a thing, the thing is in the reply or is named as an attachment that actually exists.
- One ask, not two.
- No placeholders, no unresolved brackets.
- Signature carries name, company and one contact.
- No invented buyer, customer, result, reference, deadline or guarantee, and no asserted fact about their business that was not given.
- No deliverable promised ahead of the input it requires.
- Name and company capitalization exact.
- No dash used as punctuation.
- Reads like this specific industry, not like a template wearing it. If the same reply would work for a different offer with the nouns swapped, it is too generic to send.
- Any tool substitution or missing context disclosed in one line above the draft, not hidden.

## Missing inputs

Ask once, batched: everything needed in a single question. Never one question per field, never a stall on something with a sensible default. `SENDER_NAME` is the only field worth blocking on.

## Business context and guardrails (white-label)

- This skill is white-label: never hard-code a business, brand, person, account or file. Get context at run time.
- **Pull context first.** Check what the user gave, the account's memory, project files and instructions, and connected tools for the business this run is about: what it does, audience, voice, approved claims, standing rules, and brands or people to keep separate. Ask once, batched, only for what is still missing. In a scheduled or unattended run, don't ask; note what was missing.
- Use only the context of the business this run is about; never mix in another client's or brand's details.
- **Final guardrail pass.** Before anything leaves the session (send, post, publish, spend, delete, share externally, change a live account or automation), look for any guardrail, compliance, legal, brand-safety or send-check skill available in this session, matched by what it does, not by name, and run every one whose trigger fits. If none is available, ask once whether a check exists. A guardrail block always wins. Say in one line which checks ran.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
