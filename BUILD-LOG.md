# Build log

An editorial layer on top of git history across every project under
`~/sites/personal-projects`. Commits are the source of truth; this file is
"what changed and why it matters to someone who doesn't have the repo open" —
the raw material for weekly social posts.

- **Written by:** the `social-log` skill, triggered by a `PostToolUse` hook after
  every commit. The hook drops a `status: stub` block; the skill rewrites it
  into an enriched entry.
- **Read by:** the `social-draft` skill, weekly, to draft posts.
- Newest entry first. Once this file gets long, older years move to `log/2026.md`.

Entry format lives in
`skills/social-log/reference/entry-format.md`.

<!-- entries below -->

## 2026-12-23 09:02 · movethink-app · 8b6a73d
**What:** On movethink's "log your first run" screen, Record is now the big button on top, with the same waveform icon as the app's record button. Type it and Do it later sit side by side below.
**Why it matters:** Talking through a workout is the main way to log one, so the screen now leads with it. Using the same icon teaches people what to look for later.
**Shareable:** yes — before/after of the three buttons; the waveform icon here next to the one in the tab bar.
**Tags:** #polish #ui #design
_15 files changed, 111 insertions(+), 34 deletions(-) · branch `cloving/task-c6d977c2edc7`_
status: enriched

## 2026-12-23 08:26 · movethink-onboarding · d01ab80
**What:** Noted the next onboarding tweak: on "Want to log a run?", Record goes on top with the same waveform icon as the app's record button, and "Later" becomes "Do it later".
**Why it matters:** Decision log only; the change itself is a queued ticket. Not a post.
**Shareable:** no
**Tags:** #onboarding #decision-log
_1 file changed, 15 insertions(+), 4 deletions(-) · branch `brain-offer-record-on-top`_
status: enriched

## 2026-12-22 13:18 · movethink-app · ce60410
**What:** movethink's goal setup now asks for miles or kilometers before weekly, monthly or annually, and starting goals are half what they were (5 a week for a run or walk). The reminder and first-entry screens are centered too.
**Why it matters:** A big default goal can put someone off before their first run. Starting lower makes the goal feel doable, and the questions come in a more natural order.
**Shareable:** yes — the goal screen before/after, showing the new order and the lower starting number.
**Tags:** #polish #ui #design
_22 files changed, 238 insertions(+), 43 deletions(-) · branch `cloving/task-62a2cb5dad4c`_
status: enriched

## 2026-12-22 12:34 · movethink-onboarding · 247cc4c
**What:** Wrote down two onboarding tweaks after trying it on the phone: the goal screen asks miles or km before week/month/year and starts at a gentler 5 a week, and the reminder and "Want to log a run?" screens sit in the middle like the welcome screen.
**Why it matters:** Internal decision log only; the actual change is queued as a ticket. Plumbing, not a post.
**Shareable:** no
**Tags:** #onboarding #decision-log
_1 file changed, 26 insertions(+), 1 deletion(-) · branch `brain-onboarding-layout-revisions`_
status: enriched

## 2026-12-21 15:08 · movethink-app · e68cee4
**What:** movethink's home screen no longer starts out blank. With nothing logged yet, it shows a "Log your first run" card (or whichever activity your first goal is for) with Type it and Record buttons.
**Why it matters:** An empty list on day one gives you nothing to do. Now the empty state is the first step, one tap from logging something.
**Shareable:** yes — the empty home screen with the new card, light and dark; tapping Record.
**Tags:** #new-feature #ui #design
_12 files changed, 241 insertions(+), 25 deletions(-) · branch `cloving/task-112747fb7fe6`_
status: enriched

## 2026-12-21 14:05 · assistantOS · 2b02759
**What:** assistantOS now saves what you just typed before the app reloads or the page closes. If a save fails, Reload stays on the page and tells you instead of carrying on.
**Why it matters:** Losing the last sentence you typed is a quick way to stop trusting an editor. Reloading for an update or closing the tab is now much less likely to cost you work.
**Shareable:** yes — typing in a document, hitting Reload right away, and the text still being there; the message when a save fails.
**Tags:** #bugfix #polish
_10 files changed, 194 insertions(+), 24 deletions(-) · branch `cloving/task-9ebb1688725a`_
status: enriched

## 2026-12-21 13:14 · movethink-app · 086d3ed, c1550b0
**What:** The "log your first run" step in movethink's onboarding now offers three choices: Later, Type it, and Record. Before, it was record-by-voice or skip.
**Why it matters:** Not everyone wants to talk to their phone on day one. Typing gives them a quiet way to log a first run, so fewer people skip the step entirely.
**Shareable:** yes. The first-entry step on device showing the three buttons; tapping Type it.
**Tags:** #onboarding #ios #new-feature
_5 files changed, 222 insertions(+), 46 deletions(-) · branch `cloving/task-e6be0861f713`_
status: enriched

## 2026-12-21 12:36 · assistantOS · 21fcc70, 71da12f
**What:** On a project's Kanban board in my assistant app, only the board scrolls sideways now. Before, the whole page scrolled with it, so the project title slid off the left edge whenever I looked at the Done column.
**Why it matters:** A small layout bug that made the page feel broken every time I opened it on a laptop screen. I asked for it as a one-line ticket and the agent queue built and merged it within the hour.
**Shareable:** yes. Board scrolled right, before (title cut off) and after (title stays put).
**Tags:** #polish #ui #bugfix #cloving
_5 files changed · branch `main`_
status: enriched

## 2026-12-21 11:42 · movethink-website · 00d3b1e
**What:** Kept the site's image fallback in step with the new softer orange light behind the "Mood over miles." panel, and removed the old image nothing used.
**Why it matters:** Plumbing behind the glow fix logged earlier today; nothing new to see.
**Shareable:** no
**Tags:** #plumbing #web
_8 files changed, 27 insertions(+), 12 deletions(-) · branch `cloving/task-5af422f5cec5`_
status: enriched

## 2026-12-21 10:16 · movethink-onboarding · cf7c302, 1bed148
**What:** Logged a design revision made by marking up a phone screenshot: the "log your first run" step in onboarding gets a "Type it" button next to "Later" and "Record", for people who'd rather not talk to their phone. Also logged that Home's empty state should invite a first activity with the same two buttons.
**Why it matters:** Decision-log housekeeping; the actual button ships in a later ticket. Minor on its own.
**Shareable:** no
**Tags:** #decision-log #onboarding
_1 file changed · branch `brain-first-entry-type-it`_
status: enriched

## 2026-12-21 09:24 · movethink-app · ac68c3e
**What:** If you pick kilometers during onboarding, the route map for your first run now shows kilometers too. It was still showing miles from the saved default.
**Why it matters:** A first-run bug that quietly told new users their choice didn't stick. Small, but it's the first screen after they made the choice.
**Shareable:** no
**Tags:** #bugfix #onboarding #ios
_4 files changed, 26 insertions(+), 6 deletions(-) · branch `cloving/task-ab70e155ad59`_
status: enriched

## 2026-12-21 08:58 · movethink-website · 3109491
**What:** The orange light behind the "Mood over miles." panel on movethink's home page now spreads out and fades into the page, the same way the light behind the talk panel does. Before, it was cropped narrow, so its edge showed as a bright, hard streak down the side.
**Why it matters:** The whole look of the site is soft light melting into black, and one panel had a visible seam in it. I put two backgrounds side by side, said this one spreads and blends far better, make the orange one like it, and that's now what's live.
**Shareable:** yes. Before/after of the "Mood over miles." panel: the hard orange streak, then the soft spread.
**Tags:** #polish #design #ui
_4 files changed, 22 insertions(+), 9 deletions(-) · branch `main`_
status: enriched

