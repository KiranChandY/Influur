# Influur · AI Campaign Generator (concept)

**What if launching an influencer campaign felt like sending one message?** This concept turns the brief, the platform choice and the creator match into a single prompt and a single result screen.

**[Open the live demo →](https://v0-react-influur.vercel.app)**  ·  Next.js · React · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · GSAP

> Independent design-engineering concept inspired by Influur. Not an official Influur product. Iteration 2 lives in **[Influur Pulse](https://github.com/KiranChandY/Influur-Pulse)**.

---

## The problem

Setting up an influencer campaign usually means long forms: objectives, audiences, platforms, budgets, creator filters. Brands often know what they want in one sentence ("a playful summer launch for Gen Z on TikTok"), but the tools make them translate that sentence into a dozen fields.

## The idea

Let the sentence be the interface. You describe the vibe, target or mission in plain language, tap one platform chip, and get back a campaign concept with a matched creator.

## Design decisions

**One input, one decision, one result.** The landing screen has exactly one primary action. Everything an AI can infer stays out of the form. The only thing you choose explicitly is the platform, because it changes the whole creative.

**Chips instead of a dropdown.** Instagram, TikTok and YouTube are visible at once as chips with brand icons. It's one tap, and you can see the options without opening anything.

**Energy from imagery and motion, not from UI.** An animated grid of creator imagery (GSAP) sets the tone behind a calm, minimal input. The controls stay quiet so the prompt is clearly the thing to do.

**Make the wait feel intentional.** Submitting shows a clear generating state before the result appears, so the jump to a new screen feels like the AI did work, not like a page reload.

**Reveal the result in order.** The result page uses scroll-driven motion to reveal the matched creator first, then the campaign visuals and video. You read it as a story rather than a dashboard.

## Scope

This is a **front-end prototype**. The AI step is simulated with a timed generating state, and the campaign result uses placeholder content. The goal was to design and build the interaction model, not the model behind it. Wiring it to an LLM with structured output is the natural next step.

## Built with

| Area | Tools |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui (Radix primitives) |
| Motion | Framer Motion, GSAP |
| Prototyping | v0, deployed on Vercel |

## Structure

```
app/
  page.tsx              # prompt + platform selection
  result/page.tsx       # generated campaign view
components/
  animated-ai-chat.tsx  # AI prompt input, command suggestions, generating state
  GridMotion.tsx        # animated creator grid background
  StarBorder.tsx        # animated border accent
  menu-bar.tsx          # top navigation
  card/                 # result cards and grid
```

## Run locally

```bash
pnpm install
pnpm dev
# open http://localhost:3000
```

## What I learned → what changed in v2

Looking back at the v1 flow, one gap stood out: a brand sees a creative it likes but still can't tell **whether it's worth the money**. [Influur Pulse](https://github.com/KiranChandY/Influur-Pulse) adds audience targeting and expected reach, engagement and budget right next to the creative.

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer · [Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
