# Building Home-Cooked Apps with AI Tools: beat sheet

Each numbered beat is one keypress. Step 0 is what shows when the scene enters.

## 1 · A home-cooked meal

### Scene: opener
0. "Building home-cooked apps with AI tools. Software for the people you know."
1. "Small apps, made with AI, that run in the browser you already have." (browser-pot drawing traces)
2. "The point of today is the people you know." (marker on "you know")
3. "Made for four people, not four million." (marker note)

### Scene: today's menu
1. Why home-cooked
2. What changed in 2026
3. The kitchen: one HTML file
4. The recipe: the build cycle
5. Serving it to others

### Scene: Robin Sloan quote
0. "In February 2020, Robin Sloan wrote this: 'I made a messaging app'"
1. "'for, and with, my family.'"
2. "'It is ruthlessly simple;'"
3. "'we love it;'"
4. "'no one else will ever use it.'" (marker)

### Scene: BoopSnoop by the numbers
1. Four daily active users.
2. Zero churn.
3. Three time zones.
4. About a week to build.
5. Half of that week went to code signing and provisioning. (bar draws)
6. "The plumbing ate the week, not the idea." (marker note)
7. Sloan: "In a better world, I would have built this in a day." Hold that thought for chapter 3.

### Scene: learn to code vs learn to cook
1. "'Learn to code' goes on your resume."
2. "People don't only learn to cook so they can become chefs."
3. That second card is today's frame. (card turns accent)
4. "the frame for today" (marker note)

## 2 · The long tail

