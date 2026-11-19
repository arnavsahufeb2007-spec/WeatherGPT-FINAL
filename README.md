<p align="center">
  <img src="public/logo-full.svg" alt="WeatherGPT logo" width="360" />
</p>

<h1 align="center">WeatherGPT</h1>

<p align="center"><strong>Conversational Weather Intelligence, grounded in weather-provider data.</strong></p>

<p align="center">
  Ask about the weather, explore forecasts, compare cities, assess outdoor plans, and understand weather conditions along a journey — using a multilingual, voice-enabled interface.
</p>

<p align="center">
  <a href="#getting-started">Getting Started</a> •
  <a href="#features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#api-overview">API</a>
</p>

> **Project status:** This is a working application codebase and portfolio/academic project, not a certified weather-warning or navigation service. Live integrations require internet access and, where applicable, valid provider credentials. This README documents the code currently present on the `main` branch; it is not a guarantee that every provider is available at runtime.

## Overview

WeatherGPT combines meteorological data with a conversational interface for practical decisions. Instead of asking an AI model to invent weather conditions, the server retrieves data from a weather provider, computes deterministic risk and suitability indicators, and gives the language model a structured weather context. Responses pass through grounding checks, with a deterministic fallback when AI generation is unavailable.

The application includes a React dashboard and an Express/TypeScript server, with optional authentication, persistent history, speech services, and a Gemini Live WebSocket bridge.

## Features

| Area | What the repository implements |
| --- | --- |
| **Current weather** | Location-based conditions, temperature, apparent temperature, wind, humidity, precipitation, and other available metrics |
| **Forecasts** | Hourly conditions and multi-day forecasts, including charts and forecast cards |
| **Conversational assistant** | Natural-language weather queries, context-aware explanations, numerical grounding checks, and fallback responses |
| **City comparison** | Side-by-side weather comparison of multiple locations, including forecast metrics and weather-based recommendations |
| **Travel planning** | Road-route weather analysis using OSRM checkpoints, with a geodesic-route fallback if routing fails |
| **Outdoor activities** | Weather-informed suitability and advisory logic for activities |
| **Multilingual interface** | Indian and international language selections, including Hinglish; speech availability varies by provider and browser |
| **Voice** | Browser speech recognition/synthesis; optional Sarvam, ElevenLabs, Bhashini, and Gemini Live integrations |
| **Accounts and history** | Guest usage, authentication paths, saved locations, preferences, and conversation history integrations |
| **Weather advisories** | Derived rain, wind, UV, visibility, temperature, and thunderstorm advisories; optional browser notifications |
| **Data transparency** | Weather-source labels, retrieval timestamps, stale-cache indicators, and unavailable-metric notices where provided |

### Grounded weather answers

The intended data flow is **provider observations/forecasts → normalization and deterministic analysis → context for AI → validation → user response**.

- Weather-provider values are the reference for numerical conditions; the LLM is used for explanation, not to create new measurements.
- Server-side grounding validation checks output consistency and has deterministic fallback handling.
- Open-Meteo is the primary weather provider. MET Norway is an independent forecast fallback, and cached results may be served when providers fail.
- The interface distinguishes source/freshness and may show metrics as unavailable when fallback coverage is limited.

**Important:** Grounding reduces hallucination risk; it cannot guarantee that external forecasts, geocoding, model output, or recommendations are always correct.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 6, Tailwind CSS 4 |
| UI and visualization | Recharts, Motion, Lucide React |
| Backend | Node.js, Express 4, TypeScript, WebSocket (`ws`) |
| AI | Google GenAI SDK / Gemini integration with deterministic fallbacks |
| Meteorology | Open-Meteo, MET Norway fallback |
| Locations and routes | Open-Meteo Geocoding, Open Source Routing Machine (OSRM) |
| Speech | Web Speech API; optional Sarvam, ElevenLabs, Bhashini, and Gemini Live |
| Persistence and auth | Supabase, Firebase, and local guest settings |

## Architecture

```mermaid
flowchart TD
    User["Browser: React + Vite"]
    API["Express + TypeScript API"]
    Weather["Open-Meteo / MET Norway fallback"]
    Geo["Open-Meteo Geocoding"]
    Route["OSRM / geodesic fallback"]
    Engine["Deterministic weather and risk analysis"]
    Ground["Grounding validator + fallback"]
    Gemini["Gemini explanation service"]
    Voice["Browser speech / optional speech providers"]
    Live["Gemini Live WebSocket bridge"]
    Auth["Supabase / Firebase (configured features)"]

    User -->|"HTTP /api/*"| API
    API --> Weather
    API --> Geo
    API --> Route
    Weather --> Engine
    Route --> Engine
    Engine --> Ground
    Ground <--> Gemini
    API --> Ground
    API -->|"Grounded response"| User
    User <--> Voice
    User <-->|"/live"| Live
    User <--> Auth
```

