# LevelVest · The Duolingo of the Investment World

**LevelVest** is a cozy, gamified financial literacy adventure built with React, Vite, TypeScript, Tailwind CSS, and Firebase. Explore a sunlit 2.5D European-style investment town, conquer bite-sized lessons across 10 chapters (`S1`–`S10`), compete with friends on the level leaderboard, and build real-world investing intuition with zero financial risk.

> 🌐 **Live Demo:** https://levelvest-plus-demo-yl.netlify.app

---

## ✨ Key Features

- **2.5D Immersive Learning Map**
  - Full-viewport sunlit isometric town maps that evolve as you progress from *S1 Market Starter Village* to *S10 Master Trials*.
  - Floating frosted-glass & warm parchment HUD with symmetric side quick actions (`信箱`, `詞彙`, `簽到`, `任務`, `AI`).
  - Sliding-window road slots (`1–6 關`) with chapter picker and difficulty mode switcher (`新手模式` / `實戰進階`).
- **Smart Spaced Repetition & Review**
  - **In-lesson retry**: Wrong answers automatically re-appear after one intervening question (tagged `錯題重練`, max 1 retry per question).
  - **Daily Review**: Randomly samples up to 6 completed questions the next day for `+20 XP` bonus review.
- **Soft-Cap Hearts & Social Economy**
  - Hearts auto-regenerate up to a **soft cap of 10** (every 30 minutes), with live `mm:ss` countdown in the Heart Refill modal.
  - Friend gifts & rewards can push hearts **above 10** with a golden overflow highlight.
- **Friends & Level Leaderboard (Firebase Firestore)**
  - Unique 6-character uppercase `friendCode` generation & one-click copy.
  - Send, accept, or reject friend requests.
  - **Level-only friend leaderboard** (top 3 Gold / Silver / Bronze badges) + daily **1 heart gift per friend**.
- **Community League & Coffee Pack Opening**
  - Warm hand-drawn European town podium stage with **24 Lineless Soft Plush** collectible avatars.
  - 5-cup coffee progress tracker & animated foil pack reveal with warm golden card framing.
- **Profile & Wardrobe**
  - Double-layer avatar frame with live SVG **EXP progress ring** and half-overlapping `Lv.X` badge.
  - Switchable avatar frames (`default`, `sakura`, `gold`, `mint`) and wardrobe preview tabs (`頭像外框`, `衣服`, `飾品`, `頭飾`).
- **Audio & Branded Splash Screen**
  - Chapter-mapped BGM & Web Audio SFX (`audioManager.ts`) with persistent local preferences.
  - Cobalt-blue branded splash screen featuring the red bull App Icon.

---

## 🛠️ Tech Stack

- **Frontend:** React 19, Vite, TypeScript, Tailwind CSS v4, Framer Motion (`motion/react`), Lucide Icons
- **Backend / Cloud Sync:** Firebase Authentication (Google Sign-In) & Cloud Firestore
- **Hosting / PWA:** Netlify, Vite PWA Plugin

---

## 🚀 Getting Started

```bash
cd levelvest-plus
npm install
npm run dev
```

### Environment Variables

Copy `levelvest-plus/.env.example` to `levelvest-plus/.env` and fill in your Firebase Web App credentials:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

### Build & Typecheck

```bash
npm run typecheck
npm run build
```

---

## ⚠️ Disclaimer

LevelVest is an **educational product** for learning investment concepts. All securities, prices, and scenarios used in lessons are fictional examples and do not constitute investment advice.
