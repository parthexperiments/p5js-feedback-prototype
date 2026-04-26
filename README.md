# Hearing the Unheard — A User Voice Initiative for p5.js

## The problem

When I switched p5js.org to Hindi, the navigation changed. Every tutorial stayed in English.

That moment — small, quiet, easy to miss — is the problem this project is trying to solve.

p5.js is built for everyone. Artists, teachers, students, curious adults, people who have never touched code before. Its mission is explicitly about inclusion — about making creative coding accessible to people who have historically been excluded from both technology and the arts.

But the loudest voices in p5.js are on GitHub. They're technically comfortable, English-speaking, and already embedded in the community. The Foundation listens to them — not by choice, but by default. Because they're the only ones who know how to speak in channels the Foundation can hear.

The teacher in Mumbai running a workshop with no technical support. The 50+ learner in Korea opening a code editor for the first time. The student in Nairobi on a shared device. These users exist in millions. Their voices reach nobody.

When something breaks for them — they don't file a GitHub issue. They close the tab. Silently. And the Foundation never knows it happened.

---

## What we're building

This is not a product feature. It's a practice — a repeatable system for hearing users who currently have no channel to be heard.

Three connected workstreams:

---

### 1. A first-run experience that asks who you are

The blank canvas is where most non-technical users make their decision to leave. Two empty functions. No guidance. No sense of where to begin.

We propose a simple first-run experience — triggered by a lightweight browser cookie, no account required — that asks two questions before showing the editor:

**What do you want to make?**
Three visual options that route the user to a pre-loaded starter sketch. They see something working in 60 seconds without writing a single line of code.

**What language do you prefer?**
Not just for the interface — for everything. Error messages, hints, community resources. This preference feeds directly into the Foundation's translation program, telling us in real time which languages have the most first-time demand.

For the first time, the editor actively asks a user who they are and what they need.

---

### 2. A returning user feedback flow

First-time users are overwhelmed. But users who come back for a second session have invested enough to have opinions.

When a returning user logs in, they see a simple, warm popup — not a survey, not a form, not a GitHub issue template. Just a conversation.

**"Welcome back! How did your last session go?"**

Three options: Loved it / Got stuck / Just exploring.

Based on their answer, one follow-up question changes — what did you make, what were you trying to make, what were you curious about. And always, regardless of their answer: did you face any issues?

Everything is anonymous. No account needed. Available in their preferred language — Hindi, Korean, Spanish, Portuguese, Arabic, and more. The entire popup switches language instantly, including the question, the options, the placeholder text, and the success message.

The responses are reviewed weekly by the Foundation team and surfaced as plain language insight — not a data dump, not a dashboard nobody reads. Actual human voices, tagged by language and theme, with specific examples that any maintainer can act on.

This is the prototype: [p5js_feedback_popup.html](./p5js_feedback_popup.html)

Try switching to Hindi. Try going through the flow as a returning user who got stuck. That's the experience we're proposing.

---

### 3. A global educator connector network

Teachers already reach the users the Foundation can't.

We will identify and build structured feedback relationships with 15 to 20 educators across non-English speaking contexts — India, Korea, Argentina, Turkey, and beyond. Not cold outreach. Warm contacts: educators already listed on the Foundation's own education resources page who have raised their hand by submitting their workshops.

Quarterly conversations. In whatever channel works for them — email, a simple form, WhatsApp if needed. Their students' problems become the Foundation's signal.

One teacher in Mumbai who tells us "my students always get confused by the error messages when they try to load images" is worth more than a thousand anonymous survey responses. Because she can tell us which students, which sketches, which moment in the class, and what she tried to explain it.

This connector network is also how we address the language gap identified in workstream one. The teachers know what resources exist in their language. They know what's missing. They know what their students search for and can't find.

---

## Why this matters now

p5.js gets almost half a million visitors a month. The Foundation's analytics infrastructure has been inactive since Universal Analytics was sunset in July 2024. Right now, nobody knows how many of those visitors switch the language selector and find English content. Nobody knows how many close the tab in the first three minutes. Nobody knows what language they needed.

The translation program is coming this summer. The editor improvements are on the roadmap. But without user signal — real signal from real users, not just contributors on GitHub — these efforts will be optimised for the wrong people.

This initiative exists to fix that. To make sure that when the Foundation builds something for the teacher in Mumbai or the student in Nairobi, they're building it with those people's voices in the room.

---

## What success looks like

- At least one maintainer decision during the fellowship made on the basis of unheard user research
- Return session rate improving among non-English speaking users
- Language preference data — collected for the first time — telling the translation program exactly where to focus first
- A documented, repeatable research process that survives the fellowship and can be run by whoever comes next

---

## About this prototype

The feedback popup in this repository is a working prototype of workstream two — the returning user feedback flow.

It is built with plain HTML, CSS, and JavaScript. No frameworks. No dependencies. Designed to match p5.js's visual identity — the red, the dark header, the clean minimal aesthetic.

It supports six languages with full translation switching: English, Hindi, Korean, Spanish, Portuguese, and Arabic — including right-to-left text direction for Arabic.

It is intentionally simple. The goal is not to impress with technology. The goal is to show what it feels like to be asked, in your own language, by a tool that actually wants to know.

---

*This project was built as part of a fellowship proposal for the Processing Foundation.*
*The problem is real. The users are real. The voices are just waiting to be heard.*