### Repository structure

```text
WeatherGPT-FINAL/
├── src/
│   ├── components/          # Dashboard, forecasts, chat, voice, travel, and comparison
│   ├── context/             # UI language context
│   ├── services/            # API client, auth, persistence, notifications, voice
│   ├── translations/        # Language resources
│   ├── App.tsx
│   └── languages.ts
├── server/
│   ├── providers/           # Weather, geocoding, routing, speech integrations
│   ├── services/            # Analysis, AI, grounding, fallback responses
│   └── serverApp.ts         # HTTP routes, input handling, rate limits
├── server.ts                # Express/Vite startup and Gemini Live WebSocket
├── supabase/schema.sql      # Database schema with row-level security policies
├── public/                  # Logos and assets
├── test/                    # Automated tests
├── package.json
└── vite.config.ts
```

## Getting started

### Prerequisites

- Node.js **22 or newer recommended**, and npm.
- Internet access for external weather and routing APIs.
- API keys/accounts only for the integrations you choose to enable.
- A modern browser. Microphone access, speech synthesis, and notifications depend on browser support and permissions.

### 1. Clone and install

```bash
git clone https://github.com/arnavsahufeb2007-spec/WeatherGPT-FINAL.git
cd WeatherGPT-FINAL
npm ci
```

### 2. Create local configuration

Create a file named `.env.local` in the repository root. The repository currently does **not** contain a prebuilt `.env.example` file, so create `.env.local` yourself.

For example, start with the following placeholders and fill in only the services you intend to use:

```dotenv
# Server-side Gemini integration (optional, required for Gemini-powered chat/live features)
GEMINI_API_KEY=
# GEMINI_MODEL=

# Optional Supabase browser client configuration
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=

# Optional server-side speech integrations
SARVAM_API_KEY=
ELEVENLABS_API_KEY=

# Optional OAuth origin configuration
APP_ORIGIN=http://localhost:3000
VITE_APP_URL=http://localhost:3000
```

Leaving an optional API key blank means its corresponding provider-dependent functionality may be unavailable. Weather data can be retrieved from the public weather API without a Gemini key.

**Server environment note:** The current `server.ts` does not explicitly import `dotenv/config`. Vite handles `VITE_*` client variables, but you must ensure **server-only** variables are loaded into the Node process for Gemini and server speech features.

### 3. Run locally

**Recommended when using `.env.local` with Node.js 22+:**

```bash
node --env-file=.env.local --import tsx server.ts
```

Alternatively, on **Windows PowerShell**, keep the existing package script and preload the environment:

```powershell
$env:NODE_OPTIONS = "--env-file=.env.local"
npm run dev
```

The project's standard development script is `npm run dev` (`tsx server.ts`). The server currently listens on **port 3000**, as defined in `server.ts`.

Open:

- **Application:** http://localhost:3000
- **Server health:** http://localhost:3000/health
- **API health:** http://localhost:3000/api/health

> Running `npm run dev` alone without loading server variables may start the dashboard, but server-side Gemini/Sarvam/ElevenLabs features can report that their keys are missing.

### 4. Optional persistence and sign-in

**Supabase**

1. Create your Supabase project and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
2. Run the SQL in [`supabase/schema.sql`](supabase/schema.sql) in your project's SQL editor.
3. Configure authentication providers and the appropriate redirect/allowed URLs if using OAuth.
4. Review row-level security (RLS) policies and permissions for your own deployment.

**Firebase**

This repository also contains `firebase-applet-config.json` and Firebase auth/Firestore integrations. To use your own Firebase project, supply its appropriate browser configuration, configure Google sign-in and authorized domains, and review [`firestore.rules`](firestore.rules). Firebase browser config is not a substitute for secret server credentials.

A Supabase anon/publishable key is designed for client use with correctly configured RLS; **never** put Supabase service-role keys, private keys, Gemini keys, or speech-provider secrets in `VITE_*` variables or commit them.

### 5. Build and test

```bash
npm run lint
npm run test
npm run build
```

The package scripts perform TypeScript checking, run the test suites, and build the Vite frontend plus the Node server respectively. Actual test and live-provider results depend on your environment.

To start the built server after a successful build:

```bash
node --env-file=.env.local dist/server.cjs
```

The repository's `npm start` script runs `node dist/server.cjs` and assumes the necessary server environment variables are already available.

## Configuration