## 2026-12-21 08:49 · movethink-website · 5f3fc0e, 6d77eb0
**What:** Every band of light on movethink's home and privacy pages now has a warm still image to show before the live light starts drawing (and for good on devices that can't draw it). The old violet, blue and magenta stills are gone, and one image that was stretched about 27% too wide now has the right shape.
**Why it matters:** After the light went warm-only, a slow phone could still flash the old purple for a moment before the real light appeared. Small, but it's the first thing some visitors see. Built by the agents on its own branch, not merged yet.
**Shareable:** no
**Tags:** #polish #perf #design
_19 files changed, 80 insertions(+), 19 deletions(-) across 2 commits · branch `cloving/task-5af422f5cec5` (closes #37)_
status: enriched

## 2026-12-21 00:06 · movethink-app · 014b489, 9962a2d, d397715, 8bc50a2
**What:** The onboarding step where you set your goal distance got its new look from the Figma frames (activity name as the headline, Weekly / Monthly / Annually chips, a big number), plus a new Miles / Kilometers switch. Pick kilometers and the goal, the Home screen and your first entry all use kilometers right away.
**Why it matters:** Until now, anyone outside the US had to set a goal in miles and change units later in settings. Now it's asked at the moment it matters, and the app never opens in the wrong unit while it waits on the network. On its branch with screenshots in both units, not merged yet.
**Shareable:** yes. The goal step in miles and in kilometers, light and dark (the branch's screenshots).
**Tags:** #new-feature #ui #onboarding #design
_6 to 8 files changed per commit (184+/40-, 92+/18-, 4 screenshots) · branch `cloving/task-ab70e155ad59` (#30)_
status: enriched

## 2026-12-19 16:04 · movethink-website · 00d0d88, 46036a9, 9d24d2a
**What:** A second build agent ran the "warm-only light" ticket at the same time as the first. By the time it finished, the first one's version had already shipped, so it merged main, kept the shipped version and dropped its own copy.
**Why it matters:** Plumbing: two agents picked up the same ticket. The change itself is the warm-only light entry from earlier that day. The agent also wrote down a lesson so it checks main first next time.
**Shareable:** no
**Tags:** #agents #infra
_14 files changed, 188 insertions(+), 195 deletions(-) at the merge · branch `cloving/task-ff77443db476` (#36, duplicate of PR #39)_
status: enriched

## 2026-12-19 15:46 · assistantOS · 73ff3a0, 25e9549, e2e1b52, 03f6ffa, 0215d4c
**What:** In my assistant, "New ticket" on a project the agents build now opens one open box. I type or say what I want, the planner can ask me at most one question, and a plan of tickets comes back that I can rename, trim or change in plain words. Approving it creates the GitHub issues in order, with their dependencies, and says which ones start building now.
**Why it matters:** Writing tickets one at a time was the slowest part of handing work to the agents. Now a sentence becomes a backlog. The planner runs locally with read-only tools and can't write to GitHub itself, and if creating the issues fails part way, a retry makes only the missing ones. The agents built it over three tickets, from a brainstorm they ran themselves.
**Shareable:** yes. Typing a description, the plan coming back, editing it, Approve, then the board with the new tickets.
**Tags:** #new-feature #agents #ai #ux
_29 files changed across 5 commits (549+, 266+, 23+, 6+, 706+) · branches `cloving/task-e603d4abc782`, `cloving/task-897fc1ce6040`, `cloving/task-df473f2b7ae4` (#121, #122, #123)_
status: enriched

## 2026-12-19 15:43 · movethink-app · a0d7f2d, 16a876a
**What:** movethink's first onboarding screens got their new look from Figma: big headlines with a grey line under them, slimmer buttons, a welcome that greets you by first name, new "start with a goal" rows, the goal shown as the same card you'll see on Home, and a "Want a reminder?" screen.
**Why it matters:** Onboarding is the first impression of the app, and it had drifted from the designs. Now it matches them, and the goal you set looks like the real thing on Home before you've even finished. Merged into the app's main branch.
**Shareable:** yes. Welcome, goal, goal confirmation and reminder screens before/after.
**Tags:** #design #ui #onboarding #polish
_6 files changed, 227 insertions(+), 109 deletions(-), plus a merge of main · branch `cloving/task-8600ae9d2ce9` (#29)_
status: enriched

## 2026-12-19 15:13 · movethink-app · 353f4cf
**What:** movethink's loading screen and sign-in screen now show the real movethink logo, sized and placed as in the Figma frames. Sign-in used to show the name typed out in plain text.
**Why it matters:** The logo is the brand, and the first two screens anyone sees weren't using it. Small, but it makes the app feel finished from the first second.
**Shareable:** yes. Sign-in before/after, plus the loading screen, light and dark (screenshots are in the repo).
**Tags:** #polish #design #ui
_8 files changed, 108 insertions(+), 8 deletions(-) · branch `cloving/task-8a4556a3cf00` (#28)_
status: enriched

## 2026-12-19 14:47 · movethink-onboarding · ca970de, da8a0ce
**What:** Wrote down the call to rebuild movethink's loading screen, sign-in and onboarding to match a fresh set of Figma screens, including what the new designs drop from earlier today's fixes.
**Why it matters:** Bookkeeping: the decision log, not the build. The redesign itself is queued as four Cloving tickets (#28 to #31) and is worth a post when it lands.
**Shareable:** no
**Tags:** #docs #onboarding #design
_1 file changed, 25 insertions(+), 3 deletions(-) · branch `brain-onboarding-figma`_
status: enriched

## 2026-12-19 10:23 · assistantOS · e735101, 90f2c6a, df0b36f, 8922471, 6384a94, a9dc6d4
**What:** My assistant's project board now has the two buttons I asked for that morning. "Start now" on a queued ticket starts building it straight away, and when the agents' queue stops, the board says why and offers "Restart the queue". If a restart fails it says so at once, and it all fits on a phone.
**Why it matters:** The queue kept stopping after one failed network call and waited for me to restart it from a terminal. Now it's one tap from my phone. Same day from decision to working buttons, plus a fix for a test that failed on timing.
**Shareable:** yes. The board with the stopped-queue banner and Restart, and a queued card with Start now, on a phone.
**Tags:** #new-feature #agents #reliability #ux
_10 files changed, 361 insertions(+), 31 deletions(-) in the first of 6 commits · branches `cloving/task-e4053845a22d`, `cloving/task-5ae048352f7c`, `cloving/task-d0e1f8c28d18` (#128)_
status: enriched

## 2026-12-19 10:04 · assistantOS · eb3d408, 036e5c3
**What:** You can now star people in my assistant's Memory, and starred people stay at the top of the list. The star works from the list and from the person page, and search covers both groups.
**Why it matters:** A small one: the few people I talk to most no longer get lost in a long alphabetical list. It uses the same star as projects already did.
**Shareable:** no
**Tags:** #new-feature #ux
_10 files changed, 332 insertions(+), 86 deletions(-), plus a merge of main · branches `cloving/task-915534eff22c`, `cloving/task-5ae048352f7c` (#119)_
status: enriched

## 2026-12-19 09:58 · assistantOS · 5a9f3ee
**What:** Decided that my assistant's project board gets two buttons for getting the build agents unstuck: "Start now" on a queued ticket, and "Restart the queue" when the queue has stopped. Queued it as a ticket for the agents.
**Why it matters:** The agents' queue gives up after one failed network call and waits for me to restart it from the terminal. That happened several times in one morning. Bookkeeping for now; the post is when the buttons ship.
**Shareable:** no
**Tags:** #product-decision #agents #reliability
_1 file changed, 12 insertions(+) · branch `main`_
status: enriched

## 2026-12-19 09:49 · assistantOS · d4ef664, 372b774, 6a8a165
**What:** Rebuilt the person page in my assistant. It used to show a long list of every topic from every meeting someone was in. Now it shows three things, read straight from my 1:1 notes: the projects we've talked about lately, a two-line summary of each of our last three 1:1s, and the open action items, each with a box to tick it done (with Undo). The build agents did all three tickets one after another.
**Why it matters:** The old page was noise: lots of topics, and you couldn't tell which ones were about this person. The fix came from changing the note-taking step, not adding more AI. The transcript skill now writes a one-line summary when it saves a 1:1, so the page just reads the notes, with no extra AI call and nothing new leaving the laptop.
**Shareable:** yes. Before and after of the person page, with invented names only.
**Tags:** #new-feature #ux #agents #local-first
_16 files changed across three merged PRs · branches `cloving/task-7e52d4b73166`, `cloving/task-2edbc40f5e5f`, `cloving/task-5ae048352f7c`_
status: enriched

## 2026-12-19 09:18 · assistantOS · 614523b, e84ae4c
**What:** A build agent brainstormed its own intake screen. For the "describe what you want and approve a plan" idea, it drew five wireframes: the dialog growing into the plan, a composer on the board, a plan page, a conversation, and an outline. It had them checked twice by a reviewer agent and wrote a memo recommending the plan page.
**Why it matters:** The agents are designing the screen that will feed them work, and they show their options before building anything, the way a designer would.
**Shareable:** yes. The five wireframes side by side in the playground.
**Tags:** #agents #ux #brainstorm #wireframes
_24 files changed, 532 insertions(+), 1 deletion(-) · branch `cloving/task-d0e1f8c28d18`_
status: enriched

## 2026-12-19 09:09 · movethink-website · a769dc0
**What:** The glowing bands of light on movethink's home and privacy pages are now warm only: no pink or blue. Red ran toward magenta, so it got a warm version too. The original glow lab is untouched.
**Why it matters:** A small colour call, but the site's light now reads as one consistent warm sunset instead of drifting into cool tones band to band.
**Shareable:** yes. Home page before and after, bands in view.
**Tags:** #polish #color #web
_7 files changed, 173 insertions(+), 11 deletions(-) · branch `cloving/task-5b47cdf4fa73`_
status: enriched

## 2026-12-19 09:05 · movethink-onboarding · c7b4b02, 6cc24fd
**What:** Wrote down the decision to add a "send yourself the weekly reminder now" button to movethink's admin tools, and queued the work as a ticket for the build agents.
**Why it matters:** Bookkeeping: the button itself isn't built yet. Worth a post once it ships, alongside the reminder.
**Shareable:** no
**Tags:** #product-decision #agents #notifications
_1 file changed, 11 insertions(+) · branch `onboarding-test-followups`_
status: enriched

## 2026-12-19 08:56 · assistantOS · 60f612d
**What:** Decided to replace the "new ticket" form in my assistant with one open box: I describe what I want, the agents break it into a plan of tickets, I approve it, and the tickets get created. Queued a vision ticket where an agent brainstorms the UX first, plus three build tickets that wait on it.
**Why it matters:** Filling in title, files, why and acceptance criteria one ticket at a time is the PM work the agents are better at. The fun part: the agents design their own intake screen before building it.
**Shareable:** yes, once the vision ticket's brainstorm lands (the playground ideas side by side)
**Tags:** #agents #ux #new-feature #product-decision
_1 file changed, 20 insertions(+) · branch `main`_
status: enriched

## 2026-12-19 08:53 · Cloving lessons · 4dd3c20
**What:** The build agents wrote down a lesson for themselves: an issue that's only about operations (restarting something, say) has no code for them to change.
**Why it matters:** Plumbing. The agents keep a notes file of what earlier runs learned, and this is one line in it. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #agents #plumbing
_1 file changed, 1 insertion(+) · branch `cloving/task-2d5b0639fdc1`_
status: enriched

## 2026-12-19 08:49 · movethink-onboarding · dee0f0f
**What:** Five fixes to movethink's new onboarding, from a test where 50 AI evaluators playing different kinds of people tried two versions of it. There's now a "Type it instead" link next to Record for the first entry. Switching a goal between week, month and year keeps the same pace (12 miles a week becomes 50 a month) instead of resetting. You can tap the distance and type it. The app says why iOS is about to ask for the microphone before it does. And the welcome screen says "You talk, it writes it down."
**Why it matters:** The test was clear that tapping beats talking for setting a goal (49 of 50), but also that 44 of 50 would skip the voice entry at the end, which is the app's best moment. These fixes go after the reasons people gave: no way to type, a number that kept resetting, a slow stepper, and two permission prompts arriving with no warning. Running a simulated panel before real users is a cheap way to find the obvious friction first.
**Shareable:** yes: the week/month/year switch converting the number, "Type it instead" beside Record, and a chart of the test results (49 of 50, 44 of 50 skip)
**Tags:** #onboarding #ux-research #voice #ios #movethink
_8 files changed, 318 insertions(+), 78 deletions(-) · branch `onboarding-test-followups`_
status: enriched

## 2026-12-19 08:37 · assistantOS · 52e8fd6
**What:** Settled what a person's page in my assistant should show: the projects we've talked about lately, a short summary of our last three 1:1s, and the action items still open. It replaces a long list of every topic from every meeting they were in. People can also be starred so the ones I care about stay at the top. Queued as four tickets for the agents to build.
**Why it matters:** The old page tried to be clever with an AI digest and ended up noisy. The better answer was to read what my note-saving process already writes down, so the page is instant and nothing extra leaves my machine.
**Shareable:** no (a decision record; worth a post once the rebuilt page ships)
**Tags:** #memory #product-decision #agents
_1 file changed, 28 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-12-19 08:26 · movethink-website · 33908ca
**What:** Renamed the "App opens and screens" item in the movethink admin dashboard's side menu to "App opens", so it fits on one line like the rest.
**Why it matters:** Small polish: it was the only menu item that wrapped to two lines, which broke the menu's rhythm. Minor; not worth its own post.
**Shareable:** no
**Tags:** #polish #ui #admin
_3 files changed, 14 insertions(+), 4 deletions(-) · branch `main`_
status: enriched

## 2026-12-19 08:05 · movethink-onboarding · 8a0f02e
**What:** New movethink accounts now start with "tap then talk" onboarding instead of a single "Set a goal" form: tap an activity, set a distance over a week, month or year with a stepper, confirm the goal, get offered a once-a-week Sunday-evening reminder, then optionally tell the app about your last run, walk, ride or swim out loud and see it read back as a "Your first entry" card before it saves.
**Why it matters:** The old form asked for a goal and left you on an empty app. Now you finish setup with a goal, a gentle nudge to come back, and one real entry already in, and voice shows up at the one moment it's best at (telling the story of a workout) instead of everywhere. This is the direction picked from last week's brainstorm, chosen after running it on my own phone through an admin-only preview mode that walks the whole flow without saving anything.
**Shareable:** yes — the distance stepper with Week/Month/Year, the reminder offer, recording the first entry, and the "Your first entry" card; ideally a short screen recording of the whole flow.
**Tags:** #new-feature #ui #design #ai #movethink
_15 files changed, 1276 insertions(+), 226 deletions(-) · branch `onboarding-tap-then-talk` (PR #23)_
status: enriched

## 2026-12-15 09:58 · design-context · 4b72052, e548d82, b4fb555, a2c89b6
**What:** Turned the winning format from the context test into a short recommendation people can act on: two layers (a central repo for slow-changing direction, local files with each project for the day-to-day), why each element earns its place, and the evidence moved to an appendix with links to every round's report and the slides.
**Why it matters:** Seven rounds of grades don't persuade anyone on their own; a one-page "here's the structure, here's why" does. It also says plainly what's still open (where local context lives) instead of pretending it's settled.
**Shareable:** no — internal work repo. The general idea (split agent context into slow central direction and fast local status) could be posted later in my own words if work is fine with it.
**Tags:** #content #ai #design #dx
_1 file changed, 198 insertions(+), 127 deletions(-) across 4 commits · branch `main`_
status: enriched

## 2026-12-14 19:40 · design-context · 2aa446f, fd83865, 9dcb195, 2bc299c, ced67e0, 1c1de9c, 92a9176, 59774ac, ec8ad22, 0d96525, 220abd4
**What:** Ran a seven-round experiment in one evening on how to write product and design context so coding agents make good design calls. Each round built a new candidate format from the last round's feedback, ran it and a fixed control against the same scenarios, had the answers graded blind, and kept the winner; the last round checked the best two formats against 16 new scenarios nobody had tuned for. Both held up (about +2 points over today's structure), and the recommendation is the round-6 format: one short status file per surface, a clear precedence rule, named owners, and "stop and ask" lines only for questions that are actually open.
**Why it matters:** Everyone is writing AGENTS.md files on instinct. This put numbers on what helps: explicit statuses (decided, proposed, exploring) and a default to build while waiting on an answer beat long prose, and a held-out set showed the gains weren't just overfitting to the test.
**Shareable:** no — internal work repo with internal project content. The method (blind-graded rounds, a fixed control, a held-out check at the end) is a possible future post in general terms if work is fine with it.
**Tags:** #experiment #ai #design #dx
_536 files changed, 147919 insertions(+) across 11 commits · branch `main`_
status: enriched

## 2026-12-13 21:33 · movethink-app · b3cc3b7
**What:** Signing in with Google on the movethink iPhone app now goes through Google's own iOS sign-in instead of a web page run by the app's backend. The iOS "wants to use … to sign in" alert now says google.com, and Google's account picker names movethink.
**Why it matters:** Before, both screens showed a raw backend address (a string of random letters followed by .supabase.co), which is exactly what a phishing page looks like. The first thing a new person sees when they sign up shouldn't make them wonder if they're being scammed. Not tested on a device yet, and it needs one setting turned on in the backend before it works.
**Shareable:** yes — before/after of the iOS sign-in alert and of Google's account picker (crop or blur the account list).
**Tags:** #polish #bugfix #integration #movethink
_4 files changed, 93 insertions(+), 11 deletions(-) · branch `google-native-sign-in`_
status: enriched

## 2026-12-13 17:28 · movethink-app · 4b2ce6a, 4415643
**What:** Two more takes on movethink's first-run flow. One walks the person through it a step at a time on the app's real voice screen. The other drops voice from goal setting entirely: tap an activity, then a distance over a week, a month or a year, then get one optional chance to log your last workout by talking.
**Why it matters:** The earlier versions leaned hard on voice, with the goal spoken, follow-ups spoken and the entry spoken, and that felt like too much to ask of someone who opened the app thirty seconds ago. The simpler version keeps voice for the one moment it shines, telling the story of a run, and makes everything else a tap. It's also much cheaper to build, since there's no need to parse a spoken goal.
**Shareable:** yes. Side-by-side phone screens of the voice-everything flow and the tap-then-talk flow.
**Tags:** #onboarding #voice #design-process #brainstorm #movethink
_25 files changed, 1336 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-12-11 10:16 · assistantOS · 2c5a749
**What:** When a Cloving agent run stops to ask me something, the question now opens on a one-line verdict ("the review passed; a missing key stopped the merge") and a Suggested answer card, with the full report, review and log folded away underneath. The suggested answer is the one dark button.
**Why it matters:** These questions used to open on a wall of agent log, and I had to read all of it to work out what was actually wrong. Now the answer is usually one tap, and the detail is there if I doubt the suggestion.
**Shareable:** yes — the question pane in the Inbox, before (log wall) and after (verdict + Suggested card), on phone and desktop.
**Tags:** #ui #design #cloving #agents
_7 files changed, 274 insertions(+), 60 deletions(-) · branch `cloving/task-9a52fcd4830b`, merged to `main` (#113)_
status: enriched

## 2026-12-11 10:02 · assistantOS · 2591000
**What:** The groundwork for the verdict above: assistantOS now reads why a Cloving run stopped and sums it up in one sentence, then suggests an answer. Stop when the same thing failed twice or the machine is at fault (missing key, network, GitHub), give it two more rounds when the reviewer asked for changes, and never suggest closing the PR.
**Why it matters:** Mostly plumbing, but it encodes how I actually answer these questions, so the app can make the call I'd make most of the time.
**Shareable:** no (shows up in the #113 post)
**Tags:** #ai #cloving #agents #refactor
_5 files changed, 328 insertions(+), 10 deletions(-) · branch `cloving/task-8664e0152841`, merged to `main` (#112)_
status: enriched

## 2026-12-11 09:09 · assistantOS · 8bd749d, b665e8d
**What:** The answer buttons on a Cloving question now stay pinned to the bottom of the screen, in the same raised bar as the Merge button, and the run's log is folded under a collapsed "Latest result" row instead of filling the pane. On a phone the options stack full width at a thumb-friendly height. The design call is logged in the repo's decisions.
**Why it matters:** On a long question you had to scroll past the whole log to find the buttons. Now answering works the same way as merging, always in the same spot.
**Shareable:** no (superseded a day later by #113; post that instead)
**Tags:** #ui #polish #cloving
_8 files changed, 169 insertions(+), 23 deletions(-) · branch `cloving/task-a8f996acf6fc`, merged to `main` (#110)_
status: enriched

## 2026-12-10 21:05 · movethink-app · 33ef1ef, 144d067, ed8e86a, 4ffac2b, 48eabe5, a52032b, c70192a, 7d7a8cd
**What:** Admins can now preview movethink's whole first run from Profile: onboarding, then the empty app, with test entries allowed. It runs in a sealed session that writes nothing to the server and nothing to the real account. Cloving built it as four issues, from an "is this person an admin" check up to the full preview.
**Why it matters:** I had a blind spot. Once you've onboarded, you never see onboarding again, so you can't tell whether it's still good. Now I can walk through it as a brand-new user, as often as I like, without wrecking my own data. It was also the first real feature built end to end by the Cloving queue in this repo, with three issues running at once.
**Shareable:** yes. Profile's Admin row, then the onboarding running inside the preview, with a short clip.
**Tags:** #new-feature #onboarding #admin #cloving #agents #movethink
_4 issues (#14 to #17), merged as PRs #18 to #22_
status: enriched

## 2026-12-10 18:28 · assistantOS · 7e7a821
**What:** When a Cloving agent run stops to ask a question, it now lands in Needs you on the board and in the Inbox as "Question waiting", and I can answer it right there with one button per option, or a text box when there are none. Before, only approvals showed up.
**Why it matters:** Runs were quietly stalling on questions I didn't know about until I went to the terminal. Now everything the agents need from me is in one place.
**Shareable:** no (the question UI was redesigned in #110 and #113; post the final version)
**Tags:** #new-feature #cloving #agents
_14 files changed, 462 insertions(+), 24 deletions(-) · branch `cloving/task-232cf1ed09a5`, merged to `main` (#106)_
status: enriched

## 2026-12-10 17:36 · assistantOS · cb44c94, 48fe5ea, b726789, 550a00e
**What:** The Projects overview now opens on a bar chart of pull requests merged, one bar per hour for Today and per day otherwise, each bar split by repo in its own colour. Hover, tap or slide a finger across to see the count per repo. Three follow-up rounds made it easy to use on a phone (the whole chart is one touch surface, so the thin hourly bars aren't guesswork), stopped the count card covering the heading, and stopped the page jumping when the data loads.
**Why it matters:** The Inbox already tells me what's waiting on me, so the overview should answer "how much is shipping, and where" at a glance. With agents opening PRs across six repos, a chart says that faster than a table. Built without a chart library.
**Shareable:** yes — the overview with the chart on Today and on a week, a phone clip of a finger sliding across the bars, and the stacked colours by repo.
**Tags:** #new-feature #ui #dashboard #cloving
_4 commits, 24 files changed, 673 insertions(+), 106 deletions(-) · branch `cloving/task-8620effa5ed6`, merged to `main` (#105)_
status: enriched

## 2026-12-10 16:59 · assistantOS · 0656a4b, 09ce647, b95e077, 67c95dd
**What:** Cards on the Cloving board can now be dragged between Backlog and Queued. Dropping a card in Queued hands it to the agents; dragging it back holds it. A tap still opens the card, a vertical swipe still scrolls on a phone, and if the request fails the card slides back with an error. Three small follow-ups tidied a code comment and the agent's lessons file.
**Why it matters:** Queuing work is the main thing I do on that board, and dragging a card into a column is the gesture everyone already knows from Trello. Before it was a small icon button per card.
**Shareable:** yes — a short clip dragging a card from Backlog to Queued and back, on desktop and on a phone.
**Tags:** #new-feature #ui #ux #cloving
_4 commits, 3 files changed, 276 insertions(+), 14 deletions(-) · branch `cloving/task-b2fed40a172d`, merged to `main` (#104); 09ce647 was superseded by b95e077_
status: enriched

## 2026-12-10 16:11 · assistantOS · d46fdef
**What:** Queued a change to the new Projects overview: drop the "Needs you" list at the top and put a bar chart of PRs merged per day there instead, each bar split by repo. The numbers table below stays.
**Why it matters:** Planning only. The Inbox already tells me what's waiting on me; the overview should answer "how much is shipping, and where" at a glance, and a chart does that faster than a table.
**Shareable:** no (post the overview with the chart once #105 ships)
**Tags:** #planning #dashboard #cloving
_1 file changed, 13 insertions(+) · branch `main`_
status: enriched

## 2026-12-10 16:07 · assistantOS · 7041401
**What:** Queued a ticket so the Cloving board gets drag and drop: pull a card from Backlog into Queued to hand it to the agents, or drag it back to hold it.
**Why it matters:** Planning only. Queuing work is the main thing I do on that board, and dragging a card into a column is the gesture everyone already knows from Trello.
**Shareable:** no (post it when #104 ships, with a short drag clip)
**Tags:** #planning #cloving #ux
_1 file changed, 12 insertions(+) · branch `main`_
status: enriched

## 2026-12-10 15:59 · movethink-app · ecc4479
**What:** Wrote down how an admin-only "preview first run" for the movethink app should behave: the owner can walk through onboarding and the empty app as a new person, log test entries, and none of it is ever saved to their account. Then split the build into four GitHub issues for Cloving.
**Why it matters:** Once you have finished an app's onboarding you never see it again, so the first-run experience quietly becomes a blind spot. This is planning and notes only; the feature itself is still to be built.
**Shareable:** no — worth revisiting once the preview is built and can be screen-recorded.
**Tags:** #new-feature #dx
_2 files changed, 55 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-12-10 14:10 · movethink-app · 469e85f, f15b361
**What:** The movethink iOS app now builds itself the way the website does. Cloving picks up GitHub issues marked ready, writes the change, has a second Claude pass review it, and merges once the app compiles and its unit tests pass. The home-made queue it replaces (a folder of markdown tickets and a shell script) is gone.
**Why it matters:** The old queue was a script I wrote in the summer and had stopped trusting after it ran up a bill on retries. The new setup has a daily spending cap and a written list of changes that must wait for me, such as anything touching sign-in secrets, the database, or data people have already logged. The catch for an iOS app is the check: a cold compile plus tests took 18 minutes.
**Shareable:** no — nothing to show until it has built a first issue.
**Tags:** #infra #ai #dx
_89 files changed, 7124 insertions(+), 1822 deletions(-) · branch `main`_
status: enriched

## 2026-12-10 14:09 · movethink-app · bbe8663
**What:** movethink has an Apple Watch app target. For now it is the empty starter app, with permission to read and save workouts in Apple Health and to keep running during a workout.
**Why it matters:** Groundwork. It is the shell that tracking a workout from the wrist will be built in; there is nothing to use yet.
**Shareable:** no
**Tags:** #infra #new-feature
_8 files changed, 250 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-12-08 08:29 · design-context · 88f36bd
**What:** Fixed one line in the Zapier design-context repo's README. It used to say agents could only read the shared `context/` folder; it now says designers and their agents read it and add to it. A teammate who had just moved his design notes into the repo caught it.
**Why it matters:** A small wording fix. It matters only because the repo now saves design conversations automatically, and the old line contradicted that. Internal Zapier work, and minor.
**Shareable:** no
**Tags:** #docs #zapier #design
_4 files changed, 5 insertions(+), 4 deletions(-) · branch `main`_
status: enriched

## 2026-12-07 14:14 · assistantOS · 764de8c
**What:** assistantOS's review agent now checks the wording whenever a change adds or edits text people will read, not only when the app's behavior changes. Each copy problem it finds fails the review with the file, the text and a suggested rewrite.
**Why it matters:** Copy slipped through before, because a text-only change never triggered a review. It's a process tweak to how the agents review their own work, so it's useful context for an agent-workflow post rather than a post on its own.
**Shareable:** no
**Tags:** #agents #copy #review #assistantos
_6 files changed, 95 insertions(+), 9 deletions(-) · branch `main` (via cloving/task-ebd95c855a54)_
status: enriched

## 2026-12-06 23:40 · assistantOS · 4da6aed, 5ab1329, 7c9760f, 9467746, 3e4c8bd
**What:** The Projects tab in assistantOS now opens on an overview of every repo the Cloving agent works in. A "Needs you" list sits at the top: a stopped service with a Start button, plus approvals and questions waiting on a review. Below it, each repo gets one row: whether its agent is running, PRs merged and open, commits to main, runs done and failed, and spend, for Today, Weekend, 7 days or 30 days. Under the table, a feed lists recent merges, pushes and agent runs. On a phone each row becomes a card. Cloving built it across four tickets in one evening.
**Why it matters:** With agents working in several repos at once, there was no single place to see what happened overnight or what was waiting on a human. This answers "what needs me, and what got done?" in one screen. A slow or broken repo shows its own "Loading" or "Unavailable" state without breaking the rest of the page.
**Shareable:** yes. Capture the overview on desktop with the "Needs you" list filled, the same page on a phone as cards, and the activity feed expanded.
**Tags:** #new-feature #agents #cloving #assistantos #dashboard
_46 files changed, 1791 insertions(+), 104 deletions(-) · branch `main` (via cloving/task-* branches)_
status: enriched

## 2026-12-06 22:39 · movethink-website · 9af3ba3, c4eba9a, 5532a6f
**What:** Housekeeping on the agent branch that adds setup steps to the movethink admin dashboard (ticket #34). Main was merged into it twice to keep both the new round refresh button and the setup guide. The agent also noted that a failed install was a missing icon-license key on the machine, not a code problem.
**Why it matters:** Plumbing for the dashboard polish logged below. Nothing new to show.
**Shareable:** no
**Tags:** #maintenance #agents #movethink
_branch `cloving/task-d6647e60c2b7`_
status: enriched

## 2026-12-06 22:33 · movethink-website · 2df9310, 4f57bc8
**What:** Polish on the private movethink admin dashboard, now twelve reports in four groups. Every menu item got an icon from the Central Icons set, the "Refreshed 10:23 PM · Refresh" text line became a small round refresh button on the title row, and a report that isn't connected yet now shows its own setup steps on the page (links to the right screens, copy buttons, what's already done) instead of pointing at a README. The setup-steps part is a Cloving agent branch for ticket #34, still in progress.
**Why it matters:** The dashboard went from five reports to twelve in a day, built by agents, and it read like it: text links for controls, a wall of menu items, setup hidden in docs. These are the small human passes that make agent-built UI feel designed. The README one came straight from me getting annoyed at being told to go read a file.
**Shareable:** yes — the grouped menu with icons next to the old plain one; the round refresh button; a "not set up" report showing its steps.
**Tags:** #polish #ui #ai #dashboard
_8 files changed · branches `main`, `cloving/task-d6647e60c2b7`_
status: enriched

## 2026-12-06 22:24 · assistantOS · 6afff4e, a386965
**What:** A Cloving agent ran a brainstorm round for ticket #94: options for a Projects overview that shows every repo Cloving works in at once. It also pulled its own recommendation back out of the decisions log, since picking is my call. Agent branch, not merged. _(reconstructed from commit metadata)_
**Why it matters:** This is the "explore before building" step working as intended: the agent lays out options and stops short of recording a decision nobody made.
**Shareable:** no
**Tags:** #ai #workflow
_branch `cloving/task-8e5ea299d45e`_
status: enriched

## 2026-12-06 22:13 · assistantOS · 928abeb
**What:** Planned a new front door for Projects: instead of opening one project, it will open on an overview of every repo that runs Cloving, with PRs merged, pushes, agent runs, spend and what's waiting on me side by side. Queued as four tickets: a brainstorm round first, then the data, the page and a cross-repo activity feed.
**Why it matters:** I now have three repos with agents shipping into them, and the only way to answer "how much did I ship this weekend?" was to ask Claude to run a GitHub search. The landing page should answer that at a glance.
**Shareable:** no (post it when the overview ships)
**Tags:** #planning #cloving #dashboard
_1 file changed, 13 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-12-06 17:12 · assistantOS · 2015136, 9c51941
**What:** Every card on the Cloving board now leads its status line with the same coloured dot as the status in the top bar: green and breathing while an agent is working, amber when it's waiting on me, grey when queued, red when blocked.
**Why it matters:** The board was a wall of grey text; now you can scan it for the amber dots and know where you're needed without reading a word. One shared dot means the top bar and the board always agree.
**Shareable:** yes, board with a mix of dot colours, close-up of a breathing green dot
**Tags:** #polish #ui #cloving
_branch `cloving/task-38edbe65504d` · PR #93_
status: enriched

## 2026-12-06 16:49 · assistantOS · 640ed58, d5a4906, 71b2acb
**What:** Merging a PR no longer pops the browser's grey "Are you sure?" box. The Merge button turns into Confirm merge and Cancel right where you clicked, sized as proper tap targets on a phone.
**Why it matters:** Browser confirm dialogs look like a 2004 error and block the whole page. Confirming in place keeps you in the app's own look and makes the decision feel deliberate, not like a warning.
**Shareable:** yes, before/after of the merge confirmation
**Tags:** #polish #ui #ux
_branch `cloving/task-046959b38e07` · PR #92_
status: enriched

## 2026-12-06 16:32 · assistantOS · c1888fd, e44be62
**What:** The Social tab now works like the Inbox: a list of posts on the left, the selected one open in a detail pane on the right, instead of a grid of tiles.
**Why it matters:** Two parts of the same app that both show "a stream of things to read" now behave the same way, so there's nothing new to learn when you switch between them.
**Shareable:** yes, Social list and detail side by side with the Inbox
**Tags:** #ui #consistency
_branch `cloving/task-8849774d5abf` · PR #91_
status: enriched

## 2026-12-06 16:21 · assistantOS · 5df4dcd
**What:** Opening a card on the Cloving board now shows it as a big centred card over the dimmed board, like Trello, with the agent's report on the left and the PR link and approve buttons on the right. It replaces a narrow side panel.
**Why it matters:** The side panel squeezed the agent's report and the approval hints into a thin column. The centred card gives the review room to breathe, which matters because this is where I decide whether an agent's work merges.
**Shareable:** yes, board then the card open over it
**Tags:** #ui #cloving #review
_branch `cloving/task-1ec0fe24cd61` · PR #90_
status: enriched

## 2026-12-06 15:01 · assistantOS · 8000857
**What:** Projects now opens on your first starred project on reload, instead of whichever project was touched most recently.
**Why it matters:** Small fix for a daily annoyance. Already slated to be replaced by the cross-repo overview planned later the same day.
**Shareable:** no
**Tags:** #bugfix #ux
_branch `cloving/task-fa53f080fcf3` · PR #86_
status: enriched

## 2026-12-06 14:42 · assistantOS · a0c7a5b, 420ef00, 477fa5f, 03c3daf, 0553353, fd87f73, 5c9d5fe, 7e0182c, ea4cdc3, ad86ee4
**What:** The Cloving flow map (the diagram of how my agents build, review and merge work) shipped all four changes planned this morning: a cleaner layout with a legend, cards you can drag alone or in groups (saved per project), a chat that talks only about the cards you've selected, and a button that copies the whole map as a PNG.
**Why it matters:** The map had become a tangle I couldn't read. Now I can arrange it how I think about it, ask "what does this step do?" about just the part I'm pointing at, and paste a picture of it anywhere. All four were built by Cloving's own agents from tickets, in about two hours.
**Shareable:** yes, see assets/2026-12-06-assistantos-flow-map/SHOT-LIST.md (now buildable: before/after, drag, selection chat, pasted PNG)
**Tags:** #new-feature #cloving #agents #ui
_branches `cloving/task-730569dde918`, `task-0009a85b8f03`, `task-37ec8a4e84b1`, `task-0a40006de471` · PRs #85, #87, #88, #89_
status: enriched

## 2026-12-06 14:26 · assistantOS · b1a6e06, 71a4585, b75f96f
**What:** A Cloving agent built a new reviewer, the "option picker", that can choose between design directions on my behalf when a brainstorm ticket comes back with several options. Waiting for my approval before it merges.
**Why it matters:** _(reconstructed from commit metadata)_ Brainstorm tickets stall until I pick an option; a reviewer that can pick for routine calls keeps the queue moving, with me still approving the change itself.
**Shareable:** not yet (after it merges and picks its first option)
**Tags:** #agents #cloving
_branch `cloving/task-5a8d1470130f` · PR #83, open_
status: enriched

## 2026-12-06 14:06 · movethink-website · 48b1918
**What:** The last of the movethink admin reports: an App report with Apple's power and performance metrics (launch time, hangs, battery, memory) per app version, from App Store Connect. Built by a Cloving agent, waiting to merge.
**Why it matters:** Rounds out the admin series logged earlier today; it shows whether a release made the app slower or hungrier before reviews say so.
**Shareable:** no (fold into the admin reports post, 2026-12-06 13:52)
**Tags:** #new-feature #dashboard #performance #ai
_agent branch `cloving/task-7a52c28d553f`_
status: enriched

## 2026-12-06 13:53 · assistantOS · ce0c380, 3b31ea2, beb92c4
**What:** Queued four more agent tickets for assistantOS: review cards open in the middle of the screen like Trello cards instead of a side panel, merges get confirmed with in-app buttons instead of the browser's "Are you sure?" box, Projects opens your first starred project, and the Social feed switches to the Inbox's list-and-detail layout. The decisions and the quotes behind them went into the repo's decision log.
**Why it matters:** Planning only; the shipped versions will be worth posting.
**Shareable:** no
**Tags:** #planning #agents
_2 files changed · branch `main`_
status: enriched

## 2026-12-06 13:52 · movethink-website · da462cf, e02e7cb, dacb6ed, 302bad5
**What:** Four more reports joined the movethink admin dashboard, each built by a Cloving agent from its own issue: Patterns (when and how people log), Features (how much goals, voice, notes, mood, reflections, routes and the MCP server get used), Website (visits, pages, sources, countries) and Backend (edge functions, database API and sign-ins, read from Supabase's logs).
**Why it matters:** With Activation and Growth, the admin now answers the questions a solo builder actually asks: who's sticking, which features earn their keep, where visitors come from, and whether the backend is healthy. All of it was built by agents from a queue of issues.
**Shareable:** yes: a scroll through the admin's report sections, or a grid of four report screenshots (numbers blurred if wanted).
**Tags:** #new-feature #analytics #dashboard #ai #agents
_4 agent branches_
status: enriched

## 2026-12-06 13:37 · assistantOS · c5b135d, 139078b, 8bb4daa, 42ef1bf, b9cc338
**What:** Cloving got a new reviewer: a design-system agent that reads the app's design doc, colour and theme files, shared components and existing pages, then checks each change for one-off colours, type, spacing and corners, layouts that drift from similar pages, components that copy existing ones, and colours with no dark-mode value. It joined the review list and the flow map. It was drafted from the flow map's own chat (#73).
**Why it matters:** The usual reviewers catch bugs; this one catches design drift, the slow kind of mess that builds up when agents ship UI every day. It's also the first agent added to the pipeline by asking for it on the pipeline's own map.
**Shareable:** yes: the flow map chat drafting the agent, then the review it writes on a real change.
**Tags:** #ai #agents #design-systems #new-feature
_agent branch `cloving/task-064fe6461627`_
status: enriched

## 2026-12-06 13:15 · assistantOS · 004da50, 707daea
**What:** The Cloving flow map is now in the app for real: in Projects, a repo's whole issue-to-merge pipeline is drawn as a map you can pan and zoom. Each station explains what it does, a chat lets you ask Claude about the process, and the steps or agents it suggests sit on the map as drafts until you send them off as GitHub issues. Toast pills, a shared segmented control and new mode-rail icons landed with it. Next up, queued as four agent tickets: tidy the layout, drag nodes around, a chat scoped to the nodes you select, and copy the map as a PNG.
**Why it matters:** An agent pipeline is hard to reason about from config files. Drawing it, and letting you change it by talking to it from the map, turns "how does my automation work?" into something you can point at.
**Shareable:** yes, once the layout cleanup (#74) lands: the map with a couple of drafts, plus the chat drafting a new step.
**Tags:** #new-feature #ai #agents #visualization
_61 files changed · branch `main`_
status: enriched

## 2026-12-06 13:08 · movethink-website · fa98d2e
**What:** The movethink admin dashboard gained a Growth report: each week, how many people were new, returning, came back after a break, or lapsed. A Cloving agent built it from an issue, waiting for review.
**Why it matters:** Total users only ever goes up. Splitting each week into new, returning, back and lapsed shows whether the app is keeping people or just replacing them.
**Shareable:** yes: the weekly growth-accounting chart (numbers blurred if wanted).
**Tags:** #new-feature #analytics #dashboard #ai
_15 files changed, 745 insertions(+), 10 deletions(-) · branch `cloving/task-6918ff4f1e55`_
status: enriched

## 2026-12-06 13:03 · assistantOS · 44d56a9, 429eea5
**What:** Found out why my agent pipeline was sending me API bills. My dashboard app loads an Anthropic API key for one small feature, and when it started Cloving (the service that builds my GitHub issues with Claude Code) it passed that key along. Claude Code uses an API key ahead of your subscription login when it sees one, so every build turn was billed to the API, about $55 for one day across two projects. The app now strips the key before it starts Cloving, and the turns run on my Claude subscription.
**Why it matters:** It's an easy trap: an environment variable meant for one feature quietly decides how a whole other tool gets billed. If you run Claude Code from a script or a service, check what's in its environment, because `ANTHROPIC_API_KEY` wins over your login. A test had been passing only because the real key happened to be there, which is the same mistake in miniature.
**Shareable:** yes: a short "check your env" tip post. A screenshot of `claude auth status` showing `authMethod: claude.ai` (with the email hidden) is enough.
**Tags:** #bugfix #ai #claude-code #cost #dev-tools
_4 files changed · branch `main`_
status: enriched

## 2026-12-05 18:11 · assistantOS · 4506b21
**What:** People pages in Memory now show just the person's role from their notes, not the whole raw "Role" section with its extra fields and markdown.
**Why it matters:** Small cleanup; the people list read like pasted notes. Built by a Cloving agent from an issue.
**Shareable:** no
**Tags:** #polish #bugfix
_6 files changed, 121 insertions(+), 5 deletions(-) · branch `cloving/task-6411952bec16`_
status: enriched

## 2026-12-05 18:04 · assistantOS · 37092bd, 5c9eb1e, c280f60, 7131ad1
**What:** When Cloving's brainstorm ("vision") tickets ask me something, every question now carries a link to the brainstorm itself, and the finalists are compared side by side before I'm asked to choose. Agent branch for ticket #62, waiting for my approval.
**Why it matters:** An agent asking "which option?" without showing the options is a dead end; now the answer is one click away from the question.
**Shareable:** no (part of the vision-ticket story logged 2026-12-05 16:42)
**Tags:** #ai #agents #workflow
_16 files changed · branch `cloving/task-ab9714721fc3`_
status: enriched

## 2026-12-05 17:25 · assistantOS · bf685c5, c4af699
**What:** On a person's page in Memory, a long "next step" no longer squeezes the topic row it sits in. The second commit only caught the branch up with main.
**Why it matters:** Layout fix, minor.
**Shareable:** no
**Tags:** #polish #ui #bugfix
_4 files changed, 75 insertions(+), 8 deletions(-) · branch `cloving/task-1d93cd96e011`_
status: enriched

## 2026-12-05 17:05 · movethink-website · f835805
**What:** The private movethink admin dashboard gained an Activation report: for people who signed up in a given span, how many got through each step from sign-up to onboarding, a first goal, their first, second and fifth activity, and coming back a week later. It also shows how many days it took to log a first activity, and the same funnel per sign-up week. Small groups are marked so I don't over-read them. A Cloving agent built it from an issue.
**Why it matters:** Sign-ups are a vanity number; this shows where new people actually drop off before the app becomes a habit.
**Shareable:** yes: the funnel bars and the per-week table (numbers blurred if wanted).
**Tags:** #new-feature #analytics #dashboard #ai
_14 files changed, 782 insertions(+), 9 deletions(-) · branch `cloving/task-94475b279fe0`_
status: enriched

## 2026-12-05 16:55 · movethink-website · 9b0112b
**What:** The admin dashboard's navigation is now grouped into sections, and every report that isn't connected yet shows the same "not set up" state instead of each one improvising. Built by a Cloving agent.
**Why it matters:** Groundwork as the dashboard grows; mostly plumbing.
**Shareable:** no
**Tags:** #polish #ui #dashboard
_16 files changed, 199 insertions(+), 43 deletions(-) · branch `cloving/task-65a7098f5055`_
status: enriched

## 2026-12-05 16:51 · assistantOS · 122dc6f, 737f3bf, e88119b, 829194a
**What:** Cloving's "option picker" reviewer can now carry out every step it asks for. Agent branch for ticket #58, waiting for my approval.
**Why it matters:** Part of the vision-ticket work logged 2026-12-05 16:42; plumbing on its own.
**Shareable:** no
**Tags:** #ai #agents
_3 files changed, 31 insertions(+), 8 deletions(-) · branch `cloving/task-74efd35d4655`_
status: enriched

## 2026-12-05 16:45 · movethink-website · de864c1, d397b11
**What:** The private movethink admin dashboard got a fifth section, "App opens and screens", fed by Google Analytics: app opens per day, opens per active device, and which screens get viewed most. A small function on the host checks I'm the signed-in owner before it asks Google anything, and the section has a quiet link out to the full Analytics report. A Cloving agent built it from an issue; I wired up the Google key by hand.
**Why it matters:** The database can only tell me who saved something. Analytics is the only place that knows about people who open the app and leave without logging anything, so this fills the gap between "installed" and "used". The Google key never reaches the browser, and the page returns counts only.
**Shareable:** yes — the App opens and screens section with real charts (blur or crop the numbers if wanted).
**Tags:** #new-feature #analytics #ai #dashboard
_19 files changed, 758 insertions(+), 16 deletions(-) · branch `main`_
status: enriched

## 2026-12-05 16:42 · assistantOS · a16269e, 3985c2c, adc34d9, 2311d59, c68fe81, d024a67
**What:** Cloving, my issue-to-merge agent setup, learned to explore before it builds. A new idea now starts as a "vision" ticket: the agent brainstorms several options in the playground instead of building one, a new "option picker" reviewer opens them in a real browser, scores them against the goals and design rules, writes a decision memo, and escalates the big calls to me. The build tickets wait until that vision ticket closes. These are agent branches (tickets #56, #57, #58), reconstructed from the commit messages.
**Why it matters:** Agents are good at building the first idea and bad at asking whether it was the right one. This puts a cheap "try three, pick one, write down why" step in front of the expensive build, the way a designer would work, without me having to run it.
**Shareable:** yes — a vision ticket's playground of options next to the decision memo the picker wrote.
**Tags:** #ai #workflow #new-feature #design-process
_20 files changed, 790 insertions(+), 7 deletions(-) · branches `cloving/task-27a8340180c4`, `cloving/task-f90386451f7e`, `cloving/task-74efd35d4655`_
status: enriched

## 2026-12-05 16:30 · assistantOS · 7502304
**What:** Brought the demo-video branch (ticket #52) up to date with main, so a Cloving approval can carry both the recorded demo video and the reviewer's screenshots. The two together make more outside calls than Cloving's default allows, so the limit went from 100 to 112. _(reconstructed from commit metadata)_
**Why it matters:** Housekeeping on an open branch; the feature itself is logged separately.
**Shareable:** no
**Tags:** #ai #infra
_18 files changed, 838 insertions(+), 10 deletions(-) · branch `cloving/task-3f8a82229931`_
status: enriched

## 2026-12-05 15:42 · assistantOS · 4e238f0
**What:** Raised the daily spend cap on Cloving, my issue-to-merge coding agent setup, to $200 and logged the decision.
**Why it matters:** It is a settings change: the cap is the guardrail that keeps unattended agent runs from costing more than I chose, and this just moves the ceiling.
**Shareable:** no
**Tags:** #ai #infra
_2 files changed, 13 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-12-05 14:26 · assistantOS · 22a6b76, 88f0ad1
**What:** When Cloving's reviewers escalate a change to me for approval, the pull request, the issue and the app's review pane now carry design-qa's screenshots and a "How to preview" section (a hosted preview link, or the commands to run it locally). Not merged yet: pull request #65 (ticket #54) is still open.
**Why it matters:** An approval request used to ask me to judge a UI change from a description. Now the screens are in front of me and I can try the change in one step before saying yes. Images go to a separate release rather than the code branch, and a failed post never blocks the approval.
**Shareable:** yes — the approval prompt with the screenshot sheet and the preview steps.
**Tags:** #ai #new-feature #workflow #dx
_13 files changed, 651 insertions(+), 13 deletions(-) · branch `cloving/task-ca10f6878fde`_
status: enriched

## 2026-12-05 14:24 · assistantOS · dd5d752
**What:** A Cloving agent branch for ticket #52, adding a "Turn on Demo video for screen changes" step to the Cloving flow. Only the merge from main was logged; the work itself is on the branch. Not merged yet: pull request #60 is still open.
**Why it matters:** It extends the visible build flow so a change that alters what people see can come with a recorded demo for review. Judged from the ticket title and merge stat only, so the detail is thin. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #ai #workflow
_19 files changed, 1172 insertions(+), 47 deletions(-) · branch `cloving/task-3f8a82229931`_
status: enriched

## 2026-12-05 14:07 · assistantOS · abc3cd7, 26e950a, cfba4a5
**What:** Cloving's design reviewer now opens the app in a real browser. It starts the app on sample data, screenshots every affected screen at phone and desktop widths in light and dark, and fails loudly if the app or browser can't start. A follow-up note records that parallel agent branches fight over the same test port. Merged as #64 (ticket #53).
**Why it matters:** The reviewer used to judge design from the code. Now it looks at what would actually ship, which is the check a human would do and the one that catches spacing and dark-mode slips.
**Shareable:** no
**Tags:** #ai #dx #design #workflow
_6 files changed, 388 insertions(+), 12 deletions(-) · branch `cloving/task-863d2ea75f0c`_
status: enriched

## 2026-12-05 13:54 · assistantOS · 936f668, de9c7e5
**What:** Topic pages in the Memory section can now pull in recent threads from my Slack channels (no DMs or sensitive channels, newest 15, cached) and show them as "In Slack" with links, and the AI digest can cite them. A follow-up made reading a digest never wait on Slack. Merged as #50. It can't read Slack yet, because the Slack connections lack search permission, so for now topics fall back to meeting notes only.
**Why it matters:** A topic's real state often lives in chat, not in meeting notes, so this is meant to close that gap. It also shows the unglamorous part of the work: the feature is built and merged, but gated on a permission I still have to grant.
**Shareable:** no
**Tags:** #ai #integration #new-feature
_13 files changed, 640 insertions(+), 33 deletions(-) · branch `cloving/task-1c30bc70e209`_
status: enriched

## 2026-12-05 13:35 · movethink-website · 3825b24, 941c1cb, 2901946, 9ef2e52, 37b1df1, bc28c32
**What:** Cloving agents built the private usage dashboard for the movethink app as six merged pull requests (#8 to #13): database functions and sample data, a Google sign-in at a hidden /admin page, then Overview, Breakdowns, Retention and People pages. Charts have text summaries and "View as table", the retention cohort table scrolls inside itself on phones, and the people list sorts, filters and exports CSV.
**Why it matters:** I wrote the tickets and the agents did the building. The dashboard only ever shows counts, shares and dates: never what anyone wrote, no emails, no locations. Only my account can see it, and the database functions refuse everyone else.
**Shareable:** yes — Overview with the daily charts and the retention cohort table, both on sample data; the Cloving board with the six tickets done.
**Tags:** #ai #new-feature #ui #workflow
_Six tickets, about 3,800 lines added · branches `cloving/task-832c7540f266`, `-71dddbfe4977`, `-ab15bcb2175a`, `-25c1b1b7c2e3`, `-be3aafbd4e80`, `-74db28f08c3f`_
status: enriched

## 2026-12-05 13:24 · movethink-website · 510cd6b
**What:** Set up Cloving on the movethink website repo, copied from my assistantOS setup: I write a GitHub issue, label it ready, and an agent builds it on a branch, a second agent reviews it, and it merges once the build passes. The first job queued through it is a private usage dashboard for the movethink app, split into seven issues.
**Why it matters:** A merge on this repo goes straight to the live site, so the review rules decide what ships without me: tooling and the glow lab merge on their own, while anything a visitor sees, anything touching data, and the dashboard's sign-in wait for my approval. The dashboard itself shows counts and trends only, never what anyone wrote.
**Shareable:** yes — the Cloving watch page with the seven dashboard issues queued, and later the finished dashboard on sample data.
**Tags:** #ai-agents #workflow #automation #new-feature
_53 files changed, 6698 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-12-05 13:24 · assistantOS · 962ff28, 20fd96f
**What:** Cloving, the agent that builds my assistantOS issues, can now record a short demo video when a change alters a screen, and a demo note that fails no longer ends the whole run.
**Why it matters:** Reviewing an agent's work from a diff alone is slow. A clip of the change lets me judge it in seconds, and a flaky recording should never cost a finished build. _(reconstructed from commit metadata)_
**Shareable:** yes — one of the recorded demo clips next to its pull request.
**Tags:** #ai-agents #workflow #automation
_2 files changed, 71 insertions(+), 12 deletions(-) · branch `cloving/task-3f8a82229931`_
status: enriched

## 2026-12-05 10:36 · assistantOS · ddbd02e
**What:** assistantOS's Memory pages for topics and people are richer, and written from my point of view as the owner.
**Why it matters:** A page about a person or a project is only useful if it reflects what I need from it, not a neutral summary. Built by Cloving. _(reconstructed from commit metadata)_
**Shareable:** yes — a topic page and a person page (with invented content).
**Tags:** #new-feature #ai-agents #memory
_13 files changed, 485 insertions(+), 23 deletions(-) · branch `cloving/task-fdafef23c27c`_
status: enriched

## 2026-12-05 10:25 · assistantOS · 9f2fa85, de46acd, 18fa897
**What:** assistantOS's Memory now pulls role, manager and time off from BambooHR for the people pages, and keeps a profile's Role section out of the generated digest.
**Why it matters:** People pages now carry the basic facts I'd otherwise look up, and the digest stays about what happened rather than repeating a job title. Built by Cloving. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #new-feature #integrations #memory
_13 files changed, 539 insertions(+), 13 deletions(-) · branch `cloving/task-dd30886f646c`_
status: enriched

## 2026-12-05 10:05 · assistantOS · 14fb936, 1acd8df
**What:** assistantOS's Memory shows Jira progress on topics and on my direct reports.
**Why it matters:** Progress on a project sits beside my notes about it, so I don't have to open Jira to see where things stand. Built by Cloving. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #new-feature #integrations #memory
_14 files changed, 659 insertions(+), 16 deletions(-) · branch `cloving/task-38e03edcc967`_
status: enriched

## 2026-12-05 09:42 · assistantOS · 4d929a3, 92a1de8
**What:** Memory's pages now read your Google Calendar: a person shows when you last met and when you meet next, with a quiet note when a regular 1:1 is overdue, and a topic shows the next meeting likely to touch it. It's read live through a Zapier connection you pick, and nothing is stored or sent to the AI. The same day, the person page from #37 merged after its agent resolved a merge conflict with main.
**Why it matters:** A "who is this and what's between us" page is only useful if its dates are right, and the calendar is where they actually live. It's also the first of several sources (HR, Jira, Slack) feeding Memory through Zapier, each one opt-in by connection.
**Shareable:** yes — a person page with "Last met" and "Next" filled in, and a topic showing its next meeting (invented data only)
**Tags:** #new-feature #zapier #ai
_13 files changed, 560 insertions(+), 20 deletions(-) (calendar), plus a 19-file merge commit · branches `cloving/task-195e45e978a0`, `cloving/task-e40ede9b5668`_
status: enriched

## 2026-12-05 09:53 · assistantOS · d717c6d
**What:** Logged the next direction for Memory in the repo's decision log: richer person and topic pages (current state, why it matters to me, openings, the last two conversations, what to dig into next), Slack as a source for topics, and a short "lens" note that tells the AI what I care about instead of sending my private goals.
**Why it matters:** Planning only; the work is queued as two agent tickets. Worth a post once it ships.
**Shareable:** no
**Tags:** #planning #ai #privacy
_2 files changed, 39 insertions(+) · branch `main`_
status: enriched

## 2026-12-05 07:58 · assistantOS · 0f889f3
**What:** In Memory, a long list of people no longer squashes the search box at the top of the panel. The heading, the People/Topics switch and the search field now hold their size while the list scrolls under them.
**Why it matters:** Minor layout polish: a flex-shrink bug that only showed once the list got long. Not worth a post on its own.
**Shareable:** no
**Tags:** #bugfix #polish #ui
_1 file changed, 4 insertions(+), 3 deletions(-) · branch `main`_
status: enriched

## 2026-12-04 22:09 · assistantOS · 98ae164, c253f3a, 6d337e4
**What:** In progress, not merged yet (#37): a person page for Memory. It shows who they are, your last 1:1 and the next meeting, then a list of the topics you share with them ordered by whose move it is. Tapping a topic opens it in a side sheet (a bottom sheet on phones) with where it stands, who's waiting on whom and an "Ask about it" button, without leaving the person. Two follow-up commits fixed keyboard focus in the phone sheet after Ask or Read, and made the sheet let go of Tab while a meeting is open on top of it.
**Why it matters:** This is the other half of the Memory design: from a person you see "what's going on between us, and whose move is it?" instead of an empty profile. The focus fixes are the unglamorous part that decides whether a sheet works without a mouse.
**Shareable:** no — the branch hasn't merged; revisit and fold into a post about Memory once it lands.
**Tags:** #new-feature #ui #ai
_3 commits, 1221 insertions(+), 265 deletions(-) · branch `cloving/task-e40ede9b5668` (PR not merged at time of writing)_
status: enriched

## 2026-12-04 19:29 · assistantOS · ae56fc0, e026610
**What:** Memory now has a topic page. A topic opens with where it stands, then who's where (whoever's move it is comes first, with the page's one dark button), then a folded history of decisions. If nothing has been summarised yet it offers "Read the notes", and if the notes changed since, "Read again". Each person row also has an "Ask" button that adds a dated line under "Open threads" in their profile. A second commit tightened it after review: Ask only answers the app on this machine, writes at most one line a day per person and topic, and links are proper tap-sized targets.
**Why it matters:** This is the page the whole Memory idea hangs on: instead of reading a pile of meeting notes, you land on a short "here's where this stands and who owes what". The review pass is worth a mention too, since an AI reviewer caught the security and tap-target gaps before it merged.
**Shareable:** yes — the topic page on desktop with a summary and the who's-where rows, the "Ask" button turning into "Asked", and the stale "Read again" state.
**Tags:** #new-feature #ai #ui
_2 commits, 863 insertions(+), 56 deletions(-) · branch `cloving/task-f02978230ef6` (merged as #36)_
status: enriched

## 2026-12-04 17:42 · assistantOS · de31496, 0b46962
**What:** When you approve a change in the app's board, it now says so while the merge runs its checks: the buttons give way to a status line with a spinner, and the card reads "Merging · running checks". A follow-up stopped it saying "merging" when the checks fail and the agent goes back for a fix round, so the card shows the real step again (#39).
**Why it matters:** Before, approving a change did nothing visible for a minute and it was unclear if the click had registered. A status that tells the truth, including when it has to take back "merging", is the difference between trusting an automated pipeline and hovering over it.
**Shareable:** yes — the board card going from the review pane to "Merging · running checks", and the card flipping back to a fix round when checks fail.
**Tags:** #ux #polish #ui #dx
_2 commits, 322 insertions(+), 71 deletions(-) · branch `cloving/task-f82394e9ea2a` (merged as #39)_
status: enriched

## 2026-12-04 16:49 · assistantOS · 432aaea, 055ee32, 8a71831, 04787b7, 92a62ea
**What:** Built the first working version of Memory, the notes-as-working-memory section designed earlier today. An API reads people and topics out of meeting notes and 1:1s (never the review, hiring, personal or docs folders, which a test proves). A new Memory section in the left rail has a People/Topics switch, search that filters as you type, and lists with initials avatars and topic tiles; picks live in the URL so reload and back work. Then a digest feature: ask the Claude API for where a topic or person stands from their 12 most recent meetings, check the strict-JSON answer, and cache it until a note changes. Nothing is sent unless you ask. Two small commits made the phone tap targets 44px and gave the search field the raised shadow.
**Why it matters:** This is the design landing in the app, built by the Cloving agent from GitHub issues (#33, #34, #35). It is also the first time note content goes to the Claude API, so it's opt-in per topic, capped at 12 meetings, and the private folders are walled off in code and tested.
**Shareable:** yes — the new Memory section with People and Topics lists on desktop and phone, and a side note on the "read only what you ask, never the private folders" rule.
**Tags:** #new-feature #ai #ui #privacy
_5 commits, 1679 insertions(+), 18 deletions(-) · branches `cloving/task-7c242bd93653`, `task-1baf05ab0427`, `task-2bb50ba39d74`_
status: enriched

## 2026-12-04 16:41 · assistantOS · b0c5e5a
**What:** Worked out what "the notes vault as working memory" should look like in assistantOS, over three rounds of a design brainstorm: eight grey wireframes (meeting prep, a promise ledger, a question box, notes in the margin and more), then seven ways to hold people and topics together, then three full designs in the app's own look. The pick: a Memory section with People and Topics, where a topic page leads with where it stands and who's waiting on whom, and a person's page lists your topics with them, whose move first, opening a topic in a side sheet.
**Why it matters:** Seventy people profiles were sitting mostly empty because filling them in is a chore. The bet is that what you actually want from notes isn't a profile, it's "what's going on between us, and whose move is it?" Every round was checked by a fresh AI reviewer against screenshots, and it failed more than it passed, which kept placeholder grey bars from passing as design. Next, the agent that builds the app (Cloving) builds it from five GitHub issues.
**Shareable:** yes: the three passes side by side in the playground, and the final topic page and person-with-sheet designs
**Tags:** #design #brainstorm #ai #new-feature #process
_82 files changed, 2839 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-12-04 11:44 · design-context · abda0ed, 28473e3, 4013682
**What:** Reorganised the design-context repo's context/ folder into product, quality and operations, and put on- and off-Zapier design information inside each problem space. Also dropped the rule that every change needs a merge request.
**Why it matters:** Housekeeping on the design-guidance experiment: context grouped by the problem it serves is easier for both people and AI builders to find. Internal Zapier work, not one to post about. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #process #docs #ai
_41 files changed · branches `context-problem-spaces`, `main`_
status: enriched

## 2026-12-04 10:16 · design-context · 28d0add
**What:** Second half of the design-guidance experiment. AI builders made new Zapier pages from two briefs, half with only the written rules and half with the rules plus example pages of good design. An AI judge scored them blind, and Zachary ranked all eight pages himself without knowing which was which. The viewer now shows each brief's builds side by side, plus a blind-ranking tab.
**Why it matters:** Pages built with the examples scored higher on both briefs (9 vs 7, 8.5 vs 8). Zachary's blind ranking put both example-guided pages above both rules-only pages on both briefs, which is about a 1-in-36 chance at random. That's the first human check that the AI judge's bar points the same way a designer's does. The examples fixed things the written rules never describe visually, like the app shell, tabs and which accent color does which job. Internal Zapier work, so not one to post about.
**Shareable:** no
**Tags:** #ai #design #zapier #experiment #evals
_951 files changed, 15461 insertions(+), 10 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 22:37 · assistantOS · bb57b3f, 172903a, 5576bac
**What:** assistantOS got a real test suite in one evening, with all three tickets built by Cloving. First the 1,500-line server file was split into small route modules that can start without touching the real notes vault. Then every API area got tests that run against an invented vault with recorded fake Zapier, GitHub and Cloving responses. Then browser smoke tests open each of the five modes. One `npm run check` runs lint, build and both test layers.
**Why it matters:** Until now, the only test was "open the app and click around." The smoke tests caught two real bugs on day one: opening an Inbox item returned an error, and opening Automations crashed the server. It's also a decent story about agents: three dependent tickets, each merged before the next started, with no hand-holding.
**Shareable:** yes, as an agent-workflow story: the Cloving board showing the three chained tickets, plus a terminal run of `npm run check` going green.
**Tags:** #testing #agents #cloving #assistantos #refactor
_54 files changed, 2921 insertions(+), 1506 deletions(-) · branch `main` (via cloving/task-* branches)_
status: enriched

## 2026-12-03 21:47 · assistantOS · 21d5c06
**What:** Cloving, the agent that builds assistantOS from GitHub issues, now checks its queue every 30 seconds instead of every 2 minutes.
**Why it matters:** A config tweak: queued work and tickets whose dependency just merged start within half a minute. Not worth a post on its own.
**Shareable:** no
**Tags:** #cloving #agents #config
_1 file changed · branch `main`_
status: enriched

## 2026-12-03 21:43 · assistantOS · 30faf60
**What:** The cards on assistantOS's Cloving board now say why they're stuck in the queue: "Waiting for #25 to merge", or "Paused while the Mac is busy", instead of "Waiting for a free lane" for everything. And every time someone approves an agent's merge, the app writes down where the click came from.
**Why it matters:** Three cards all said "waiting for a free lane" when the truth was two were waiting on each other and the whole queue was paused because my laptop was overloaded (by the company security agent, not the builds). Then a merge went through that I didn't remember approving, and nothing could say where it came from. When an agent ships code on your behalf, "why is it waiting" and "who said yes" have to be on the record.
**Shareable:** yes: the board with the new wait reasons, before and after
**Tags:** #ux #agents #cloving #trust #polish
_6 files changed, 96 insertions(+), 12 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 21:25 · assistantOS · c54ebe8
**What:** Redesigned an assistantOS Inbox item to read like a document: a centred column in the same type as my notes, with one raised composer at the bottom (note, buttons, ⌘Enter) in place of a full-width text box and a row of big buttons.
**Why it matters:** The Inbox is where I approve or send back agent work, so it's reading first and acting second. Laying it out like a doc made the agent's summary the main thing on the page and the actions one tidy place to finish. Also fixed markdown italicising the middle of snake_case words.
**Shareable:** yes: an Inbox item before and after
**Tags:** #ui #polish #inbox #agents
_6 files changed, 255 insertions(+), 100 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 13:30 · assistantOS · 2c3b780, d45a31b · PR #29
**What:** Built by Cloving, the agent that works my GitHub issues: assistantOS's notes vault and data folders can now be pointed somewhere else with two environment variables, instead of being hard-wired to my real folders.
**Why it matters:** Plumbing, but it's step two of a test safety net: the API tests coming next need a fake vault to run against, so they never touch real notes. The agent's first attempt got stale when the previous ticket merged, so it rebased itself, reran the tests and asked again.
**Shareable:** no
**Tags:** #testing #agents #cloving #infra
_10 files changed · branch `cloving/task-34a44819c3a6` · merged as PR #29_
status: enriched

## 2026-12-03 13:05 · assistantOS · c3d4809 · PR #28
**What:** Built by Cloving: assistantOS got Vitest and its first real unit tests, covering the core logic (zap health rules, the board's wording, parsing the social log and similar).
**Why it matters:** Until now the only gate on the agent's merges was "does it compile". This is step one of five toward every merge having to pass real behaviour tests, so the agent can't quietly break things I'd only find later.
**Shareable:** maybe: part of a "my agent is writing its own safety net" thread once all five land
**Tags:** #testing #agents #cloving
_11 files changed · branch `cloving/task-1738c4833feb` · merged as PR #28_
status: enriched

## 2026-12-03 12:46 · assistantOS · b95cc8b
**What:** Queued the next big assistantOS project for the agent that builds it (Cloving): a testing safety net in five GitHub issues (unit tests, a split-up server, API tests against a fake notes vault, browser smoke tests, and one check that gates every merge). Making the notes vault a working memory (people, topics, commitments, meeting prep) comes after.
**Why it matters:** The agent was merging code that only had to compile; nothing checked the app still worked. Before handing it bigger projects, it needs a way to catch its own mistakes. Worth a post when the first issues land: "I made my coding agent build its own guardrails first".
**Shareable:** no (not yet: the issues are queued, nothing built)
**Tags:** #agents #cloving #testing #assistantos
_1 file changed, 12 insertions(+) · branch `main`_
status: enriched

## 2026-12-03 12:23 · assistantOS · 1a6ba55
**What:** assistantOS now runs itself: a macOS LaunchAgent starts it at login and keeps it up, and a small runner restarts the API whenever it crashes or its code changes. No more opening a terminal to start the dashboard.
**Why it matters:** A personal dashboard is only useful if it's there when you look. It also turned up a macOS quirk worth knowing: watching a file reports an event when the file is merely read, so a naive "restart on change" loop restarts itself forever.
**Shareable:** no
**Tags:** #devtools #macos #assistantos
_3 files changed, 92 insertions(+) · branch `main`_
status: enriched

## 2026-12-03 12:18 · assistantOS · 862ac7e
**What:** The Slack alert settings in assistantOS's Automations page moved out of a sentence under the title and into a small bell button that opens a settings dialog; the bell gets a red dot when alerts aren't getting through.
**Why it matters:** Minor tidy-up: the page header now holds just the title and its buttons. Nothing new to show beyond a bell icon.
**Shareable:** no
**Tags:** #polish #ui #assistantos
_3 files changed, 99 insertions(+), 68 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 11:36 · assistantOS · 042f6bf
**What:** Took the pure white out of assistantOS's light mode: cards, tables and menus are now a soft off-white one step above the warm linen background, the way dark mode already worked. And every page title now comes from one shared style, so Inbox stopped being the one lighter headline.
**Why it matters:** Pure white on a warm background looked heavy and boxy; the off-white lets the shadow do the lifting and the whole app reads calmer. The title fix is the boring kind of design work that makes an app feel finished: one rule, written once, instead of six slightly different copies.
**Shareable:** yes: before/after of the Knowledge page in light mode (white vs off-white cards)
**Tags:** #polish #ui #design #assistantos
_10 files changed, 57 insertions(+), 22 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 11:02 · assistantOS · 71d97eb, 599de4c, 84981c6
**What:** Redesigned the cards across assistantOS as one family: the build-log feed, the Zapier health dashboard, and both kanban boards in Projects. Each card is a white tile with a single state icon, a quiet number or time, a title and a line or two. Everything else (commits, stats, success rates) moved behind a tap, and on the narrow kanban columns the tile gets a smaller icon and a tighter top so more cards fit. It came out of two brainstorm rounds of 16 options, the second taking cues from Airbnb's settings grid, Asana's board and incident.io.
**Why it matters:** These screens were walls of badges, labels and metric grids. Now one glance says what state each thing is in (a check, a pencil, a camera, a red exclamation), and the icon means the same thing on every screen, so the app finally looks like one product. It's also a nice example of brainstorming with an agent: picking from screenshots, not specs.
**Shareable:** yes: before/after of the Social feed, the zap grid and a Projects board, and the brainstorm playground with both passes
**Tags:** #ui #polish #design #assistantos
_113 files changed, 6500 insertions(+), 254 deletions(-) · branch `main` (most of it the brainstorm playground)_
status: enriched

## 2026-12-03 09:30 · assistantOS · 245027c, 0103e89
**What:** assistantOS is now built by Cloving, the same way my website is. Label a GitHub issue `cloving: ready`, and an agent builds it, a second Claude turn reviews it against the repo's own rules (code, design and UX reviewers), and I approve the merge. The old home-made markdown ticket queue and its launchd script are gone.
**Why it matters:** assistantOS is the dashboard I use to run Cloving across my repos, and now it's built by Cloving too, so every rough edge in the loop shows up in the tool I use every day. One queue for everything instead of a bespoke script per repo.
**Shareable:** yes: an issue labelled `cloving: ready` turning into a reviewed PR, seen from the assistantOS Projects view
**Tags:** #agents #cloving #assistantos #workflow
_71 files changed, 6510 insertions(+), 1636 deletions(-) · branch `main`_
status: enriched

## 2026-12-03 09:15 · assistantOS · 3fabdc1
**What:** assistantOS got an Inbox: one list of everything across my repos that's waiting on me (agent builds that need approval, open pull requests, GitHub review requests and mentions), and I can act on each one in place: approve or send back the agent's work, comment, merge, or mark it done.
**Why it matters:** With agents opening PRs across a dozen repos, the bottleneck is me noticing what's waiting. Now it's one place with a count in the sidebar, and merging is safe by default: it only merges the exact commit I looked at, so a late push can't slip in.
**Shareable:** yes: the Inbox with a PR open beside the list, and the rail badge
**Tags:** #new-feature #agents #assistantos #ui
_branch `inbox` · PR #22_
status: enriched

## 2026-12-03 07:30 · assistantOS · 08e6110
**What:** assistantOS's Projects screen now runs Cloving, the agent that builds the site's GitHub issues: a live board (backlog, queued, building, needs you, done) where I write a ticket, queue it, read what the build and the review said, and send it back or approve the merge without leaving the app.
**Why it matters:** The agent loop used to live in a terminal and GitHub tabs. Now the one decision that's actually mine, ship it or send it back, sits in a single sheet with both summaries side by side. The first ticket went from "write it" to "waiting on me" in about two minutes.
**Shareable:** yes: the board with a card in Needs you, and the review sheet open
**Tags:** #new-feature #agents #assistantos #ui
_branch `cloving-projects` · PR open_
status: enriched

## 2026-12-03 07:24 · ztwalsh.com · a8b8f4e
**What:** A resume page for the site: the whole career as one lower-case first-person paragraph where each role opens in place, with a "year dial" underneath showing how busy each year was. A one-page PDF prints from the same data in the site's type.
**Why it matters:** Resumes are usually the least-designed thing a designer owns. This one reads like the rest of the site, and the PDF can't drift from the page because both come from one file.
**Shareable:** yes: the paragraph with a role opened, the year dial, and the PDF beside the page
**Tags:** #new-feature #portfolio #typography #ui
_14 files changed, 765 insertions(+), 20 deletions(-) · branch `resume-page`_
status: enriched

## 2026-12-02 23:00 · ztwalsh.com · f52f6d6, 5bf86cc
**What:** Cloving's first end-to-end ticket: it cleared unused catch variables in a script, I sent it back once asking it to finish the file, and it did.
**Why it matters:** Minor lint cleanup; the interesting part is the send-back loop working, which is covered in the assistantOS entry.
**Shareable:** no
**Tags:** #bugfix #agents
_2 commits, branch `cloving/task-7bae91c6b867` · merged in #31_
status: enriched

## 2026-12-02 22:39 · assistantOS · 4035b72, 3e2ed0f, 04ce338
**What:** Three things landed in assistantOS, my personal dashboard. The warm, monochrome "Linen" look is now the default, with a new icon set, and the unused Kanban board is gone. The logo changed to a disc cut level into three bands, with a colour version that reads as a sun (yellow, orange, brick). And the repo now has a `brain/` folder: what the product is, its design principles, and every design decision with the reason I gave, or "No reason given." when I gave none.
**Why it matters:** The brain folder is the part worth noticing. Agents working on the app now read the same record of past decisions before they touch anything, so a choice like "never use the inline logo lockup" survives past the chat it was made in. Writing it up also showed how many of my decisions had no recorded reason at all.
**Shareable:** yes. Capture the sun logo beside the one-colour mark, and the logo decision entries in `brain/decisions/brand.md` showing the "No reason given." lines.
**Tags:** #design #logo #ai-agents #memory #polish
status: enriched

## 2026-12-02 22:27 · skills · b8cf3b1
**What:** Published two skills from my work notes setup. process-transcript takes meeting transcripts from Granola, files each note by who was in the room rather than what it was about, pulls out my own action items, and now adds a dated line to a running history file for every topic the meeting touched. vp-design-document-review reads a strategy doc or PRD the way a VP of Design would, starting with whether it needs that level of attention at all.
**Why it matters:** The topic step is the useful part: after a year of meetings, "what happened with X" is one file with dated, linked entries instead of a search across hundreds of transcripts. It came out of reorganising about 1,200 notes that had been filed by subject, which put the same recurring meeting in up to four folders.
**Shareable:** yes. Capture a topic history file (a public-safe or mocked one, not real work notes) showing "Where it stands" above the dated timeline.
**Tags:** #skills #notes #ai-agents #meetings
status: enriched

## 2026-12-02 21:54 · skills · 3fcbb89
**What:** The ticket-planner skill, which breaks a big idea into small tickets, now writes GitHub issues in repos that use Cloving. Each issue stands on its own and lists the issues it needs, so Cloving holds it back until those are merged. Repos still on the old markdown queue keep working as before.
**Why it matters:** Plumbing that follows from the Cloving switch: planning a feature now lands straight in the queue the agents build from.
**Shareable:** no
**Tags:** #ai-agents #cloving #planning
status: enriched

## 2026-12-02 21:49 · ztwalsh.com · a79d302, a5d5206, 7ed7944, ed5cd55
**What:** Gave Cloving's automatic code review the site's own rulebook. Every review now follows a reviewer written from the repo's design doc and decision log: ink and paper only, two Krause styles, nothing moves without a reduced-motion fallback, no licensed font files in git. A test commit that added a yellow, bold-Krause, endlessly spinning banner was sent back with each broken rule quoted; a clean commit was accepted. Then a second reviewer for design and taste, built from the useful parts of a borrowed skills collection (leaving out the ones that push their own look): it judges visible changes against the same rules, from screenshots at desktop and phone width in both colour schemes when it can. It caught a white glow on the menu that had been ruled out a week earlier, and "Elevate your mind with a seamless, game-changing walking app!" as filler copy.
**Why it matters:** An AI reviewer that only checks "did it do the ticket" will happily approve work that's off-brand. This one can only fail work against rules a human actually wrote down, so it enforces taste you've already decided on without inventing its own.
**Shareable:** yes. Capture the review's "Review verdict: change" report quoting DESIGN.md next to the sloppy diff.
**Tags:** #ai-agents #code-review #cloving #design-systems
status: enriched

## 2026-12-01 22:59 · ztwalsh.com · a843c27, 25b57b2, 6bcf995, e70be1a
**What:** Swapped the homemade markdown ticket queue on the portfolio site for Cloving, an open-source "software factory" that drives Claude Code. Tickets are now GitHub issues: label one `cloving: ready` and Cloving builds it in its own work folder, has a second Claude turn review it, opens a PR and then waits for a person to approve the merge. The old `tickets/` folder, the 600-line queue script and its launchd job are gone.
**Why it matters:** The old queue had got "squirrely": its state drifted out of sync and runs stalled, so it stopped getting used. Moving tickets to GitHub puts the whole record (what was asked, the discussion, the PR) in the cloud instead of in markdown files on one laptop. The merge stays behind a human yes, because merging to main deploys the live site. Setup had its snags: Node 24, rewriting the workflow's tests for non-default choices, a busy laptop tripping Cloving's load guard, and a run waiting for approval holding the only queue lane (now three lanes, one working).
**Shareable:** yes. Capture the Cloving watch page mid-run, a GitHub issue with the `cloving: ready` label, the PR it opened, and the approval prompt.
**Tags:** #ai #automation #workflow #claude-code
_54 files changed, 6515 insertions(+), 727 deletions(-) · branch `cloving-setup`_
status: enriched

## 2026-12-01 22:52 · assistantOS · d43681c
**What:** assistantOS has its own logo now: a circle cut once on a lean, solid on one side and an open ring on the other. It replaces the placeholder "A" badge at the top of the sidebar rail and the default Vite favicon in the browser tab. It came out of two rounds of drawing, 60 marks and then 33 grown from two picks, all browsable in a small viewer that also exports the artwork.
**Why it matters:** The app had been wearing a letter in a circle and the stock favicon of its build tool since day one, which is the tell of a side project nobody has named properly. The mark is one flat shape in the app's own ink colour, so it sits inside the quiet Linen look instead of adding colour to it, and it still reads at favicon size. The process is the interesting part: 93 candidates, picked by number, with the whole lineage kept.
**Shareable:** yes — the final mark large, the round 1 grid of 60 and the round 2 grid of 33 it grew from, and a before/after of the sidebar rail and browser tab.
**Tags:** #design #ui #polish #ai
_20 files changed, 17368 insertions(+), 4 deletions(-) · branch `new-logo`_
status: enriched

## 2026-11-30 17:33 · design-context · 12a1a8f
**What:** Built an experiment testing whether showing AI design reviewers a few example pages of good Zapier design makes them better judges than written rules alone. AI judges scored eight real Zapier pages with and without the examples, and a side-by-side viewer shows both sets of findings for each page.
**Why it matters:** With only the written rules, every judge gave every page an 8 and found nothing wrong with how it looked. With the examples, the scores spread from 5 to 8 and the judges agreed on specific problems, like a violet button system and card-stacked lists. Rewording one guideline (about the navigation rail) moved two pages by two points, so the guidance can be tuned and re-measured. Internal Zapier work, so not one to post about.
**Shareable:** no
**Tags:** #ai #design #zapier #experiment
_352 files changed, 13607 insertions(+) · branch `zinnia-canon-eval`_
status: enriched

## 2026-11-30 15:01 · design-context · ae67dca
**What:** The illustration-drawing skill can now work inside Slack and other chat threads. It renders a numbered picture of each round of drawings, plus a detail card for any one of them, so people reply with numbers instead of opening a local viewer.
**Why it matters:** The skill's viewer only worked for someone sitting at the machine holding the files, which ruled out anyone collaborating from a thread. Now the same pick-by-number loop works anywhere you can post an image. Internal Zapier tooling, so not one to post about.
**Shareable:** no
**Tags:** #new-feature #ai #zapier #dx
_5 files changed, 296 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-11-25 15:49 · ztwalsh.com · 85db4ad
**What:** Set the hero name in the headline's own heavy italic, tilted to match, with more room under it. Gave the page menu a faint drop shadow and moved a story's closing buttons below its last paragraph.
**Why it matters:** The cream menu was melting into the giant cream letters behind it. A shadow in the page's color fixed both themes on paper, but it glowed white around the dark menu, so a plain dark shadow won.
**Shareable:** no
**Tags:** #polish #ui
_5 files changed, 67 insertions(+), 13 deletions(-) · branch `main`_
status: enriched

## 2026-11-25 13:00 · ztwalsh.com · aa4067b
**What:** On a branch, not live yet: the portfolio gets a one-sentence introduction, a section for professional work with one chapter on screen at a time, and a small menu beside the page arrows that lists every page.
**Why it matters:** The site only showed side projects, so half the story was missing. The details took the care: pages click into place, the page number rolls, and the menu icons fade while their neighbors scoot over instead of popping.
**Shareable:** yes, once it is live: the menu opening and the icons shifting as you page
**Tags:** #new-feature #ui #motion
_52 files changed, 1842 insertions(+), 60 deletions(-) · branch `professional-work`_
status: enriched

## 2026-11-25 08:14 · ztwalsh.com · 3c9576a
**What:** Turned sideways, the site's color now runs all the way under an iPhone's notch while the words and buttons stay clear of it. The site also has a new favicon: a slanted lower-case z.
**Why it matters:** Cream pages had a black strip down each side on a sideways phone, which made a full-screen site look unfinished. The z is lifted straight from the headline's typeface, so the tab looks like the site.
**Shareable:** yes, notch before/after and the z in a browser tab
**Tags:** #polish #ui #mobile #bugfix
_7 files changed, 25 insertions(+), 6 deletions(-) · branch `notch-strips`_
status: enriched

## 2026-11-24 18:42 · ztwalsh.com · 0723b1b
**What:** Gave the new portfolio its motion: the headline and "say hi." type in letter by letter ("hi." waves), and each project picture lifts, grows 5% and tilts its own way on hover, then opens the project on click. Also kept words and picture side by side on sideways phones.
**Why it matters:** Small motion is mostly removing hitches. The first headline version slowed down because every word eased to a stop, so it became one steady beat per letter. The hover jerked only the first time because the arrival animation and the hover fought over the same CSS property; giving each its own fixed the snap.
**Shareable:** yes: screen recording of the headline typing in, and hovering through the six pictures
**Tags:** #polish #motion #ui #responsive
_12 files changed, 165 insertions(+), 45 deletions(-) · branch `sideways-phone`_
status: enriched

## 2026-11-24 14:44 · ztwalsh.com · 3653905
**What:** My new site's display typeface now reaches every visitor. The licensed font files stay out of the code and are copied in from private storage when the site builds, which fails if they are missing. Button text is also properly centered.
**Why it matters:** The site looked perfect on my own computer because the typeface is installed there. My phone showed the truth: everyone else was getting a fallback.
**Shareable:** no — a good aside in the redesign post
**Tags:** #infra #bugfix #ui
_4 files changed, 361 insertions(+), 6 deletions(-) · branch `krause-fonts`_
status: enriched

## 2026-11-24 14:26 · ztwalsh.com · 04ecc12
**What:** Polished my new site and put it live. The Harps picture now shows what the app does: hold a key, your voice draws itself in the sentence, and it turns into words when you let go. The logo picture uses six very different marks, the phone layout is centered, and the last arrow reaches the bottom of the page.
**Why it matters:** A picture of an app's website says little about the app. Replacing it with the one thing the app does made it easier to understand at a glance. The arrow bug was a neat one: hiding the button you just clicked made the browser give up on the scroll.
**Shareable:** yes — the Harps picture as a short recording (assets/2026-11-24-ztwalsh.com-harps-voice)
**Tags:** #polish #motion #ui #bugfix
_17 files changed, 186 insertions(+), 82 deletions(-) · branch `site-redesign`_
status: enriched

## 2026-11-24 11:53 · ztwalsh.com · ad560f2
**What:** Rebuilt the contact form for my new site. Errors appear under each field in plain words, a failed send keeps everything you wrote and offers another way to reach me, and a successful one swaps the headline from "say hi." to "got it." Not deployed yet.
**Why it matters:** A contact form is the one place on a portfolio where failing quietly costs you something. The site has no red and no accent color, so errors had to work with shape and weight alone.
**Shareable:** no — part of the redesign post; add the "got it." state to those shots.
**Tags:** #ui #ux #accessibility
_8 files changed, 340 insertions(+), 242 deletions(-) · branch `site-redesign`_
status: enriched

## 2026-11-24 11:21 · ztwalsh.com · 65aaf14
**What:** Rebuilt my personal site from scratch: a tilted, chunky "designer and builder." up front, one full-screen page per project, and a "say hi." at the end, all in near-black and warm white. Every project has a live, moving picture instead of a screenshot (a spoken run turning into a logged one, a galaxy re-forming as its sliders move), each with its own crop for phones. Not deployed yet.
**Why it matters:** It took eight rounds and about fifteen prototypes to get from painted grocery signs to something simple. What made it work was restraint: one playful typeface used in two styles, no accent color, and letting the projects supply the color. The moving pictures are drawn in code or captured from the real projects, so they show what each thing does without a video.
**Shareable:** yes — hold until the site is live.
**Tags:** #design #new-feature #ui #motion
_180 files changed, 12948 insertions(+), 1232 deletions(-) · branch `site-redesign`_
status: enriched

## 2026-11-24 09:40 · movethink-app · 2cc0728
**What:** Switched on Apple Health access for movethink: the app is now allowed to ask for permission to read workouts, and the permission prompt says it reads running, walking, cycling and swimming workouts so they show up alongside the entries you log. Nothing reads from Health yet.
**Why it matters:** Groundwork. It is the permission step that has to exist before workouts recorded on a watch can appear in the log without being typed in; on its own it changes nothing a user can see.
**Shareable:** no
**Tags:** #infra #integration
_2 files changed, 30 insertions(+), 22 deletions(-) · branch `main`_
status: enriched

## 2026-11-24 09:14 · movethink-app · 530ff3d
**What:** The app's setup screen for connecting movethink to an AI assistant now gives out the server address `mcp.movethink.app` instead of the old `cardio-mcp.vercel.app`.
**Why it matters:** Plumbing that follows the rename. The app has been called movethink for a week, and the address people paste into their assistant was the last place still using the old name and a hosting provider's domain.
**Shareable:** no
**Tags:** #infra #integration
_1 file changed, 1 insertion(+), 1 deletion(-) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-20 15:57 · skills · 58c56ab
**What:** Flattened my skills repo. The ten skills used to sit in a `skills/` folder inside a repo that is itself called skills; now each one is a folder at the top level, and the README, licence and install notes point at the new paths. The local folder was also renamed from `ztwalsh-skills` to `skills` to match the repo.
**Why it matters:** Housekeeping. `skills/skills/logo` was one folder deeper than it needed to be, and a shorter path makes the install command and the links easier to read. Subfolders can come back when there are enough skills to need them.
**Shareable:** no
**Tags:** #infra #refactor #dx
_418 files changed, 22 insertions(+), 22 deletions(-) · branch `main`_
status: enriched

## 2026-11-19 16:27 · ztwalsh-skills · 237f322
**What:** My own skills now have a repo of their own. Ten skills (logo, brainstorm, brain, ship, code reviewer, ticket planner, ticket queue, the two social ones, and a copy of Benji Taylor's Stageshow) were split out of a fork of someone else's collection into one flat folder, with their commit history kept, a README that says what each does and how to install it, and a licence in my name. Not yet on GitHub.
**Why it matters:** The skills lived in a fork whose README, licence and front page all belonged to another author, so a link to the logo skill made it look like their work. A repo that holds only what I use is something I can point people to.
**Shareable:** no — nothing to show until the repo is public; the post is the logo skill itself.
**Tags:** #infra #ai #dx
_418 files changed, 86 insertions(+), 8 deletions(-) · branch `main`_
status: enriched

## 2026-11-19 16:16 · Skills · 82b19c5
**What:** Removed the Zapier illustrations skill from my personal skills repo. It now lives only in
Zapier's design-context repo, where the reference illustrations can sit beside it.
**Why it matters:** Housekeeping. A skill that depends on company artwork belongs in the company's
private repo, and one copy is easier to keep right than two.
**Shareable:** no
**Tags:** #infra #skills #zapier
_16 files changed, 5073 deletions(-) · branch `main`_
status: enriched

## 2026-11-19 14:12 · Skills · ddd8bf5, df09da0
**What:** Built a new skill that draws product illustrations in Zapier's illustration style: thin
plum line structures, big orange shapes with grainy airbrushed edges, tiny figures. It draws 8 to 10
numbered options a round as SVG, shows them in a viewer where I pick by number, grows the next round
from the picks, and can export a short looping mp4 or gif. Clicking an option opens a panel that
lists the colors it uses and lets me swap them for other palette colors live.
**Why it matters:** It started as a copy of the logo skill, but the hard part was getting drawn-in-code
SVG to sit beside a studio's hand-made work. What got it there was being critical rather than
clever: sub-agents drew tests, set them next to the real illustrations at the same size, listed every
difference, and wrote each miss back into the style guide with a number (how big the hero shape is,
how much of it dissolves, how many hand-drawn marks). Fresh agents that knew nothing then ran the
skill cold, which caught wrong step orders and a viewer bug. Measuring the reference animations
also overturned a guess: the grain never boils, it only sprays on fast frames.
**Shareable:** yes — the viewer with a round open and the color panel swapping an accent; a side-by-side of an early test and a later one. Check before posting any Zapier-style artwork publicly.
**Tags:** #new-feature #design #ai #zapier #skills
_16 files changed, 5068 insertions(+) · branch `zapier-illustrations-skill`_
status: enriched

## 2026-11-18 16:51 · assistant · a730ab9, b60ebd0
**What:** Filed two more meetings into the work knowledge-base repo, one customer feedback session
and one on how a research insights repository should be structured. Each is a written summary plus
the full transcript.
**Why it matters:** Routine filing by the meeting-notes skill, no new behavior. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #work #skills #knowledge-base
_2 files changed, 2254 insertions(+) · branch `main`_
status: enriched

## 2026-11-17 13:07 · assistant · ef2ba53
**What:** Filed four meetings into the work knowledge-base repo — three from this week and one from
October that had been missed. Each note is a written-up summary plus the complete verbatim
transcript, routed to the right person or initiative folder, with my own action items pulled out
into a Trello card.
**Why it matters:** This is output from a skill rather than code — the interesting part was finding
what was actually unprocessed. Matching meeting titles against filenames is guesswork, so instead I
grepped every note in the repo for Granola's meeting UUIDs and diffed that against the full meeting
list. 572 meetings already on file, 11 October ones apparently missing — and of those 11, ten turned
out to be empty recordings or notes filed under a duplicate ID. Only one was a real gap. The cheap
exact-match check saved re-processing a month of meetings that were already done.
**Shareable:** no
**Tags:** #work #skills #knowledge-base
_5 files changed, 3720 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-11-16 18:25 · movethink-app · 5f58978, 2ebef21
**What:** Took the old "Cardio Tracking" name out of the app itself. The Xcode project, its three
targets, the scheme, the Swift module and the source folders are all movethink now, the repo folder
is `movethink-app` alongside `movethink-mcp` and `movethink-website`, and the docs, ticket scopes,
pre-commit hook and ticket prompt follow. One thing deliberately left alone: the bundle ID is still
`com.zacharywalsh.Cardio-Tracking`. Also wrote both naming decisions down in the repo's brain folder.
**Why it matters:** The website and the MCP server had already moved over, so this was the last
place the old name survived — and it was the most tangled, since an Xcode rename touches 177 files.
The bundle ID stays because App Store Connect, TestFlight and every existing install are tied to it
and nobody ever sees it; that's the kind of tradeoff that's annoying to rediscover in six months, so
it's on the record with the reason. Mostly plumbing, but the name is finally uniform everywhere.
**Shareable:** no
**Tags:** #brand #chore #ios
_178 files changed, 194 insertions(+), 169 deletions(-) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-16 15:45 · movethink-website · 001b8b1
**What:** The glow lab, the tool that draws the site's grainy gradient light, went from editing one image to a small design tool. It now opens on a files screen, and a file is a canvas holding many frames that saves as you work. Select a frame to edit it, or remix it into a handful of variations: colours only, shape only, both, or wild. Frames and the shapes inside them align, distribute and snap to each other with guide lines, and the usual keys work: Option-drag to copy, Shift-drag to lock an axis, Cmd+. to hide the tools.
**Why it matters:** Making one background at a time meant losing every version I did not export. Now I can lay twenty variations side by side, keep the ones I like, and come back to the file tomorrow. New files also start from a plain circle instead of a shape matched to someone else's reference, so what I make from here is my own.
**Shareable:** yes — a board full of remixes, the files screen, and a short clip of remixing one frame and Option-dragging a copy with the snap guides showing.
**Tags:** #new-feature #tools #design-process #webgl
_22 files changed, 4671 insertions(+), 277 deletions(-) · branch `main`_
status: enriched

## 2026-11-15 13:31 · Skills · dc6bdfa
**What:** One-line fix to the hook that feeds this log: it now recognises a commit that is already listed further along in an entry covering several commits.
**Why it matters:** Minor plumbing. Without it, merging several commits into one entry made the hook add the same commits back as new stubs.
**Shareable:** no
**Tags:** #bugfix #tooling
_1 file changed, 1 insertion(+) · branch `main`_
status: enriched

## 2026-11-15 13:31 · cardio-tracking · 37ae7d1, a92e133
**What:** Cards across the app (goals, mood, settings) lost their thin outline and now sit on a plain filled surface, and goal rows on Home are a little taller. Also adds a first version of recap cards: a swipeable set of three full-screen cards for a period, one on activity, one on how it felt, one in your own words, each pairing a single value with a full sentence.
**Why it matters:** Removing the outlines was a pure simplicity call, to reduce the visual design language, and the decision is now written down in the repo. The recap cards are a quieter take on a year-in-review: no number appears without a sentence beside it, so it cannot be read as a scoreboard. On a feature branch, not yet built or released.
**Shareable:** yes — a card before and after the outline was removed, and the three recap cards.
**Tags:** #polish #ui #ios #new-feature
_13 files changed, 417 insertions(+), 51 deletions(-) · branch `feature/goals-home-insights-tab`_
_(reconstructed from commit metadata)_
status: enriched

## 2026-11-15 13:31 · movethink-website · 6236586
**What:** Wrote down two decisions about the App Store screenshot backgrounds: soft lobes of light off one edge in the warm cream-to-violet colours, and light that fills the whole frame so it is dark but never black.
**Why it matters:** Record-keeping only. Dark app screenshots need a background that is not quite black to stand out, and the reason is now on file.
**Shareable:** no
**Tags:** #design-process #docs
_1 file changed, 22 insertions(+) · branch `main`_
status: enriched

## 2026-11-15 13:25 · movethink-mcp · 246bb75
**What:** Renamed the server that lets AI assistants read my workout data from "cardio-mcp" to "movethink-mcp": the folder, the package, the Vercel project, and a new private GitHub repo, which it had never had. The existing server address still works.
**Why it matters:** Minor plumbing. It was the last piece still carrying the old cardio name after the app and website became movethink, and the code now has an off-machine backup.
**Shareable:** no
**Tags:** #brand #chore #mcp
_2 files changed, 3 insertions(+), 3 deletions(-) · branch `main`_
status: enriched

## 2026-11-15 13:20 · Skills · 19a5ca6
**What:** A new "logo" skill for my coding agent. It draws logo marks in rounds, dozens at a time, as numbered vector shapes in a grid. Selecting a mark shows it beside the wordmark in three lockups, on an app-icon tile and at small sizes, and the wordmark can be switched between my own artwork and Google Fonts candidates in the same panel. I pick by number, the next round grows only from the picks, and the finished mark gets a summary page where every asset downloads as SVG, PNG or JPG, light or dark.
**Why it matters:** The movethink logo took four rounds and 285 marks in a one-off setup. This turns that process into something any project can run from an empty folder, and it writes down each pick and its reason as it happens, which the first time round I had to reconstruct afterwards.
**Shareable:** yes — a round grid with the preview panel open, and the summary page with its download buttons.
**Tags:** #new-feature #ai-agents #design-process #branding
_15 files changed, 17311 insertions(+) · branch `main`_
status: enriched

## 2026-11-15 08:55 · cardio-tracking · 4abcf41, 0b1d632
**What:** The app is now called "movethink" everywhere: the home-screen name, sign-in, onboarding and the rest of the copy, replacing three older spellings. The loading screen shows the new logo, "move", the dot mark, "think", in place of plain text. Shipped as version 3.3.
**Why it matters:** The name had drifted into move/think, Move/Think and MoveThink across the app. The new mark chosen on the website two days earlier now opens the app too, so the site, the icon and the first screen match.
**Shareable:** yes — the new loading screen, and the old and new home-screen name side by side.
**Tags:** #brand #polish #ios
_(reconstructed from commit metadata)_
status: enriched

## 2026-11-15 08:50 · Skills · 794b0e8, eb5377f, d2009ab, fa0f663, 09d061f, 51b108a, 3d15de0, 82d0070, 48b1495
**What:** Two new skills for my coding agent. "Brain" gives every repo a folder that holds the product direction, the principles, what has been learned, and every decision with its reason, filed by area of the product. "Brainstorm" was rebuilt so ideas always land in the same playground: numbered ideas grouped into passes, each with a square illustration, browsed through one small dark-mode interface that is identical in every repo. Both the website and the iOS app repos now have a brain folder, backfilled from the last few days of work, and a hook asks the agent after every commit whether a decision went unlogged. After trying it on the app's 52 existing prototypes, the playground was pared back so every screen is a title, a toolbar and a list, and ideas open in a viewer you can step through. The website's own site-direction brainstorm now lives in the same playground. (Commits span the Skills, movethink-website and cardio-tracking repos.)
**Why it matters:** The day before, I asked for the history of how the logo was chosen and four of the key reasons were gone, because they had only ever been said in a chat that could not be read back. Now each pick is written down the moment it is made, in my own words, and a missing reason is recorded as missing instead of being guessed. The playground also no longer has to be rebuilt per project.
**Shareable:** yes — the playground index and a pass page with an idea's "grew from / led to" panel open, and a decisions file showing quoted reasons.
**Tags:** #new-feature #ai-agents #workflow #design-process
_20 files changed, 2240 insertions(+), 120 deletions(-) · branch `main`_
status: enriched

## 2026-11-14 21:37 · movethink-website · ec0ea3c
**What:** The glow lab, the small in-browser tool that makes MoveThink's grainy gradient backgrounds, can now frame an image as an iPhone screen, a square or a desktop screen and export it at 4K, 6K or 8K. The arrows that set which sides a burst of light pours out of are now on/off toggles, so any combination of the eight directions works.
**Why it matters:** The backgrounds were only ever sized for the website. With shapes and big exports the same tool makes phone wallpapers, social squares and print-size art from one scene. An 8K square only rendered after sizing the canvas before asking the browser for a graphics context; resized afterwards, Chrome quietly capped it at 5760 pixels.
**Shareable:** yes — the lab with three arrows selected, and one scene exported as iPhone, square and desktop.
**Tags:** #new-feature #tools #webgl #design
_4 files changed, 135 insertions(+), 37 deletions(-) · branch `main`_
status: enriched

## 2026-11-14 15:01 · movethink-website · d8dee52
**What:** On a phone, the MoveThink landing page now moves one full screen at a time. Each section is exactly as tall as the screen, and the animated app scene in it shrinks to whatever room is left under the headline, so a swipe always lands on a whole section. The last traces of the old purple accent were also cleared out of earlier design drafts.
**Why it matters:** Scroll snapping is easy on a desktop and usually switched off on phones, because any section taller than the screen makes the page fight your thumb. Making every section fit the screen first is what lets the same paced, one-idea-per-screen feel work where most people will see the page.
**Shareable:** yes — a phone screen recording swiping through the six sections, and the same section at two phone heights to show the scene resizing.
**Tags:** #ui #polish #mobile
_10 files changed, 312 insertions(+), 138 deletions(-) · branch `main`_
status: enriched

## 2026-11-14 15:01 · cardio-tracking · 42c3422
**What:** The MoveThink app no longer has an accent color at all. The lavender used for selected bars, progress fills and chart lines is deleted from the design tokens, those marks are now plain ink, and the design guide was rewritten from the current code with "no accent color" as its first rule.
**Why it matters:** The color had been "removed" several times and kept coming back, because the token still existed and the written guide still described it, so every new screen picked it up again. Deleting the token and rewriting the doc is what makes a design decision stick when agents are doing the building.
**Shareable:** yes — a goal card and a chart before and after, purple versus ink.
**Tags:** #design #design-system #polish
_7 files changed, 160 insertions(+), 136 deletions(-) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-14 14:36 · cardio-tracking · fb13fbe, c657427
**What:** Bumped the MoveThink app's version number for the next TestFlight build, first to 3.2 and then to 3.3 once it turned out 3.2 was already closed.
**Why it matters:** Release bookkeeping, nothing a reader would notice.
**Shareable:** no
**Tags:** #release
_2 commits, 1 file each · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-14 09:46 · movethink-website · 84d001b
**What:** Got the new MoveThink site ready to replace the live one. The Afterglow page is now the home page, the privacy policy loads from a direct link, the earlier design directions are left out of the public build, and the page has a proper title, share image and an icon made from the new logo mark. The logo exploration and the glow lab stay public but ask search engines and other bots to keep out.
**Why it matters:** Mostly plumbing, but it's the plumbing that separates a design prototype from a site you can point a domain at. The one detail worth noticing: the App Store links straight to the privacy page, so a single-page app that 404s on a direct link would have broken that.
**Shareable:** no
**Tags:** #infra #polish
_10 files changed, 111 insertions(+), 14 deletions(-) · branch `main`_
status: enriched

## 2026-11-14 08:55 · cardio-tracking · 57ab3cf
**What:** The MoveThink app has a new icon. The plain "m/t" lettering is replaced by the new logo mark, a disc of dots that grow into one solid shape, with separate versions for light mode, dark mode and iOS's tinted home screen.
**Why it matters:** The icon is the part of the app people see most, and until now it was placeholder type. It now matches the mark on the new website, so the app and the site finally look like the same product.
**Shareable:** yes — the old and new icons side by side, and the new one on a home screen in light, dark and tinted modes.
**Tags:** #design #polish #ui
_4 files changed, 2 insertions(+), 2 deletions(-) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-14 08:35 · movethink-website · f0e94bb
**What:** MoveThink's new landing page now carries the real site's words, led by "Focus on what you're really working out", and it has a privacy policy page in the same style: a big title under deep blue light, a section index that stays beside you, and links that glide to each section. The page's glows also got grainier, and the magenta one became a wide soft lobe.
**Why it matters:** A privacy policy is usually the one page nobody designs. Giving it the same light and type as the home page takes an afternoon and makes the whole site feel finished. Swapping placeholder headlines for the live copy is the step that turns a visual direction into a page that could replace the current one.
**Shareable:** yes — the privacy page top with the blue light, a recording of a section link gliding, and the hero with the new two-line headline.
**Tags:** #design #content #polish #ui
_7 files changed, 598 insertions(+), 30 deletions(-) · branch `main`_
status: enriched

## 2026-11-14 07:26 · cardio-tracking · dee9a30
**What:** Merged the latest main branch into the goals, home and insights feature branch. The only overlap was in three planning tickets for the home screen's headline card.
**Why it matters:** Housekeeping. It keeps a long-running feature branch level with main so it can land cleanly later; nothing in the app changed.
**Shareable:** no
**Tags:** #infra
_3 files changed, 23 insertions(+), 14 deletions(-) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-11-13 17:49 · movethink-website · 0acbd04
**What:** A polish pass on MoveThink's Afterglow landing page. The product scenes now sit in cards that are only as tall as their contents and grow as things arrive: the capture card opens a line at a time as the transcript comes in, and the activity card opens when the mood lands. The coloured light reaches half way into each panel, and on the last screen it rises as a dome behind the headline. The nav carries the full new logo mark.
**Why it matters:** The first version had demos floating in fixed boxes with dead space around them, which read as mock-ups. Cards that grow with their content make the same animations feel like the app doing something, and that is the difference between a page that describes a voice journal and one that shows it.
**Shareable:** yes — a screen recording of the hero capture card growing as the words arrive, and one scroll through all six panels to show the light.
**Tags:** #design #polish #ui
_9 files changed, 237 insertions(+), 135 deletions(-) · branch `main`_
status: enriched

## 2026-11-13 17:09 · movethink-website · d537a3c
**What:** MoveThink has a logo mark. After four rounds and about 285 candidates, the pick is a disc of small dots that grow from left to right until they close up into one solid shape. The logo section of the site now opens on that mark, with the earlier rounds one dropdown away, and the mark replaces the old three bars in the Afterglow landing page's nav and footer.
**Why it matters:** The mark says what the app is for: scattered thoughts coming together after you move and talk. Keeping every rejected round browsable behind the winner shows the route from three slanted bars to a halftone disc, and that route is more interesting than the result alone.
**Shareable:** yes — the chosen mark page, a scroll back through rounds 1 to 4, and the mark in the Afterglow nav.
**Tags:** #design #ui #polish
_16 files changed, 396 insertions(+), 343 deletions(-) · branch `main`_
status: enriched

## 2026-11-13 14:41 · movethink-website · e282f36
**What:** The MoveThink marketing site is under version control for the first time: a single commit holding seven competing landing-page directions (Afterglow, Fieldnotes, Loud, Marks, Partner, Slash, Weather), a pitch page that lines them up side by side, and the product and design principles they were all built against.
**Why it matters:** MoveThink is a running app that tries to be a partner who remembers what you were thinking about, not a dashboard that measures you, and that is a hard thing to say on a landing page. Instead of polishing one guess, the site was built seven different ways first so the directions could be compared as real pages. The commit itself is housekeeping; the seven-way exploration is the story.
**Shareable:** yes — the pitch page with all seven directions side by side, plus a short scroll through the Afterglow direction with its grainy gradient light.
**Tags:** #design #experiment #ui #infra
_256 files changed, 33982 insertions(+) · branch `main`_
status: enriched

## 2026-11-12 13:41 · design-context · 634cb13, 766ce4e, 14675f9
**What:** Set up a new design-context repo: moved five skills over from the older skills repo, then added the folder structure, READMEs, and placeholders around them.
**Why it matters:** Plumbing. It gives design-related skills and context one home instead of living scattered in a general skills repo. _(reconstructed from commit metadata)_
**Shareable:** no
**Tags:** #infra #dx
_32 files changed, 3541 insertions(+), then 11 files changed, 194 insertions(+), 73 deletions(-) · branch `setup-structure`_
status: enriched

## 2026-11-12 10:48 · remote-control · fbf3a27
**What:** In my iPhone TV remote, when a search box or password field comes up on the TV, a text field now opens on the phone with the iPhone keyboard ready. Whatever you type shows up on the TV as you type it. On LG TVs the play/pause button also follows what the TV is actually doing, instead of guessing.
**Why it matters:** Typing a password one letter at a time with arrow keys is the worst part of any TV. Now you just type on your phone. There's a catch worth sharing: Netflix and YouTube draw their own letter grids, so the TV never says a keyboard is open there, and the phone can't help. The play/pause fix came from the same kind of digging: the button seemed "backwards" because TVs only get "play" or "pause" commands, never a toggle.
**Shareable:** yes — screen recording of the phone and TV side by side, typing into the LG browser's address bar or a Wi-Fi password field, with the text appearing on the TV.
**Tags:** #new-feature #integration #ui #bugfix
_13 files changed, 315 insertions(+), 13 deletions(-) · branch `main`_
status: enriched

## 2026-11-11 12:52 · remote-control · a469af9
**What:** My iPhone TV remote now works with Samsung and Vizio TVs as well as LG. It also got a swipe-and-tap touchpad for moving around the TV's menus, a full app list where you can pin favorites, a screen for editing a saved TV, a custom icon set with light, dark and tinted app icons, and a slowly pulsing dot under whichever app is on screen.
**Why it matters:** Most TV remote apps only work with one brand and are full of ads. This one covers the three brands in the house from a single clean screen. The pulsing dot replaced a glowing ring that felt too loud; a small cue that it's live is enough.
**Shareable:** yes — on-device screen recording of the remote: switching between TVs of different brands, the navigate pad, pinning from All apps, and a close-up of the pulsing current-app dot.
**Tags:** #new-feature #integration #ui #polish #design
_98 files changed, 5212 insertions(+), 379 deletions(-) · branch `real-tv-connection`_
status: enriched

## 2026-11-06 14:13 · ai-experience-review · a80436a, 1c66d80, 86deebc
**What:** Internal work deck update: wording tweaks, reworked two slides, and fixed review tooling bugs.
**Why it matters:** Internal work content, not for sharing.
**Shareable:** no
**Tags:** #internal
_13 files changed across 3 commits · branch `main`_
status: enriched

## 2026-11-06 14:02 · ai-experience-review · 03b68f1
**What:** Internal work deck update: added a diagram slide and refreshed related content.
**Why it matters:** Internal work content, not for sharing.
**Shareable:** no
**Tags:** #internal
_8 files changed, 287 insertions(+), 29 deletions(-) · branch `main`_
status: enriched

## 2026-11-06 10:31 · ai-experience-review · 32ddb21
**What:** Internal work project: small visual cleanup.
**Why it matters:** Internal only, not for posting.
**Shareable:** no
**Tags:** #polish
_5 files changed, 104 insertions(+), 49 deletions(-) · branch `main`_
status: enriched

## 2026-11-05 09:23 · ai-experience-review · 8e71acf
**What:** Internal work project: labeled a draft page so reviewers don't read it as final.
**Why it matters:** Internal only, not for posting.
**Shareable:** no
**Tags:** #content
_2 files changed, 35 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-11-02 18:06 · ai-experience-review · ecb10dd, fadae63
**What:** Internal work project: reorganized a presentation.
**Why it matters:** Internal only, not for posting.
**Shareable:** no
**Tags:** #content
_19 files changed, 2194 insertions(+), 420 deletions(-)_
status: enriched

## 2026-10-25 15:19 · cardio-tracking · 1d9dd7e, 271e3f1
**What:** Two small fixes to logging a new entry by voice. After you tap Done, the screen now shows a single spinning ring while it works out the details, instead of leaving the transcript and old buttons on screen. And the X on the review screen now closes the whole new-entry flow, instead of dropping you back onto a half-finished step. Then bumped the version to 3.1 (14) and sent the build to App Store Connect, together with the new Home, Insights tab and smooth chart.
**Why it matters:** Hitting X and having the screen you're trying to close keep coming back was the most annoying bug in the app. Both fixes make the voice flow feel like one clean motion: talk, wait a beat, review, done.
**Shareable:** no. These are small flow fixes; the release itself is better posted as part of the Home/Insights entry.
**Tags:** #bugfix #polish #release
_New Entry: 2 files changed, 56 insertions(+), 20 deletions(-); release bump: 1 file · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-10-25 14:12 · cardio-tracking · a319dc5
**What:** The distance chart in move/think's Insights tab got smoother and touchable. The line now curves gently between weeks instead of bending sharply, and if you press and drag on it, a thin crosshair, a dot and a little dark label follow your finger showing that week's distance, with a soft haptic tick on each week. The current week's stretch is dotted, because it isn't over yet.
**Why it matters:** The old chart looked chunky and a bit misleading: it shot up from zero at the start (the first week was only half counted) and fell off a cliff at the end (this week, still in progress). Fixing the data made the shape honest, and the scrubbing borrows the exact feel of the chart in my voice-capture Mac app, so my apps start to share one interaction language. A brief hold starts the scrub, so a quick swipe on the chart still scrolls the page.
**Shareable:** yes. A screen recording of the hold-and-scrub across the Distance chart, plus a before/after still (chunky Swift Charts line vs. the smooth one). Shot list in `assets/2026-10-25-cardio-tracking-chart-scrub/`.
**Tags:** #polish #ui #dataviz #interaction
_5 files changed · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-10-25 10:18 · cardio-tracking · 14ef214, e51d090, f744c69
**What:** Reworked move/think's two main screens. Home now opens on my goals under one plain headline worked out instantly from my own runs ("Five weeks in a row at 10 miles."), then the list of entries. The AI reflection moved to a new Insights tab, which looks back at a period through four lenses (what's on my mind, mood, distance, goals). Each lens has a one-line read and a tiny trend line, with a 30 days / 3 months / Year switch. Settings got folded into Profile to make room in the tab bar, and the tab bar itself got quieter: Insights has a lightbulb, and the selected tab is just the same outline icon in darker ink, with no filled glyph or highlight pill.
**Why it matters:** The AI-written reflection at the top of Home took a while to load and kept saying roughly the same thing, so the screen I open most felt slow and stale. Splitting it in two fixes both: Home is instant and changes with what I actually did, and the slower, thoughtful reflection lives somewhere a short wait feels fine. The headline rules also deliberately never count down or scold a missed week, because the app is meant to feel like it knows you rather than like it's watching you.
**Shareable:** yes. Before/after of Home (the old AI headline vs. the new goals-first headline), plus a screen recording of Insights: the index, then flipping 30 days → Year, then tapping into Mood (the dot map). Shot list in `assets/2026-10-25-cardio-tracking-goals-home-insights/`.
**Tags:** #new-feature #ui #redesign #ai #product-thinking
_two commits: 5 files (Home headline) + 21 files changed, 1635 insertions(+), 448 deletions(-) + tab bar polish (2 files) · branch `feature/goals-home-insights-tab`_
status: enriched

## 2026-10-25 09:09 · remote-control · 9c61418, fe5c655
**What:** My LG TV remote app can now connect to an actual TV. Type in the TV's IP address, tap Allow on the TV once, and the phone remembers it: it reconnects on launch, catches up when you come back to the app, and waits for the TV to boot after you turn it on. Until a real TV is paired it still shows three example TVs. Also set up signing so it runs on my own iPhone instead of just the simulator.
**Why it matters:** Until now every button talked to a fake TV. Finding TVs automatically needs a special permission from Apple that I've only just requested, and that can take weeks, so typing the IP address by hand gets me testing the real protocol on my TVs today instead of waiting on Apple's review.
**Shareable:** yes — phone screen recording of Add a TV → "Choose Allow on your TV" → the TV's own Allow prompt (filmed on the TV) → volume moving on the TV as I drag the bar. Shot list in `assets/2026-10-25-remote-control-real-tv-pairing/`.
**Tags:** #new-feature #integration #experiment
_two commits: 2 files (signing) + 7 files changed, 353 insertions(+), 22 deletions(-) · branch `real-tv-connection`_
status: enriched

## 2026-10-20 13:56 · zapier-gallery · 3961be0
**What:** Removed the gray circle that appeared behind a nav icon on hover and when active — now only the icon itself changes color, to orange.
**Why it matters:** Immediate self-correction on the orange-icon change: a gray pill behind an orange icon muddied the color instead of highlighting it. Simpler reads cleaner.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_1 file changed, 3 insertions(+), 3 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 13:55 · zapier-gallery · b558182
**What:** The gallery's nav icons now turn Zapier's signature orange on hover and when their section is active, instead of the deep plum from the previous pass.
**Why it matters:** A quick follow-up swap — orange is the one unmistakably "Zapier" color, so reserving it for interaction states makes the nav feel more branded without going color-heavy everywhere.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_1 file changed, 2 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 13:19 · zapier-gallery · 9b77495
**What:** Switched the gallery's nav icons from plain gray to Zapier's deep plum-black brand color — dimmed at rest, full strength on hover and when a section is active.
**Why it matters:** Small continuation of the rail's visual cleanup — swapping generic gray for the design system's own near-black plum ties the icons back to Zapier's actual brand palette instead of a default neutral.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_1 file changed, 6 insertions(+), 4 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 13:14 · zapier-gallery · 45f22c1
**What:** Pulled the account icon out of the gallery's nav rail for now.
**Why it matters:** It was only ever a disabled "?" placeholder since real sign-in isn't wired up yet — better to leave it out than show an icon that does nothing. It'll come back once Okta credentials land.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #zapier
_1 file changed, 3 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 13:10 · zapier-gallery · 82918d7
**What:** The gallery's left-edge nav icons no longer sit inside a pill-shaped container — they float directly on the page now, keeping their hover highlight and tooltips, with a soft shadow on each icon so they stay readable over busy tile screenshots behind them.
**Why it matters:** One more step toward the "no visible chrome" look from the on.design reference — a floating capsule still reads as a UI element; bare icons read as part of the page itself.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_1 file changed, 2 insertions(+), 4 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 08:25 · zapier-gallery · 01f554d
**What:** Sized the new top wordmark up and gave the content below it more breathing room so the logo and the filter button no longer crowd the first row of prototype tiles.
**Why it matters:** The logo looked a little timid at its first size, and the page content started right underneath it with no real gap — a quick follow-up pass after seeing it live.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #zapier
_1 file changed, 2 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 08:18 · zapier-gallery · 06679a1
**What:** Pulled the Zapier logomark out of the rail and replaced it with the full wordmark, tastefully sized and centered at the top of the page, present on every route.
**Why it matters:** A small logomark tucked into a nav rail reads as decoration; a centered wordmark at the top reads as a masthead — it's the difference between "this app has a logo somewhere" and "this is a Zapier thing." Closes out this round of chrome polish.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #zapier
_4 files changed, 19 insertions(+), 13 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 07:57 · zapier-gallery · 567ca20
**What:** Replaced the gallery's page header entirely with a floating vertical icon rail pinned to the left edge — navigation, account, and "add a project" all live there now, and the submit button became a rail icon that offers "Add a URL" or "Start from Seed" on click.
**Why it matters:** Dropping the header and its dividing lines is what made the page stop looking like a typical internal tool with a nav bar bolted on top. It took two rounds to get right — a first version borrowed too literally from a personal project's dark floating toolbar before landing back on the site's own light, neutral look with just the shape kept.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_8 files changed, 233 insertions(+), 132 deletions(-) · branch `main`_
status: enriched

## 2026-10-20 08:02 · zapier-gallery · 200ac24
**What:** Reverted the rail to a plain white background and removed the redundant "All prototypes" page headline sitting above content that already said the same thing.
**Why it matters:** A fast self-correction after the floating-rail rework overshot into a darker, more opinionated look than the rest of the site. Cutting the duplicate headline is the kind of small redundancy that's obvious once you're staring at the real page instead of a mockup.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #zapier
_2 files changed, 11 insertions(+), 35 deletions(-) · branch `main`_
status: enriched

## 2026-10-18 19:08 · zapier-gallery · 1b35555
**What:** Tags became a searchable filter in the gallery's own content area instead of a sidebar list, the Seed starter card now stays pinned at the top, and clicking a tile opens a near-full-screen detail view instead of cramming everything into a hover state.
**Why it matters:** The old hover card was trying to show a title, description, tags, and actions all at once in a tiny space, and it was unreadable. Splitting "quick glance" from "I want the details" into a light hover and a real modal is the kind of UX call that only shows up once you're using the thing daily.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #zapier
_6 files changed, 250 insertions(+), 52 deletions(-) · branch `main`_
status: enriched

## 2026-10-19 23:14 · zapier-gallery · 9fd9c5b
**What:** Took a design reference (on.design) and rewrote the gallery's visual language against it — a full token pass across color, radius, and motion, aimed at making the internal tool feel as clean and considered as a polished product site.
**Why it matters:** Internal tools usually look like internal tools. This was a deliberate push to hold this one to a real design bar instead — using the team's own Zinnia tokens, not borrowed styling, so it still looks native to Zapier while reading as considerably more finished.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #design #polish #ui #zapier
_3 files changed, 112 insertions(+), 193 deletions(-) · branch `main`_
status: enriched

## 2026-10-18 19:08 · zapier-gallery · 1b35555
**What:** The gallery's 58-item tag list left the sidebar and became a searchable "Filter by tag" popover above the tiles. Hovering a tile now shows only its title, and clicking opens a near-full-screen view with the full screenshot, description, owner, tags and Open/Repo/Edit buttons.
**Why it matters:** The old hover overlay put small text over busy screenshots, where it was unreadable, and the long tag list made the sidebar the loudest thing on the page. Moving details into a click-to-open view keeps the grid about the screenshots.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #design #polish #zapier
_6 files changed, 250 insertions(+), 52 deletions(-) · branch `main`_
status: enriched

## 2026-10-18 18:55 · zapier-gallery · 1fbb7db
**What:** Prototype tiles in the gallery can now carry an optional repo link, always show who submitted them, and a pinned "Seed" card points people at the team's prototype starter template.
**Why it matters:** Three small asks that came in over Slack from teammates browsing the gallery — a repo link so people can fork what they're looking at, visible authorship so credit doesn't get lost, and a standing pointer to the starter kit so first-time submitters know where to begin. Internal tooling, shipped from feedback.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #new-feature #polish #zapier
_13 files changed, 96 insertions(+), 15 deletions(-) · branch `main`_
status: enriched

## 2026-10-15 15:26 · assistantOS · 8b0bdad, bb1f450, 9028366, 450e33b, 7f03f3c
**What:** Built an "Automations" section into my personal OS: a small observability dashboard for the Zapier zaps I own. I pick which zaps to watch, and it shows each one's health (failing, broken trigger, gone quiet, healthy), recent runs, success rate and run times, a 30-day trend chart, and the full input/output of any run. When a watched zap breaks, Zapier's Slack bot DMs me once, then again when it recovers.
**Why it matters:** My zaps fail silently. The only way I'd find out was noticing something didn't happen. Now there's one place to see they're working, and a ping when one isn't, without a flood of repeats: a flaky zap is one alert, not one every five minutes. It's built on Zapier's own SDK, which is the fun part to show: Zapier observing Zapier. The quiet-zap rule also had to learn that a zap I trigger by hand going quiet overnight isn't an outage.
**Shareable:** yes — overview grid of health cards; a zap's detail page with the run timeline and 30-day chart; the Slack DM landing on my phone. Blur zap names, email content and run inputs (work data).
**Tags:** #new-feature #zapier #integration #ui #design
_5 commits, ~3.5k lines across server and UI · branch `main`_
status: enriched

## 2026-10-14 09:14 · assistant · 86b583d
**What:** Filed a day's worth of work meetings into my private assistant repo — pulled five transcripts from Granola, wrote structured notes for each, and routed them to the right person or topic folder automatically.
**Why it matters:** Private work notes. The only interesting part is the routing, and that's already covered by the skill itself.
**Shareable:** no
**Tags:** #content
_5 files changed, 2771 insertions(+) · branch `main`_
status: enriched

## 2026-10-12 17:38 · wallpaper · 4142b07, b630ff2
**What:** Tore the whole backend out of Wallypaper. No more Supabase database, no Cloudflare R2 storage, no admin login. The gallery is now one prerendered static page, built from whatever images are sitting in a folder in the repo. Adding a wallpaper means dropping a file in and pushing.
**Why it matters:** I'd started turning a small wallpaper gallery into an invite-only multi-artist platform (auth, uploads, moderation tickets, the works) before anyone was using it. Walking that back deleted ~2,800 lines, freed a Supabase free-tier slot for a new project, and left a site with nothing to break or pay for. Sometimes the right-sized version is the one you started with.
**Shareable:** yes — the diff stat (+171 / −2,786), the folder of images next to the live gallery, and the closed ticket list for the abandoned epic.
**Tags:** #refactor #infra #design
_52 files changed, 171 insertions(+), 2786 deletions(-) · branch `main`_
status: enriched

## 2026-10-08 15:09 · Skills · 3e74373
**What:** Added a "bants to blog" skill to my public Skills repo: point it at a meeting transcript, pick one topic from a short list of ones it actually found in the conversation, and it writes a 400–800 word internal blog post about just that topic. It researches every outside idea people mentioned in passing (frameworks, books, company practices), links a verified source for each, and flags where the speaker's version didn't match the source.
**Why it matters:** Good conversations rarely get written down, and when they do it's as a whole-meeting summary nobody reads. The skill is built around two observations: a meeting wanders but a good post covers one thing, and people cite ideas loosely from memory, so the write-up should check and link them rather than repeat them.
**Shareable:** yes — the SKILL.md on GitHub, the "pick a topic" prompt showing 3–4 candidate topics, and a finished post with its linked sources (blur anything internal).
**Tags:** #ai #new-feature #content #dx
_2 files changed, 187 insertions(+) · branch `main`_
status: enriched

## 2026-10-06 18:04 · harps-website · 5829e15
**What:** Fixed a font-loading race in the Harps hero animation: the voice capsule measured its own width before the site's monospace font had loaded, so it sized itself to the fallback font for the whole visit. It now waits for the real font (up to 3 seconds) before measuring.
**Why it matters:** A 1-pixel bug nobody would ever see — found only because a pixel-diff check during an unrelated change flagged it. Plumbing; a footnote at most.
**Shareable:** no
**Tags:** #bugfix #fonts #harps
_2 files changed, 40 insertions(+), 21 deletions(-) · branch `main`_
status: enriched

## 2026-10-05 15:38 · zapier-gallery · bf4ed65, cff5483, 3f36f22, cce6584
**What:** Simplified the internal prototype gallery: the per-prototype detail page is gone, so clicking a tile opens the prototype itself and hovering shows its description. Each tile got a small pencil icon next to its title that leads to an edit page (title, link, description, tags, a new screenshot, or archiving it out of the main view). Tag picking became a searchable set of highlighted chips instead of a long checkbox list, using the same curated tag list as the team's prototype starter.
**Why it matters:** The detail page was an extra click between people and the thing they came to see. Editing and archiving mean stale or wrongly tagged prototypes can now be fixed by their owners instead of piling up.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #ui #polish #new-feature #zapier
_19 files changed, 413 insertions(+), 309 deletions(-) · branch `main`_
status: enriched

## 2026-10-01 15:56 · zapier-gallery · 8a359b8
**What:** The gallery's Okta sign-in requirement now switches itself off while the real Okta credentials aren't set up yet, so submitting and posting updates work again, attributed to a shared "Unattributed (Okta pending)" placeholder. It turns back on automatically once the credentials are added.
**Why it matters:** Sign-in was blocked on IT issuing credentials, and in the meantime every submission hit a generic server error. Plumbing: a stopgap so the tool stays usable while waiting on someone else.
**Shareable:** no
**Tags:** #infra #bugfix #zapier
_8 files changed, 81 insertions(+), 32 deletions(-) · branch `main`_
status: enriched

## 2026-10-01 15:49 · zapier-gallery · 0ecbfb4
**What:** Changed how the gallery talks to its database: queries now go through the standard Postgres driver instead of Prisma's own built-in connection engine.
**Why it matters:** On at least one network, Prisma's engine just hung trying to reach the database, while every other way of connecting to the same host worked instantly (it looked like broken IPv6 routing). Swapping the connection layer sidestepped it. Plumbing.
**Shareable:** no
**Tags:** #bugfix #infra #zapier
_4 files changed, 174 insertions(+), 10 deletions(-) · branch `main`_
status: enriched

## 2026-09-30 13:08 · assistant · 0fa3a07
**What:** Filed a batch of work meeting notes into my private assistant repo.
**Why it matters:** Private work notes. Nothing to share.
**Shareable:** no
**Tags:** #content
_16 files changed, 4446 insertions(+) · branch `main`_
status: enriched

## 2026-09-29 17:05 · harps-website + voice-capture · 8fe361b · ccc7103
**What:** Harps downloads now come from GitHub Releases instead of a file checked into the website's code. The site's Download buttons point at "latest release", and the app's release process now publishes each new version as a proper GitHub release with its notes — the first one, 0.4.4, is up.
**Why it matters:** Every release used to add another 1.6 MB copy of the app to the website's repository forever. Now releases are versioned, have their own page and notes, and the site automatically serves whichever is newest. Old download links still work.
**Shareable:** no — plumbing, though the public release page is a nice thing to link when announcing the next version
**Tags:** #release #github #harps #infra
_9 files changed, 51 insertions(+), 17 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 17:01 · harps-website · 81c0466
**What:** The animated hero on getharps.app (the drifting particles and the looping voice-capture demo) now stops when you scroll past it or switch tabs, and picks up exactly where it left off when you come back.
**Why it matters:** Both animations were running forever in the background, eating CPU and battery on a page most people scroll straight past — on laptops, which is the entire audience for a Mac app. The subtle part: simply pausing the demo would have made it jump ahead and break when resumed, so its internal clock pauses too.
**Shareable:** maybe — a short "your hero animation is probably still running after you scroll past it" tip, with the before/after CPU numbers
**Tags:** #perf #animation #harps #web
_5 files changed, 72 insertions(+), 7 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 16:51 · harps-website · 8f3e8d9
**What:** Switched getharps.app's fonts to the compressed web format, cutting them from 133 KB to 56 KB, and told the browser to show text immediately and fetch the two most-used weights first. Rendering is pixel-identical to before.
**Why it matters:** Faster first paint, no invisible-text flash while fonts load. Standard web hygiene — not post material on its own.
**Shareable:** no
**Tags:** #perf #fonts #harps #web
_13 files changed, 26 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 15:13 · harps-website · b282f52 · 463aac2
**What:** Added automatic style checks to the Harps site: a linter that rejects any color, font size or animation curve that isn't one of the site's design tokens, and a formatter for the HTML. This was the first change to go through the new AI code-reviewer, and it failed my work twice before passing — first because the formatter would have rewritten files it was told to leave alone, then because it would have silently deleted the explanatory comments at the top of ten components.
**Why it matters:** The design tokens from yesterday are now enforced by a machine, not memory. And the reviewer earned its keep immediately: both catches were things I'd have shipped. The one-time formatting pass was verified pixel-for-pixel — zero pixels changed on any page.
**Shareable:** yes — pairs with the code-reviewer post: "its first gated ticket, it failed me twice, both times correctly"
**Tags:** #tooling #linting #ai-tools #code-review #harps
_8 files changed, 1852 insertions(+), 40 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 15:11 · zapier-gallery · 57e8d6f, 45d55fd, c551168, 54a51c1, 1a2d9de, 563d2e0
**What:** Got prototype submissions and their screenshots working behind Vercel's login wall. The gallery moved to a team Vercel account where every deployment requires sign-in, which blocked the submit CLI, and the gallery's screenshot bot couldn't load prototypes protected the same way. The CLI got an optional bypass key. For screenshots, a first attempt (having the gallery identify itself to other Vercel projects as a trusted source) was configured but still didn't get through. The fix that shipped: the CLI now takes the screenshot on the submitter's own machine with their installed Chrome and uploads the image, and the server-side capture remains as a fallback for web-form submissions.
**Why it matters:** Two days spent trying to get through the protection, then a fix that skips it entirely: the submitter already has the prototype running locally, so there's nothing protected to fetch. Internal tooling, but "stop fighting the wall and take the screenshot where the app already runs" is the lesson.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #infra #integration #bugfix #zapier
_8 files changed, 353 insertions(+), 35 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 15:02 · harps-website + Skills · 9ecba96 · 00a89d3
**What:** Built a reusable AI code-reviewer that judges changes only against a project's own written rules (its design doc), not generic best practices — saved as a universal tool in my public Skills repo that can be dropped into any project, and installed first on the Harps site. To prove it worked, I fed it a deliberately sloppy change (it failed it, citing every broken rule) and then one of my own real commits from an hour earlier — which it also failed, correctly: the design doc I'd just written made a claim the site didn't back up.
**Why it matters:** The reviewer's very first real review caught a mistake I'd shipped and missed. A reviewer that only cites rules a human wrote down is one you can actually trust to block things — and now every future change to the site gets checked before it lands.
**Shareable:** yes — "my new AI reviewer's first real catch was my own commit" angle
**Tags:** #ai-tools #code-review #claude-code #harps #workflow
_11 files changed, 122 insertions(+), 20 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 14:49 · harps-website · 911e890
**What:** Settled three small design questions the new design doc had flagged on getharps.app: the home page's sections and footer now line up exactly with the header (they'd been sitting 8px off), two color tokens that were secretly the same color became one, and the accent color keeps its "live" name on purpose.
**Why it matters:** Writing the design doc down is what surfaced the misalignment — an 8px drift nobody had noticed. Small polish; a nice footnote to the design-doc story rather than its own post.
**Shareable:** no
**Tags:** #polish #design-systems #harps
_7 files changed, 27 insertions(+), 31 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 10:03 · harps-website · cfc2dee
**What:** Rewrote the Harps website's design doc to describe the site as it actually is — it had still been describing an earlier light, red-accented version. It now covers the real palette, the new type/motion/layout tokens, every component, the coding rules learned the hard way this week, and a step-by-step recipe for adding a page (tested by building a throwaway page from it).
**Why it matters:** This doc is what future work — including automated reviewers — gets checked against. A design doc that describes a site that no longer exists is worse than none. Internal, not post material on its own.
**Shareable:** no
**Tags:** #docs #design-systems #harps
_2 files changed, 217 insertions(+), 67 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 09:43 · harps-website · 0560c60
**What:** Gave getharps.app a real design-token system: a single type scale, named motion curves and durations, and shared layout widths and section spacing, with every component pointing at them. Along the way, 21 different font sizes in use on a three-page site collapsed to 13 — most of the extras were half-pixel near-duplicates like 13 vs 13.5.
**Why it matters:** "21 font sizes on a 3-page site" is a relatable kind of drift — nobody chose it, it just accumulated one tweak at a time. Now a new page picks from a short list instead of eyeballing a number.
**Shareable:** yes — "counted the font sizes on my tiny site: 21" angle
**Tags:** #design-systems #tokens #harps #web #css
_13 files changed, 116 insertions(+), 64 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 09:38 · harps-website · 758be6f
**What:** The Harps changelog page now has its release notes baked into the page when the site is built, instead of loading them with JavaScript after the page opens.
**Why it matters:** The page no longer flashes empty, search engines can actually read the release notes, and there's no "couldn't load" failure state. Small follow-on to the Astro move — plumbing, not a post on its own.
**Shareable:** no
**Tags:** #astro #harps #web #seo
_2 files changed, 51 insertions(+), 57 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 09:16 · harps-website · f8aa199 · 144276e
**What:** Moved getharps.app from hand-copied HTML files onto Astro: every page now shares one layout for its head, analytics, header and footer, so a new page is a small file instead of a copy-paste of the last one. The home page followed: its hero animation, feature grid, stepper, and pricing card are now reusable components, and the Download button carries its own click tracking. Verified with a pixel-by-pixel screenshot diff against the live site — which turned up a real bug: headings on the inner pages had been stuck a few pixels short of where their entrance animation should land, on the live site, for everyone.
**Why it matters:** The site only has three pages and they'd already drifted into three slightly different copies of the same code. Fixing structure before adding more pages is the cheap moment. The pixel diff catching a live bug nobody had noticed is the fun part.
**Shareable:** yes — "screenshot-diffed my own site during a migration and found a bug that was already live" angle
**Tags:** #astro #refactor #harps #web #testing
_35 files changed, 4499 insertions(+), 327 deletions(-) · branch `main`_
status: enriched

## 2026-09-29 08:57 · harps-website · 46cd4cc
**What:** Swapped getharps.app onto a brand-new Google Analytics tag after the previous one turned out to be dead on Google's side — Google refused to serve its script (404) even though it happily serves one for made-up IDs. Visits are now confirmed reaching GA.
**Why it matters:** A day of "No data received" had nothing to do with the site; the tag ID itself was broken upstream. Mostly plumbing, though the debugging trick (compare the real ID against a fake one) is a mildly useful tip.
**Shareable:** no
**Tags:** #analytics #debugging #harps
_3 files changed, 6 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-09-28 22:48 · harps-website · abec0c5
**What:** The two "Download for Mac" buttons on getharps.app now report clicks to Google Analytics, each labeled with where it sits (header vs. pricing section), so downloads can be counted and the two buttons compared.
**Why it matters:** GA's automatic download tracking doesn't recognize .dmg files, so until now there was no way to know how many people actually downloaded the app from the site. Small instrumentation, but it's the first real signal on whether the site converts.
**Shareable:** no
**Tags:** #analytics #harps #instrumentation
_2 files changed, 12 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-09-28 22:46 · voice-capture · b167656
**What:** Harps' Settings and Transforms pages now group their rows into bordered, iOS-style card sections — Settings splits into Dictation / Storage / General instead of one long flat list — matching the grouped-list look of the cardio-tracking sibling app, using a plain hairline border with no background or shadow change.
**Why it matters:** Settings had quietly grown to a dozen-plus rows in one undifferentiated column; grouping them is the difference between a settings screen that looks native to macOS and one that reads as a form. Also a good real-time example of iterating live with feedback — an early pass added a background wash and drop shadow that changed the whole page's tone, and got reverted back down to just borders once that looked wrong running in the actual app.
**Shareable:** yes — before/after of the Settings page (flat list vs. the three bordered groups).
**Tags:** #polish #ui #macos
_3 files changed, 143 insertions(+), 49 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-28 22:44 · cardio-tracking-website · 647bad8
**What:** Hooked movethink.app up to Google Analytics, and added a short "This website" section to the privacy policy saying that the site (not the app) counts visits, and that none of it is tied to an account.
**Why it matters:** First time the Move/Think landing page can show whether anyone is actually visiting ahead of launch. Doing the disclosure in the same commit keeps the "the app doesn't track you" promise honest, since the tracking stays on the marketing site.
**Shareable:** no (plumbing; pairs with the harps GA cleanup from the same night if there's ever an "analytics housekeeping" post)
**Tags:** #analytics #privacy #movethink #web
_2 files changed, 28 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-09-28 22:38 · harps-website · 9ddd20e
**What:** First cleanup pass on getharps.app after a full code audit: fixed a privacy contact address that bounced and a footer linking the wrong domain, added a favicon and link-preview tags, and stopped old prototypes and internal docs from being publicly viewable. Also wrote a 10-ticket plan to move the site onto Astro with shared layouts so new pages stop being copy-paste.
**Why it matters:** The audit turned up real bugs hiding in a "finished" site — anyone emailing about privacy was getting a bounce. The bigger story is the plan: a three-page static site had already drifted into three slightly different copies of the same header and animations, which is the moment to fix structure before adding more pages.
**Shareable:** yes — "I audited my own tiny marketing site and found a dead contact email" angle; capture the ticket list and before/after of the browser tab favicon
**Tags:** #audit #cleanup #harps #web #astro
_15 files changed, 237 insertions(+), 5 deletions(-) · branch `main`_
status: enriched

## 2026-09-28 22:28 · harps-website · 99e65b7
**What:** Moved getharps.app's Google Analytics tag over to a fresh, dedicated Harps property, so visits to the site now show up alongside the rest of Zachary's GA accounts instead of in a stray property nobody could find.
**Why it matters:** Housekeeping — the old tag pointed at a property of unknown whereabouts, so site traffic was effectively invisible. Minor plumbing, not post material on its own.
**Shareable:** no
**Tags:** #analytics #housekeeping #harps
_3 files changed, 6 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-09-28 22:00 · zapier-gallery · 5559db4
**What:** Replaced the internal prototype gallery's "just type your name" placeholder login with real Okta sign-in, and now requires it to submit a prototype or post an activity update — both now attribute to the actual signed-in person instead of a free-text name, and the "Mine" filter (previously a permanent disabled placeholder) actually works.
**Why it matters:** Closes the obvious hole in a shared internal tool — anyone could previously post as anyone by just typing a different name. Real auth is what makes "Mine" and attribution trustworthy.
**Shareable:** no — internal Zapier tooling, not for a public audience.
**Tags:** #infra #integration #zapier
_15 files changed, 195 insertions(+), 82 deletions(-) · branch `main`_
status: enriched

## 2026-09-24 19:24 · zapier-gallery · dc44ad5
**What:** Fixed screenshot capture silently failing in production on Vercel, and pointed the companion submit-to-gallery CLI at the real deployed gallery URL by default.
**Why it matters:** A serverless-only bug — `@sparticuz/chromium` loads its binary from disk at runtime, so Next's bundler was dropping it from the deployed bundle even though everything worked locally. The kind of failure that only shows up once something's actually live.
**Shareable:** no — infra bugfix on an internal tool.
**Tags:** #bugfix #infra #zapier
_3 files changed, 18 insertions(+), 13 deletions(-) · branch `main`_
status: enriched

## 2026-09-24 19:18 · zapier-gallery · 722b4ad
**What:** Made the build script explicitly run `prisma generate` instead of relying on it firing automatically after install.
**Why it matters:** Vercel skips postinstall scripts for packages it doesn't already trust, so the Prisma client was silently never generated and the build failed on a type check with no obvious cause. One-line fix once found.
**Shareable:** no — build plumbing.
**Tags:** #bugfix #infra #zapier
_1 file changed, 1 insertion(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-09-24 19:09 · zapier-gallery · ffcd9e3, 71a0fb9
**What:** First commit of a new internal tool: a gallery for browsing Zapier prototype apps, submitted either through the site or a companion CLI/skill that posts straight from another repo.
**Why it matters:** Gives scattered internal prototypes one shared, browsable home instead of living only in whichever repo built them.
**Shareable:** no — internal Zapier tooling.
**Tags:** #new-feature #infra #zapier
_71 files changed, 11084 insertions(+) · branch `main`_
status: enriched

## 2026-09-24 12:03 · harps-website · 8894e4e
**What:** Published the v0.4.4 changelog entry and updated the downloadable DMG on getharps.app.
**Why it matters:** The changelog page is the paper trail for what "0.4.4" actually means to someone who isn't reading commits — see the paired voice-capture entry (`fbe222a`, same night) for the real fix.
**Shareable:** no — the website side is just publishing; the fix itself is the story.
**Tags:** #harps #dx
_2 files changed, 7 insertions(+) · branch `main`_
status: enriched

## 2026-09-24 12:02 · voice-capture · fbe222a
**What:** Fixed the real source of slow transcription in Harps: the on-device cleanup step (stripping filler words, tightening phrasing) now reuses one warmed-up AI session for the app's whole lifetime instead of spinning up a brand-new one on every single dictation.
**Why it matters:** This is the second release in a row chasing the same root cause from a different angle (v0.4.3 fixed the speech model itself; this fixes the follow-up cleanup pass) — the kind of fix that doesn't show up as a new feature but is exactly what "feels fast" is made of.
**Shareable:** no — a latency fix has no visual to show; would read better as a line in a "Harps got noticeably snappier" recap than its own post.
**Tags:** #perf #bugfix #ai #harps
_3 files changed, 51 insertions(+), 5 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-24 11:31 · harps-website · 8cb2f8e
**What:** Published the v0.4.3 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture fix (`0333d85`) — see that entry for what actually changed.
**Shareable:** no.
**Tags:** #harps #dx
_2 files changed, 7 insertions(+) · branch `main`_
status: enriched

## 2026-09-24 11:31 · voice-capture · 0333d85
**What:** Transcription is noticeably faster in Harps now — the on-device speech model stays loaded for the app's entire session instead of being torn down and rebuilt before every single capture.
**Why it matters:** "Hold a key, speak, see text" only feels instant if nothing has to warm up in between; this removes a reload that was happening on literally every dictation.
**Shareable:** no — a latency win, nothing new to look at.
**Tags:** #perf #harps
_2 files changed, 17 insertions(+), 2 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-23 10:14 · ztwalsh.com · c810a2f
**What:** Rebuilt my personal site's whole look: black-and-white instead of
green-and-gold, and the entire page now renders through a real WebGL CRT
shader — scanlines, bloom, RGB shift — with a click to invert between a dark
and light "tube." Also added Solid State, a drag-to-spin point-cloud toy that
morphs between sphere, cube, and pyramid, to the experiments list.
**Why it matters:** This started as two throwaway Claude artifact prototypes
that got good enough to ship for real — mirroring the actual DOM onto a canvas
and running it through a genuine CRT fragment shader, not a CSS filter doing a
vague scanline impression. The invert toggle plays a little power-cycle
animation, which is the kind of detail that makes a personal site feel like a
piece of software instead of a brochure.
**Shareable:** yes — screen recording of the invert toggle's power-cycle
animation, plus the Solid State toy being dragged/spun on the experiments page.
**Tags:** #new-feature #ui #design #experiment
_7 files changed, 1136 insertions(+), 353 deletions(-) · branch `main`_
status: enriched

## 2026-09-21 17:07 · harps-website · 551be5f
**What:** Published the v0.4.2 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture fix (`d98224b`) — see that entry for the actual changes.
**Shareable:** no.
**Tags:** #harps #dx
_2 files changed, 8 insertions(+) · branch `main`_
status: enriched

## 2026-09-21 17:07 · voice-capture · d98224b
**What:** Fixed a crash that could hit shortly after finishing a recording, most noticeable on longer captures, and gave the Overview page's stat cards a red down-arrow when a number has dropped versus last week instead of showing nothing next to "vs last week."
**Why it matters:** A crash right after you finish speaking is about the worst possible moment for one — it's exactly when you're about to paste the result somewhere. The stat-card fix is small but makes the dashboard actually readable at a glance instead of only half-telling the story.
**Shareable:** yes — the stat cards showing the new red down-indicator next to a dropped number.
**Tags:** #bugfix #ui #harps
_4 files changed, 49 insertions(+), 22 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-19 12:11 · harps-website · b345458, 1b8c288
**What:** Two quick rewrites of the one-line intro sentence at the top of the Harps changelog page, minutes apart, landing on "Keep up with Harps. There's always something new in the works."
**Why it matters:** Just copy-tightening — the kind of pass where you write a line, read it back, and immediately try again.
**Shareable:** no — too small to stand alone.
**Tags:** #polish #content #harps
_1 file changed, 1 insertion(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-09-19 12:03 · harps-website · ef452cc
**What:** Published the v0.4.1 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture polish pass (`6ad904e`) — see that entry for what changed.
**Shareable:** no.
**Tags:** #harps #dx
_2 files changed, 10 insertions(+) · branch `main`_
status: enriched

## 2026-09-19 12:02 · voice-capture · 6ad904e
**What:** Switching between Today and other days in Harps' sidebar now animates instead of snapping instantly, added a Cancel button next to Save in the Transforms editor, gave the text area more breathing room, fixed wrapped bulleted/numbered list lines falling back to the left margin instead of indenting correctly, and polished the shape of the recent-captures refresh button.
**Why it matters:** A pure polish pass — nothing new to do, everything a little more pleasant to look at and use, especially the day-switch animation and the list-indent fix, which was the kind of small "off" detail that's easy to walk past until it's fixed.
**Shareable:** yes — the day-switch animation, and a wrapped list before/after (falling to the margin vs. indenting correctly).
**Tags:** #polish #ui #motion #harps
_5 files changed, 67 insertions(+), 6 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-19 08:10 · harps-website · 8d5414e
**What:** Published the v0.4.0 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture release (`d3e8aca`) — see that entry for what changed.
**Shareable:** no.
**Tags:** #harps #dx
_2 files changed, 10 insertions(+) · branch `main`_
status: enriched

## 2026-09-19 08:10 · voice-capture · d3e8aca
**What:** Added a manual refresh button (on Overview and Today's Transcripts) to pull in captures recorded since the window was last opened, fixed a crash that could happen when starting a new capture while the previous one was still transcribing, made deleting a transform ask for confirmation instead of deleting immediately, and gave opening a transform a smooth transition instead of a hard cut.
**Why it matters:** The refresh button and delete confirmation are both "I actually hit this while using my own app" fixes — a background recording's captures not showing up until something else nudged the view, and a one-click-undoable delete on something you spent time writing, are exactly the rough edges that make an app feel unfinished.
**Shareable:** yes — the refresh button spinning as it pulls in new captures, and the delete-confirmation step on a transform.
**Tags:** #new-feature #bugfix #ui #harps
_8 files changed, 199 insertions(+), 63 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-19 07:20 · harps-website · 968edc3
**What:** Moved an old particle-background experiment out of the site's root and into its playground folder, with a link from the playground index.
**Why it matters:** Housekeeping — keeping one-off visual experiments out of the way of the real site pages.
**Shareable:** no.
**Tags:** #dx #housekeeping
_2 files changed, 5 insertions(+) · branch `main`_
status: enriched

## 2026-09-19 07:17 · harps-website · 153f4f5
**What:** Published the v0.3.0 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture release (`08133d5`) — see that entry for what changed.
**Shareable:** no.
**Tags:** #harps #dx
_2 files changed, 10 insertions(+) · branch `main`_
status: enriched

## 2026-09-19 07:16 · voice-capture · 08133d5
**What:** Gave Harps' Transforms a real editor — a formatting toolbar (headings, bold, italic, code, lists) with both a clean Rich Text view and a raw Markdown view that stay in sync — made transcription noticeably faster by loading the speech model once at launch instead of rebuilding it before every capture, and fixed the transcribing indicator's animated dots plus the capture timer wrapping onto two lines on longer recordings.
**Why it matters:** Transforms went from a plain textarea to an actual editor, which is the difference between writing a clean-up rule once and fighting raw Markdown syntax every time you tweak one.
**Shareable:** yes — the Transforms rich-text toolbar, switching between Rich Text and Markdown views on the same rule.
**Tags:** #new-feature #ui #ai #harps
_7 files changed, 824 insertions(+), 43 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-19 06:49 · ticket-home-hero-generating-state · 9185f1c
**What:** Cold-start on cardio-tracking's Home hero (no cached headline yet) now shows a shimmer-pulsed skeleton with honest "generating" copy for the headline and theme chips, instead of a static fallback line dressed up as a finished insight. Warm starts still show cached content instantly, and generated headlines now actually get cached so warm starts stay reachable across launches.
**Why it matters:** A static placeholder that looks like a real insight is a small lie — this makes "the app is thinking" visibly true instead of quietly faking a finished thought while the model runs.
**Shareable:** yes — the shimmer skeleton state, side by side with the instant warm-start version.
**Tags:** #ui #polish #ai
_1 file changed, 108 insertions(+), 14 deletions(-) · branch `worktree-ticket-home-hero-generating-state`_
status: enriched

## 2026-09-18 16:38 · ticket-home-hero-period-comparison · 8665241
**What:** Cardio-tracking's Home hero headline can now name a real month-over-month comparison ("more runs than last month," etc.) when there's enough data in the prior window — grounded only in totals and mood mix, never a specific theme or note-level claim about the previous period, and never raw numbers in the headline text itself.
**Why it matters:** A single-window summary ("you ran 5 times") is less interesting than one that knows whether that's up or down from before — this is what turns the hero into something closer to an actual insight instead of a fact restated.
**Shareable:** yes — the before/after headline copy: single-window summary vs. a real comparison line.
**Tags:** #new-feature #ai
_2 files changed, 108 insertions(+), 7 deletions(-) · branch `worktree-ticket-home-hero-period-comparison`_
status: enriched

## 2026-09-18 16:23 · cardio-tracking · f5608b3
**What:** Wrote three tickets scoping the next round of Home hero work: a freshness/cache-invalidation fix, the month-over-month comparison, and the honest generating-state skeleton — the three that shipped over the following day (see the entries above and below).
**Why it matters:** Planning, not a feature — the paper trail for how one ticket queue became three shipped fixes in under 24 hours.
**Shareable:** no.
**Tags:** #dx #infra
_3 files changed, 238 insertions(+) · branch `main-sync`_
status: enriched

## 2026-09-18 16:22 · queue-main · 909a0dc
**What:** Fixed the ticket queue's own bookkeeping — a ticket had gotten erroneously re-locked, which wiped its review status and PR link; restored both.
**Why it matters:** Internal tooling housekeeping — keeping the ticket queue's own state honest so it doesn't lose track of work that's actually done.
**Shareable:** no.
**Tags:** #dx #infra
_1 file changed, 3 insertions(+), 1 deletion(-) · branch `queue-main-snapshot`_
status: enriched

## 2026-09-18 14:23 · ticket-home-hero-freshness-cache-invalidation · b32b57e, fb34328
**What:** Fixed cardio-tracking's Home hero cache so it regenerates the headline/theme summary whenever runs, notes, or moods change inside the current rolling window — not only when the calendar month rolls over, which was the only thing that used to bust the cache.
**Why it matters:** Before this, logging a new run (or editing an old one's notes) didn't change the hero's summary at all until the next month started — the headline could sit stale, quietly describing data that had since changed. Two commits on the same ticket: an initial fingerprint-based fix, then a same-day refinement to how that fingerprint is computed.
**Shareable:** no — a correctness/cache fix with nothing new to look at, though it's the reason the comparison and generating-state features above actually stay accurate.
**Tags:** #bugfix #ai
_2 commits, ~62 insertions / 19 deletions across InsightRange.swift · branch `worktree-ticket-home-hero-freshness-cache-invalidation`_
status: enriched

## 2026-09-17 22:54 · harps-website · 22c3191
**What:** Published the v0.2.0 changelog entry and updated the downloadable DMG.
**Why it matters:** Pairs with the same-day voice-capture release (`370f3b5`) — see that entry for what changed. This is the release that introduced Transforms, so it's the more interesting half of the pair.
**Shareable:** no — website-side publishing only.
**Tags:** #harps #dx
_2 files changed, 11 insertions(+) · branch `main`_
status: enriched

## 2026-09-17 22:53 · voice-capture · 370f3b5
**What:** Added Transforms to Harps — on-device text clean-up rules that apply automatically as you dictate, shipping with a General Clean-up default and support for writing your own — plus a hotkey mode setting (hold-to-record or press-to-toggle), a fix so clicking the Dock/Applications icon reliably opens the dashboard and switches the menu bar even across multiple displays and Spaces, a freely resizable sidebar with icons, and a round of copy/delete interaction polish (hover states, a copy confirmation, a Cancel/Delete step before deleting a capture).
**Why it matters:** Transforms is the headline feature of this release — it's the difference between "transcribe exactly what I said" and "transcribe what I meant," entirely on-device. Everything else in this release is the app catching up to feeling reliable around it (opening reliably from the Dock, a sidebar that fits your screen).
**Shareable:** yes — Transforms actually cleaning up a dictated sentence (filler words removed, phrasing tightened) as the headline moment, plus the resizable sidebar.
**Tags:** #new-feature #ui #harps
_41 files changed, 2544 insertions(+), 85 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-17 21:36 · harps-website · 10ef374, 0287d77
**What:** Added a real changelog page to getharps.app and moved the Privacy/Changelog links out of the header and into the footer.
**Why it matters:** Gives the site a public paper trail of what's shipped, matching the version-bump cadence the app itself was already on. (Two identical SHAs from the same commit attempt — merged into one entry.)
**Shareable:** no — site plumbing.
**Tags:** #new-feature #harps #web
_3 files changed, 178 insertions(+), 1 deletion(-) · branch `main`_
status: enriched

## 2026-09-17 15:30 · assistant · c771b9f
**What:** Imported meeting notes from a Growth Zone Leads AMA into the assistant project.
**Why it matters:** Housekeeping — feeding the assistant real meeting context to work from, not a feature.
**Shareable:** no.
**Tags:** #housekeeping
_1 file changed, 269 insertions(+) · branch `main`_ _(reconstructed from commit metadata — repo/SHA not locally reachable)_
status: enriched

## 2026-09-17 13:47 · assistant · 81c2d66
**What:** Imported four more meeting transcripts (three 1-1s and a Post Build All-Hands Q&A) into the assistant project.
**Why it matters:** Housekeeping — same as the entry above.
**Shareable:** no.
**Tags:** #housekeeping
_4 files changed, 1524 insertions(+) · branch `main`_ _(reconstructed from commit metadata — repo/SHA not locally reachable)_
status: enriched

## 2026-09-16 22:19 · harps-website · b75cbac
**What:** Swapped the site's downloadable DMG for the first public build — the one with Harps' real icon and a designed installer background, matching changelog v0.1.0 ("First public build of the Harps DMG, with the new icon and installer background").
**Why it matters:** This is the DMG a stranger actually double-clicks — the difference between a generic installer window and one that looks like it belongs to a finished app.
**Shareable:** yes — the DMG installer window with the real icon and background art.
**Tags:** #polish #ui #harps
_1 file changed, 0 insertions(+), 0 deletions(-) · branch `main`_
status: enriched

## 2026-09-16 22:14 · ztwalsh.com · bc563a3, e25711e
**What:** Swapped the personal site's icon set over to Hugeicons and moved Harps to the top of the experiments list.
**Why it matters:** Harps had become the thing actually worth leading with on the experiments page, and a consistent icon set is the kind of detail that makes a personal site's "experiments" list feel curated rather than accumulated. (Two identical SHAs — merged into one entry.)
**Shareable:** yes — before/after of the experiments list icons, plus Harps now at the top.
**Tags:** #polish #ui #design
_3 files changed, 39 insertions(+), 18 deletions(-) · branch `main`_
status: enriched

## 2026-09-16 14:37 · assistant · 6a84d1a
**What:** Imported eight more meeting transcripts (a skip 1-1, a Growth Zone merger AMA, a design/research roundtable) into the assistant project.
**Why it matters:** Housekeeping — same as the other meeting-note import entries this week.
**Shareable:** no.
**Tags:** #housekeeping
_8 files changed, 1966 insertions(+) · branch `main`_ _(reconstructed from commit metadata — repo/SHA not locally reachable)_
status: enriched

## 2026-09-13 21:47 · harps-website · f0ac4fe
**What:** Wired up Google Analytics on the marketing site and rewrote the privacy page's "This website" section, which had previously stated outright that there was no analytics on the site — now it accurately discloses what GA collects (cookies, standard visit data like pages viewed and device/browser type) and makes explicit that the actual Mac app is unaffected and still has zero telemetry or connection to Google.
**Why it matters:** The interesting part isn't the tracking snippet itself — it's the discipline of catching that adding analytics quietly made an existing privacy claim false, and fixing the claim in the same change instead of letting the site's stated privacy stance drift out of sync with what it actually does.
**Shareable:** no — infrastructure, and the actual interesting bit (a privacy page that keeps itself honest) is subtle enough to undersell in a screenshot.
**Tags:** #infra #privacy
_2 files changed, 23 insertions(+), 2 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 15:34 · harps-website · b18e5a6
**What:** Bumped up the type size on the hero subhead, feature-card headings, and how-it-works step headings for clearer hierarchy, and simplified the pricing card — folded "Lifetime access" directly into the badge instead of repeating it as a separate heading, and updated the section headline to "Free for everyone."
**Why it matters:** A pass of the same instinct as the rest of this week's work on the site — once the bigger structural pieces (how-it-works section, pricing card, dark-only palette) were in place, the remaining gap was type feeling a size too small in a few spots.
**Shareable:** no — incremental type/copy tightening, not visually distinct enough to carry its own post; would read fine as an aside in a broader "here's the finished site" thread.
**Tags:** #polish #ui #design
_1 file changed, 10 insertions(+), 10 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 11:52 · harps-website · d1ee1cb
**What:** Killed light mode on the marketing site entirely — the page now always renders the dark palette, no matter the visitor's system setting.
**Why it matters:** A straightforward call ("it looks better") but a real one: rather than maintaining two palettes that both need to look intentional, the site now commits to one. Cleaned up the code too — the capsule's shadow and the hero's ambient particle field no longer branch on `prefers-color-scheme`, since there's only one scheme now.
**Shareable:** no — a "we removed a feature" commit doesn't carry a post on its own; worth a passing line in a broader "here's the site" thread if one gets written.
**Tags:** #polish #ui #design
_2 files changed, 23 insertions(+), 54 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 11:20 · harps-website · ea65c24
**What:** Built a real three-step "how it works" section for the homepage — capture, transcribe, review & tune — each step with its own tiny live mockup (a listening capsule, text assembling in a field, a mini activity/settings window), replacing a section that had sat there with just an unlabeled dashboard screenshot and nothing else. Also reworked the footer (simplified to just the brand mark and copyright, no link clutter), evened out and increased the spacing between every section, and gave the privacy page the same load-in/scroll-reveal motion the homepage already had.
**Why it matters:** The site had a "How it works" link in the nav that, until this, actually scrolled to the feature grid — there wasn't a real how-it-works section at all. This closes that gap with an actual walkthrough instead of a placeholder, and catches the privacy page up so it doesn't feel like a separate, unfinished corner of the site.
**Shareable:** yes — before/after of the old bare dashboard mockup vs. the new three-step stepper, plus a clip of each mini mockup animating (pulsing capsule, text typing in, the settings toggle).
**Tags:** #new-feature #ui #polish #motion
_5 files changed, 572 insertions(+), 60 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 09:56 · harps-website · 717f48b
**What:** Fixed three icons in the feature grid that didn't match what they were labeling (a music note for "search," a hamburger menu for "works in any app," a lightning bolt for "push-to-talk"), removed a couple of unnecessary divider lines, and rebuilt the pricing section from a two-tier free/paid structure into a single "free during early access" card that hints at a future $5 one-time price without committing to a date.
**Why it matters:** The pricing rewrite solves a real problem: how do you launch free without training everyone to expect free forever? The card says exactly that — early access is free, and there'll be a one-time cost once it's ready to leave that phase — without overpromising specifics. Also caught a genuinely sneaky CSS bug along the way: a hover transition that looked correctly written but silently never applied, because a later, unrelated rule with equal specificity was fully overwriting the `transition` property on the same elements.
**Shareable:** yes — before/after of the pricing card (two-tier vs. single early-access card), and the icon swaps side by side with what they used to be.
**Tags:** #ui #polish #bugfix #pricing
_2 files changed, 33 insertions(+), 32 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 09:39 · harps-website · 6116095
**What:** The homepage's "Download for Mac" buttons now point at a real, signed and notarized DMG instead of a dead `#download` anchor that went nowhere. Also carried forward a handful of smaller edits that had been sitting uncommitted locally — softer hero headline copy, smoother card hover easing, and a couple of unneeded section-divider lines removed.
**Why it matters:** This is the moment the site stopped being a mockup and started being able to actually convert a visitor — clicking Download used to be a dead end, now it's the real app.
**Shareable:** no — infrastructure/plumbing, nothing visually new to show; the fact that the button now works is more of a footnote in a "the site is live" post than its own.
**Tags:** #infra #bugfix
_2 files changed, 12 insertions(+), 18 deletions(-) · branch `main`_
status: enriched

## 2026-09-13 08:23 · harps-website · d01eb51
**What:** Promoted the hero's headline demo from a playground prototype to the real homepage: a text field and a capsule now swap places on the same line to show the product's actual loop — idle → listening → transcribing → the result drops into the field → dwells → deletes itself → loops. Rebuilt the crossfade so the capsule's inner content (dot, waveform, label, timer) fades out and back in on its own short delay, decoupled from the pill's own collapse/expand, so nothing ever looks squished mid-transition.
**Why it matters:** This is the first thing anyone sees on the site, and it went from a static screenshot to a live, looping demonstration of the actual product — a visitor watches the real capture-to-text loop before reading a single line of marketing copy.
**Shareable:** yes — screen capture of the full hero loop: field idle, capsule rising and listening, transcribing, text dropping into the field, then deleting and looping again.
**Tags:** #new-feature #ui #motion
_3 files changed, 525 insertions(+), 59 deletions(-) · branch `main`_
status: enriched

## 2026-09-12 19:37 · harps-website · 1beb0a9, 4f23ee1
**What:** Two small consistency fixes minutes apart: the accent color was still the original red in light mode even though dark mode had already switched to the Figma file's blue, so both modes were made to match — and the header picked up a touch more top padding so it doesn't feel cramped against the browser edge.
**Why it matters:** Housekeeping, not a feature — the kind of small mismatch that's invisible until you flip between light and dark and notice the accent color changed meaning halfway through.
**Shareable:** no — too small to stand alone.
**Tags:** #polish #ui
_2 files changed, 3 insertions(+), 3 deletions(-) · branch `main`_
status: enriched

## 2026-09-12 17:30 · harps-website · b193d6e
**What:** Added a `.gitignore` entry for the local Vercel project-link files so they stop showing up as untracked in every `git status`.
**Why it matters:** Pure housekeeping — keeps the repo clean, nothing a reader would care about.
**Shareable:** no
**Tags:** #housekeeping #dx
_1 file changed, 2 insertions(+) · branch `main`_
status: enriched

## 2026-09-12 17:17 · voice-capture · f0d585f
**What:** Replaced every system icon in the app with a real icon set pulled by hand from Central Icons, added search filters and an auto-delete setting for old transcripts, gave Document view a selection-anchored copy/delete toolbar, added a Feedback page that dogfoods the app's own dictation hotkey, and fixed a real bug where that hotkey silently did nothing while the app's own window was focused.
**Why it matters:** The hotkey fix is the one that actually matters to a user — "hold the hotkey to dictate" not working while inside the app's own window (e.g. typing feedback about the app) is exactly the kind of self-referential bug that's easy to miss and embarrassing to ship. Root cause was a one-line macOS gotcha: `addGlobalMonitorForEvents` explicitly never fires for a process's own windows. Everything else is the visual pass catching up to a real icon system instead of borrowed SF Symbols and hand-drawn shapes.
**Shareable:** yes — before/after of the icon set (SF Symbols vs. Central Icons), and a quick clip of dictating feedback into the app's own Feedback page.
**Tags:** #bugfix #ui #polish #new-feature
_20 files changed, 1912 insertions(+), 576 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 17:17 · harps-website · 224fca2
**What:** Stood up a static marketing site for Harps, built straight from the app's own design system — same fonts (Geist/Geist Mono), same near-monochrome palette, plus a hero section with a capsule demo that cycles through the app's own states live.
**Why it matters:** _(reconstructed from commit metadata)_ Building the marketing site directly off the app's `design.md` rather than a fresh design pass means the site and the app can't visually drift apart — anyone who tries the site sees exactly the product they'd actually get.
**Shareable:** yes — the live-cycling capsule hero is the kind of thing that reads well as a short clip.
**Tags:** #new-feature #marketing #ui
_19 files changed, 2578 insertions(+) · branch `main`_
status: enriched

## 2026-09-12 09:13 · voice-capture · a5b20f0
**What:** Fixed an ugly, always-visible scrollbar in the transcript window that Apple's own recommended one-line fix didn't actually fix, once tried live.
**Why it matters:** Second time this project has hit "the documented API for this just silently doesn't work" in this particular app's unusual setup — worth noticing as a pattern, since it means anything that looks visually wrong here is worth actually testing rather than trusting the fix on paper. Had to reach one layer deeper into the underlying macOS toolkit to force the real fix.
**Shareable:** no — too small/technical to stand alone.
**Tags:** #bugfix #ui #polish
_5 files changed, 42 insertions(+) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 08:57 · voice-capture · 7b48a0a
**What:** Replaced the generic macOS-blue "OK" button and mis-aligned header on the first-run setup screen with real buttons designed to match the rest of the app — solid black/white fill for the main action, a bordered style for secondary ones — since the app's whole visual language deliberately avoids color except for two very specific meanings (red = recording, green = improved).
**Why it matters:** A screenshot review caught what code review couldn't: the setup screen technically worked but looked like a generic system dialog bolted onto a custom-designed app, which undercuts the effort put into everything else. Small detail, but exactly the kind that separates "looks handmade" from "looks default."
**Shareable:** yes — before/after of the setup screen, generic blue button vs. the new matching style.
**Tags:** #polish #ui
_3 files changed, 75 insertions(+), 20 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 08:44 · voice-capture · 16f3b8d
**What:** Fixed a weird visual glitch spotted live: two entries in the transcript list that looked identical, where hovering over one made the *other* one light up instead.
**Why it matters:** Classic case of a bug that's invisible in the code but obvious the instant you touch the actual app — two dictations happened to land in the same minute in the same app, and the list was accidentally using "time + app" as each row's unique identity instead of something that's actually always unique. Screen-shared feedback caught it in seconds; it would've been easy to miss just reading the source.
**Shareable:** no — too small/technical to stand alone.
**Tags:** #bugfix #ui
_1 file changed, 12 insertions(+), 1 deletion(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 08:39 · voice-capture · 9aa8b8c
**What:** Added the small interaction details that separate "functional" from "feels designed": buttons on each transcript card now fade in only when you hover over it instead of cluttering the view all the time, cards animate smoothly open instead of snapping, new items settle into place with a soft rise instead of popping in, and the tab switcher's highlight slides between tabs instead of jumping.
**Why it matters:** None of these change what the app does — they change how it feels to use, which is the whole point of a dedicated polish pass. Small, deliberate motion is what makes an interface feel considered rather than assembled.
**Shareable:** yes, once bundled with the rest of the polish pass — a short before/after clip of hover-reveal and the sliding tab would read well.
**Tags:** #polish #ui #motion
_3 files changed, 39 insertions(+), 4 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 08:32 · voice-capture · 84e3f84
**What:** Swapped every piece of text in the dictation app — the floating pill and the whole history window — from the generic system font over to the actual typeface (Geist) the design called for from the start, with the right weight and letter-spacing in each spot instead of guessed approximations.
**Why it matters:** First step of a broader "make it actually look designed, not just functional" pass. The font files only existed in a web format that doesn't work in a native Mac app, so had to extract real weight variants from them by hand before any of this was possible — the unglamorous prerequisite before the visible payoff.
**Shareable:** no — a font swap alone isn't visually dramatic enough to post; better bundled with the fuller polish pass once it's done.
**Tags:** #polish #ui
_14 files changed, 145 insertions(+), 49 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 08:05 · voice-capture · 1f42957
**What:** Added a second way to dictate: click the menu bar icon once to start recording hands-free (no key to hold down), click again (or a stop button on the floating pill itself) to finish. The icon itself turns red for as long as it's listening, in either mode, so you can tell it's live even with every window covered.
**Why it matters:** The original hold-a-key method is great for a quick sentence but awkward for anything longer — this is the "start it and keep typing/thinking while it listens" mode. Found a fun bug building it: macOS reports which mouse button you clicked on a menu bar icon backwards from what its own documentation implies, so left and right click were swapped until tested by hand.
**Shareable:** yes — screen recording clicking the menu bar icon to start, the wider pill with its stop button, clicking stop, text landing.
**Tags:** #new-feature #ui #macos
_5 files changed, 213 insertions(+), 39 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 07:42 · voice-capture · bd8242a
**What:** Turned the dictation app from "something I run from Xcode" into something installable: a real first-run setup screen that checks all three permissions live and tells you exactly what to click, working Launch-at-Login and debug-audio toggles in Settings, an activity log for when something goes wrong, and a one-command script that builds a double-clickable app.
**Why it matters:** This is the gap between a working demo and something you'd actually trust to run every day — including the unglamorous but important bit: if you revoke one of its permissions by accident, it notices immediately and tells you, and un-revoking it works again without restarting the app. Tested that exact scenario live, both directions.
**Shareable:** yes — screen recording of the setup screen catching a missing permission live, and toggling it on/off to show the app adapting without a restart.
**Tags:** #new-feature #onboarding #macos
_13 files changed, 568 insertions(+), 55 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 07:24 · voice-capture · 7000f5f
**What:** Built the window where dictated transcripts actually live: a sidebar with an overview dashboard (a chart of captures per day, this week vs last), a searchable browsable list of everything ever said, a "read the raw file" document view, and a settings page — plus the menu bar icon needed to open any of it, since until now the app had no way in besides the hotkey itself.
**Why it matters:** The dictation app was "type by voice" only — the words landed in whatever app you were using but there was no way to go back and find, copy, or clean up something you said last week. This is the piece that makes a session's output actually yours to manage afterward, not just a one-way fire-and-forget. Caught a real bug along the way too: search worked in the card-list view but silently did nothing in the "read the file" view — found only by trying it, not by reading the code.
**Shareable:** yes — screen recording browsing the window: overview stats/chart, searching for a phrase, switching to the document view, deleting a card.
**Tags:** #new-feature #ui #macos
_12 files changed, 1225 insertions(+), 9 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 06:59 · voice-capture · 7d0d5a7
**What:** Fixed the dictation app's "Reduce Motion" accessibility support, which looked right in code but silently did nothing when actually toggled on — found by testing it live rather than trusting the implementation.
**Why it matters:** A neat lesson in the gap between "the code says it should work" and "it works": the app was checking Apple's standard SwiftUI signal for the system's Reduce Motion setting, but that signal never reached this particular floating panel because of how it's built (a background panel that never becomes the active window). Reading the setting a different, lower-level way fixed it. A feature that silently no-ops for the people who most need it is worse than not having the feature at all.
**Shareable:** no — too in-the-weeds to stand alone as a post.
**Tags:** #accessibility #bugfix
_1 file changed, 16 insertions(+), 1 deletion(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-12 06:35 · voice-capture · ecff2b9
**What:** Swapped the dictation app's plain placeholder box for the actual designed UI: a floating pill that shows a real waveform while listening, a shimmering "Transcribing" label, and shake-and-message error states — matching a design/motion spec written earlier in the project, in both light and dark mode and with Reduce Motion support. Also fixed a real transcription bug found only by testing on real hardware: Apple's on-device speech engine was silently dropping everything said before a mid-sentence pause, so swapped to Apple's newer long-form engine instead.
**Why it matters:** This is the "does the polish actually work" phase, and almost every fix here came from watching the real thing on a real Mac rather than from re-reading the spec: the waveform's motion looked like stop-motion because its smoothing rode the audio hardware's own jittery timing instead of a steady clock; the pill's shadow had a nasty rectangular halo from AppKit's own default window shadow; and it stayed stuck on one monitor in a three-monitor setup because it never re-checked where the cursor actually was. Each was invisible from the code and only showed up by trying it.
**Shareable:** yes — screen recording of a full dictation showing the waveform responding to voice, the transcribing shimmer, and an error state shake; before/after if a stop-motion vs. smooth waveform clip can be captured.
**Tags:** #ui #motion #bugfix #ai
_7 files changed, 702 insertions(+), 88 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-11 16:05 · voice-capture · 417efd3
**What:** Actually ran the Mac dictation app end to end on real hardware for the first time: held the hotkey, spoke, released, and the transcribed sentence landed in TextEdit. Also caught and fixed a bug in the app's own latency counter — it had been timing from when you first pressed the key (so it counted the time spent talking) instead of from release, which made the release-to-text number look 5-10x worse than reality.
**Why it matters:** This is the moment a proof-of-concept either works or doesn't, and it worked — the full loop (hotkey → record → transcribe → insert → log) is real, not just a plan. And the timing fix matters because a self-reported number that's wrong is worse than no number: once corrected, release-to-text came in at 0.53s for a 15-word sentence, comfortably under the 1.5s target.
**Shareable:** yes — screen recording of holding the hotkey in TextEdit and watching the text appear, plus the corrected terminal timing line.
**Tags:** #milestone #macos #ai
_2 files changed, 8 insertions(+), 5 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-11 15:55 · voice-capture · aefd92c
**What:** Ran the last untested piece of the Mac dictation app's de-risking phase: fed real 10-second recordings of my own voice to Apple's on-device speech recognizer and timed it, three separate takes.
**Why it matters:** The whole app hinges on transcription being fast enough that dictating feels instant rather than like waiting on a spinner. The budget was under 1.5 seconds for a 10-second clip; it came back at 0.37–0.56 seconds — 18 to 28 times faster than real time, with clean transcripts and no hallucinated words on silence. That closes out the last open question from the app's proof-of-concept phase, so it's cleared to move on to actually running the full loop end to end.
**Shareable:** yes — the terminal output showing the three PASS runs with realtime multipliers.
**Tags:** #experiment #ai #macos
_1 file changed, 17 insertions(+), 6 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-11 11:10 · assistantOS · 4b019a7
**What:** Bulk-imported a dozen meeting transcripts (1-1s, all-hands, review sessions) into the assistant project's notes.
**Why it matters:** Housekeeping, not a feature — feeding meeting context into the assistant so it has real material to work from. Nothing here is shareable.
**Shareable:** no
**Tags:** #housekeeping
_13 files changed, 1139 insertions(+) · branch `main`_
status: enriched _(reconstructed from commit metadata — repo/SHA not locally reachable)_

## 2026-09-10 16:44 · voice-capture · 910a3bc, 63b6c3c
**What:** Proved out the two hardest unknowns for the Mac dictation app on real hardware, and got the throwaway "walking skeleton" compiling cleanly. Test one: the small floating "listening" panel never steals keyboard focus — confirmed in native Mac apps, a Chromium browser, and Slack (Electron). Test two: a matrix of how to insert transcribed text into eight target apps — pasting via the clipboard works in all eight; the tidier "accessibility API" route works in only four, and silently fails in Terminal while reporting success.
**Why it matters:** This is the phase that decides whether the idea is even feasible on macOS, which offers no supported way to type into another app or to show UI without grabbing focus. Both came back green: focus stays put, paste is the insertion path to build on. The sharp lesson — a "success" result can't be trusted, the app has to read the text back to confirm it landed. A browser password field even accepted fake keystrokes without the OS flagging it, so the app has to dodge password fields itself.
**Shareable:** yes — the 8-app × 3-strategy insertion matrix plus the focus-test output. Screenshot the terminal showing PASS across Notes / Chrome / Slack, the LANDED / NOT FOUND matrix, and the "SECURE INPUT IS ACTIVE" detection line.
**Tags:** #experiment #infra #dx
_2 files changed, 81 insertions(+), 23 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-10 16:43 · assistantOS · c89e790, f5cb131, 7e9ea3c, 52676bb
**What:** Selecting text in assistantOS and right-clicking now offers Copy as Markdown, Rich Text, or Plain Text — in both the rich editor and the read-only document view, matching the whole-file copy menu the viewer already had but scoped to the selection. Also fixed the reason the menu did nothing at first: opening the context menu cleared the selection, so every copy was a silent no-op; the selection is now captured the instant you right-click. And dropped the coloured tint from the project board's four column-header icons, since the layout already conveys status.
**Why it matters:** Pulling a few paragraphs out of a doc and getting clean Markdown back — not HTML soup, not literal markup — is a small thing you feel every time it fails. The no-op bug is the classic kind that demos perfectly while nothing actually reaches the clipboard.
**Shareable:** yes — right-click Copy-as menu open on a selection in the editor; before/after of pasting that selection somewhere plain (clean markdown vs raw HTML).
**Tags:** #new-feature #bugfix #ui
_4 commits, ~505 insertions / 159 deletions · branch `editor-copy-and-swimlane-icons`_
status: enriched

## 2026-09-08 20:21 · assistantOS · 34f7c73
**What:** The "push to Google Drive" button in assistantOS now turns Markdown files into properly formatted Google Docs instead of a wall of literal `#` and `**`. Markdown is rendered to HTML first and handed to Drive's importer as an .html upload, so Google builds real headings, lists, tables, and bold/italic. Other file types keep the plain-text path.
**Why it matters:** Before this, every doc pushed to Drive needed reformatting by hand before it was fit to share — the markup came through as raw text. Now it arrives as a real Doc. Small integration fix, but it's the difference between the feature being usable and not.
**Shareable:** yes — the same document in Google Docs before and after: literal `# Heading` / `**bold**` versus rendered headings, real bold, and a table.
**Tags:** #integration #zapier #bugfix
_2 files changed, 199 insertions(+) · branch `drive-markdown-formatting`_
status: enriched

## 2026-09-06 10:23 · voice-capture · 09a171a
**What:** Added one index page for the dictation app's design prototypes: every prototype — capsule states, background treatments, the main window, the capture flow — listed and grouped in one place, with the ability to archive superseded versions and filter to just the current set. It's now what loads by default at `/prototype/`.
**Why it matters:** There were half a dozen loose prototype files and no map; finding "the latest main-window direction" meant knowing filenames. This makes the set browsable and keeps old versions out of the way without deleting them. Purely internal scaffolding.
**Shareable:** no
**Tags:** #dx #ui
_3 files changed, 1289 insertions(+), 897 deletions(-) · branch `claude/mac-voice-capture-app-fdpi64`_
status: enriched

## 2026-09-05 07:58 · assistantOS · a6b70ef
**What:** Dropped a redundant sentence from the empty-project state on the
kanban board — it used to explain that a `tickets/` folder gets created for
you, right above four columns already saying "No tickets" in plain sight.
**Why it matters:** Small copy trim, but it's the same instinct as the kanban
redesign a day earlier: once you actually look at a screen instead of just
shipping it, the redundant bits get obvious fast.
**Shareable:** no — too small to stand alone.
**Tags:** #polish #ui
_1 file changed, 6 deletions(-) · branch `main`_
status: enriched

## 2026-09-04 23:58 · assistantOS · 388712a
**What:** Cleaned up the small text labels on the Social build-log cards
("Why it matters", "Shareable", tags, day headings) so they use the exact
same small-caps label style as the kanban board cards from earlier today,
instead of a handful of slightly-different one-off sizes and weights.
**Why it matters:** A follow-up to the kanban redesign — once one part of the
app got a real design-token pass, the mismatched sibling right next to it in
the nav became obvious. Small, but this is the kind of detail that decides
whether an app feels like one considered thing or several screens bolted
together.
**Shareable:** no — too small a diff to carry a post on its own; worth folding
into the kanban before/after post as a "and the sibling screen too" aside.
**Tags:** #polish #ui #design
_1 file changed, 5 insertions(+), 5 deletions(-) · branch `main`_
status: enriched

## 2026-09-04 23:42 · assistantOS · 093445c
**What:** Redesigned the Projects kanban board and ticket cards to look like a
real product instead of a functional prototype — clear swim lanes for each
column, colored priority dots, tidier spacing, and PR references that are now
actual clickable links instead of static text.
**Why it matters:** This is the board I actually use to track my own tickets,
and it looked like a wireframe. Matched it against two reference screenshots
of a polished SaaS kanban, but reused this app's own existing design tokens
rather than importing new colors or components — so the whole app still feels
like one system. Also caught and fixed a real keyboard bug along the way: the
new PR link (and the pre-existing run/delete buttons) would get hijacked by
the card's own click handler when activated with Enter instead of a mouse.
**Shareable:** yes — before/after of the kanban board, plus a close-up of one
card showing the priority dot + PR link.
**Tags:** #polish #ui #design #bugfix
_1 file changed, 79 insertions(+), 29 deletions(-) · branch `main`_
status: enriched

## 2026-08-31 17:47 · assistantOS · 50f4e86
**What:** Added a Social view inside the app itself that shows this very
build log — grouped by day, flagging entries still waiting to be enriched —
instead of having to open the raw markdown file to see what's been shipped.
**Why it matters:** The whole point of this log is to lower the friction of
remembering what I built well enough to post about it; making it visible
inside the app removes the last bit of friction (opening a separate file) and
makes half-finished stub entries visible so they don't just pile up unseen.
**Shareable:** no — this is tooling for writing about the other tools, not
something a reader outside this workflow would care about on its own.
**Tags:** #dx #infra #ui
_6 files changed, 517 insertions(+), 5 deletions(-) · branch `main`_
status: enriched

## 2026-08-31 13:46 · Skills · fd19891
**What:** Taught the build-log system to clear its whole backlog, not just the
latest entry. The automation drops a rough one-line "stub" after every commit
and I (well, the assistant) turn each into a real write-up — but stubs from
unattended runs or closed sessions were piling up untouched. Now any time the
system runs, it works through every unfinished stub oldest-first.
**Why it matters:** Second fix in a day to a thing I built yesterday. The
capture half was solid; the "turn it into something readable" half only fired
for whatever I'd just committed, so a gap of a few days meant a wall of raw
stubs to slog through later. Small change, but it's the difference between a
log that's always current and one that's a chore. Building-in-public tools
have to survive your actual habits, not your intended ones.
**Shareable:** no — too incremental on its own; fold into a broader "I'm
building a tool to make myself post more" thread if that ever gets written.
**Tags:** #dx #infra #building-in-public
_2 files changed, 15 insertions(+), 6 deletions(-) · branch `main`_
status: enriched

## 2026-08-31 09:18 · assistantOS · 7567265, e0354c0
**What:** Finished a pass giving the whole app one consistent motion language —
seven screens' worth of open/close, hover, and load-in animations built from a
shared set of timing/easing tokens instead of ad-hoc values scattered around.
The last piece was the file viewer: toggling in and out of edit mode now
replays the panel's own open animation so the swap reads as "the document
reopened," and closing plays that entrance in reverse at a quicker pace,
because dismissing something shouldn't feel as heavy as summoning it.
**Why it matters:** Motion is the thing that most separates an app that feels
considered from one that feels like a stack of forms. Doing it as a token
system rather than one-off transitions means the next new screen inherits the
feel for free, and there's a written `MOTION.md` so I'm not re-deciding
durations every time. Also a nice reminder that "done" is rarely done — the
close animation needed a watchdog for the case where a browser extension
strips animations without tripping the reduced-motion flag, or the close
button would silently stop working.
**Shareable:** yes — short screen recording of the file viewer opening,
toggling to edit mode, and closing; plus the `MOTION.md` token table.
**Tags:** #polish #ui #motion #design-system
_files across two commits: 8 changed (token cleanup) + 4 changed, 322 insertions — MOTION.md, file-viewer-sheet.tsx, motion.ts, index.css · branch `main`_
status: enriched

## 2026-08-31 08:24 · Skills · 48bccd6
**What:** Fixed a blind spot in the automation that logs my work: when I commit
with a one-liner like `cd other-project && git commit`, the session's working
directory never actually changes, so the logger was looking at the wrong repo
and silently skipping the commit. It now also scans all my project folders for
whichever one's latest commit just happened, and catches it.
**Why it matters:** I built this whole "log every commit so I can post about it
later" system a day ago, then immediately watched three of my own commits slip
through the cracks because of how I habitually type git commands. Kind of the
whole point of building in public — the tool meets real usage and the seams
show. This one's fixed; the log caught this very commit (the one adding the
fix) on the first try.
**Shareable:** yes — screenshot of the BUILD-LOG.md entry that logged its own
fix, side by side with the terminal showing the `cd … && git commit` that
triggered it.
**Tags:** #dx #infra #experiment #building-in-public
_3 files changed, 101 insertions(+), 50 deletions(-) · branch `main`_
status: enriched

## 2026-08-29 08:22 · cardio-tracking · 936aeb0
**What:** Rebuilt the route-drawing map screen in Move/Think — tap-to-plot
waypoints on a full-screen map with a distance readout that updates live,
controls that finally match the rest of the app's look, and a plain
read-only route viewer when you're just looking back at a past run instead
of editing it.
**Why it matters:** This screen had been a rough edge for a while — wrong
colors, markers invisible on light maps, and losing the app's own nav bar
after backing out of it. It now matches the app's actual design language
(same circular buttons as every other detail screen, same dot style as the
mood slider) and the route line/markers automatically flip black or white
so they're always visible against the map, in light or dark mode.
**Shareable:** yes — before/after of the route editor (purple line on dark
map vs. black line on light map), the floating controls close-up, and the
new read-only full-screen route view.
**Tags:** #polish #ui #bugfix
_9 files changed, 271 insertions(+), 127 deletions(-) · branch `main`_
status: enriched
