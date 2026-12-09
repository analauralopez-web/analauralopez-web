# Hi, I'm Ana Laura López 👋

Product builder based in Uruguay. I design products and lead their development end to end, working with AI coding agents as my implementation partners while I own the product, architecture and quality calls.

## What I'm building

### Planificana · [planificana.com](https://planificana.com)
*See the capacity. Make the call.*

Planificana is a workforce capacity-planning tool for teams that staff people across multiple projects — built for operations and resourcing leads who need a clear, real-time view of who's available, overbooked, or about to roll off an assignment. I own the product and technical architecture end to end (React/TypeScript + Supabase/Postgres), directing an AI coding agent as my implementation partner while making every design, security, and scope call myself.

- **Multi-tenant isolation as a first-class concern:** every cross-company data boundary is enforced in Postgres via Row-Level Security and audited `SECURITY DEFINER` functions, with a recurring audit process and CI checks built specifically to catch any new function that could bypass it.
- **AI features designed to stay factual, not just fluent:** the in-app assistant and AI-generated executive summaries run on a deterministic calculation layer for every number and ID, with the LLM restricted — via forced tool-use schemas — to drafting prose around data it's already been given, so it can't invent figures.
- **Real CI/testing discipline:** automated unit and end-to-end suites gate every change, alongside dependency-vulnerability scanning in CI — engineering guardrails I put in place for a tool meant to run in production, not just a demo.

**Tech:** React · TypeScript · Supabase (Postgres, RLS) · Vite · Anthropic Claude API · Cypress · Vitest · GitHub Actions

### Lo Tuyo · [lotuyo.com.uy](https://lotuyo.com.uy)
*Out of all the news, only yours.*

A free web app for Uruguay that checks 170+ sources every day — news outlets, government agencies and consulates — and shows each person only what affects them: paperwork deadlines, changes in their neighborhood, benefits and document expirations. I designed the product and led its development end to end, with AI-assisted development.

- **Privacy by design:** each person's profile lives only on their device and never reaches the server. The server sends the same feed to everyone and each device decides what to show. Usage metrics are optional, anonymous counters that can't be linked back to anyone.
- **AI with guardrails:** an LLM reads each item and tags who it's for (age, work, household, neighborhood, citizenship, topics). Deterministic rules then check and correct those tags, discarding past events and fixing scope mistakes, all covered by automated tests. When in doubt, an item goes to a topic, not to the personal feed.
- **Fully automated:** three runs a day fetch, filter and publish with no manual work, under a hard daily AI budget. Push notifications go out only when there's something new for that person or a document is about to expire.

**Tech:** Python · FastAPI · PostgreSQL · PWA (vanilla JavaScript) · Web Push · Claude API · Render

### Bluffo · [bluffo.onrender.com](https://bluffo.onrender.com)
*An original bluffing card game for the whole family, inspired by Uruguayan truco: printed deck and online multiplayer.*

Bluffo brings the tension of truco to players who have never played it: you bluff, raise what the hand is worth, and decide whether to accept or fold, with simpler rules and its own 44-card deck. I designed the game and led its development end to end, from the rules and the printed deck to a web app that runs in any browser with no download. I built the app with AI-assisted development.

- **Game and product design:** Designed the rules, the deck (identical in print and in the app) and a bilingual English/Spanish experience with an interactive tutorial. Kept it family-friendly on purpose: games are played for points only, with no gambling language.
- **Real-time multiplayer:** 1 vs 1 and 2 vs 2 against bots, with friends by link, or through quick match. An authoritative server deals and validates every move, so each player only sees their own cards. When someone disconnects, a bot takes their seat, so no game is lost.
- **Architecture decisions:** A pure, dependency-free rules engine is shared by the server, the bot, the tutorial and the tests. A single codebase serves both the web and a game-portal build, with a compatibility number so that different versions never share a table.

**Tech:** TypeScript · React · Vite · Node.js · Colyseus · Web Audio API · Python · Render

## Contact
📧 [analaura.lopez@gmail.com](mailto:analaura.lopez@gmail.com)
