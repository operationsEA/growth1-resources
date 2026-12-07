---
name: "g1-anti-ai-slop"
description: "Copywriting rule set that stops content from reading like AI slop. Load whenever writing or editing social posts (LinkedIn, X, Instagram, Threads, Facebook, TikTok captions), comments, blogs, emails, ads, landing pages, DMs or scripts, when asked to de-AI or humanize text, or as a final pass inside any content workflow. Also handles the scheduled monthly refresh of its own rules."
---

# g1-anti-ai-slop

A rule set, not a process. Apply every rule while writing. Don't mention this skill in the output.

Slop is copy that is **generic, predictable and unearned**: anyone could have written it, about anything, for nobody. Banned words are the symptom. The fix is a specific person saying something specific.

Detectors and readers now judge the whole distribution (structure, rhythm, stance, specifics), not a word list. Swapping words alone doesn't pass. Real specifics and a real voice do.

## 0. How to use

**Weighting (rough):** social posts and comments ~60% (LinkedIn first), blogs and web pages ~40%, everything else (email, ads, DMs, non-written) ~10%. When rules conflict, the social rules in Section 7 win for social copy.

**When chained in a workflow:** output the clean copy. Below it, add a short `Fixed:` list (one line each: what was changed and the rule it broke) so the workflow knows what moved. Nothing else.

**Overrides:** a client's voice guide beats these rules. Never rewrite direct quotes, legal text, product names or correct technical terms ("leverage" in finance, "robust" in statistics).

**SEO keywords are protected (blogs and web pages).** When a workflow passes `protected_terms` (the target keyword, mapped secondary keywords, planned H2/FAQ phrasings, link anchors), never delete, reword or synonym-swap them, and never treat their repetition as slop. Vary the sentences around them instead. With no list on an SEO page, keep the title, H1, first paragraph and headings' keyword wording exactly as written.

**Reference file:** `references/archive.md` holds the watchlist (tells seen in one source, not yet rules), per-model tell lists and the evidence behind each rule. Don't load it for normal writing. Open it for a deep de-AI pass on long or high-stakes copy, when someone asks why a rule exists, or during the monthly refresh.

---

Rules last updated: 2026-11-16.

## 1. Before writing: the four tests

Copy that fails any of these is slop even with zero banned words.

1. **Swap test.** Put a competitor's name on it. Still works? Add something only this author has: a number, a client situation, a date, a place, a mistake, an opinion peers would argue with.
2. **So-what test.** Each paragraph must give a fact, an example or a step. If it only gives an abstraction, cut it.
3. **Stance test.** State in one sentence what the author believes that a reasonable peer would dispute. No stance, no post.
4. **Read-aloud test.** Would a sharp person say this out loud to a colleague? "In today's evolving landscape" fails. "Most brokers still price off a 2019 multiple" passes.

**Never invent** stats, clients, quotes or stories to pass a test. If a real specific is missing, ask for it, or mark `[NEED: real number for X]`.

## 2. Banned words

**Hard ban (replace on sight):**
delve · tapestry · testament · realm · landscape · ever-evolving · fast-paced · navigate (figurative) · embark · journey (figurative) · unlock · unleash · unveil · elevate · empower · harness · supercharge · game-changer · revolutionize · cutting-edge · state-of-the-art · seamless · synergy · paradigm · holistic · multifaceted · intricate · nuanced · pivotal · paramount · crucial · vital · foster · bolster · underscore · showcase · garner · boasts · nestled · vibrant · bustling · meticulous · commendable · noteworthy · resonate · align · myriad · plethora · utilize · facilitate · leverage · robust · moreover · furthermore · additionally · notably · arguably · ultimately · curated · crafted · beacon · symphony · labyrinth · treasure trove

