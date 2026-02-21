# Moderatos - AI Call Moderator

AI-powered call moderator that runs alongside group conversations. Analyzes conversation dynamics in real-time and surfaces patterns humans typically avoid — ego dominance, conflict avoidance, silent participants, groupthink.

## Overview

Build a real-time meeting analysis application that:
1. Captures audio from microphone and system audio (tab capture)
2. Streams audio to Deepgram for live transcription with speaker diarization
3. Periodically analyzes the transcript using Claude (via AWS Bedrock) for group dynamics
4. Displays results on a real-time dashboard

## Technical Requirements

### Stack
- **Framework**: Next.js (App Router) + TypeScript
- **Server**: Custom Node.js server (server.ts) wrapping Next.js — needed for future WebSocket support
- **UI**: shadcn/ui + Tailwind CSS
- **Transcription**: Deepgram (client-side WebSocket, multichannel stereo)
- **AI Analysis**: Anthropic Claude (via AWS Bedrock SDK)
- **Auth**: Clerk
- **Database**: PostgreSQL via Drizzle ORM (use Neon for serverless)

### Architecture
```
Browser (Landing / Dashboard)
  ↓ Deepgram WebSocket (client-side, stereo)
  ↓ multichannel=true, channels=2
Minimal Node Server (server.ts)
  ├── Next.js App (API routes, pages)
  ├── PostgreSQL (Drizzle ORM)
  └── Anthropic Claude (via Bedrock SDK)
```

### Audio Pipeline
- Multichannel stereo: Mic audio on channel 0 (left), tab/system audio on channel 1 (right)
- Client-side Deepgram: Browser connects directly to Deepgram WebSocket
- Energy-based VAD (Voice Activity Detection): RMS speech detection with debounce, pauses streaming during silence to reduce costs
- No server-side audio processing — audio never passes through the Node server

### Pages
- `/` — Landing page (public, redirects to /app if authenticated)
- `/app` — Main dashboard (authenticated) with session management and real-time moderation
- `/sign-in`, `/sign-up` — Clerk auth pages

### API Routes
- `POST /api/analyze` — Trigger AI dynamics analysis on current transcript
- `GET/POST /api/sessions` — List/create moderation sessions
- `PATCH/DELETE /api/sessions/[id]` — Update/delete session
- `GET /api/deepgram-key` — Issue temporary Deepgram API key for client-side connection
- `GET/PATCH /api/profile` — User profile and plan info

### Database Schema
- `profiles` table: userId, email, plan (free/pro), usage tracking
- `sessions` table: id, userId, title, goal, participants, audioSource, meetingType, status, transcript (JSONB), analyses (JSONB)

### Analysis Engine
Every ~60 seconds, send the transcript to Claude for analysis. Output schema:
- `insights[]` — Observations with category (turn_taking, decision_health, psychological_safety, goal_progress, group_dynamics, energy, information_flow), observation, interpretation, valence, significance
- `meeting_health` — Score (on_track/needs_attention/at_risk), goal progress, phase, momentum
- `suggestions[]` — Actionable suggestions with rationale
- `speaker_stats` — Per-speaker talk time, turn count, energy, role

### Meeting Types
Support configurable meeting types that calibrate analysis: general, brainstorm, decision, status_update, retrospective, expert_briefing, one_on_one, crisis.

## Definition of Done

1. App builds successfully (`npm run build` exits with code 0)
2. Custom Node.js server (server.ts) starts and serves the Next.js app
3. Landing page renders at `/` with product description
4. Dashboard page renders at `/app` (requires authentication)
5. Audio capture UI allows selecting microphone or system audio
6. Client-side Deepgram WebSocket integration for real-time transcription
7. Real-time transcript display with speaker labels/diarization
8. AI analysis pipeline triggers periodically and displays results on dashboard
