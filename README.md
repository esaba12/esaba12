# Ethan Saba

Junior studying computer science at the University of Michigan, looking for a software
engineering / forward deployed engineering internship.

Almost everything below started as something that annoyed me: a job search I couldn't keep
track of, a $170 alarm clock I didn't want to buy, a song I wanted to play as an
instrument. The idea is never the hard part. The hard part is auth, malformed input, rate
limits, a bulb that doesn't answer, and what happens when the model is wrong. That's the
work I like.

## Tech Stack

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge)
![TeamCity](https://img.shields.io/badge/TeamCity-000000?style=for-the-badge&logo=teamcity&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

## Currently

- **[Warp Pi](https://github.com/esaba12/warp-pi-desktop)**: an experimental fork of the
  open-source Warp terminal (Rust) with a native pane where coding agents run as separate
  conversations. Two agents can stream, ask for write approval, and cancel independently.
  A one-click handoff moves a conversation to a fresh session from any state, even
  mid-stream or waiting on an approval. On a long test it cut the context sent to the
  model from 63 KB to 3.7 KB, and an interrupted write is recorded as an unknown outcome
  instead of a guess.
- **[Subreddit Issue Profiles](https://github.com/esaba12/Subreddit-profiles)**: research
  design for measuring how each subreddit leans, issue by issue, with honest error bars.
  LLM labels are distilled into a small model, then corrected with human labels using
  prediction-powered inference. Spec and research plan so far; there is no lookup of
  individual users.

## Projects

**[SpeakEasy](https://github.com/esaba12/conversaton-practice)** · [live](https://speakeasyapp.tech) · MHacks 2026, 2 prizes
FaceTime-style rehearsal for a conversation you've been putting off: describe the
situation, edit the fictional counterpart, then talk it through on a live video call that
reacts, pushes back, and can be interrupted. Built solo in a weekend and won Best Project
Built with ElevenLabs and the .Tech domain prize. Next.js, Tavus over Daily, ElevenLabs,
Supabase. Private notes never reach the model, and CI checks that no secrets land in the
client bundle. About 795 unit tests plus Playwright.

**[Recruiting OS](https://github.com/esaba12/recruiting-tool)** · [live](https://recruiting-os-phi.vercel.app)
A recruiting CRM, application tracker, and job-board aggregator for a student job search.
Multi-tenant with bring-your-own-key AI, so your data stays in your own account and you're
never billed for anyone else's usage. A read-only Gmail scan keeps contacts and
applications current and drafts replies with real open times from your calendar. It also
has interview prep with LeetCode sync and a spaced-repetition re-solve queue. React +
Supabase.

**[Lecture Lock](https://github.com/esaba12/lecture-lock)** · [download](https://github.com/esaba12/lecture-lock/releases/latest)
A macOS app that locks your computer to the lecture you're watching until you're done.
Other apps bounce you back, the browser is pinned to the lecture tab, and the lock comes
back after a Force Quit. It unlocks on a timer, at the end of the video, at a finished
SQLBolt course, or after a new Accepted LeetCode submission. Swift + AppleScript.

**[OpenRestore](https://github.com/esaba12/openrestore)**
A bedside sunrise alarm and sound machine built from a smart bulb and a speaker you
already own. Self-hosted, LAN-only, no cloud and no subscription. Replaces a $170 Hatch
Restore plus $60/year of content for about $65 in parts. Python, `pytest` / `ruff` /
`mypy --strict`, with mock drivers so the whole thing runs without hardware.

**[kitCreator](https://github.com/esaba12/kitCreator)** · [live](https://kitcreator-app.vercel.app/)
Turns any song into a playable multi-octave sampler kit: hand it an audio file and get back
an SFZ + DecentSampler preset that loads in any sampler. Drums, bass, guitar, piano, and
synth all work end to end. Built for a Roland MC-101, generalized to any DAW.

**[Course Signal](https://github.com/esaba12/course-signal)** · [live](https://course-signal-demo.vercel.app)
An advisor-facing planning tool that reads course history to make the next scheduling
conversation clearer. Institution-neutral by design; UIUC is the demo adapter. Built for
OpenAI build week, and deliberately scoped as a *signal*, not a capacity forecast.

**[Shishi](https://github.com/esaba12/Shishi)** · [live](https://shishi-app.vercel.app/)
A three-sided platform for funding and organizing Shabbat dinners in Tel Aviv, connecting
sponsors who underwrite dinners, hosts who open their homes, and attendees looking for a
seat at the table.

**[Real Estate Market Update Bot](https://github.com/esaba12/real-estate-news)**
A weekly pipeline that turns commercial real-estate news into a short market update with
voiceover. Built while working in commercial real estate, for the people I worked with.

**[Portfolio](https://github.com/esaba12/EthanSabaPortfolio)** · [ethansaba.com](https://ethansaba.com)
Personal site. Next.js + TypeScript.

## Private work

Two larger projects aren't public, but are the ones I'd most want to talk through:

- **Outpost**: a fashion shopping app that unifies one feed across retailers and surfaces
  the real price, with sale and price-drop alerts. React Native + Expo on a 31-table
  Postgres schema with row-level security throughout, CI, and a test harness.
- **Community Directory**: an access-controlled member directory with an Obsidian-style
  graph view. Louvain community detection and degree centrality are computed at import,
  then rendered as a force-directed graph over a roster held under strict RLS.

Additional work lives in separate GitHub environments tied to my school, Axonius, and
Alias Intelligence, and stays private there.

## What I like building

- Interfaces that make complicated information legible
- Small tools that save people real time
- Systems that connect data, people, and decisions
- Creative software, especially anything involving sound

## Links

[Portfolio](https://ethansaba.com) · [SpeakEasy](https://speakeasyapp.tech) · [Recruiting OS](https://recruiting-os-phi.vercel.app) · [Course Signal](https://course-signal-demo.vercel.app) · [kitCreator](https://kitcreator-app.vercel.app/) · [Shishi](https://shishi-app.vercel.app/)
