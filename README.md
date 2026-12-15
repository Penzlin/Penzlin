# Mark Penzlin

Information Systems graduate passionate about AI Agents, Data, Automation and Tech. I like building systems that do real work end to end: from the data pipeline to the LLM agent to the app people use. Previously worked for Red Bull, Scalable Capital, VC and visiting student at UC Berkeley in fall 2025.

## Current project

**ImmoMark** · *in development, since 04/2026*

An AI rental agent for the German housing market. It searches like a real estate agent, contacts landlords on the user's behalf and reports back in a chat.

- **Listing pipeline:** ingests real estate websites every two minutes, normalizes and geocodes listings (PostgreSQL/PostGIS) and finds the same flat across portals via MinHash text similarity and perceptual image hashing
- **LLM agent:** contacts landlords only after the user approves a listing, turns their replies into structured data, schedules viewings and answers status questions
- **Guardrails:** rule-based fraud checks, an isolated reader model without tools, a policy check on outgoing data and rate limits; models are chosen against a golden-case eval set
- **iOS app (React Native/Expo):** guided onboarding interview, in-app chat with the agent and push updates
- **Infrastructure:** Docker Compose on a VPS, Caddy for HTTPS

The repository is private. Happy to give a code walkthrough or demo on request.

## Other projects

**TrumpTradeAnalyzer** · *03/2026 – 04/2026, no longer pursued*

ML pipeline that screened Trump's Truth Social posts in real time, classified their sentiment (trained on ~10K posts), predicted market impact, recommended the instruments most likely to move and placed trades via a broker API.

The thesis held up: four months later, in 08/2026, Trump Media launched Truth API, a paid feed that sells trading firms faster access to Trump's Truth Social posts for up to $100K a month.

## Side projects

**MarkLer** · *04/2026 – 05/2026* · first prototype of ImmoMark

Web app (Next.js, Prisma) that pulls real estate listings via Apify, matches them to the user's criteria and lets an LLM agent write tailored applications, handle landlord replies and escalate sensitive questions to the user.

**futurepace** · *04/2026*

Self-hosted running dashboard for a Raspberry Pi: syncs runs from Strava every 15 minutes (FastAPI) and visualizes pace, heart-rate zones and routes with custom D3 charts and a 3D route terrain in Three.js.

## Tech

- **Languages:** Python (pandas, NumPy, scikit-learn), SQL, TypeScript
- **Data engineering:** Snowflake, dbt, Dagster, PostgreSQL/PostGIS
- **AI:** LLM agents, Claude API, evals, MCP, tools, Guardrails
- **Apps & infrastructure:** React Native/Expo, Next.js, FastAPI, D3.js, Docker, Raspberry Pi, Git

## Contact

mark.bewerbungen@gmail.com
