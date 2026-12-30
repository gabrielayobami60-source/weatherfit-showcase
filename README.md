# WeatherFit

**Stop checking the weather and then staring at your wardrobe.** WeatherFit looks at the real forecast where you are and picks an outfit from *your own* closet, then learns from whether it got it right.

**Try it:** https://weatherfit-app-theta.vercel.app

<p>
  <img src="home.jpg" alt="WeatherFit home screen: today's weather and the outfit picked for it" width="260">
  <img src="onboarding.gif" alt="WeatherFit onboarding walkthrough" width="260">
</p>

> The source code is private. This page explains what I built and the product decisions behind it.

## The problem

Weather apps tell you it's 9°C and drizzly. They don't tell you *which of your coats* to wear, or that you run cold and should add a layer. The decision is left to you every morning.

## What it does

- **Today's outfit** from live weather and your location, chosen from the clothes you've added
- **Your closet**: items by category, warmth and formality, with schedules (work days, weekends)
- **Explains itself**: every pick comes with a short "why" tied to the actual temperature and occasion
- **Style chat**: ask about your outfit; answers only use items you actually own
- **Trips**: packing lists and a day-by-day plan built from the destination's forecast
- **Feedback loop**: "got it right / off today" is saved and shapes future picks

## How it works

| Part | Choice | Why |
|---|---|---|
| Weather | Open-Meteo + browser location | Accurate, free, no API key to leak |
| Accounts and data | Supabase (Postgres, auth, row-level security) | Each user can only ever read their own closet |
| Recommendations | A scoring engine (warmth vs weather, formality vs occasion, colour clash) plus an AI layer in a server function | The rules make it reliable; the AI makes the explanation human |
| AI stylist | Server-side function with a model call | Keys stay on the server, and the prompt forbids inventing clothes you don't own |
| App | React + TypeScript + Vite, deployed on Vercel | Fast to ship and update |

## Product decisions

- **Useful before you've done any work.** Until you've added five items, it gives category-level advice ("a waterproof and a mid layer") instead of an empty screen.
- **Grounded AI.** The assistant can only recommend what's in your closet; if nothing fits, it says so and suggests what to add.
- **Cut what a web app can't do well.** Face ID sign-in and a fake lock-screen alert from the prototype were dropped rather than faked.
- **Personal, not generic.** Onboarding asks if you run cold or warm, because two people don't dress the same for 9°C.

## What's next

Photo upload for closet items, push notifications for the morning pick, and measuring whether people keep using it after week one (retention is the real test of whether it's useful).

---

Built by [Gabriel Adewunmi](https://gabrieladewunmi.com), product manager.