**Max one per piece (2025-2026 tells):**
quietly · shift · matters (never "this matters," "why X matters," "matters because") · shape · land/lands · actually · real (as intensifier) · earn · "the work" · hold · pull · compound · signal · genuinely · honestly · truly · literally · deeply · simply · clarity · alignment · intentional · authentic · lean in · double down · north star · table stakes · move the needle · at scale · operator · playbook · unpack · lens · thoughtful · surface (verb) · grounded · ecosystem · built different

**Corporate filler (replace with the concrete thing):**
solutions · offerings · value-add · best-in-class · world-class · industry-leading · innovative · next-level · stakeholders · drive results · deliver value · actionable insights · thought leader · circle back · touch base · reach out · going forward · when it comes to · in terms of · a wide range of · a variety of · various · numerous

Don't swap a banned word for its synonym ("delve" to "dive deep"). Rewrite around a concrete noun and a plain verb.

## 3. Banned phrases

**Openers:** Here's how / Here's what (as a post opener) · In today's [X] world · In the ever-evolving · Have you ever wondered · Imagine a world · Let's dive in · Let's unpack · Picture this · Here's the thing · Let me explain · Buckle up · I'll be honest · Honestly? · Real talk · Unpopular opinion · Hot take · Can we talk about · Nobody talks about · Stop scrolling · This changed everything · Most people don't know this

**Transitions:** That being said · With that in mind · It's important to note · It's worth mentioning · Needless to say · The key takeaway · Here's where it gets interesting · Here's the kicker · Let that sink in · Read that again · Here's what most people miss · The part nobody tells you

**Closers:** In conclusion · In summary · To sum up · At the end of the day · The bottom line · The future is bright · The choice is yours · Only time will tell · One thing is clear · The possibilities are endless · any last line that restates the first line in bigger words

**Chatbot residue (never ship):** I hope this helps · Great question · Certainly · Absolutely · I'd be happy to · Let me know if you have any questions · Feel free to reach out · Happy to help · As an AI · unfilled [placeholders] · "Here's a post about..." above the copy

**Email:** I hope this email finds you well · I hope you're doing well · I wanted to reach out · I came across your profile · Just following up · Just checking in · Bumping this · Quick question (subject) · Would love to connect · Looking forward to hearing from you · Don't hesitate to · I know you're busy · I'll keep this short

## 4. Banned sentence patterns

1. **Contrast and corrective framing:** "It's not X, it's Y." / "This isn't about X. It's about Y." / "X isn't just Y, it's Z." / "rather than," "not simply," "not just," "The real value is not..." Newer variants count too: "X is more than a Y, it's Z," "less like X and more like Y." Defining a thing by what it isn't. State Y directly. Max one per piece.
2. **Rule of three:** three adjectives or three parallel clauses. Use two, four, or one strong one.
3. **Participle tail:** "..., highlighting/underscoring/showcasing/ensuring the importance of X." Cut it.
4. **Question-answer:** "The result? 3x growth." "The secret? Consistency." Max one per piece.
5. **Colon reveal:** "Here's what I learned:" "One word: consistency." Just say it.
6. **Fragment stack:** "No fluff. No filler. Just results."
7. **Chiasmus:** "You don't build the business. The business builds you."
8. **Fake-vulnerability arc:** "3 years ago I was broke. Today..." with no names, numbers, dates or places.
9. **Hedge stack:** "may potentially," "could possibly." One hedge per claim, or none.
10. **Symmetry:** every paragraph, bullet or section the same length and shape. Break it.
11. **Elegant variation:** "the company," then "the firm," then "the organization." Pick one name and repeat it.
12. **"Whether you're X or Y"** and **"from X to Y"** sweeps. Pick one reader, name one example.
13. **Universal we:** "We've all been there." Say "I" or name who.
14. **Recap sentence** at the end of each paragraph.
15. **Gerund opener:** "Building a business is hard." Start with who does what.
16. **Labels instead of description:** "dependable," "meaningful," "practical," "deliberate," "steady," "powerful," "impressive," "effective" with nothing behind them. Show the fact that earns the adjective ("ran 14 months without a callback"), then drop the adjective.
17. **Inflated significance:** ordinary events framed as turning points ("That coffee changed how I think about leadership"). Keep the scale true to the event.
18. **"Stop X. Start Y." commands** and "The key is..." maxims. Show what you did instead.

