# Whyb — Product Brief (v2)

> **One-liner:** Scan the QR on your table, land in a live room of everyone else in the venue *right now*, and connect three ways — chat solo-to-solo, request to join a group, or merge your table with another — all gated by a playful **vibe-check**, all gone the moment you leave.

*(Product name: **Whyb** — a stylized spelling of "vibe." Original name "Heat it Up" is retired. This v2 reflects the founder's decision to ship all three connection modes, a Supabase backend, and a playful-first design.)*

---

## 1. Executive Summary (TL;DR)

**Whyb turns a physical venue into a live, playful social room.** You walk into a pub, scan the QR on your table, confirm you're 18+, and land — with no app install — in a web room showing everyone else in that venue *right now*. From there you choose your own path:

| # | Mode | Who it's for |
|---|---|---|
| **①** | **Solo ↔ Solo** — chat 1:1 with another individual | The person who came alone |
| **②** | **Solo → Table** — request to join a group's table by clearing a vibe-check | The person who came alone but wants *into a group* |
| **③** | **Table ↔ Table** — create your table, then challenge / vibe-match another table and merge | The gang that came together |

Everything is **consent-gated** (nobody can be contacted without approval), **verified-but-anonymous** (real phone behind a fake handle), **playful** (games and challenges *are* the ice-breaker), and **ephemeral** (you leave the venue → it all deletes).

- **Real problem solved:** the gap between being physically near interesting people and actually connecting with them — solo *or* in a group.
- **Differentiator:** **you earn your way in.** The vibe-check / challenge is the consent mechanism *and* the fun — nobody else does this.
- **Business model:** B2B2C — venues pay, users are free.
- **Tech:** React PWA (web-first, no install) on **Supabase** (DB + Auth + Realtime + Edge Functions). Cheap enough to run the pilot on free tiers.
- **Founder:** solo founder-developer, Bangalore/Hyderabad, tight budget.

---

## 2. The Problem

People are constantly surrounded by strangers they'd enjoy meeting — and almost never do. The barrier is **social risk**, not opportunity.

- You come **alone** and want to talk to someone — but cold-approaching a stranger is terrifying.
- You come alone and want to **join that fun group of six** — but you *cannot* walk up to a table of strangers and ask to sit down.
- You come **with your gang** and would love to merge with the lively table next to you — but no one makes the first move.

Existing apps connect people who are **not** in the same place and ask them to meet *later*. Anonymous chat apps have **no tie to a place**, so a chat never becomes a real meeting. **Nobody serves the here-and-now, in-this-venue, in-this-mood moment.** Whyb does.

---

## 3. The Core Product — The Three Modes

### 3.1 Entry flow (identical for everyone)

```
1. User is physically inside a partner venue.
2. Every table has a printed QR code (encodes venue + table).
3. User scans it with their phone camera.
4. → Opens a web page instantly (PWA — no app install).
5. Age gate:  "Are you 18+?"   No → blocked.
6. Lightweight verify + setup:
      • Phone OTP (via Supabase Auth) — real number, hidden from others.
      • Pick a fun anonymous handle + avatar/emoji.
      • "Here to: meet solo / join a group / hang with my table"
7. → Lands in THE ROOM for this venue.
8. Leaves the venue (geofence) → session ends, everything deletes.
```

### 3.2 The Room — one screen, two lists

The Room is the home screen for the venue. It shows **who's here right now**, split into two tabs:

- **👤 People** — individuals open to connecting (Mode ① and ②).
- **🍻 Tables** — public groups you can request to join or merge with (Mode ② and ③).

From this one screen, the user can do **anything** across the three scenarios below. The modes aren't separate apps — they're three doors off the same room.

### 3.3 Mode ① — Solo ↔ Solo (individual chat)

Two people who came alone connect 1:1.

- You see other **People**; you send a **"wave"** (a lightweight ping), *not* a message.
- The other person must **accept the wave** before any chat opens. **No cold DMs. Ever.** *(This single rule is what keeps Mode ① from becoming a creep channel.)*
- Once both accept → a **text-only** anonymous chat opens (no voice, no video — you're in the same room; go say hi).
- Before the chat, a quick **vibe-check** (2–3 fun questions or a mini-game) warms it up and filters out low-effort/bad actors.

### 3.4 Mode ② — Solo → Table (request to join a group) ⭐ *the signature feature*

*"I came alone. That table of six looks fun. I can't walk up to them cold — but I can earn my way in."*

- Solo user taps a public **Table** → **"Request to join."**
- The table receives the request and sets the terms — the joiner must **clear a vibe-check**: answer the table's questions, win a quick challenge, or pass a mini-game.
- **The table approves.** Consent lives with the group → safe, non-creepy, socially legitimate.
- On approval: a shared chat opens *and* the app nudges — **"Table 4 says come over 👋"** — so the connection lands in real life.

> This is the most original thing in Whyb. It solves a problem nothing else solves: **getting into a room you can't walk into alone.** Build the brand around this sentence.

### 3.5 Mode ③ — Table ↔ Table (create, challenge, merge)

*The gang that came together, scaling their night up.*

- A group scans their table's QR to **create a Table** — **Public** (visible to the room) or **Private**.
- A table can **challenge** or **vibe-match** another public table (a trivia round, Truth-or-Dare, "2 Truths 1 Lie", a table-vs-table game).
- Both accept → tables **merge**: 6 + 5 becomes one 11-person night. They play together, then meet in person.
- Two public tables can chain → a small hangout becomes a 20–30 person social event.

### 3.6 The design pillars

| Pillar | Meaning | Why it matters |
|---|---|---|
| **In the moment** | Only people physically here, right now. | The entire differentiator — not pen-pals, the people around you tonight. |
| **Verified but anonymous** | Real phone (OTP) behind a fun handle. | Anonymity lowers social risk; verification means a creep can be banned for good. Best of both. |
| **Consent-gated** | No contact without a wave-accept or table-approval. | Kills the harassment vector at the design level, not with moderation after the fact. |
| **Ephemeral** | Chats + presence deleted on leaving the venue. | Low-stakes, safe, and reinforces "for this moment only." |
| **A bridge, not a screen** | Text-only, timers, "go say hi" nudges. | The app's job is to spark the first hello and get out of the way — never to keep you glued to your phone. |

---

## 4. The Vibe-Check — the mechanic that runs the whole product

The **vibe-check** is Whyb's core interaction, and it does **two jobs at once**:

1. **It's the fun.** A quirky question, a quick game, a "would you rather" — it breaks the ice better than a blank chat box ever could.
2. **It's the safety gate.** Nobody connects without clearing it, so every connection is *earned* and *consented to*. The gate that makes it playful is the same gate that makes it safe.

This is the design insight to protect above all else: **in Whyb, having fun and being safe are the same action.**

---

## 5. Playfulness & Design Principles

Whyb must feel like a **game you play with the room**, not a utility. Non-negotiable design rules:

- **Playful by default** — bright, animated, emoji-forward UI; mini-games as the primary connection method (Truth or Dare, Would You Rather, 2 Truths 1 Lie, table trivia battles, spin-the-vibe).
- **Friendly "cautions," not scary walls** — consent and safety prompts are warm and light ("You're both at *The Pub* right now 🍻 — say hi?"), never bureaucratic. Reporting/blocking is one tap and judgement-free.
- **Anti-distraction — the app must want to die.** Whyb is a launchpad, not a destination. Use gentle timers, "go meet them" nudges, and minimal notifications so people look *up* from their phones, not down. If users stare at screens all night, the product has failed.
- **Zero-friction entry** — from QR scan to Room in under 20 seconds. Every extra tap loses a tipsy, distracted user.
- **Delight in the small stuff** — playful handles, reaction emojis, confetti on a table merge, a shared "we met on Whyb tonight" moment.

---

## 6. Safety, Trust & Consent (engineered, not bolted on)

Because Mode ① (solo↔solo) is the highest-risk path, safety is designed **into the mechanics**:

- **No cold contact** — waves must be accepted; table-joins must be approved. Consent is structural.
- **Verified anonymity** — phone OTP (Supabase Auth) means handles are anonymous *to peers* but a banned number/device stays banned. No throwaway creeps.
- **18+ age gate** at entry.
- **Algorithmic content filter** — banned words/content blocked before send (Supabase Edge Function); repeat hits → auto-ban.
- **Text-only** — no voice, no video, by design.
- **Women-safety controls** — visibility toggles, "approve every request," instant one-tap block/report, optional "hide me."
- **Ephemeral data** — chats and presence purged on venue exit → minimal data at rest.
- **Venue-side policy** — partner pubs get a simple incident playbook (a real trust product needs a human backstop, not just code).

> **Analyst note (on the record):** Mode ① is still the riskiest and least differentiated piece. It's consent-gated and survivable now, per your decision — but if it draws complaints in the pilot, cut it first, without sentiment. Modes ② and ③ are the soul of Whyb.

---

## 7. Post-Pilot Roadmap

1. **Richer games library** — seasonal packs, venue-branded challenges, table-vs-table tournaments across the room.
2. **"Whyb Night" mode** — a venue-run event where the whole pub is one connected game (drives weeknight traffic — the thing pubs will pay for).
3. **Light reputation** — good-vibe reactions build a soft, ephemeral trust signal (never a permanent profile).
4. **Category modes** — café and park variants (§8).

---

## 8. The Bigger Vision — a place-based social platform

Pubs are the wedge, not the ceiling. Each venue category gets a tailored mode:

| Category | Vibe | Whyb mode |
|---|---|---|
| **Pubs** 🍺 | Nightlife, social discovery | Solo chat, join-a-table, table merges, games |
| **Cafés** ☕ | Professional, creative | Host a live **brainstorm/idea session** at a table; others see it, vibe-check in, join in person. Sector tasks instead of pub games. |
| **Parks** 🌳 | Community, wellness | Host or join **events** (walks, runs, meetups); buy a pass, join in the moment. |

Through-line: **spontaneous, in-the-moment micro-communities wherever you physically are.** (This is exactly why "Heat it Up" had to go and "Whyb" works everywhere — see §16.)

---

## 9. Market & Competition (India / Bangalore)

- **Why Bangalore now:** the founder's read is right — Bangalore's culture is *shifting* toward meeting new people group-to-group and person-to-person. Whyb bets on that rising behavior, not the old "lone stranger DM" behavior.
- **A packed pub is an advantage, not a problem** — more tables and more people = more to join and merge. Density is the fuel.
- **Direct competitors:** effectively none. Anonymous chat apps (Whisper-type) exist but are **not location-locked**; dating apps aren't in-venue or group-based. The **venue-locked + group-join + vibe-check** combination is genuinely new.
- **Honest caveat:** "no competitor" can also mean the two-sided cold-start is hard. Density in the first venues is make-or-break (see §14).

---

## 10. Business Model

**B2B2C — venues pay, users are free.**

| Model | How it works | Notes |
|---|---|---|
| **Venue subscription** *(primary)* | Small monthly fee to be on the network. | Willingness-to-pay is the open question. |
| **Freemium** | Free listing; pay for premium placement, branding, custom games. | Lowers entry barrier, upsell later. |
| **"Whyb Night" events** | Charge to run a promoted social night. | Ties revenue to a measurable busy night — the clearest value. |

**Positioning:** don't chase packed weekend pubs that don't need it — target venues wanting a **differentiator** or **weeknight traffic**. Land a few wins, then convert others with proof.

---

## 11. Go-To-Market

1. Start tiny — **1–2 partner pubs, free**, fitting the zero-budget reality.
2. Optimize for **density** (concurrent users per venue), not features.
3. Get real feedback, build buzz, refine.
4. Prove it in pubs → then cafés/parks. **Don't broaden too early.**

---

## 12. Tech Stack — Supabase-first

**Decision: web-first PWA (no install), with Supabase as the entire backend + database.** This is the right, cheap, fast choice — Supabase collapses backend, DB, auth, and realtime into one service a solo founder can actually run.

### Backend + Data — **Supabase** (the whole spine)
| Supabase piece | Used for |
|---|---|
| **Postgres DB** | Venues, tables, sessions, presence, messages, join-requests, challenges. |
| **Auth (Phone OTP)** | Lightweight verification; users appear anonymous to peers, but numbers are bannable. |
| **Realtime** | Live presence (who's in the venue *now*), live chat, live table state, merge events. **This replaces any custom WebSocket server.** |
| **Edge Functions** | Word/content filter, QR→venue resolution, matchmaking/challenge validation, geofence-exit purge. |
| **Row Level Security (RLS)** | Hard-scopes all data to the current venue-session — the backbone of privacy + ephemerality. |
| **Storage** | Venue logos, avatars, game assets. |
| **pg_cron** | Scheduled purge of stale sessions/messages (belt-and-suspenders on ephemerality). |

### Frontend
- **React + Vite**, shipped as a **PWA** (add-to-home-screen, push notifications later).
- **Tailwind CSS** for fast, playful UI + **Framer Motion** for playful animation (confetti on merge, wave/challenge transitions).
- **Browser Geolocation API** for the venue geofence (drives "you've left → purge").
- Static **QR per table** encoding `venue_id + table_id` → deep link into the Room.

### Hosting
- Frontend free on **Vercel** or **Netlify**.
- Backend/DB/realtime all on **Supabase free tier** — comfortably handles the pilot (2 venues, ~200–300 concurrent users). Scale up only with traction/revenue.

### Future
- **React Native / Expo** for Android + iOS later, reusing logic and pointing at the *same* Supabase backend — zero backend rewrite.

> **Why this is the right call:** one service, one founder, near-zero cost, real-time out of the box, and a clean path to mobile. Supabase is the correct spine for this product.

---

## 13. Data & Ephemerality Model

- A user's presence + chats are tied to a **venue-session** row.
- On **geofence exit** (or session timeout / inactivity), an Edge Function + `pg_cron` job **purges** messages and presence; RLS ensures nobody can read another venue's or a past session's data.
- **Minimal data at rest** = smaller safety surface *and* alignment with India's **DPDP Act** (data minimization, purpose limitation, deletion). Age-gating minors and location handling must have a clear, simple privacy policy from day one.

---

## 14. Risks & Honest Challenges

1. **Two-sided cold start (#1 kill risk).** An empty Room is a dead product. Solve **density** in the first venues before anything else — one or two users per night = failure.
2. **Mode ① is the weak link.** Least original, highest risk. Keep it consent-gated and be ready to cut it if it draws heat.
3. **Will pubs pay?** Unproven. Rests on differentiator-seeking venues, a narrower market than "all pubs."
4. **Safety is existential in India.** Anonymous + mixed-gender + alcohol is the highest-risk combo. Consent-by-design + verified anonymity + reporting is the minimum bar. Any "creepy app" perception kills venue partnerships and word of mouth.
5. **Scope discipline.** Three modes + games + categories is a lot for a solo dev. Ship the Room + Modes ②/③ *rock-solid* first; treat ① and expansion as fast-follows.
6. **The "walk over" leap.** Getting people to actually meet in person is harder than getting them to tap. The nudges, timers, and games must actively engineer that final step or Whyb stalls as just-another-chat-app.

---

## 15. Founder & Constraints

- **Solo founder + sole developer.** Bangalore / Hyderabad, India.
- **Tight budget** — pilot must run near-free (Supabase + Vercel free tiers, 1–2 free pilot pubs).
- Strong instinct for the *feel* of the product; needs most rigor on **density, safety depth, focus, and monetization**.

---

## 16. Naming: "Heat it Up" → Whyb

- **"Heat it Up"** implied sparking romantic heat between two people — fine for a pub flirting app, fatal for a group-based café/park platform, and a magnet for the exact safety/cultural concerns that could sink it in India.
- **"Whyb"** = a stylized spelling of **"vibe"** — the literal word the product runs on ("check the vibe," "match the vibe"). The name *is* the value prop.

| Test | Verdict |
|---|---|
| Captures the essence | ✅ Vibe = anonymous, in-the-moment, group social energy. |
| Neutral & inclusive | ✅ No "heat"/hookup baggage; works for pubs, cafés, parks. |
| Short & memorable | ✅ One syllable, four letters. |
| Ownable / brandable | ✅ Unusual spelling → easy domain/handle/trademark. |
| Verb-able | ✅ "Let's Whyb tonight" — a name that becomes an action fuels growth. |

> **Lock down early:** confirm it reads as *vibe* (not *why-b*) with a few target users, and grab the `.com`/`.in` domain + Instagram handle now.

---

## 17. My Verdict (Product Analyst, on the record)

**The product is now sharp and ownable — because of Modes ② and ③.** "Get into a room you can't walk into alone" (②) and "merge your table with another" (③) are genuinely new, culturally right for a changing Bangalore, and turn a *packed* pub from a liability into fuel. The **vibe-check** is the killer mechanic: it makes fun and safety the same action.

**Where I stand, plainly:**
- **Modes ② and ③ are the soul.** Build the brand, the pitch, and the polish around them.
- **Mode ① stays per your decision, but it's the weakest and riskiest.** It's consent-gated and survivable now — but if it draws complaints in the pilot, cut it first, without sentiment.
- **Density is the whole game.** The one pilot metric that matters is *concurrent active users per venue per night.* Everything else is secondary.
- **Supabase is the correct spine** — cheap, real-time, solo-founder-friendly, mobile-ready.
- **Playfulness is the moat, not decoration.** The games *are* the ice-breaker and the safety gate. Protect that.

**Bottom line:** This version is worth building. It will live or die on **(1) density in the first two pubs and (2) never letting it feel creepy.** Nail those and Whyb has a real, defensible shot in Bangalore.

---

*Prepared from the source transcript "AI convo for the inMoment idea.pdf" and the founder's subsequent decisions (three-mode product, Supabase backend, playful-first design). Product officially named **Whyb**. This brief is intended to convey 100% of the concept, mechanics, safety model, tech, and risks.*
