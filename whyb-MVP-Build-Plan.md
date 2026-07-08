# whyb — MVP Build Plan

> The single source of truth for building the whyb MVP. Read top to bottom once, then build phase by phase (§7). Everything here is scoped to **ship a real pilot in 1–2 pubs**, cheaply, with a solo developer.

**The MVP is two products on one backend:**
1. **The User App** — a universal web app users open by scanning a QR at their table. No install.
2. **The Admin Panel** — where you (and later venue owners) manage venues, QR codes, reports, and revenue.

Both share one **Supabase** backend and one **design language** (§2).

---

## Project files — the canonical set

Everything needed lives in this one folder. This is the *entire* project; nothing else.

| File | What it is | Rule |
|---|---|---|
| `index.html` | **PRODUCTION.** The live prototype deployed on Netlify (the only HTML tracked in git). | Never break it. Change → `git push` → auto-deploys. |
| `whyb-prototype.html` | Byte-identical design master / working copy — the **source of the design language** (§2). | Edit here first, copy to `index.html`, push. Never let the two drift. |
| `whyb-MVP-Build-Plan.md` | **This doc** — the build bible: design system, product specs, phased plan. | The main dev reference. Keep it updated as you build. |
| `whyb-Product-Brief.md` | The **strategy/context** — problem, Bangalore market, business model, risks, naming rationale. | Reference for pitching + "why." Not needed to code. |
| `README.md` | Public repo readme + Netlify deploy steps. | Lives in the git repo. |
| `.gitignore` | Ignores the PDF + OS files. | — |
| `AI convo for the inMoment idea.pdf` | The original brainstorm that started whyb (archived, git-ignored/private). | Archive only. |

*Removed as redundant:* the Notion copy of the brief, the rendered brief HTML, and the old explainer HTML — all superseded by the two docs above + the prototype.

**Golden rules:**
- `index.html` is live. All experiments happen in `whyb-prototype.html` (or a branch) first.
- Design decisions are made once, in §2, and applied everywhere.
- To develop the MVP, you only ever need: **this doc (§2 + §5–7)** and the **prototype** for the visual language.

---

## 0. How to read this doc

- **§1** — what the MVP is and isn't (scope discipline).
- **§2** — the **Design Language** (colors, type, components). *This is law. Both apps obey it.*
- **§3–4** — architecture + data model (the skeleton).
- **§5** — the User App spec (every screen).
- **§6** — the Admin Panel spec (every screen + every field).
- **§7** — the **step-by-step build plan** (do these in order).
- **§8–10** — timeline, launch checklist, what to *not* build yet.

---

## 1. MVP Scope

### The one sentence
*A person scans a QR at a pub table, lands in the live room, and connects with the people there — while you, the operator, can onboard venues, print their QR codes, and see what's happening + who's paying.*

### In scope ✅
| User App | Admin Panel |
|---|---|
| Scan QR → age gate → handle → room | Login (you + venue owner roles) |
| Live room: People + Tables lists | Dashboard (live KPIs) |
| **Wave** (solo ↔ solo) | Venues: create/edit + **location/geofence** |
| **Knock** (solo → table, vibe-check) | Tables + **QR code generation & print** |
| **Merge** (table ↔ table) | **Reports** (usage analytics, export) |
| Vibe-check games (ice-breakers) | **Revenue** (plans, billing status) |
| Consent, report/block, banned-word filter | Moderation (reports, bans) |
| Ephemeral: everything clears on leave | Content settings (games, banned words) |

### Out of scope ❌ (post-MVP — see §10)
Native iOS/Android apps · payment gateway/auto-billing · push notifications · light reputation scores · café/park modes · in-app payments · multi-city ops tooling.

### Guiding rules
1. **Simple beats clever.** Ship the thinnest thing that proves people connect.
2. **Density is the only metric that matters** in the pilot: *concurrent users per venue per night.*
3. **Safety is designed-in, not bolted-on** (consent gates, verified-anonymous).
4. **One design language, ruthlessly applied** (§2).

---

## 2. Design Language (the whyb design system)

> Codified from the approved prototype (`index.html`). Every screen in both apps uses these tokens. Put them in one shared file (`tokens.css` / a `theme.ts`) and import everywhere.

### 2.1 Brand in one line
**Bold, playful, professional.** Acid green + vampire black, thick black outlines, hard offset shadows, chunky rounded corners. Loud where it shouts, clean where it reads.