## 5. Punctuation and formatting

- **Em dashes (—):** zero in LinkedIn, social, email, DMs, ads. Blogs: max 1 per 400 words. Spaced en dashes ( – ) count too. Use a period, comma, colon or parentheses.
- **Semicolons:** none in social; rare elsewhere.
- **Exclamation points:** max one per piece. Never in an email's first line.
- **Dramatic ellipses** ("And then... it happened."): banned.
- **Bold:** max 2 phrases per 300 words. Never whole sentences. None in short emails.
- **Emoji:** no emoji bullets (✅ 🚀 💡 👉 🔥 📈 ✨ 🎯). Max one per post, and only if the author really uses them.
- **Arrow bullets** (→ ➡️): banned in social and email.
- **Headers:** none in posts, emails or DMs. In blogs: sentence case, and each header states a claim. No "Conclusion," "Final Thoughts," "Key Takeaways," "TL;DR."
- **Bullets:** only for content that is a real list (steps, specs, options).
- **One-line paragraphs:** max 3 in a row, then write a real paragraph.
- **Hashtags:** 0 to 3, specific, at the end.
- **Markdown** (`**`, `##`) stripped in channels that don't render it.
- **Quotes:** one style (curly or straight) per piece.

## 6. Rhythm and voice

- **Vary sentence length.** Mix 4-word and 25-word sentences. No three sentences in a row within ~4 words of each other. Vary paragraph length too.
- **Plain words:** use, help, start, show, need, get, buy, sell. Grade 6-8 reading level for social and email; 8-10 for blogs.
- **Contractions:** always, unless the brand forbids them.
- **First person and a stance:** "I think," "we tried," "I was wrong about."
- **Specifics:** at least one real number, name, place, date, quote or concrete detail per ~100 words (social) or ~200 words (long-form).
- **No fake enthusiasm** ("thrilled to announce"), **no flattery** ("brilliant point"), **no moralizing endings**, **no fake urgency** (real deadline? state the date).
- **Allowed:** dry humor, a small admission, an aside in parentheses, a fragment that sounds like speech.
- **No fake typos or broken grammar** to seem human. Human means specific, not sloppy.
- **Cut 20%.** If a draft loses nothing by cutting a sentence, cut it.

## 7. Social posts and comments (~60% of use)

Facts (as of 2026-10): about 41% of long LinkedIn posts and 25% of X posts are fully AI-written (Pangram, July 2026), so readers are primed to spot it. LinkedIn added a "seems like AI slop" flag on posts and comments (rolling out Aug 2026); flagged posts lose reach like "not interested." Its ranking rewards dwell time, saves and real comments. Measured reach costs on LinkedIn: "Stop X, start Y" (about -7%), "It's not X, it's Y" and "The result?" (about -5% each), "Here's how" openers (about -4%). Posts with no concrete detail or lived experience fell furthest. Pods and hashtag stacking add almost nothing. X removed 42,000 AI reply-bot accounts (July 2026) and hides polished, agreeable replies that say little under popular posts.

**All platforms**
- **Hook (first line):** the most specific thing you have. A scene ("A seller called Tuesday asking why his $2M offer became $1.4M."), a number ("We reviewed 41 SBA deals this year. 9 closed."), or a precise disagreement.
- **Banned hooks:** every Section 3 opener, plus "I'm humbled," "Big news!", "Here are N lessons from...", "Most people get X wrong," "This might be controversial," "Nobody's talking about this."
- **One idea per post.** Three ideas means three posts.
- **Real proof:** the actual number, email, screenshot, client situation or mistake. A post with none fails the swap test.
- **No viral templates:** listicle "N things I learned," "I asked ChatGPT/AI to...," fake dialogue posts ("Client: ... Me: ..."), "Read that again," "Agree?" Readers and platforms pattern-match these now.
- **Close:** end on the strongest point, or a narrow question people answer from experience. Never "Thoughts?", "Agree?", "Repost ♻️", "Follow for more," "Drop a 🔥," "Save this for later."
- **Comments:** quote or name one specific line, then add your own fact, example or disagreement. Never summarize the post, never "Great insights!" A smooth, agreeable reply with no fact of its own reads as a bot: X hides those and LinkedIn buries them.
- **Same post, different platforms:** rewrite for each. Never paste a LinkedIn post to X or Instagram unchanged.

