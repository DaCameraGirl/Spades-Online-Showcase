<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1f3a,100:145a32&height=200&section=header&text=%E2%99%A0%EF%B8%8F%20Spades%20Online&fontSize=50&fontColor=f5d998&animation=fadeIn&fontAlignY=35&desc=Pull%20up%20a%20chair%2C%20anywhere%20in%20the%20world&descAlignY=58&descSize=18&descColor=f5d998" width="100%" alt="Spades Online banner" />
</p>

<p align="center">
  <a href="https://spades-online.onrender.com"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_PLAY_LIVE-spades--online.onrender.com-145a32?style=for-the-badge&logo=vercel&logoColor=f5d998" alt="Play live" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-public%20showcase-145a32?style=flat-square&labelColor=0b1f3a&color=145a32" alt="Public showcase" />
  <img src="https://img.shields.io/badge/deploy-Render-0b1f3a?style=flat-square&logo=render&logoColor=f5d998" alt="Render" />
  <img src="https://img.shields.io/badge/realtime-Socket.IO-0b1f3a?style=flat-square&logo=socketdotio&logoColor=f5d998" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/server-Node.js%20%2F%20Express-0b1f3a?style=flat-square&logo=node.js&logoColor=f5d998" alt="Node.js / Express" />
</p>

<p align="center">
  <img src="assets/hero.png" width="100%" alt="A live hand at the table, all aces, kings, and queens, on a 2s wild table" />
</p>

Spades Online is a Pogo style Spades lobby built for playing with real people, not just bots. Open a link, pick a table, and you're seated with players joining from anywhere in the world.

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
  A["🚪 Pick a room"] --> B["🪑 Pick a table"]
  B --> C["🃏 Take a seat or watch"]
  C --> D["🎲 Play the hand"]
  D --> E["🏆 First to the stake wins"]

  style A fill:#0b1f3a,stroke:#f5d998,color:#f5d998
  style B fill:#0b1f3a,stroke:#f5d998,color:#f5d998
  style C fill:#0b1f3a,stroke:#f5d998,color:#f5d998
  style D fill:#0b1f3a,stroke:#33a06f,color:#f5d998
  style E fill:#0b1f3a,stroke:#33a06f,color:#f5d998
```

## 🏛️ The lobby

- 🚪 Three rooms, Beginner, Advance, and Expert, each holding 25 live numbered tables
- 💬 Room chat and table chat, synced live for everyone browsing that room
- 👀 Click a filled seat to spectate that specific player, hosts can boot a spectator any time
- 🔒 Lock a table off the public grid and share the code with your own group instead
- 🔴 Table cards update the moment anyone sits, leaves, or starts a hand

## 🃏 At the table

- 🎖️ Real accounts with a rating that tracks your skill across matches, not a cosmetic number
- 🗳️ Vote kick for a stuck or disruptive player
- ⏱️ Optional host set turn timer, an away player's seat plays itself until they're back
- ⚙️ Host controlled table settings, stake, nil rules, low club lead, and more, all live server state
- 🔁 Reconnect within a grace period and keep your seat, hand, and score

## 🎴 The game

- ♠️ Standard ace high Spades by default
- 🃎 An optional "2s wild" house rule the host can flip on, all four deuces jump to the top of their suit
- 🏆 A real match end, first team to cross the table's stake wins instead of dealing forever
- 🎬 Dealing and trick throw animation, table sound, dealer callouts
- ⏮️ A "Last Trick" button to review the hand that just happened

## Project status and scope

This public repository is a showcase, not the application source. The game
source is maintained separately and is private; setup, build, and self-hosting
instructions are therefore not available here. The feature list and technology
badges above describe the published project, but could not be independently
verified against its source during this documentation review.

The live link returned HTTP 200 on 2026-11-30 and served a page titled
“RetroArcade Spades.” Gameplay, multiplayer behavior, and the production
deployment were not tested. The existing `assets/hero.png` image shows one
in-progress table state; it does not demonstrate every listed feature.

## License

No `LICENSE` file is included in this showcase repository, so no license grant
is documented here. Do not assume permission to reuse the game or its assets.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1f3a,100:145a32&height=110&section=footer" width="100%" alt="" />
</p>

<p align="center">
  Source is private. This is a public showcase of the game.<br>
  Built by <b>Angela Hudson</b> · <a href="https://github.com/DaCameraGirl">DaCameraGirl</a>
</p>