### 2.2 Color tokens
| Token | Hex | Use |
|---|---|---|
| `--acid` | `#D9FD95` | Primary brand — big blocks, highlights, active states |
| `--black` | `#07000F` | Ink, dark sections, borders, hard shadows |
| `--white` | `#F4F4EF` | Anti-flash white — light surfaces, dark-section text |
| `--cyan` | `#22E0CE` | Accent pop / "verified/live" |
| `--purple` | `#9B5DE5` | Accent pop / primary action (buttons) |
| `--yellow` | `#FFE24A` | Accent pop / highlights |
| `--surface` | `#FFFFFF` | Cards on light |
| `--card-dark` | `#140C1E` | Cards on black |

Semantic (functional): success `--cyan`, warning `--yellow`, danger `#FF5470`. These are separate from brand accents.

### 2.3 Typography
| Role | Font | Where |
|---|---|---|
| **Display** | **Climate Crisis** | *Only* the `whyb` logo + the hero subtitle + the closing statement. Nothing else. |
| **Everything else** | **Bricolage Grotesque** | Headlines (800), titles/verbs (800), labels/eyebrows (800 uppercase, tracked), body (500), captions (500). |

Weights available: 400 / 600 / 800. Use weight — not the display font — to build hierarchy. Both fonts embedded as base64 (`@font-face`, `font-display:swap`) so it's self-contained and offline-safe.

### 2.4 Components (the "chunky sticker" system)
- **Border:** `3px solid var(--black)` (2.5px on small elements).
- **Shadow:** hard offset, no blur — `box-shadow: 7px 7px 0 var(--black)` (cards), `3px 3px 0` (pills). On black sections the edge/shadow color is `--acid`.
- **Radius:** cards `18–24px`, pills `999px`, icon tiles `13px`.
- **Buttons/pills:** solid fill + black border + hard shadow; primary = `--purple` (white text) or `--acid` (black text).
- **Tags:** small uppercase, tracked, `--yellow` fill, black border, slight tilt (`rotate(3deg)`) as a sticker.
- **Section rhythm:** alternate grounds — black → acid → white → acid → black — for high contrast.

### 2.5 Icons
Custom inline **SVG**, one coherent set: `fill:none; stroke:currentColor; stroke-width:2.4; round caps/joins`. Filled details use a `.fill` class. **No emoji as UI.** Keep icons semantically literal (lock = gated, mask = anonymous, dissolving circle = ephemeral).

### 2.6 Motion
Restrained and purposeful: soft drifting background glows, sequential reveal on scroll (IntersectionObserver), the top bar slides in on scroll, avatar animations for wave/knock/merge. Everything respects `prefers-reduced-motion`.

### 2.7 Hard rules (never break these)
- **Zero non-ASCII bytes** in shipped HTML (use entities `&mdash; &middot; &ldquo;`, SVG for graphics) — prevents encoding bugs across devices.
- **Always** include `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Fully responsive: horizontal timelines become vertical on mobile; grids collapse to one column ≤900px.
- Self-contained: no external CDN/fonts/scripts (CSP-safe, offline-safe).

---

## 3. Architecture & Tech Stack

```
                    ┌─────────────────────────────┐
   Table QR  ──────▶│   USER APP  (React+Vite PWA) │───┐
   (phone browser)  │   whyb.in                    │   │
                    └─────────────────────────────┘   │
                                                       ▼
                                          ┌──────────────────────────┐
                                          │        SUPABASE           │
   Admin/Owner ────▶┌────────────────────┐│  Postgres (data)          │
   (desktop)        │ ADMIN (React+Vite) ││  Auth (phone OTP + email) │
                    │ admin.whyb.in      │├─│  Realtime (presence/chat) │
                    └────────────────────┘│  Edge Functions (logic)   │
                                          │  RLS (security)           │
                                          │  Storage · pg_cron        │
                                          └──────────────────────────┘