| Variable | Used for | Required? |
| --- | --- | --- |
| `GEMINI_API_KEY` | Server-side Gemini responses, transcription, and Live bridge | For Gemini features |
| `GEMINI_MODEL` | Override the server's default text model | Optional |
| `VITE_SUPABASE_URL` | Supabase client URL | For Supabase |
| `VITE_SUPABASE_ANON_KEY` | Supabase client anon/publishable key | For Supabase |
| `SARVAM_API_KEY` | Sarvam text-to-speech | For Sarvam |
| `ELEVENLABS_API_KEY` | ElevenLabs speech-to-text/text-to-speech | For ElevenLabs |
| `BHASHINI_ENABLED`, `BHASHINI_USER_ID`, `BHASHINI_API_KEY` | Optional Bhashini integration | For Bhashini |
| `APP_ORIGIN` | Explicit allowed origin for the OAuth callback | Optional; recommended with OAuth |
| `VITE_APP_URL` / `APP_URL` | Frontend/app URL settings used by relevant flows | Deployment dependent |
| `MET_NORWAY_USER_AGENT` | User-Agent for fallback weather requests | Optional |
| `AI_RATE_LIMIT_MAX`, `TTS_RATE_LIMIT_MAX`, `STT_RATE_LIMIT_MAX` | Server request limits | Optional |
| `TRUST_PROXY` | Express trusted-proxy configuration | If deploying behind a proxy |

Other optional voice settings include `ELEVENLABS_STT_MODEL`, `ELEVENLABS_TTS_MODEL`, `ELEVENLABS_VOICE_ID`, `SARVAM_TTS_MODEL`, and `SARVAM_TTS_ENDPOINT`. Use actual provider-supported values and check costs/quotas before enabling paid APIs.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Server status and provider configuration summary |
| `GET` | `/api/languages` | Supported app languages |
| `GET` | `/api/location/search` | Location search and geocoding |
| `GET` | `/api/weather/current` | Current weather and derived analysis |
| `GET` | `/api/weather/hourly` | Hourly forecast |
| `GET` | `/api/weather/daily` | Daily forecast |
| `GET` | `/api/alerts` | Weather advisories |
| `POST` | `/api/weather/query` | Conversational weather response |
| `POST` | `/api/activity/analyze` | Outdoor activity suitability |
| `POST` | `/api/comparison/analyze` | Location comparison |
| `POST` | `/api/travel/analyze` | Route weather assessment |
| `GET` | `/api/voice/status` | Voice provider availability |
| `POST` | `/api/voice/transcribe` | Speech recognition integration |
| `POST` | `/api/voice/tts` | Unified speech synthesis route |
| `POST` | `/api/weather/localize` | Weather response localization |
| `WS` | `/live` | Gemini Live audio/text WebSocket bridge |

Example health check:

```bash
curl http://localhost:3000/health
```

Request bodies and query parameters are defined in [`server/serverApp.ts`](server/serverApp.ts) and [`src/services/api.ts`](src/services/api.ts).

## Reliability, privacy, and limitations

- **Forecasts are not direct ground truth:** Weather forecasts can be wrong or delayed. Displayed metrics depend on available provider fields and freshness.
- **Fallback data is limited:** MET Norway fallback and cached observations may omit some metrics; an absent value should not be interpreted as zero.
- **Travel is weather-only:** Route weather analysis is **not** live traffic, road-closure, flooding, flight-status, or emergency navigation data. OSRM failure can trigger a simplified geodesic-route estimate.
- **Voice is conditional:** Browser microphone/speech support varies. Sarvam, ElevenLabs, Bhashini, and Gemini Live need provider support, configuration, and possibly paid quotas. Model IDs in source code must be supported by the chosen provider/account.
- **Credentials must stay private:** Keep server API keys out of the browser bundle, commits, screenshots, and issue reports. `.env.local` is ignored by `.gitignore`.
- **Authentication and access:** Configure OAuth domains/redirect URLs and review Supabase RLS and Firebase rules before using real user data.
- **Security controls are not a certification:** The code includes some size limits, rate limits, response headers, and grounding checks, but production deployment still needs appropriate HTTPS, observability, abuse protection, access review, and security testing.
- **Notifications are not official emergency alerts:** Browser notifications require permission and do not replace official meteorological or civil authorities.
- **Port:** The current entry point uses a fixed port `3000`; it is not driven by a `PORT` environment variable.

## Possible next improvements

- Provide a checked `.env.example` and streamline server-side environment loading.
- Add automated CI for lint, tests, and production builds.
- Add verified deployment documentation and separate development/production configuration.
- Publish annotated screenshots or a short demo of the current UI.
- Continue improving live provider integration tests, accessibility, and error reporting.

## Author

Developed by [Arnav Sahu](https://github.com/arnavsahufeb2007-spec) as a weather intelligence and conversational AI project.

Repository: [`arnavsahufeb2007-spec/WeatherGPT-FINAL`](https://github.com/arnavsahufeb2007-spec/WeatherGPT-FINAL)

## License

No `LICENSE` file is currently included in this repository. Public visibility alone does not grant an open-source license. Contact the repository owner about reuse, redistribution, or licensing permissions.
