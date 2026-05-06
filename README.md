# Energy-Efficient CPU Scheduling System

Interactive CPU scheduling simulation built with Next.js 14 App Router, Zustand, Tailwind CSS, and Recharts. The interface uses a dark industrial terminal aesthetic and models DVFS, thermal-aware scheduling, process migration, and an always-on Round Robin baseline.

## Stack

- Next.js 14 App Router
- TypeScript
- Tailwind CSS
- Zustand
- Recharts

## Local Setup

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Production Build

```bash
npm run build
npm run start
```

## Deploy To Vercel

1. Push the project to a Git repository.
2. Import the repository into Vercel.
3. Keep the default Next.js framework detection.
4. Deploy. No environment variables are required.

## Project Structure

- `app/page.tsx` main dashboard entry
- `app/layout.tsx` root layout and font setup
- `lib/types.ts` shared TypeScript interfaces
- `lib/scheduler.ts` scheduling policies, DVFS helpers, thermal utilities
- `lib/simulation.ts` tick engine, process spawning, state transitions
- `store/simulationStore.ts` Zustand store for the live simulation
- `components/*` dashboard panels

## Simulation Notes

- Tick interval: `800ms`
- Process arrivals: every `3-5` ticks
- Adaptive DVFS policy:
  - below 30% utilization -> `1.2GHz`
  - 30-70% utilization -> `2.4GHz`
  - above 70% utilization -> `3.6GHz`
- Thermal throttle threshold: `85°C`
- Energy model: `P = C × V² × f`
