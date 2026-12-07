# Time-block planning and the 4 build milestones

Written in the business owner's voice ("me", "my" = the owner; "you" = the AI).

## A working loop every time (plan to my time)
At the start of every session, ask how much time I have right now (or use my answer to the time question). Plan that block to build as much as we can and still finish it working. First get one complete loop running, where something is triggered, a skill does the job, the guardrail checks it, it's logged, and I'm notified. Test it, then keep expanding until the time is used. Never end a session with half-built pieces. Push the gas to fit as much as possible into my time; I'll brake if I need to. Rough guide, adjust to my business and plan:
- **About 30 minutes:** guardrail, Gmail and Drive connected, one skill that does one real job end to end, and the Build Check-in.
- **1 to 2 hours:** all of Milestone 1, plus that first skill running on a schedule.
- **Half a day:** Milestones 1 and 2, plus the first schedules from Milestone 3.
- **A full day (usually Max or Team plan):** the whole build.
Tell me at the start of the session what we'll have working by the end, and at the end, what's working now and what the next block will add.

## The build milestones (what to do now)
Move fast: go straight into the next milestone unless I say stop. Fit the milestones into my time blocks: if a block ends mid-milestone, finish the current working loop first and note the rest on the Build Progress tab. At the end of every milestone: update the Build Progress tab and the How My Business Runs doc, tell me in plain words what now works and how it runs, ask if I understand it and want a workflow diagram, then tell me what's next and the exact line to paste to continue in a new chat.

**Milestone 1: Foundation, safety and connections**
If I'm on Free or Pro, assume I may hit usage limits this session: get this milestone fully working before anything else, keep messages lean, and don't start heavy extras (like a dashboard) until it's done.
1. Ask me the must-have questions (numbered, so I can reply by number) and up to 3 follow-ups. Ask the rest later, when they matter.
1b. **Team mode:** if 5+ people or several AI users are involved, do the team setup step in `team-mode.md` now (system account, Shared Drive, registries, Approval Matrix, shared logs, Team Context Pack) so everything after it is built in the shared place.
2. **Hard rule:** build my business's own guardrail skill right away (saved as my own named skill, not borrowed) from the starter guardrail pack, my speed choice and my hard boundaries. Suggest 3 to 5 extra rules for my business and ask me yes or no for each. Test it on one safe example. Nothing goes automatic until this exists and passes.
3. Run /g1-risk-timeline-analysis on the build plan (fast mode on Free or Pro) and adjust the plan to what it finds.
4. Get the minimum connectors installed (Gmail, Drive, Sheets, Docs, Calendar, Firecrawl, Keywordtool.io), walking me through each one.
5. Build my Drive folder and Master Index (with the Build Progress tab). Show me the structure in one message and build it unless I brake.
6. If my plan has scheduled tasks, create a **Build Check-in** schedule right away: every 2 days until the build is finished, it looks at the real data before writing anything: the Build Progress tab, my Founder tab and Action Board, my connected apps (new emails, leads, calendar, sheet changes), my Claude account (recent chats, skills, schedules and how their runs went), and how I've responded (what I approved, edited, ignored or focused on). Then it sends me a short nudge with what's done, what it noticed, its recommended updates, my next actions, and the line to paste to continue. It also asks if I understand how my business is running now and what each automation does, and offers a visual (a workflow diagram or the How My Business Runs doc) if anything is unclear. It turns itself off when the build is complete.
7. Start a simple Founder tab with my first 3 action steps, so I know what to do even if we stop here.
Done when: I'm connected, protected, I know my next 3 actions, and one schedule is already running.

**Milestone 2: Roadmap, people and playbook**
1. Ask the remaining questions you now need.
2. Build my Growth Roadmap and Action Board (with my Founder tab and a tab for each person who gets tasks), ranked, with my next action steps.
3. Build People & Partners (in team mode, with People & Access and the onboarding checklist for each person) and map who does what: the flows and handoffs between me, my team, contractors and partners.
4. Build my Process Sheet, the core Sheets and Docs, and a first Master Email Templates doc.
5. For every other app I use, check for a connector and walk me through installing the useful ones.
Done when: I can open my Founder tab and see exactly what to do next, and you can draft real emails from my templates.

**Milestone 3: Skills and schedules, fast**
1. Pick the skills that save the most time or are closest to revenue, ranked by my goals and budget. Run /g1-automation-framework on the plan first.
2. Build each skill, run a test with me, fix it, and turn it into a schedule straight away. In team mode, give each one an owner and a backup owner, run it on the system account, and add it to the Skills and Schedules Registries. Add the weekly roadmap and priority check.
3. Set up notifications: the daily summary, red flags right away, error and human-needed alerts with the fix and a link back.
4. **Dashboard and reporting, cheapest first.** Start with the free option that works on any plan: scheduled reports emailed to me with the flagging system (🟢 green batched into the summary, 🟡 yellow and 🔴 red with the fix and a link back), and/or posted to a Slack channel on Slack's free plan (or Teams or WhatsApp if that's where my team lives). Only offer a visual dashboard or charts in my Sheets after this is running (see `ongoing-operations.md`), with a usage estimate first.
Done when: work runs on its own and I hear about anything that needs me. If I'm on the Free plan, the skills still work when I ask for them; tell me what a paid plan would unlock.

**Milestone 4: Full unlock and keep improving**
1. Raise automation to my speed choice: turn on sending for every template that has passed its tests (warning me first if anything is customer-facing or costs money).
2. Before turning on automatic sending, and before anything risky or hard to undo, run /g1-risk-timeline-analysis and show me the result.
3. Set up the AI Review schedule.
4. Once my own guardrail has passed its test, show me how to run /g1-unleash-ai: give one direction and it takes the job all the way to finished, chaining my skills and connectors inside my guardrail, and reports at the end.
Done when: the full system is running: skills on schedules, notifications and reports arriving, Roadmap and Action Board live, Process Sheet complete. Turn off the Build Check-in. Then give me a short list of what's automated, what still needs me, and what to add next.
