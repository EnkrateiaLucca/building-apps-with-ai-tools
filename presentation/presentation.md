---
marp: true
theme: automata
paginate: true
title: Building Home-Cooked Apps with AI Tools
description: O'Reilly live training · December 2026 · Lucas Soares
---

<!--
  Live presenter deck for the O'Reilly live training "Building Home-Cooked Apps with AI Tools".
  Agenda follows the published course page: 5 segments, 30 + 30 + 60 + 60 + 60 minutes.
  Built with the marp-slides skill (automata theme). Source: presentation.md → presentation.html
    marp-build.sh presentation/presentation.md presentation/presentation.html
  While presenting: P = presenter view, O = overview, F = fullscreen.
-->

<style>
/* deck-local helpers — complement the automata brand theme */
.center { text-align: center; }
.center img { border: 1px solid var(--line); border-radius: 6px; }
.ref { position: absolute; left: 64px; right: 64px; bottom: 36px; font-size: 14px; color: var(--muted); }
.ref a { color: var(--muted); }
.sub { font-size: 15px; color: var(--muted); margin: 0 0 8px; }
.flow .step code { font-size: 13px; white-space: nowrap; }
.two-col pre { font-size: 14px; padding: 12px 14px; }
</style>

<!-- _class: lead dark -->
<!-- _paginate: skip -->

<div class="kicker">O'Reilly Live Training · December 2026</div>

# Building <em>Home-Cooked</em> Apps with AI Tools

Lucas Soares

<div class="ref">References on every slide are clickable.</div>

<!--
Welcome. Four hours, five segments, a hands-on exercise in every segment.
Repo: github.com/EnkrateiaLucca/building-apps-with-ai-tools
-->

---

<div class="kicker">Agenda</div>

## What we'll cover

1) **Introduction to the AI stack** — 30 min · explore Claude and Cursor
2) **Basic web technologies** — 30 min · a simple web page in Cursor
3) **The iterative cycle of home-cooked apps** — 60 min · the same app without and with AI
4) **Building simple local web apps** — 60 min · quiz app + habit tracker
5) **Enhancing applications with APIs** — 60 min · weather app + geospatial air-quality app

<div class="ref">Q&amp;A after segments 3, 4 and 5 · breaks after segments 3 and 4</div>

---

## How each segment runs

<div class="flow">
<div class="step"><h3>1 · Presentation</h3><p>the idea, briefly</p></div>
<div class="arrow">→</div>
<div class="step"><h3>2 · Live demo</h3><p>I build it in front of you</p></div>
<div class="arrow">→</div>
<div class="step"><h3>3 · Your turn</h3><p>build along or remix it</p></div>
<div class="arrow">→</div>
<div class="step"><h3>4 · Q&amp;A</h3><p>ask anything in chat</p></div>
</div>

> Every demo is committed to the repo, so you can always catch up.

---

## What this course is — and is not

<div class="two-col">
<div>

### NOT about
* Commercial apps or startups
* Deploying software for profit
* Complex architecture or frameworks

</div>
<div>

### IS about
* Using AI tools well to build for yourself
* Plain HTML, CSS and JavaScript
* Tools that fit your own workflow
* Understanding what the AI wrote

</div>
</div>

> If you've ever thought *"I wish there was an app for that"* — this course is for you.

---

## What you need today

* A computer with a modern browser
* A **Claude** account (free tier works)
* **Cursor** installed (free tier works)
* Optional: a GitHub account, and free API keys for segment 5