### Scene: the long tail chart
0. Axes: people who share a need, against how specific the need is.
1. The curve: a few needs are shared by millions, most needs by a handful.
2. The head is where industrial software lives: Gmail, Excel, Notion.
3. Out in the tail: a newborn feeding log.
4. A glucose display built for a partner.
5. A pancake planner (an attendee's request in the Feb 2026 cohort).
6. "No market, no app." (marker note)
7. Maggie Appleton's point: the tail is where home-cooked software lives. (accent arc)

### Scene: two kinds of software
1. One size fits millions vs fits the people you know.
2. Built by strangers at scale vs built with local context.
3. Profit-driven vs problem-driven.
4. Changes when the roadmap says vs Sloan: "it won't change unless we want it to change."
5. "Rough edges are fine." (marker note)

### Scene: barefoot doctors
1. China, 1960s–70s: over 1.5 million barefoot doctors by the mid-1970s.
2. Life expectancy went from 35 to 63 (Maggie's figures). Chart draws.
3. Maggie's name for the software version: barefoot developers.
4. "That's who this course is for." (marker note)

### Scene: the command line wall (2024)
1. In 2024, a barefoot developer had spreadsheets, no-code tools and a chatbot. Then a wall. (wall draws)
2. Maggie: "But they never make it over what I call the command line wall."
3. And the models only handed you pieces. (lego bricks draw)
4. Maggie: "Language models give you a bunch of disconnected lego pieces."

## 3 · 2026: the wall came down

### Scene: release timeline
0. The line from 2024 to now.
1. Aug 2024: Claude Artifacts go GA. Small apps inside the chat.
2. Jun 2025: AI-powered artifacts. Apps that call Claude, billed to whoever uses them.
3. Oct 2025: Apps in ChatGPT, built on MCP.
4. Jan 2026: Claude Cowork, pitched as "Claude Code without the code."
5. Mar 2026: Google AI Studio Build adds login and a database by prompt (Firebase).
6. Sep 2026: Cowork and chat merge into one Claude. Artifacts keep their own data (up to 100 MB).
7. Now: install an artifact as a Mac or Windows app.
8. "intention → software" (marker note)

### Scene: how much is being cooked
1. 500M+ artifacts created in Claude by June 2025.
2. About 1M new Lovable projects every week (June 2026, company-reported).
3. On Codex, knowledge workers grow 3x faster than developers (June 2026).
4. "the cooks aren't all chefs" (marker note)

### Scene: install as app
1. Open the artifact in Claude Desktop.
2. Open its title menu (or right-click).
3. Choose "Install as app".
4. Confirm Install.
5. It sits in your Dock like any other app.
6. Edit the artifact and the installed app changes too. No build step.
7. "Sloan's week → four clicks" (marker note)

### Scene: the catch
0. "It feels like an app you own."
1. "It runs only while you're online"
2. "and signed in to Claude Desktop."
3. Strike "you own".
4. "You're renting the kitchen."
5. Maggie, 2024: "And it turns out what they've built was never actually theirs all along."

### Scene: where does your app live?
0. Axes: how much of it is yours, against how easy it is to start.
1. BoopSnoop, 2020: fully yours, a week of Xcode, AWS and TestFlight.
2. Claude artifact or installed app: easiest start, needs Claude to run.
3. Hosted builders (Lovable, v0, Replit, AI Studio): easy, lives on their servers.
4. One .html file on your disk: easy enough, opens offline, yours to copy.
5. The course move: prototype in a chat, then save the file. (dashed arrow)
6. "prototype there, keep it here" (marker note)

## 4 · The kitchen

### Scene: the question for today
0. "What is the least technical stuff you need to know"
1. "to ask AI for an app that works?"
2. "Not a language. A vocabulary."

### Scene: one file, three jobs
1. `<html>`: structure, what's on the page. (browser draws)
2. `<style>`: looks.
3. `<script>`: behaviour.
4. Delete the style and the app is ugly but still works.
5. Delete the script and the app is pretty but dead.
6. The browser you already have is the runtime.

### Scene: the minimum vocabulary
1. Sections. 2. State. 3. Events. 4. Data as JSON. 5. localStorage. 6. APIs and keys. 7. Context window. 8. Spec.

## 5 · The recipe

### Scene: the build cycle
1. Problem: narrow it to a small thing.
2. App flow (optional): sketch screens and clicks.
3. Spec: write what you want before you prompt. (accent)
4. Build: hand the spec to any AI tool; expect ~90% on the first pass.
5. Use and improve: notice friction, fix it.
6. Then go round again. (loop arrow + marker note)

### Scene: spec first
1. Overview.
2. Tech stack: one file, plain HTML, CSS and JS, localStorage.
3. Key features.
4. Draft v1 yourself; dictation is fine.
5. Then let a thinking model fill the gaps.
6. "specify well → good code, not slop" (marker note)

### Scene: a conversation is a pot that fills up
0. The context window is a fixed-size pot.
1–5. Instructions, your spec, app v1, a screenshot, app v2 plus errors.
6. Answer quality drops as it fills: context rot.
7. Fix: start a fresh chat and paste the spec.

### Scene: show, don't tell
0. The paragraph you'd type to describe a UI problem.
1. The screenshot.
2. One circle on the problem. (marker: "this, half the size")
3. The paragraph ghosts.
4. A screenshot with one circle beats a paragraph.

## 6 · Pick your stove

### Scene: the stove ladder
0. Start with zero installs. Most of the last cohort had no paid AI subscription.
1. Chat + artifact (free): describe, preview, save as .html.
2. Artifacts with storage, install as app (paid plans).
3. Claude Desktop / Cowork: reads and writes your local files.
4. Coding agents (Claude Code, Codex, Cursor): edit a folder, run it, test it.
5. Hosted builders (Lovable, v0, Replit, AI Studio): when other people need logins.
6. "everything today works here" (marker on rung 1)

## 7 · Serving it to others

### Scene: when the meal leaves the house
0. "For you, rough edges are fine."
1. "For anyone else, the support tax arrives."
2. Logins. 3. Privacy and data deletion. 4. API keys. 5. Updates and support.
6. Sloan: "Leave me in charge of a critical database and you will return to a smoldering crater."

### Scene: three house rules
1. Keys never live in the code.
2. Private by default.
3. Keep a copy you own.

## 8 · Your turn

### Scene: Illich
0. "People need new tools to work with"
1. "rather than tools that 'work' for them."
2. A convivial tool: anybody can use it, as often or as seldom as they like, for a purpose they choose.
3. Marker on "a purpose they choose".

### Scene: my own kitchen
0. 105 apps started this year.
1. The grid fills.
2. A few: question-card, speed-chess-clock, rocket-design-lab, decision-swiper, video-quiz.
3. 76 are still on disk. Most have exactly one user: me.
4. "home-cooked, used daily" (marker note)

### Scene: close
0. "Cook something"
1. "for someone you know."
2. Sloan: "Is it simply … the feeling of being home?"
3. "Let's build." (marker note)

## Sources

- Robin Sloan, "An app can be a home-cooked meal" (Feb 2020): https://www.robinsloan.com/notes/home-cooked-app/
- Maggie Appleton, "Home-Cooked Software and Barefoot Developers" (Local-First Conf, Berlin, May 2024): https://maggieappleton.com/home-cooked-software
- Claude Artifacts GA (Aug 2024): https://www.anthropic.com/news/artifacts
- AI-powered artifacts, 500M+ artifacts (Jun 2025): https://claude.com/blog/claude-powered-artifacts
- Apps in ChatGPT (Oct 2025): https://openai.com/index/introducing-apps-in-chatgpt/
- Claude Cowork research preview (Jan 2026): https://claude.com/blog/cowork-research-preview
- Google AI Studio full-stack Build (Mar 2026): https://blog.google/innovation-and-ai/technology/developers-tools/full-stack-vibe-coding-google-ai-studio/
- One Claude: Cowork and chat merged (Sep 2026): https://claude.com/blog/cowork-is-now-claude
- Artifacts storage limits: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them
- Install an artifact as an app: https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app
- Lovable, ~1M projects a week (Jun 2026): https://techcrunch.com/2026/06/09/lovable-says-it-has-hit-500m-in-annualized-revenue-with-1-million-new-projects-a-week/
- Codex and knowledge workers (Jun 2026): https://axios.com/2026/06/02/openai-codex-knowledge-workers
- Ivan Illich, *Tools for Conviviality* (1973)
