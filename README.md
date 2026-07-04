# Safarnama 🧭

**"Har safar, ek kahaani"** — every journey, a story. Safarnama is a GenAI-powered platform 
that helps travelers discover destinations and connect with local culture through personalized, 
narrated itineraries — not just a list of attractions.

Built for **PromptWars: Destination Discovery & Cultural Experiences (Build with AI) on 
Hack2skill**.

## The problem it solves

Most travel-discovery tools return generic top-10 lists. Safarnama asks who you are (passport, 
travel style, interests) and what you're looking for (a destination in mind or a visa-free 
surprise pick, timing, cultural depth), then generates a day-by-day itinerary woven with 
immersive storytelling, hidden gems, heritage context, and real local events — grounded in real 
place data, not invented facts.

## Features

- **Public exploration** — browse the Explore page, curated Safarnama stories, and category 
  paths without an account
- **Sequential, conversational signup** (6 steps) — name, email, passport country, DOB, 
  traveller type, confirmation — with progress saved if you leave mid-way
- **"Plan on your own" branching wizard** (4 steps) — destination-first or a visa-free-filtered 
  surprise pick, timing, layered interest selection ("What moves you?") with contextual 
  sub-questions, and budget/style
- **Grounded generation** — real destination/attraction/event data is fetched first; the AI's 
  job is storytelling and sequencing on top of that real data, not inventing places or events
- **"Read the Safarnama"** — an immersive long-form Story Mode reader for each day/destination
- **Honest disclaimers** — visa-free suggestions and cultural notes are clearly labeled as 
  guidance to verify independently, repeated everywhere they appear
- **Guest-friendly** — non-signed-up users can complete the full planning wizard and see the 
  generated itinerary before committing to an account
- **Age-aware filtering** — nightlife/adult event suggestions are quietly filtered for 
  under-18 accounts
- **Installable PWA**, mobile-first, responsive down to 320px

## Design system

Safarnama uses a Material 3-style semantic color token system (see `DESIGN.md` for the full 
spec) rather than a fixed palette — surface/on-surface, primary/primary-container, and inverse-* 
roles. Notably, **"Story Mode" (the immersive reading view) is not a separate dark theme** — it 
reuses this same token set's `inverse-surface` / `inverse-on-surface` / `inverse-primary` roles 
directly, so the whole product runs on one coherent theme rather than a toggled light/dark 
system.

- **Typography**: Archivo Narrow (display/headlines), Sora (body/labels/UI)
- **Shape**: pill-shaped controls (buttons, chips, nav, progress dots), rounded-lg/xl content 
  cards
- **Category colors** (fixed, used consistently): Heritage = Sage Green, Food = Mustard Yellow, 
  Hidden Gems = Dusty Blue, Local Events = Soft Lavender, Nature = Muted Teal
- **Layout**: 12-column desktop / 4-column mobile fluid grid, base-8 spacing rhythm, generous 
  120px+ section gaps, occasional "broken grid" image bleed on storytelling pages

## Tech stack

- React (Vite) + TypeScript
- Tailwind CSS + shadcn/ui, theme tokens defined per `DESIGN.md`
- Serverless/edge function proxy for LLM, Places/geocoding, and events API calls
- [Your LLM provider] for itinerary sequencing and narrative generation
- [Places/geocoding API] for real destination/attraction grounding
- [Events API or curated source] for local events data

## Architecture