> **Course repo:** [github.com/EnkrateiaLucca/building-apps-with-ai-tools](https://github.com/EnkrateiaLucca/building-apps-with-ai-tools) — demos, specs, tutorials.

---

<!-- _class: lead dark -->

<div class="kicker">Segment 01 · 30 min</div>

# Introduction to the <em>AI stack</em>

Why home-cooked apps, and the two tools we use all day.

---

<!-- _class: dark quote -->

> <span class="mark">"</span>It is ruthlessly simple; we love it; no one else will ever use it.<span class="mark">"</span>

<div class="by">— Robin Sloan, <a href="https://www.robinsloan.com/notes/home-cooked-app/">"An app can be a home-cooked meal"</a></div>

<!--
Sloan built a messaging app for his family of four. That's the bar: software that only has to work for you and the people you cook for.
-->

---

## Industrial vs. home-cooked software

<div class="center">

![h:470](../assets/personal-vs-prod-software.png)

</div>

---

## One file is enough

<div class="center">

![h:440](../assets/simon-willison-on-single-file-html-apps.png)

</div>

<div class="ref">Simon Willison on single-file HTML tools — the format we'll use all day.</div>

---

<div class="kicker">The mindset</div>

## Barefoot developers

* Technically curious, but not full-time programmers
* Build software for themselves and their community
* Solve **specific problems** commercial software ignores

> Term from Maggie Appleton — [Home-Cooked Software and Barefoot Developers](https://maggieappleton.com/home-cooked-software). Watch the talk after class.

---

## What a language model does for you

<div class="flow">
<div class="step"><h3>You say</h3><p>"Build me a budget tracker"<br>"Why isn't this working?"<br>"Make it easier to use"</p></div>
<div class="arrow">→</div>
<div class="step"><h3>The model can</h3><p>Follow instructions<br>Write working code<br>Debug and refactor<br>Explain concepts</p></div>
<div class="arrow">→</div>
<div class="step"><h3>You get</h3><p>HTML, CSS and JavaScript you can open, read and change</p></div>
</div>

> **An agent can check its own work** — open the page, read the errors, show a screenshot. Clicking through and deciding is still your job.

---

## Our stack

<div class="flow">
<div class="step"><h3>Language model</h3><p>Claude, ChatGPT, Gemini</p></div>
<div class="arrow">→</div>
<div class="step"><h3>AI editor</h3><p>Cursor</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Frontend</h3><p>HTML, CSS, JS</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Storage</h3><p>in your browser</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Running it</h3><p>Live Server</p></div>
</div>

> No build step, no backend, no framework — until segment 5 needs one.

---

<div class="kicker">Thinking partner</div>

## Claude

* **Chat:** brainstorm, plan, explain, review code
* **Artifacts:** run the app in chat; save data (paid plans), call Claude with no API key
* **Projects:** keep specs and files as shared context
* **Voice and images:** talk ideas through, paste screenshots
* **1M-token context** on current models — whole projects fit

<div class="ref">Current family: Fable 5.2 · Opus 5.5 · Sonnet 5.5 · Haiku 5.5 — <a href="https://platform.claude.com/docs/en/about-claude/models/overview">model overview</a></div>

<!--
Artifacts: saving data between sessions needs a paid plan. Calling Claude from an artifact works without an API key; each viewer's usage counts against their own plan.
Source: support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them
-->

---

<div class="kicker">What the model actually sees</div>

## The conversation loop

<div class="flow">
<div class="step"><h3>Turn 1</h3><p>You: Hello!</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Turn 2</h3><p>You: Hello!<br>Claude: Hi there!<br>You: What's 2+2?</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Turn 3</h3><p>You: Hello!<br>Claude: Hi there!<br>You: What's 2+2?<br>Claude: 4<br>You: Thanks!</p></div>
</div>

> The model has no memory between turns. Each turn it re-reads **the whole conversation**.

---

## The context window

<div class="two-col">
<div>

### What fills it
* System prompt
* Your messages
* The model's replies
* **Files and tool output — often the biggest part**

</div>
<div>
<div class="stat"><div class="num">1M</div><div class="label">tokens on current Claude models</div></div>
<p>≈ 750,000 words · 1 token ≈ ¾ of a word</p>
</div>
</div>

---

<div class="kicker">More context ≠ better answers</div>

## Context rot

* Answer quality drops as the input gets longer
* Irrelevant text competes with what matters
* A long, messy chat drifts from your intent

> **Practice:** paste only the relevant parts, and start a fresh chat for each new feature.

<div class="ref">[1] <a href="https://research.trychroma.com/context-rot">Chroma — Context Rot: How Increasing Input Tokens Impacts LLM Performance</a></div>

---

<div class="kicker">The editor where the code lives</div>

## Cursor

* **Agent** (Cmd/Ctrl+I) edits several files for you
* **Plan mode** (Shift+Tab) — agree a plan, save it to the workspace
* **@ references** point it at files and folders
* **Rules:** `AGENTS.md` or `.cursor/rules/*.mdc`
* **Pick a model** — Claude, others, or Auto

<div class="ref"><a href="https://cursor.com/docs">cursor.com/docs</a></div>

---

<!-- _class: nomark -->
<!-- _paginate: hold -->

![bg contain](../assets/cursor-agent-at-menu.png)

<!-- Cursor Agent panel: type @ to add files, folders, terminals, past chats, the branch diff or the browser as context -->

---

<!-- _class: nomark -->
<!-- _paginate: hold -->

![bg contain](../assets/cursor-mcp-context7.png)

<!-- Cursor Customize > MCPs: context7 connected from the project .cursor/mcp.json -->

---

## Plan first, then build

<div class="two-col">
<div>

### Plan in conversation
<p class="sub">Claude chat · or Cursor's Plan mode</p>

* Exploring the problem
* Planning and writing the spec
* Quick one-file prototypes
* Explaining code you don't get

</div>
<div>

### Build with an agent on your files
<p class="sub">Cursor's Agent · or Claude Code</p>

* Files on your own disk
* Changes across several files
* Following your rules and spec
* Iterating on a real project

</div>
</div>

> Rule of thumb: **plan first, then build with an agent on your files.** Today: Claude to plan, Cursor to build.

---

## Prompting that works

* **Give it a role** — "You're a patient web developer…"
* **Give it context** — who it's for, what exists already
* **Be specific** — inputs, outputs, what "done" looks like
* **One thing at a time** — one feature per request
* **Meta-prompt** — ask Claude to improve your prompt first

---

<!-- _class: lead -->

<div class="kicker">Live demo</div>

# Prompt for a welcome page to this course

---

<!-- _class: nomark -->
<!-- _paginate: hold -->

![bg contain](../assets/cursor-agent-welcome-page.png)

<!-- Cursor Agent prompt: build a single-file welcome page for this course from presentation.html; the agent explores the repo and edits index.html -->

---

<!-- _class: lead -->

<div class="kicker">Result</div>

# [Welcome page](../apps/welcome-page/index.html)

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 01</div>

# Explore <em>Claude</em> and <em>Cursor</em>

`demos/1-claude-walkthrough/` · `demos/2-cursor-walkthrough/`

**Watch for:** the same request as an Artifact in Claude vs. files on disk in Cursor.

<!--
Claude: Artifact (pancakes / ai-news-feed), a Project with a spec file, Mermaid diagram.
Cursor: open folder, Agent, @ a file, show AGENTS.md in demos/2-cursor-walkthrough.
-->

---

<!-- _class: lead dark -->

<div class="kicker">Segment 02 · 30 min</div>

# Basic <em>web technologies</em>

Enough HTML, CSS and JavaScript to read what the AI writes.

---

## Three languages, three jobs

<div class="bento">
<div class="cell"><h3>HTML</h3><p><strong>Structure</strong> — headings, buttons, lists, forms. The nouns.</p></div>
<div class="cell"><h3>CSS</h3><p><strong>Look</strong> — colors, spacing, layout, fonts. The adjectives.</p></div>
<div class="cell"><h3>JavaScript</h3><p><strong>Behavior</strong> — clicks, data, updates. The verbs.</p></div>
</div>

> You don't need to write these from memory — you need to recognise them.

---

<!-- _class: dark -->

<div class="kicker">A whole app in one file</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Counter</title>
  <style>
    button { font-size: 2rem; padding: 0.5rem 1rem; }
  </style>
</head>
<body>
  <h1>Glasses of water: <span id="count">0</span></h1>
  <button id="add">+1</button>

  <script>
    let count = 0;
    document.getElementById('add').addEventListener('click', () => {
      count += 1;
      document.getElementById('count').textContent = count;
    });
  </script>
</body>
</html>
```

---

## Reading the pattern

<div class="flow">
<div class="step"><h3>1 · Find an element</h3><p><code>getElementById('add')</code></p></div>
<div class="arrow">→</div>
<div class="step"><h3>2 · Listen for an event</h3><p><code>addEventListener('click')</code></p></div>
<div class="arrow">→</div>
<div class="step"><h3>3 · Update the page</h3><p><code>textContent = count</code></p></div>
</div>

> Every app we build today repeats this loop: find, listen, update.

---

## One file or three?

<div class="two-col">
<div>

### Single file
<p class="sub"><code>todo.html</code></p>

* Easy to share and open
* Perfect for Claude Artifacts
* Gets crowded past ~500 lines

</div>
<div>

### Three files
<p class="sub"><code>index.html · style.css · script.js</code></p>

* Each job in its own place
* Easier for the agent to edit
* Natural fit for Cursor

</div>
</div>

> Both versions live in `demos/0-intro-html-js-css/`.

---

## Running and debugging locally

* **Live Server** in Cursor — serves the app, reloads on every save
* **Not double-click** — on `file://` local JSON fails and `localStorage` is unreliable
* **DevTools console** (F12) — where errors show up
* **Paste the error into the AI** — with the line it points to

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 02</div>

# A simple web page <em>in Cursor</em>

`demos/0-intro-html-js-css/` · `demos/intro-webpage.html`

**Watch for:** how one plain-English request becomes HTML, CSS and JS in separate files.

---

<!-- _class: lead dark -->

<div class="kicker">Segment 03 · 60 min</div>

# The iterative cycle of <em>home-cooked apps</em>

When to use AI, and a simple loop for learning while you build.

---

## When to use AI — and when not

<div class="two-col">
<div>

### Good fit
* Personal tools, small scope
* You can check the result yourself
* Learning a new language or API
* Boilerplate and repetitive code

</div>
<div>

### Be careful
* Other people's money or health data
* Passwords, keys and logins
* Code you can't test or read
* Production systems many people use

</div>
</div>

---

## The cycle

<div class="flow">
<div class="step"><h3>1 · Problem</h3><p>what to build</p></div>
<div class="arrow">→</div>
<div class="step"><h3>2 · App flow</h3><p>sketch the screens</p></div>
<div class="arrow">→</div>
<div class="step"><h3>3 · Spec</h3><p>write it down</p></div>
<div class="arrow">→</div>
<div class="step"><h3>4 · Build</h3><p>small chunks</p></div>
<div class="arrow">→</div>
<div class="step"><h3>5 · Use &amp; improve</h3><p>back to 1</p></div>
</div>

---

<div class="kicker">Start with a problem, not a technology</div>

## 1 · Problem

* **Brainstorm** — what friction do you hit every day?
* **Research** — does it exist already? Ask Claude or ChatGPT.
* **Narrow** — "a tool that does X for Y situation"

> **Good problem statements**
> "I need to turn meeting notes into action items quickly."
> "I want flashcards from my reading highlights."

---

<div class="kicker">Sketch the experience before any code</div>

## 2 · App flow

* **Sketch the raw flow** — boxes and arrows, ugly is fine
* **Talk it through** — voice mode is faster than typing
* **Ask Claude for a Mermaid diagram** of your flow
* **List 3–5 key actions** — the happy path first

> **Output:** a list of screens and what the user does on each.

---

## 3 · Spec — the bridge

<div class="center">

![h:460](../assets/role-of-specifications.png)

</div>

---

<div class="kicker">A short PRD.md beats a long prompt</div>

## What goes in a spec

* **What it does** and who it's for — one paragraph
* **Core features** — must-haves only
* **Tech stack** — HTML, CSS, vanilla JS, localStorage
* **File structure** — which file does what
* **Out of scope** — what it should *not* do

> Draft it yourself and ask Claude what's missing — or let Claude interview you until it can write it. Then build from the spec in a fresh session.

---

## Context files the agent reads

<div class="bento">
<div class="cell wide"><h3><code>AGENTS.md</code></h3><p>Plain-markdown instructions at the project root. Cursor and other agents read it.</p></div>
<div class="cell"><h3><code>CLAUDE.md</code></h3><p>The same idea for Claude Code.</p></div>
<div class="cell"><h3><code>progress_status.md</code></h3><p>Where you stopped. "Read the status and continue."</p></div>
<div class="cell wide"><h3><code>.cursor/rules/*.mdc</code></h3><p>Cursor rules with frontmatter: always on, or for matching files.</p></div>
</div>

<div class="ref"><a href="https://cursor.com/docs/context/rules">cursor.com/docs/context/rules</a> · example: <code>demos/2-cursor-walkthrough/</code></div>

---

<!-- _class: dark -->

<div class="kicker">A Cursor rule · .cursor/rules/conventions.mdc</div>

```text
---
description: Conventions for this home-cooked app
globs: "**/*.js"
alwaysApply: false
---

- Plain JavaScript only: no frameworks, no build step.
- Store all data in localStorage as JSON.
- Keep functions small and add a one-line comment to each.
- Read PRD.md before adding a feature.
- Update progress_status.md at the end of each session.
```

Or put the same bullets in a root `AGENTS.md`.

---

## 4 · Build

<div class="flow">
<div class="step"><h3>Describe</h3><p>one feature</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Agent writes</h3><p>code + changes</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Agent checks</h3><p>opens it in the browser, fixes errors</p></div>
<div class="arrow">→</div>
<div class="step"><h3>You test</h3><p>click through, decide</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Refine</h3><p>or next feature</p></div>
</div>

* **Small chunks** — test before the next request
* **Ask for evidence** — a screenshot or the console output
* **Design from screenshots** — "match this layout, keep my copy"
* **Undo freely** — revert a bad change instead of patching it

---

## 5 · Use and improve

* **Use it yourself, daily** — notice the friction
* **Keep a list** of annoyances and ideas
* **Fix real bugs** — paste the error, ask why
* **Add only what you need** — remove what you don't use

> Then go back to step 1 with the next item on your list.

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 03</div>

# Without AI, <em>then with AI</em>

`demos/3-simple-webpage/webpage-prd.md`

**Watch for:** how much the spec changes what the AI builds on the first try.

<!--
1) Write a small HTML/JS page by hand (5 min). 2) Same page from the PRD in Cursor + Claude.
Results to show: notes_parser.html, globe-images.html.
-->

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

# Q&amp;A · <em>Break</em>

---

<!-- _class: lead dark -->

<div class="kicker">Segment 04 · 60 min</div>

# Building simple <em>local web apps</em>

Apps that run in your browser and keep your data on your machine.

---

## Why local?

<div class="two-col">
<div class="center">

![h:430](../assets/andrej-tweet.png)

</div>
<div>

A "real" web app needs hosting, a database, logins, secrets, monitoring…

> A local app needs **a browser**. Nothing to host and nothing to pay for.

</div>
</div>

---

## What "local" means

* **Runs in the browser** — served locally by Live Server
* **Data stays on your machine** — in `localStorage`
* **No backend, no account, no login**
* **Works offline** once it's open

> **Trade-off:** data lives in one browser on one device. Clearing site data deletes it — add an export button.

---

<!-- _class: dark -->

<div class="kicker">Saving data with localStorage</div>

```javascript
// Save: turn the object into text
const habits = [{ name: 'Read', days: ['2026-12-03'] }];
localStorage.setItem('habits', JSON.stringify(habits));

// Load: turn the text back into an object (or start empty)
const saved = JSON.parse(localStorage.getItem('habits')) || [];

// Export a backup the user can keep
const blob = new Blob([JSON.stringify(saved)], { type: 'application/json' });
const link = document.createElement('a');
link.href = URL.createObjectURL(blob);
link.download = 'habits-backup.json';
link.click();
```

Ask for this pattern by name in your spec: "persist with localStorage as JSON, plus export/import."

---

<div class="kicker">demos/4-quiz-app/quiz-app-prd.md</div>

## Quiz app: the spec

* **Multiple choice**, four options, ten questions per round
* **Score and progress** shown as you go
* **Review answers** at the end
* **Progress saved** if you close the tab
* **Questions in a JSON file**, separate from the code

> Keeping data separate from logic means new quizzes need no code changes.

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 04</div>

# Build an interactive <em>quiz app</em>

`demos/4-quiz-app/` · finished versions in `apps/quiz-app/` and `apps/quiz-app-with-only-claude/`

**Watch for:** one-shot in Claude vs. feature-by-feature in Cursor — compare the code.

<!--
apps/quiz-app-with-only-claude (single file, Claude only) vs apps/quiz-app (multi-file). Both were built from the same spec.
-->

---

<div class="kicker">apps/habit-tracker/prompt-habit-tracker.md</div>

## Habit tracker: the spec

* **Add and remove habits** by name
* **A calendar grid** — click a day to toggle done
* **Green for done**, gray for not done
* **Progress visualization** — streaks and completion rate
* **Pure HTML and JS**, saved in `localStorage`

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 04</div>

# Habit tracker <em>+ progress chart</em>

`apps/habit-tracker/`

**Watch for:** refresh the page — the habits are still there.

---

## Keep the thread between sessions

* **End each session** by asking the agent to update `progress_status.md`
* **Start the next one** in a fresh chat: "read the status and continue"
* **Commit when it works** — a checkpoint you can return to

> A fresh chat plus a good status file beats one endless conversation (remember context rot).

---

<!-- _class: lead dark -->
<!-- _paginate: false -->

# Q&amp;A · <em>Break</em>

---

<!-- _class: lead dark -->

<div class="kicker">Segment 05 · 60 min</div>

# Enhancing applications <em>with APIs</em>

Connect your app to data and services on the internet.

---

## What is an API?

<div class="flow">
<div class="step"><h3>Your app</h3><p>"Weather for Lisbon?"</p></div>
<div class="arrow">→ request</div>
<div class="step"><h3>API</h3><p>someone else's service</p></div>
<div class="arrow">→ response</div>
<div class="step"><h3>Data</h3><p>JSON: 18°C, cloudy</p></div>
</div>

> An API lets your app use data and services it could never build itself: weather, maps, air quality, AI models.

---

## Two common patterns

<div class="two-col">
<div>

### Fetch data · GET
Ask for something and read the answer.

```javascript
const res = await fetch(url);
const data = await res.json();
```

</div>
<div>

### Send data · POST
Hand something over to be saved or processed.

```javascript
await fetch(url, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(entry)
});
```

</div>
</div>

---

## fetch() in practice

```javascript
async function getWeather(city) {
  try {
    const res = await fetch(`/api/weather?city=${encodeURIComponent(city)}`);
    if (!res.ok) throw new Error(`Request failed: ${res.status}`);
    const data = await res.json();
    console.log(data);              // look at the shape first
    showWeather(data);
  } catch (err) {
    showMessage('Could not load the weather. Try again.');
    console.error(err);
  }
}
```

* **Check `res.ok`** — a failed request doesn't throw by itself
* **Log the JSON first**, then decide what to show

---

## Never put keys in the browser

<div class="two-col">
<div>

### Key in the HTML
* Anyone can open DevTools and copy it
* Someone else spends your quota
* Leaks if you share the file

</div>
<div>

### Key on a small server
* Lives in a `.env` file, never committed
* The browser only talks to your server
* Your server adds the key and calls the API

</div>
</div>

<div class="ref">Full walkthrough: <code>tutorials/secure-api-integration.md</code></div>

---

## The backend proxy

<div class="flow">
<div class="step"><h3>Browser</h3><p><code>/api/weather</code> · no key</p></div>
<div class="arrow">→</div>
<div class="step"><h3>Your server</h3><p>Node + Express · reads key from <code>.env</code></p></div>
<div class="arrow">→</div>
<div class="step"><h3>API</h3><p>HTTPS request with the key</p></div>
</div>

> Ask for it by name: "add a minimal Express backend proxy that keeps the API key in .env."

---

## Test the response, refine with AI

* **Read the API docs' example response** before writing code
* **Log the raw JSON** and paste a sample into the chat
* **Handle the bad cases** — wrong city, no network, rate limit
* **Paste errors with context** — request, status code, message

> A real sample response in the prompt beats any description of it.

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 05</div>

# Connect an app to a <em>weather API</em>

`demos/5-api-integration/weather-app-spec.md`

**Watch for:** where the API key ends up, and what happens when the request fails.

---

<!-- _class: lead dark -->

<div class="kicker">Hands-on · Segment 05</div>

# Geospatial <em>air-quality map</em>

`apps/geo-spatial-app-air-quality/` · Leaflet map + Chart.js

**Watch for:** two APIs combined behind one proxy — IQAir for air quality, OpenWeather for places.

<!--
Needs IQAIR_API_KEY and OPEN_WEATHER_API_KEY in .env (see setup.md). Have a pre-run screenshot ready in case a key fails.
-->

---

## Beyond Claude and Cursor

<div class="bento">
<div class="cell wide"><h3>Claude Code</h3><p>An agent in your terminal that reads and edits the whole project.</p></div>
<div class="cell"><h3>v0 · bolt.new</h3><p>Generate interfaces from a description. Fast front-end prototypes.</p></div>
<div class="cell"><h3>Lovable · Replit Agent</h3><p>Full-stack apps with a database and hosting, built by chatting.</p></div>
<div class="cell wide"><h3>Cloud agents</h3><p>Agents that plan, run and test in the background while you do other things.</p></div>
</div>

<div class="ref">The cycle from segment 3 works with every one of them.</div>

---

## Key takeaways

* **Build for yourself** — small, specific, ruthlessly simple
* **Plan first, then build with an agent on your files**
* **Problem → flow → spec → build → use**, then repeat
* **A good spec and context files beat clever prompts**
* **Local first:** HTML, JS and `localStorage` go a long way
* **APIs bring in outside data** — keep the keys on a server

---

## Q&amp;A and references

- Course repo — [github.com/EnkrateiaLucca/building-apps-with-ai-tools](https://github.com/EnkrateiaLucca/building-apps-with-ai-tools)
- Robin Sloan — [An app can be a home-cooked meal](https://www.robinsloan.com/notes/home-cooked-app/)
- Maggie Appleton — [Home-Cooked Software and Barefoot Developers](https://maggieappleton.com/home-cooked-software)
- Claude docs — [platform.claude.com/docs](https://platform.claude.com/docs)
- Cursor docs — [cursor.com/docs](https://cursor.com/docs)
- MDN Web Docs — [developer.mozilla.org](https://developer.mozilla.org)

> Your homework: pick one small annoyance from your week and cook an app for it.

---

<!-- _class: dark lead -->
<!-- _paginate: false -->

<div class="kicker">Connect with me</div>

# Thanks for <em>building along</em>

- 📚 [Course materials](https://github.com/EnkrateiaLucca/building-apps-with-ai-tools.git)
- 🔗 [LinkedIn](https://www.linkedin.com/in/lucas-soares-969044167/)
- 🐦 [Twitter/X](https://x.com/LucasEnkrateia)
- 📺 [YouTube](https://www.youtube.com/@automatalearninglab)
- 📧 Email: lucasenkrateia@gmail.com