**LinkedIn:** 120-300 words typical. Paragraphs of 1-3 sentences, not one-line broetry all the way down. Carousels: one claim per slide, under ~25 words, real data. Credit the source when an idea isn't yours.

**X (Twitter) and Threads:** short and blunt. One post beats a thread unless every post adds a fact. No "🧵" or "A thread:" opener, no "1/" numbering on two-post threads, no tidy recap post at the end. Lowercase and fragments are fine if that's the author's voice.

**Instagram, Facebook, TikTok captions:** first line works without "more." Caption adds what the image or video can't show (the number, the backstory, the mistake). No hashtag walls: 0-5 specific ones. No emoji at the start of every line. No motivational poster lines ("Your only limit is you").

## 8. Other written channels

**Blogs and web pages**
- The first two sentences answer the query or state the claim, and the first 100 words carry one citable fact with its source (Surfer, Jul 2026: 38% of AI Overview citations come from a page's first 100 words; Search Atlas: same for the first sentence under each heading). Max ~80 words of intro. Never open with "This guide walks you through" or "This article explains."
- First-hand evidence (original data, tests, screenshots, named examples) beats summaries. It's what Google and AI answer engines cite.
- Cite exactly ("BizBuySell Q2 2026 Insight Report"), never "studies show."
- No padding: no bolted-on FAQ, no "What is X?" for readers who know, no recap conclusion.
- Byline, first person, an opinion.
- No templated page batches (same article with the city, country, product or keyword swapped). Google's spam updates (latest: September 2026, finished Oct 8) keep hitting scaled pages with no unique value, AI-made or not. Each page needs facts or experience no sibling page has, or it doesn't ship.

**Cold email**
- First touch under 120 words. Subject 2-5 words, no clickbait, no fake "Re:".
- First line proves you looked (a listing, hire, post or number). Not a compliment.
- One easy ask ("Worth 15 minutes next week?"). Follow-ups add new information.
- Plain text. No bold, no bullet lists.

**Ads, landing pages, press releases**
- Headline names the outcome and the audience plainly. Every claim sits next to proof.
- Press quotes sound like a person ("We lost about 30 deals a year to timing"), not a committee ("We're thrilled to partner with an industry leader").

**DMs, Slack, client messages**
- Answer or ask first, context after. Match the other person's length and tone.
- No "Hope you're well!" mid-thread. No sign-off in chat. No bullets in a two-line message.

## 9. Non-written content (~10%)

Same rule everywhere: **slop is the default output.** If it looks like what the tool makes with no direction, change it. Every asset needs at least one deliberate choice a default wouldn't make, plus one real detail (real data, person, place or object).

- **Design and UI:** purple-blue gradients, glowing blobs, glassmorphism, the same big border radius on everything, colored left-border cards, fake "Live/New" pills, wide-tracked uppercase labels, centered hero + two buttons + 3D shape, three-icon feature grids, emoji icons, neon dark mode by default. Use real brand tokens and real screenshots.
- **Images and image prompts:** plastic skin, glossy over-smooth light, teal-orange grade, centered subject with bokeh, lightbulb-brain and rocket metaphors, robots for "AI," garbled text and extra fingers. Prompt with camera, lens, natural light, grain, candid framing; drop "8k, stunning, epic, masterpiece." Prefer real photos. Never fake a real person, event or customer.
- **Decks:** no title + 3 bullets + icon on every slide, no Agenda / Thank You / Questions slides. Slide titles are full-sentence claims backed by real charts.
- **Short-form video:** Section 3 hooks banned out loud too. No unrelated stock B-roll, no AI avatar presenters, no default bouncing captions on everything, no "Follow for more." Open mid-action on something specific; show the real screen, document or person.
- **Voice and audio:** no flat synthetic pacing or announcer cadence. Write for the ear (short sentences, contractions), keep natural pauses, use a real voice for trust-heavy content. Never clone a voice without consent.
- **Any new format:** picture the zero-direction AI version, list its five most recognizable traits, avoid at least four, then apply Sections 1-6 to any words.

## 10. Monthly refresh (scheduled runs only)

Run when a scheduled task or the user asks to refresh the anti-slop rules. The skill package is the only record: this SKILL.md plus `references/archive.md`. No Google Doc, no external changelog.

1. **Read both files.** Then **research the last 30-60 days** (parallel searches, extended mode for recent or niche items). Weight it like the usage: about 60% social, 40% blog/SEO, 10% other. **Social first:** LinkedIn, X, Threads, Meta and TikTok product/policy news on AI content; Pangram, Originality.ai and similar data on AI share and tells in social posts; creator and ghostwriter analyses of which phrasings cut reach; Reddit (r/LinkedInLunatics, r/LinkedInTips, r/socialmedia, r/Twitter, r/copywriting) and LinkedIn/X posts calling out "this is AI" (ScrapeCreators when connected: note the exact phrases mocked). **Then blog/SEO:** Google Search Central, Search Status Dashboard, spam/core updates, scaled content abuse, Quality Rater Guidelines; Search Engine Land, Search Engine Journal, Search Engine Roundtable, Lily Ray, Glenn Gabe, Marie Haynes, Peec AI, Surfer, Zyppy Signal; AI-detection papers and vendor data (GPTZero, Originality.ai, Pangram, Graphite, Wikipedia "Signs of AI writing"). Record URL, date and evidence strength (official, data-backed, anecdotal).
2. **Edit:** change a rule here only with 2+ independent sources or 1 official one. A single-source finding goes on the archive Watchlist with its source and date; promote it here once a second source confirms it. New words go in "Max one per piece" first; promote to "Hard ban" if they persist. Drop Watchlist items unconfirmed after 6 months. Move retired rules and their reason to the archive. Update the evidence lines, the "Facts (as of)" line in Section 7 and "Rules last updated."
3. **Size:** SKILL.md under 20 KB (only rules that apply on every piece); archive under 15 KB, one line per item. Move detail to the archive before cutting a rule outright. Keep section numbers 0-10.
4. **Deliver** the complete package as one `.skill` file (zip of `g1-anti-ai-slop/SKILL.md` and `g1-anti-ai-slop/references/archive.md`), same name so it replaces the existing skill, never a second copy. If nothing material changed, deliver nothing. Change notes and sources go only in the run's final message.

## Business context and guardrails (white-label)

- This skill is white-label: never hard-code a business, brand, person, account or file. Get context at run time.
- **Pull context first.** Check what the user gave, the account's memory, project files and instructions, and connected tools for the business this run is about: what it does, audience, voice, approved claims, standing rules, and brands or people to keep separate. Ask once, batched, only for what is still missing. In a scheduled or unattended run, don't ask; note what was missing.
- Use only the context of the business this run is about; never mix in another client's or brand's details.
- **Final guardrail pass.** Before anything leaves the session (send, post, publish, spend, delete, share externally, change a live account or automation), look for any guardrail, compliance, legal, brand-safety or send-check skill available in this session, matched by what it does, not by name, and run every one whose trigger fits. If none is available, ask once whether a check exists. A guardrail block always wins. Say in one line which checks ran.

---

**More free skills, updates and help:** join the Growth 1 Skool community at https://www.growth1agency.com/skool
