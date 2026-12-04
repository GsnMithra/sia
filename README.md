<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Sia, by Sivera: an AI interviewer that handles the first round." src=".github/readme/hero-light.svg">
</picture>

Sia is [Sivera](https://www.linkedin.com/company/siveraio/)'s AI interviewer. A recruiter describes a role, Sia runs the first-round interview by voice, and the recruiter gets a scored write-up of how it went.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-it-works-dark.svg">
  <img alt="How Sia works: a recruiter describes a role and Gemini generates an interview flow, which they can edit; candidates are invited, join a voice call where Sia follows the flow, and get scored in a report." src=".github/readme/how-it-works-light.svg">
</picture>

1. **Describe:** in the dashboard, the recruiter adds the job description, the skills to test and the length of the interview.
2. **Generate:** `core/backend/src/llm_handler/flow_generator.py` asks Gemini for an interview flow: an introduction, a stage per skill with its share of the time, and a wrap-up.
3. **Edit:** the flow opens as a graph (React Flow) and can be changed before it goes out.
4. **Invite:** candidates get an email with a link to their round.
5. **Talk:** `core/backend/src/services/interview_flow.py` runs the interview with Pipecat and Pipecat Flows over a Daily call. Deepgram turns speech into text, an LLM (OpenAI, Gemini, Claude or Groq) replies, and Cartesia speaks.
6. **Report:** `analytics.py` reads the transcript with the candidate's resume and links, and scores the interview.

Sia can also run phone screens, scheduled from the platform.

## What's inside

| Folder | What it is |
| --- | --- |
| `core/backend/` | The interview bot: flow generation, the voice pipeline, phone screening, resume reading and analytics (Python, FastAPI, Pipecat). |
| `core/flowterview-backend/` | The platform API: organizations, users, candidates, interviews, rounds, invites, recordings and analytics (Python, FastAPI, Supabase). |
| `core/flowterview-app/` | The recruiter dashboard (Next.js 15). |
| `core/frontend/` | The candidate's interview page (Next.js 15, port 3001). |
| `landing/frontend/` | The Sivera landing page (React, Vite). |

## Run it

```bash
# Interview bot and platform API (each reads its settings from the environment, see src/core/config.py)
cd core/backend && uv sync && uv run main.py
cd core/flowterview-backend && uv sync && uv run main.py

# Recruiter dashboard and interview page
cd core/flowterview-app && npm install && npm run dev
cd core/frontend && npm install && npm run dev
```