```

| Layer | Choice | Why |
|---|---|---|
| Backend + DB + Auth + Realtime | **Supabase** | One service, free tier covers the pilot, realtime out of the box, solo-friendly |
| User frontend | **React + Vite → PWA** | No-install, add-to-home-screen, instant load from QR |
| Admin frontend | **React + Vite** (separate deploy) | Clean separation + security from the public app |
| Styling | Tailwind (mapped to §2 tokens) + a tiny CSS token file | Fast, consistent |
| Hosting | **Netlify** (both apps, auto-deploy from GitHub) | Already set up; push-to-deploy |
| QR generation | `qrcode` npm lib (admin generates PNG/SVG to print) | Simple |
| Geofence | Browser Geolocation API + a distance check | Drives "you left → purge" |

**Repo layout (monorepo, simplest):**
```
whyb/
├─ apps/user/     # the QR web app (PWA)
├─ apps/admin/    # the admin panel
├─ packages/ui/   # shared design tokens + components (§2)
├─ packages/db/   # supabase types + client
└─ supabase/      # migrations, edge functions, RLS policies
```

---

## 4. Data Model (Supabase / Postgres)

> Minimum tables to run the MVP. All timestamps `timestamptz`. All access controlled by **Row-Level Security** scoped to venue-session.

| Table | Key fields | Notes |
|---|---|---|
| `venues` | id, name, category, address, city, **lat, lng, geofence_radius_m**, logo_url, status, plan, owner_id, created_at | The physical venue + its geofence |
| `venue_tables` | id, venue_id, label ("Table 12"), **qr_token** (unique), is_active | One row per physical table = one QR |
| `app_users` | id, phone_hash, is_verified, is_banned, ban_reason, created_at | End-user; anonymous to peers, phone verified for bans |
| `sessions` | id, user_id, venue_id, table_id, handle, avatar, gender, intent(solo/group), status, lat, lng, joined_at, last_seen, **left_at** | A user's live presence; `left_at` triggers purge |
| `app_tables` | id, venue_id, owner_session, name, visibility(public/private), created_at | In-app group table (for knock/merge) |
| `table_members` | table_id, session_id | Who's at an in-app table |
| `waves` | id, from_session, to_session, status(pending/accepted/declined), created_at | Mode 1 consent |
| `join_requests` | id, from_session, table_id, vibe_check_id, answer, status(pending/approved/declined), created_at | Mode 2 (knock) |
| `merges` | id, table_a, table_b, status, created_at | Mode 3 |
| `threads` + `messages` | thread_id, kind(dm/table), participants; msg: id, thread_id, from_session, body, created_at | **Ephemeral** — purged on leave |
| `vibe_checks` | id, kind(question/game), prompt, options(jsonb), active | Ice-breaker content |
| `reports` | id, reporter_session, reported_session, reason, snapshot, status, created_at | Moderation |
| `events` | id, venue_id, session_id, type, created_at | Analytics feed (scan/enter/wave/knock/merge/leave) — **powers Admin Reports** |
| `subscriptions` | id, venue_id, plan, amount, currency, period_start, period_end, status, invoice_url | **Powers Admin Revenue** |
| `admins` | id (auth user), role(superadmin/venue_owner), venue_id | Admin panel access + scoping |

**Ephemerality:** on geofence exit / inactivity, set `sessions.left_at`, delete that session's `messages` + presence. A nightly `pg_cron` job sweeps stale sessions and orphaned threads.

---

## 5. Product A — The User App (QR web app)

**Principle:** from scan to the room in **under 20 seconds**, on any phone browser, no install. The app is a launchpad — it sparks the hello, then gets out of the way.

### 5.1 Screen inventory
| # | Screen | Purpose |
|---|---|---|
| U1 | **Scan landing** | QR resolves `qr_token` → venue+table; shows venue name |
| U2 | **Age gate** | "Are you 18+?" — No → blocked |
| U3 | **Quick setup** | Phone OTP (Supabase Auth) → pick handle + avatar + intent (solo / group) |
| U4 | **The Room** | Two tabs: **People** (solo) · **Tables** (groups); live presence |
| U5 | **Wave / chat** | Send wave → on accept, text-only ephemeral chat opens |
| U6 | **Knock flow** | Request to join a table → clear its **vibe-check** → on approval, chat + "come over" nudge |
| U7 | **Create table** | Group makes a public/private table; can challenge/merge another |
| U8 | **Merge** | Two tables accept → combined chat/game |
| U9 | **Vibe-check / game** | Question / "would you rather" / mini-game as the gate + ice-breaker |
| U10 | **Report/Block** | One-tap, judgement-free |
| U11 | **Left / vanished** | On leaving geofence: "tonight's gone" — data cleared |

### 5.2 Core behaviors
- **Consent-gated:** no cold contact — waves must be accepted, knocks approved.
- **Verified-anonymous:** phone OTP behind a fun handle; banned number stays banned.
- **Text-only:** no voice/video by design.
- **Realtime:** Supabase Realtime channels per venue for presence + per thread for chat.
- **Content filter:** Edge Function checks messages against banned-word list before insert; repeat hits → auto-ban.
- **Ephemeral:** leaving the geofence (or timeout) ends the session and purges chats/presence.

---

## 6. Product B — The Admin Panel

**Who uses it:** you (superadmin) for everything; venue owners (later) see only their own venue. Auth = Supabase email/password, role-scoped via RLS.

### 6.1 Screen inventory + exactly what each holds

**A1 — Dashboard (home)**
KPI tiles + recent activity:
- Active venues · **Live users right now** · This-week scans · **MRR** (monthly recurring revenue)
- Sparkline: users per day (last 14 days)
- Recent activity feed (new venue, payment received, flagged report)

**A2 — Venues** *(create / edit / list)*
List columns: name · city · category · status · plan · live users · this-week scans.
Create/Edit form fields:
- Name, Category (pub/café/park), **Logo** upload
- **Address**, City
- **Location**: map pin → `lat`, `lng`
- **Geofence radius** (meters) — how far from the venue a session stays "here"
- Number of tables (generates that many `venue_tables`)
- Plan (Free / Pro), Status (Active / Paused)
- Owner (assign a venue-owner login)
Actions: **Generate & download QR codes** (printable sheet, one per table, with table label) · Activate/Pause · Delete.

**A3 — Tables & QR codes** (per venue)
List of tables (label + QR). Actions: add/remove table, regenerate QR, **download printable QR** (PNG/SVG, sized for a table tent card).

**A4 — Reports** *(the analytics core)*
Filters: venue + date range (+ compare).
Metrics (from `events`):
- Total scans · Unique users · Sessions · **Peak concurrent users**
- **Sessions by hour** (find peak hours) · Avg session length
- Waves sent / accepted (+ accept rate) · Knocks / approved · Merges
- Reports filed · Bans
Views: KPI tiles + line/bar charts + a table. **Export CSV.**

**A5 — Revenue**
- MRR, total collected, overdue count
- Per-venue: plan, amount, billing period, **status (active / overdue / trial)**, next due date
- Invoices list · **Record a payment** (manual in MVP) · mark paid/overdue
- (Post-MVP: auto-billing via Razorpay/Stripe)

**A6 — Moderation**
- Reported users (reason + message snapshot) → Ban / Dismiss
- Content-filter hits log
- Ban list (unban)

**A7 — Content settings**
- Vibe-check questions & games (add/edit/toggle)
- **Banned-words list** (feeds the filter)
- Categories & default geofence radius

**A8 — Admins & roles**
- Invite admins; assign role (superadmin / venue_owner) + venue scope.

---

## 7. Build Plan — step by step (do in order)

> Each phase has a **Goal**, the **Build**, and **Done when**. Don't start a phase until the previous is "done." Ship to Netlify at the end of every phase so it's always live.

### Phase 0 — Foundations
- **Goal:** empty but deployable skeleton for both apps.
- **Build:** monorepo (§3); create Supabase project; connect both apps to Netlify auto-deploy; add `<meta viewport>`; set up env vars.
- **Done when:** both `whyb.in` and `admin.whyb.in` show a "hello" page, auto-deploying on push.

### Phase 1 — Design system
- **Goal:** the design language (§2) as reusable code.
- **Build:** `packages/ui` — color tokens, embedded fonts, base components (Button/Pill, Card, Tag, IconTile, the SVG icon set, avatar).
- **Done when:** a Storybook/demo page renders all components on-brand in both apps.

### Phase 2 — Backend: data + auth + security
- **Goal:** the skeleton database.
- **Build:** all tables (§4) as migrations; Supabase Auth (phone OTP for users, email for admins); **RLS policies** (session-scoped for users, role-scoped for admins); seed 1 test venue + tables.
- **Done when:** you can create a venue row and a QR token; RLS blocks cross-venue reads.

### Phase 3 — User App: scan → room (presence)
- **Goal:** the magic core — see who's here live.
- **Build:** U1–U4. QR resolves venue/table; age gate; OTP + handle/avatar; **the Room with live presence** via Realtime.
- **Done when:** two phones scanning the same venue see each other appear/disappear in real time.

### Phase 4 — User App: Wave (Mode 1)
- **Goal:** first real connection.
- **Build:** U5. Wave → accept → ephemeral text chat. Consent gate enforced.
- **Done when:** two users can wave, accept, and chat; declining blocks contact.

### Phase 5 — User App: Knock + vibe-check (Mode 2 — the signature)
- **Goal:** the differentiator.
- **Build:** U6, U9. Request to join a table → answer its vibe-check → table approves → shared chat + "come over" nudge.
- **Done when:** a solo user earns their way into a table via a challenge.

### Phase 6 — User App: Merge + games (Mode 3)
- **Goal:** group-to-group.
- **Build:** U7, U8. Create public/private table; challenge/merge another; simple game (trivia / would-you-rather / truth-or-dare).
- **Done when:** two tables merge into one chat and play a game.

### Phase 7 — Safety + ephemerality
- **Goal:** trustworthy + "vanishes."
- **Build:** U10, U11. Report/block; banned-word Edge Function + auto-ban; women-safety toggles; **geofence exit → session end → purge**; pg_cron sweep.
- **Done when:** leaving the venue clears your chats/presence; a banned number can't return.

### Phase 8 — Admin: venues + QR
- **Goal:** you can onboard a venue end-to-end.
- **Build:** A2, A3 (+ A8 basic). Create venue with location/geofence; generate & download printable QR codes.
- **Done when:** you onboard a pub and print real QR codes from the panel.

### Phase 9 — Admin: dashboard + reports
- **Goal:** see what's happening.
- **Build:** A1, A4. Emit `events` from the user app; build KPI tiles, charts, peak-hours, CSV export.
- **Done when:** a night of activity shows up as real numbers + charts.

### Phase 10 — Admin: revenue + moderation
- **Goal:** track money + keep it safe.
- **Build:** A5, A6, A7. Subscriptions/plans, record payment, overdue flags; moderation queue; content settings (games, banned words).
- **Done when:** you can record a venue's plan and see MRR; ban a reported user.

### Phase 11 — Polish + pilot launch
- **Goal:** ship to a real pub.
- **Build:** PWA manifest + add-to-home-screen; QA on real phones; empty/edge states; the launch checklist (§9).
- **Done when:** live in 1–2 pilot pubs.

---

## 8. Rough timeline (solo dev, part-time)

| Phase | Est. |
|---|---|
| 0–1 Foundations + design system | ~1 week |
| 2 Backend + auth + RLS | ~1 week |
| 3–4 Room + Wave | ~1.5 weeks |
| 5–6 Knock + Merge + games | ~2 weeks |
| 7 Safety + ephemerality | ~1 week |
| 8–10 Admin (venues/QR/reports/revenue) | ~2 weeks |
| 11 Polish + pilot | ~1 week |
| **Total** | **~9–10 weeks** to pilot |

*Cut to fastest possible pilot: Phases 0–4 + 8 (Room + Wave + venue/QR) = a demoable product in ~4 weeks. Add Knock/Merge next.*

---

## 9. MVP launch checklist

- [ ] Viewport meta + responsive on real iPhone & Android
- [ ] Zero non-ASCII bytes; renders identically across devices
- [ ] QR → room in < 20s; OTP works on Indian numbers
- [ ] Realtime presence stable with ~50 concurrent users
- [ ] Consent gates enforced (no cold contact possible)
- [ ] Banned-word filter + report/ban working
- [ ] Geofence purge verified (leave → data gone)
- [ ] Privacy policy + 18+ gate live (DPDP-aware: minimize, delete)
- [ ] Admin can onboard a venue + print QR unaided
- [ ] Reports show real numbers; CSV export works
- [ ] Both apps auto-deploy from GitHub → Netlify

---

## 10. Out of scope now (post-MVP)

Native React Native apps · auto-billing (Razorpay/Stripe) · push notifications · reputation/trust scores · café & park modes · "Whyb Night" event tooling · advanced analytics/retention cohorts · multi-city ops. Build these only after density is proven in the first pubs.

---

*Prepared as the whyb MVP build bible. Design language (§2) is derived from the approved prototype (`index.html`). Keep this doc updated as the source of truth; check off phases in §7 as you go.*
