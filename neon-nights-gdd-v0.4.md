# Project: Neon Nights (working title) — Bubble-Era Kyabakura Tycoon
**Genre:** Cozy Business Management Sim / Tycoon / RPG Lite
**Setting:** Tokyo, 1986. The bubble economy at full glow — and in this game, it never pops.
**Aesthetic:** Pixel-art club floor × late-80s cel-anime portraits · City pop / 80s J-fusion OST · Expressive character emotes
**Doc Version:** v0.4 (2026-08-05)

---

## How to read this document

Every system is written the same way: **what it is, when it happens, and the numbers**. Short "Why:" notes explain the reasoning only where it matters. If the save-format JSON near the end ever disagrees with the design sections, the design sections win.

Three kinds of tags appear throughout:

- *(placeholder)* — the rule is decided, the number is a first guess awaiting the balance pass.
- *(proposed)* — drafted by design to answer a previously open question; **not yet approved by Ming**. Accept, edit, or reject during review.
- **[MVP]** / **[Full Vision]** — scope tags per the months-timeline deal: every system is either in the first shippable build or explicitly not. Untagged systems are [MVP].

## Changelog

**v0.4** — The alignment rewrite. Product of an 8-round vision grill (2026-08-05):
- **Era locked**: canonically 1986 bubble-era Tokyo; the bubble never pops. Full re-theme pass (Tech Exec → Hotshot Trader, influencers → TV talents, online buzz → magazines & word-of-mouth, currency to ¥ *(proposed)*, city pop identity).
- **New front matter**: One-Pager and Vision & Pillars sections (closes old items 24, 25).
- **New characters & framing**: the Mama (mentor: tutor + alerts + daily counsel), player avatar select (2 avatars, set name), nightly "Irasshaimase" greeting ritual, anime→pixel opening match-cut concept [Full Vision].
- **Structure**: campaign is now 4 months × 28 days (one season each), Gala on New Year's Eve — supersedes the ~60-day guess. Endless mode after credits.
- **Scope cuts**: outfit/boutique system deferred post-launch (charisma formula, day menu, and save schema updated). Nomination and dōhan remain V2.
- **Proposed systems** answering old Section 15: Hearts model (2.0), seat charges / house drinks / lady's drinks (2.5), XP-rank-stat growth (3.2), roster & scheduling (3.1), reviews & buzz (9.2), backstage recovery, arrival tables per tier (5), trait layer (6.0), Critic inspection (9.3), Mama's Purse safety net (4.2), AP scaling, tier costs.
- **Rules of the fiction**: core cast can strike but never quits; poaching threatens generated hostesses only and stays pastel. Chaos-comedy failure tone. Ghost-hybrid embodiment. Mouse-first input with Deck-ready abstraction.
- Fixed v0.3 catches: tutorial gauge math (scripted values), Tea Party achievement redefined, LOGISTICS HUD defined, Iron Grace rank-gating clarified, "Pop Culture Knowledge" stat removed (stats are Empathy / Wit / Refinement only), aura staff wages unified to flat nightly.
- Code sketch section removed (design prose is the spec; the save-format JSON stays as a data reference).

**v0.3** — Full rewrite in plain language. No design changes.

**v0.2** — Time locked (1h = 60s, night = 300s). Removed real-time lockouts. Bottle Gauge replaces dice. Drink Craft line added. Pause rules written. Dave the Diver staff model locked. Staff pay + Mood/Morale. 14-day review average win condition.

---

## The One-Pager

| | |
| :--- | :--- |
| **Pitch** | Run a tiny hostess club in 1986 Tokyo and grow it into the city's No. 1 luxury lounge. Read who walks in, seat the right hostess, keep the drinks flowing — and keep your people standing — through a golden year that never has to end. |
| **One line** | *Yakuza 0's Cabaret Czar as a full cozy tycoon, run at Kairosoft pace, staged like Ace Attorney.* |
| **Comps** | Yakuza 0 (Cabaret Czar minigame) · Dave the Diver · Kairosoft sims · Ace Attorney (dialogue & BGM feel) |
| **Audience** | Cozy-management players (Stardew, Two Point, DtD) AND Yakuza fans who wanted the cabaret minigame as a whole game — unified by the bubble-era identity |
| **Platform / Price** | PC (Steam), $10–15. Mouse-first; Steam Deck pass planned post-launch |
| **Length** | 112-day campaign (4 months × 28 days), ~10–13 hours, then endless mode |
| **Player** | Set your name, pick one of two avatars (M/F). Everyone calls you *Tenchō* (Manager) |
| **MVP** | The night-shift floor puzzle, 4 customer types, 4-tier club arc, core cast of 4 + small generated pool, 6 traits, ~8 backstage events. If it isn't on this line, it ships later |

## Vision & Pillars

**The spine: tycoon first.** This is a business puzzle wearing a warm coat. The people-systems exist to make the economy interesting; optimal play may occasionally be a little ruthless, and the game never moralizes at the optimizer. Cozy is the **UX contract** and the **aesthetic** — never the incentive structure.

**The UX contract (binding pillars):**

1. **Never punish in real-world time.** No lockouts, no timers that outlive a session.
2. **Nothing permanent without a warning.** Every lasting consequence announces itself first.
3. **Choices pause the game.** Reading is never a race; pressure comes from decisions, not reflexes.
4. **Visible bars, never dice.** Progress is deterministic and watchable. Randomness lives **only in inputs** (who walks in, which events fire); everything downstream of an input is deterministic and visible.
5. **Money pressure comes through people, not landlords.** No rent, no game over. Failing to pay staff — and losing them — is the pressure.

**The difficulty pyramid.** A night is won or lost at three altitudes before execution matters: **Economy** (weeks — long-term health buys access to better staff) → **Roster prep** (days — field a bench with trait coverage for the expected crowd, while managing fatigue and mood) → **Matchmaking** (minutes — play the hand you built) → **Attention** (seconds — the rescue layer; sharp eyes salvage a night your prep fumbled). *You win the night during the day.*

**The sacred core.** If scope ever forces a choice, the night-shift floor puzzle survives at full quality. Meta and story scale around it. Scope tiebreaker question: *"What would Kairosoft cut?"*

**Rules of the fiction:**
- **1986 forever.** The bubble never pops. The campaign and endless mode live in an eternal golden evening.
- **Pastel ceiling.** The heaviest on-screen beat is a spilled drink on a showcase dress. The industry's rough edges do not exist in this world.
- **Chaos-comedy failure.** Bad nights are funny — trays drop, everyone pouts theatrically, the tally screen winces with you.
- **Warm ambiguity.** Bond scenes may flutter; there are no romance mechanics, confessions, or dating.
- **Core cast strikes, never quits.** Written characters can refuse shifts and extensions; only generated hostesses and floor staff can truly be lost.
- **Played straight.** Period-authentic presentation throughout; no contemporary editorializing in either direction.

---

## 1. The Night Shift (main gameplay)

The main game happens while the club is open. The player seats hostesses at customer tables, answers popups, works small money opportunities, and keeps drinks flowing, all against the clock.

### 1.1 Time (locked)

| Rule | Value |
| :--- | :--- |
| Speed | 1 in-game hour = 60 real seconds |
| A full night | 8:00pm to 1:00am = 300 real seconds |
| A table session | 60 game minutes = 60 real seconds |
| Extension | +30 game minutes = +30 real seconds. Max one per customer. |
| Extension fee | *(placeholder)* Salaryman ¥8,000 / Trader ¥20,000 / CEO ¥50,000 |
| Last seating | **Decided**: no new customers walk in after 12:00am. Tables in session finish normally, even past 1:00am. |

Why this matters: each table serves about 3 to 4 customers per night, so every seat counts. Extending a cheap customer at 10pm might block a rich one from walking in. Extending anyone after midnight is free money, because nobody new is coming anyway.

> **Currency note *(proposed)***: all money is now ¥, converted from v0.3 at $1 ≈ ¥100 for continuity. All figures remain *(placeholder)* until the balance pass.

### 1.2 Screen Layout

```text
+--------------------------------------------------------------------------------------+
|  [NIGHT: 22:30 · WINTER 12/24]  |  [CASH: ¥1,820,000]  |  [PIPELINE: Smooth] | [⏸]  |
+--------------------------------------------------------------------------------------+
| [1. THE BAR AREA]                                         | [2. TONIGHT'S ROSTER]    |
|  +--------------------+                                   |  HOSTESSES:              |
|  |   BARTENDER AREA   |  🍹 [Waiter Ken is Waiting]       |  - Yuki (Table A) 😊     |
|  | [Speed: High (Exp)]|  🏃‍♂️ [Waiter Leo is Running]       |  - Mia (Backstage) 😴    |
|  +--------------------+                                   |  SUPPORT STAFF:          |
|                                                           |  - Waiter Ken (¥1,500)   |
| [3. MAIN CLUB FLOOR VIEW — side-view dollhouse]           |  - Waiter Leo (¥2,500)   |
|  +---------------------+    +---------------------+       |  - Bouncer Kenji (Aura)  |
|  | TABLE A (CEO)       |    | TABLE B (Trader)    |       |  - Stylist Mami (Aura)   |
|  | ⏱ 42m | 🍾 ▓▓▓░ 68% |    | ⏱ 12m | 🍾 ▓░░░ 25% |       |                          |
|  | ♥♥♥♥░ | 🥂 [!]      |    | ♥♥♥░░ |             |       |  [🌸 MAMA'S NOTE]        |
|  +---------------------+    +---------------------+       |                          |
+--------------------------------------------------------------------------------------+
| [4. ACTIVE STAFF AURAS]                                                              |
| 🛡️ Bouncer: Troublemaker Chance -40% | 💄 Stylist: Hostess Charisma +15%             |
+--------------------------------------------------------------------------------------+
```

Every occupied table always shows three things: the session countdown, the Bottle Gauge (2.1), and the customer's Hearts (2.0). A `🥂 [!]` icon marks a live lady's-drink opportunity (2.5).

**PIPELINE** (formerly "LOGISTICS", now defined): a three-state health readout of the drink delivery chain — **Smooth** (no waiter queued at the bar), **Busy** (1–2 queued), **Jammed** (3+ queued or any order older than 20s). Jammed is the early warning for Impatient Customer popups (7.2).

### 1.3 The Rules on the Floor

- **Seating**: Drag a hostess card from the roster onto a customer's table. Each arriving customer displays his **type icon** and his **wanted-trait icon** (6.0) while waiting.
- **Patience while waiting** *(proposed)*: an unseated customer waits 45 seconds, visibly fidgeting for the last 15, then leaves (counts as a negative review, 9.2). The Mama calls out "guest waiting!" once. *(placeholder number)*
- **Session clock**: Each table counts down 60 seconds. At zero, a popup appears and the game pauses: the customer either pays and leaves, or offers to extend. Extending = extension fee + 30 more seconds of session (gauge keeps running). One extension max.
- **Pulling a hostess early**: The player can remove a hostess mid-session. The customer pays everything so far (seat charge + drinks + bottles) and leaves; his review is generated from his Hearts at that moment (9.2), so pulling at high hearts is safe. Leftover session time and gauge progress are lost. There is no additional penalty *(proposed — resolves old item 16)*.
- **Energy**: A hostess loses a little energy from table time (0.02/sec) and a lot from Toasts (2.2). At 0 energy she passes out: done for the night, **"Hungover"** tomorrow (lower charisma, lower max energy) unless the Driver (2.4) or a Spa Day (3) clears it. Passing out is staged as chaos-comedy (dramatic swoon, catch by a waiter, sympathetic "ehhh?!" from the table) — a banner, never a pause.
- **Backstage recovery** *(proposed — resolves old item 6)*: benched or pulled hostesses recover **0.4 energy/sec** backstage *(placeholder)*. A 60-second rest ≈ +24 energy. This is what makes rotation and early pulls a real strategy, not just damage control.

### 1.4 Waiters and Bartenders (Dave the Diver style, locked)

Drinks are physically carried around the club by staff who move on their own. The player never controls their paths. You hire them and they do their job, exactly like the chefs and waiters in Dave the Diver.

1. **Order**: The Bottle Gauge pops, a house drink is ordered (2.5), or a lady's drink is accepted. A "Call Waiter" icon appears over the table.
2. **Pickup**: A free waiter walks to the table, takes the order, then walks to the bar.
3. **Prep**: The bartender mixes while the waiter waits. Expensive bartenders finish almost instantly (and hide mocktail swaps, 2.3). Cheap bartenders are slow, so waiters pile up — PIPELINE goes Jammed.
4. **Delivery**: The waiter serves. The sale is counted.

Waiters improve in two ways: **Speed** (walk pace) and **Tray size** (2–3 orders per trip). House drinks (2.5) keep this pipeline visibly busy from Tier 1 onward, so the staffing difference is felt all game.

### 1.5 Presentation, Embodiment & Input (new)

- **The floor is a side-view pixel dollhouse.** Fixed camera per venue tier.
- **Ghost-hybrid Manager**: your avatar sprite is present and alive on the floor — greeting at the door, reacting to pops and disasters — but the player's *hands* are an instant cursor. No walking cost, no pathing. The avatar is warmth, not mechanics.
- **The nightly ritual**: every night opens with the doors, the light spilling out, the hostess line bowing — *"Irasshaimase!"* — before the first walk-in. Marquee dates (9.1) dress this beat up. This recurring image is the game's signature shot.
- **The opening** [Full Vision]: an 80s-OVA-style animated opening — VHS grain, neon reflections on a car window, city pop vocal, Shōwa-era title typography — ending on a hand pushing the club door that **match-cuts into the engine**: the door opens in pixels, the line bows, night one begins. v1 ships the stills-with-motion pastiche (pans, rack focus, grain) [MVP]; full animation is a post-launch marketing beat.
- **Input**: mouse-first (drag-and-drop native). All interactions go through an input-abstraction layer so a Steam Deck / gamepad pass (select-then-place) is a project, not a rewrite. [Deck pass: Full Vision]

---

## 2. Hearts, Bottles, Toasts, and Drink Craft

### 2.0 Hearts *(proposed — resolves old item 1)*

Hearts are the customer's happiness, **0.0 to 5.0**, shown as five pips (half-pips visible). They drive the Bottle Gauge, lady's-drink generosity, the exit review, and which bottle he picks. Nothing about hearts is random.

**Starting hearts** = 1.5 base
+ 1.0 if the seated hostess's trait matches his wanted trait (6.0)
− 0.5 if her trait is his disliked trait
*(A no-match, no-dislike seat starts at 1.5 flat.)*

**Passive drift**: hearts climb toward a **comfort ceiling** while the match is good, at **+0.02/sec** *(placeholder)*. The ceiling is set by how well her stats fit his preference:

> **Comfort ceiling = 2.0 + (her value in his preferred stat ÷ 25)**, capped at 5.0.
> *Example: Salaryman (prefers Empathy) with Yuki (Empathy 45) → ceiling 3.8. Hearts drift up to 3.8 and stop; dialogue wins (7.4) push above it.*

**Event moves** (all deterministic):

| Event | Hearts |
| :--- | :--- |
| Dialogue choice (7.4) | +1.5 great / +0.5 neutral / −0.5 miss |
| Lady's drink accepted (2.5) | +0.25 |
| Drink stuck in pipeline past threshold | −0.5 per 10s stuck |
| Troublemaker at adjacent table, unresolved | −1.0 (−2.0 for the CEO) |
| Live Stage active (Tier 3+) | +1.0 to starting hearts, club-wide |

**Caps**: absolute cap 5.0. Some events cap hearts for the session (Angry Customer swap: cap 3.0; Birthday event option B: cap 4.0). A capped table shows a small ceiling icon — visible, per the pillars.

**At exit**, hearts convert to a review (9.2): **≥ 4.0 positive · 2.5–3.9 neutral · < 2.5 negative**. A customer heading for a negative review shows a grumpy icon while seated — you always get a warning and a chance to fix it.

### 2.1 The Bottle Gauge (no dice rolls)

Every occupied table has a gauge from 0 to 100. It fills at a steady, visible speed:

**Fill speed (points per second) = Base Fill × (1 + Hearts ÷ 10) × Charisma**

When it reaches 100 it "pops": the customer orders a bottle, the gauge resets to 0, and a Toast happens (2.2).

The numbers:
- **Base Fill** by customer type *(placeholder)*: Salaryman 0.8 / Trader 1.5 / CEO 2.5 points per second.
- **Hearts** (2.0): each full heart adds 10% fill speed. 5 hearts = 1.5×.
- **Charisma** (0.8 to 1.5), now derived as *(proposed, outfit term removed)*:

> **Charisma = rank base (C 0.80 / B 0.95 / A 1.10 / S 1.25) + 0.05 if Morale ≥ 80, × 1.15 if the Stylist is on shift.**
> *Max in practice: S-rank, high morale, stylist = 1.30 × 1.15 ≈ 1.50.*

What this produces in practice:

| Situation | A bottle every... | Result |
| :--- | :--- | :--- |
| CEO, 5 hearts, 1.4 charisma | ~19 seconds | 2 to 3 bottles per session |
| Trader, 4 hearts, 1.2 charisma | ~40 seconds | 1 per session, 2 if extended |
| Salaryman, 4 hearts, 1.0 charisma | ~90 seconds | Only pops on a well-played, extended visit. On purpose — extensions matter, and his money lives in 2.5 |

Why a gauge instead of a dice roll: the player can see a bottle coming and choose to let it land for the money, or pull the hostess first to save her energy. A random roll never gave that choice.

### 2.2 The Toast (happens on every pop)

1. The hostess drinks with the customer.
2. She loses energy based on the bottle's price *(placeholder)*: ¥30,000 bottle = 15 energy / ¥80,000 = 25 / ¥150,000 = 32 / ¥300,000 top-shelf = 40. *(Balance pass: 14-B #6.)*
3. Which bottle he picks depends on his type and current Hearts, chosen from whatever the club has unlocked.
4. If her energy hits 0, she passes out (1.3), unless Iron Grace saves her (2.3).

### 2.3 Drink Craft (skill line)

**Alcohol Tolerance** stays a normal stat: it lowers how much every Toast drains. **Drink Craft** is a 3-step skill line on top of it, learned through the Mocktail Masterclass in the daytime (3). It reflects how real hostesses survive the job: pace yourself, swap for mocktails, know when to bow out.

| Step | Name | How it works |
| :--- | :--- | :--- |
| 1 | **Pacing** | Always on. Toasts drain 20% less energy. |
| 2 | **The Switch** | Toggle per table. She secretly drinks mocktails: Toasts drain 70% less, but the gauge fills 10% slower because customers half-notice. **Bonus rule**: with an expensive bartender the swap is seamless — no slowdown at all. A top bartender gives you two things: fast drinks and protected hostesses. |
| 3 | **Iron Grace** | Once per night. When her energy would hit 0, she politely excuses herself instead of passing out. The session ends cleanly, no Hungover tomorrow. **Rank gate (clarified)**: the Masterclass only offers Step 3 to S-Rank hostesses — an A-rank cannot take the course early and sit on it. |

How customers react to The Switch:
- **Old-Money CEO**: sharp eyes. The slowdown doubles (20%) at his table unless she has Iron Grace or Refinement ≥ 50 *(placeholder)*. He expects her to really drink with him.
- **Hotshot Trader**: never notices. No penalty. The safest table for mocktails.
- **Salaryman / TV Producer**: normal penalty.

The Switch also applies to lady's drinks (2.5) — a mocktail lady's drink drains almost nothing. This is the engine behind the Tea Party achievement (9.5).

### 2.4 Background Staff Bonuses ("Aura Staff")

Hired in the daytime. All aura staff cost a **flat nightly wage** (unified — no per-hostess fees), deducted at close (4.2):

| Role | Nightly wage *(placeholder)* | What they do |
| :--- | :--- | :--- |
| **Bouncer** | ¥6,000 | "Drunk Troublemaker" popups happen 40% less often |
| **Stylist** | ¥5,000 | All working hostesses get ×1.15 charisma |
| **Driver** | ¥3,000 | Hostesses recover 30% more energy overnight, and Hungover is cleared automatically |

### 2.5 Seat Charges, House Drinks, and Lady's Drinks *(proposed — resolves old item 2)*

Bottles are the jackpot layer. Three quieter streams sit underneath — era-authentic, and they make sure no customer is ever worth ¥0:

**Seat charge** (the kyabakura "set"): every customer pays for table time when he leaves, by type *(placeholder)*: Salaryman ¥3,000 / Trader ¥8,000 / TV Producer ¥6,000 / CEO ¥20,000. Doubled if extended. Automatic — no player action.

**House drinks**: seated customers automatically order a cheap drink (highball, oolong-hai, beer) every ~25 seconds *(placeholder)* if no order is in flight. Revenue ¥800–1,500 each *(placeholder)*. No player action — their job is to feed the waiter pipeline from Tier 1 so staffing quality is always felt, and to make the floor look alive.

**Lady's drinks — the micro-task** *(the idle-filler verb)*: periodically, a seated customer becomes open to buying his hostess a drink: a `🥂 [!]` bubble appears over the table for **10 seconds** *(placeholder)*. Click it and she suggests one; he buys (¥1,500–3,000 *(placeholder)*, +0.25 hearts, a small Toast: 5 energy, reduced by Drink Craft — with The Switch it's a mocktail, 1–2 energy). Ignore it and it quietly expires — no penalty, just money left on the table.

- Offer frequency scales with Hearts (happier customers offer more) — generous tables are self-reinforcing but drain her faster. The core trade in miniature.
- **This never pauses the game.** It is an *opportunity*, not a decision popup: one icon, one click, no reading. The pause pillar governs choices; micro-tasks are the thing your hands do between them.
- Commission applies to lady's drinks (they are "her" sales, 4.1).

Why: a non-extended Salaryman now leaves ~¥6,000–9,000 behind (seat charge + house drinks + a lady's drink or two) instead of ¥0, waiters have work at Tier 1, and idle minutes always offer a small, optional action.

---

## 3. The Daytime Phase

Before opening, the player spends **Action Points (AP)** on care and training, then sets tonight's roster (3.1).

**AP per day by venue tier** *(proposed — resolves old item 17)*: Tier 1 = 3 / Tier 2 = 4 / Tier 3 = 5 / Tier 4 = 6. At Tier 3+, Spa Day upgrades to treat two hostesses per action *(placeholder)*.

```text
+---------------------------------------------------------------------------------+
|                    [DAYTIME — WINTER 12 · 3 AP REMAINING]                       |
+---------------------------------------------------------------------------------+
|  [SPA DAY] (-1 AP, ¥20,000)    |  [ROOFTOP CAFE CHAT] (-1 AP)                   |
|  Full energy restore.          |  Raises Bond Level.                            |
|  Clears "Hungover"/"Burnout".  |  Unlocks a backstory vignette.                 |
|                                |                                                |
|  [CULTURE LESSONS] (-1 AP, ¥)  |  [MOCKTAIL MASTERCLASS] (-2 AP, ¥50,000)       |
|  Train one stat: Conversation  |  Advances the Drink Craft line (2.3).          |
|  (Empathy) / Current Affairs   |  Repeat per hostess, one step per course.      |
|  (Wit) / Etiquette (Refine.)   |                                                |
|                                |  [CONSULT MAMA] (free, 1× per day)             |
|  [REWARD / TREAT] (-1 AP, ¥)   |  She reads tonight's reservations against     |
|  Gift or cash bonus.           |  your roster and gives one concrete tip.       |
|  Raises Morale (4.3).          |                                                |
+---------------------------------------------------------------------------------+
```

- **No back-to-back training**: training the same hostess two days in a row gives her a "Fatigued" penalty. (Applies to Culture Lessons and the Masterclass.)
- **Fashion Boutique — deferred post-launch.** The outfit system (dresses with gameplay bonuses) is cut from v1 for art-scope reasons. Cosmetic *club* skins (couches, decor, achievement rewards) remain.
- **Bond scenes and backstage events play as dialogue vignettes**: cel-anime portraits over painted backgrounds, Ace Attorney staging. No walkable daytime map.

### 3.1 Roster, Hiring & Scheduling *(proposed — resolves old items 4, 9, 18)*

**Scheduling (nightly)**: after spending AP, assign tonight's floor from your roster. Every scheduled hostess costs her **base wage** whether she sells or not; unscheduled hostesses take the day off (no wage, mood fully resets, +20 energy *(placeholder)*).

- **Base wage per shift by rank** *(placeholder)*: C ¥2,000 / B ¥4,000 / A ¥8,000 / S ¥15,000.
- **Consecutive-nights rule**: a hostess scheduled 3+ nights running starts the night at −10 mood, with a "needs a day off" icon at scheduling time — the warning comes *before* you commit.
- **Roster cap by tier** *(both levers adopted)*: Tier 1 = 4 / Tier 2 = 6 / Tier 3 = 9 / Tier 4 = 12 hostesses. Wages punish hoarding economically; the cap keeps the UI honest.

**Hiring before the Scout (Tier 1)**: you start with **Aoi, Yuki, and Mia**. High buzz (9.2) brings walk-in applicants on later days — a daytime card showing type, stats, and asking commission; hire or pass. Applicants are generated. The Tier 2 **Nightlife Scout** upgrades this: pay to search the generated pool *by trait or stat*.

**Why scheduling is the mid-game**: the arrival forecast (5) tells you roughly *who* is coming tonight — trait coverage, energy budgeting, and rest rotation against that forecast is where the difficulty pyramid's second layer lives.

### 3.2 Growth: XP, Ranks, and Stats *(proposed — resolves old item 3)*

**XP is earned nightly** *(placeholder values)*: +10 per completed session · +15 per bottle popped · +10 per successful dialogue check · +5 per lady's drink.

**Rank-ups** happen at close-of-night when XP crosses the threshold *(placeholder)*: C→B 500 · B→A 1,500 · A→S 4,000. A rank-up is a small ceremony at the tally screen — and often triggers a raise demand (4.4), as in life.

**Stats grow two ways**:
1. **By use**: a successful dialogue check grants +1 to the stat used *(placeholder)*.
2. **By lessons**: Culture Lessons (3) grant +2 to the chosen stat *(placeholder)*.

**Rank caps stats**: C caps all stats at 30 / B at 45 / A at 60 / S at 80. Charisma is not trained — it derives from rank, morale, and the Stylist (2.1).

The Gala requires three S-Ranks (9.3), so the whole growth loop feeds the win condition.

---

## 4. Paying Your Staff, and Keeping Them Happy

### 4.1 How Hostesses Get Paid

Real kyabakura pay is a base wage plus commission on personal sales. We copy the real model:

- **Base wage**: per scheduled shift (3.1), whether she sells or not.
- **Commission**: she keeps a percentage of her own bottle, extension, and lady's-drink sales, deducted automatically at the moment of sale.

Commission by rank *(placeholder)*:

| Rank | Starts at | Can demand up to |
| :--- | :--- | :--- |
| C | 10% | 15% |
| B | 12% | 20% |
| A | 15% | 28% |
| S | 20% | 35% |

### 4.2 Floor Staff Wages, and Mama's Purse

- Waiters, bartenders, and Aura Staff get a flat wage automatically deducted at close each night.
- If there is not enough cash, that person is marked **"UNPAID"** and their morale drops. **Miss two nights in a row and they quit.**
- There is no rent and no game-over screen. Running out of cash means losing your people. That is the pressure.

**Mama's Purse — the soft landing** *(proposed — resolves old item 22)*: if close-of-night cash cannot cover payroll, the Mama covers the gap from her own savings — with a raised eyebrow and a one-liner. Terms *(placeholder)*: max ¥200,000 per rescue, max twice per month; repaid automatically as 25% of nightly profit until clear. While in debt to her, the Consult Mama tip gets pointed ("*Tonight, we don't extend Salarymen, hm?*"). No interest, no doom spiral — just her face at the tally screen. Chaos-comedy, not tragedy.

### 4.3 Mood (tonight) vs Morale (long-term)

Two separate meters per hostess.

**Mood** resets every night:
- Down from: difficult customers, failed dialogue choices, trouble at her table, and back-to-back sessions with no break (−5 per consecutive session after the first *(placeholder)*).
- Shown as a small icon on her roster card. Never pauses the game.
- **The key rule**: working her while her mood is red damages Morale. This is a *cost*, not a sin — sometimes the night demands it. The game states the price and lets you pay it.

**Morale** is permanent and changes slowly:
- **High (80+)**: +0.05 charisma and +5 on dialogue checks.
- **Low**: she refuses extensions and asks for raises more often.
- **Critical**: a warning conversation. If nothing improves within a week —
  - **Generated hostess**: she quits. Gone.
  - **Core cast (Aoi, Yuki, Mia…)**: she **goes on strike** — unavailable for scheduling until Morale recovers above 40 *(placeholder)* via rest, Spa Days, and Rewards. She never leaves. The story is protected; the capacity loss still hurts the business.
- Up from: gifts (Reward), Spa Days, days off, snack events, granted raises.
- Down from: repeatedly working her red, badly refused raises, and the club failing to pay floor staff (hostesses notice when the waiters go unpaid).

### 4.4 Raise Demands and Rival Clubs

- After a rank-up, a hot sales streak, or at low morale, a hostess may demand a bigger commission cut.
- Options: **Accept** / **Negotiate** (half the raise, small morale dent) / **Refuse** (morale hit — and a rival club may court her).
- **Poaching is pastel and only ever lands on generated hostesses**: the rival is *Mama Ayame of Club Hibiscus*, all silk scarves and dramatic entrances. Courted core cast members turn her down on their own ("this is my home — but *pay me properly*, Tenchō") and convert the event into a raise demand instead.
- She can never demand past her rank ceiling (4.1), so the economy stays solvable.

### 4.5 Saved for Version 2

- **Nomination (shimei)**: regulars pay to request a specific hostess — the natural base for a regulars system.
- **Dinner date (dōhan)**: a customer takes a hostess to dinner before the shift and arrives already very happy.
- **Fashion Boutique / outfit system**: dresses with gameplay bonuses and visible portrait changes (deferred v0.4 for art scope).

---

## 5. Club Upgrade Path

The club grows through four venues. Each venue now includes its **arrival profile**: how often customers walk in and the type mix. *(All numbers placeholder — resolves old item 14.)*

**How arrivals work** *(proposed)*: at door-open the night's full arrival list (times + types) is generated from the venue's profile and the calendar (9.1) — randomness lives here, in the inputs, and nowhere downstream. The **reservations preview** on the daytime dashboard shows tonight's expected *type mix* (not exact times), which is what roster prep plays against. Consult Mama sharpens it.

```text
[Tier 1: Neon Basement] ➔ [Tier 2: Velvet Lantern] ➔ [Tier 3: Sapphire Lounge] ➔ [Tier 4: Apex Penthouse]
```

### Tier 1: "The Neon Basement" (starter)
- **Look**: cozy retro pixel interior, tight basement layout, purple neon spill, cassette-warm city pop B-sides.
- **Capacity**: 3 tables, 1 bar counter. Roster cap 4.
- **Arrivals**: one walk-in every ~45s average; 80% Salaryman / 20% Trader. Weekends ×1.5 volume.
- **Crowd flavor**: local salarymen, office juniors, the neighborhood's regulars.
- **Upgrade to T2** *(placeholder)*: ¥3,000,000 + 7-day review average ≥ 80%.

### Tier 2: "The Velvet Lantern" (mid)
- **Look**: warm wood, red velvet booths, smooth jazz-fusion piano.
- **Capacity**: 5 tables, 2 bar counters, 1 semi-private booth. Roster cap 6.
- **New feature**: **The Nightlife Scout** — pay street recruiters to search the generated pool by trait or stat.
- **Arrivals**: every ~35s; 55% Salaryman / 35% Trader / 10% TV Producer.
- **Crowd flavor**: department managers, ad men, TV production crews.
- **Upgrade to T3** *(placeholder)*: ¥10,000,000 + at least one A-Rank hostess.

### Tier 3: "The Sapphire Lounge" (premium)
- **Look**: indoor waterfall walls, glass furniture, vintage city-pop vocals, light-blue wash.
- **Capacity**: 6 tables, 3 private VIP booths. Roster cap 9.
- **New feature**: **The Live Stage** — hire a jazz singer or pianist; live music adds +1 to every table's starting hearts (2.0).
- **Arrivals**: every ~30s; 35% Salaryman / 40% Trader / 15% TV Producer / 10% CEO.
- **Crowd flavor**: trading-house men, corporate lawyers, minor TV celebrities.
- **Upgrade to T4** *(placeholder)*: ¥30,000,000 + 14-day review average ≥ 90% + two A-Ranks.

### Tier 4: "The Apex Penthouse" (end-game)
- **Look**: floor-to-ceiling glass over the 1986 neon skyline, gold and marble, orchestral city pop — the night drive at the top of the world.
- **Capacity**: 8 tables, 4 luxury super-VIP suites. Roster cap 12.
- **New feature**: **The Global Import Menu** — ultra-expensive vintage bottles for massive single-night paydays.
- **Arrivals**: every ~25s; 20% Salaryman / 35% Trader / 20% TV Producer / 25% CEO.
- **Crowd flavor**: international executives, land developers, legendary "Whales."

---

## 6. Customer Types & Matchmaking

The core skill of the game: read who just walked in, and seat the right hostess.

### 6.0 The Two Layers *(proposed — resolves the frame of old item 7)*

Matchmaking runs on two visible layers:

1. **Trait tags — the seating layer** (Yakuza 0 style). Every hostess has one personality trait; every arriving customer displays a **wanted trait** and (sometimes) a **disliked trait**. Match = +1.0 starting hearts; dislike = −0.5 (2.0). Read the icon, seat the tag.
2. **Stats — the conversation layer.** Hostess stats are **Empathy / Wit / Refinement** (the only three; "Pop Culture Knowledge" from v0.3 is gone). Stats gate dialogue choices (7.4) and set the comfort ceiling (2.0).

**The cozy six traits** *(proposed, replacing Y0's set)*: **Cute · Elegant · Funny · Party · Clever · Cool**.

- **Source**: born with one trait (rare generated hostesses have a main + sub). The Scout searches by trait. Traits do not come from items.
- **Core cast traits** *(proposed)*: Aoi = Elegant · Yuki = Cute · Mia = Clever.
- **Best Friends**: fixed chemistry pairs within the core cast (and rare generated pairs). Seated at *adjacent* tables: both gauges +10%. Chains of three power the Legendary Synergy achievement (9.5).
- **Bond levels (1–5)**, raised by Rooftop Cafe Chats: each level unlocks a backstory vignette; Bond 3 grants +5 to all her dialogue checks (she trusts your read); Bond 5 unlocks her **Signature Move** — once per night, auto-succeed one dialogue check at her table *(proposed — detail session still owed, 14-B #1)*.

### Type 1: The Tired Salaryman (common, from Tier 1)
- **Wants**: to vent about the office over a cheap highball and be listened to. Wanted trait: usually **Cute** or **Funny**.
- **Best stat**: Empathy.
- **The trap**: tiny budget. Push bottles early and his happiness crashes; he leaves angry. His gauge only pops on a well-played, extended visit (2.1) — but his seat charge, house drinks, and lady's drinks (2.5) mean patience still pays.

### Type 2: The Hotshot Trader (uncommon, Tiers 2+) *(re-themed from "Tech Exec")*
- **Wants**: energy. Fresh off the trading floor, jacket over one shoulder, bragging about the Nikkei and the new car. Wanted trait: usually **Party** or **Funny**.
- **Best stat**: Wit.
- **The trap**: he drinks *fast*. A hostess with low Alcohol Tolerance and no Drink Craft will pass out at his table. Upside: he never notices The Switch. The safest table for mocktails.

### Type 3: The TV Producer (uncommon, Tiers 2+) *(new — begins old item 23)*
- **Wants**: to feel like the most interesting man in the room; casts his shows from bar stools. Wanted trait: usually **Clever** or **Elegant**.
- **Best stat**: Wit.
- **The hook**: leaves loud. A happy exit (hearts ≥ 4) grants **+buzz** (9.2) on top of his review — he talks about you on the airwaves. An unhappy Producer is equally loud: −buzz.

### Type 4: The Old-Money CEO (rare, Tiers 3–4)
- **Wants**: quiet, refined company. Speaks softly, spends enormously. Wanted trait: **Elegant** or **Cool**.
- **Best stat**: Refinement.
- **Trap 1**: hates noise. An unresolved incident at the adjacent table costs him double hearts (2.0).
- **Trap 2**: sharp eyes. The Switch penalty doubles at his table unless she has Iron Grace or high Refinement (2.3). He expects her to really drink with him.

*Full Vision adds*: the Banker (nervous, deep pockets), the Enka Singer, the Land Developer. [Full Vision]

---

## 7. Popups: Which Ones Pause the Game

### 7.1 The Rule (locked)

**If a popup asks the player to make a choice, the whole club pauses.** Every clock, gauge, energy bar, and waiter freezes. If something resolves by itself, the game never pauses for it. Two popups queue and appear one at a time, oldest first.

Why: reading and choosing should never be a race. The pressure comes from the decisions, not from reading speed.

*(Clarified v0.4)*: **micro-task opportunities** — the lady's-drink bubble (2.5) — are not choices; they are one-click, icon-only, optional, and expire harmlessly. They never pause and never punish.

### 7.2 Popups That Pause (a choice is needed)

| # | Popup | When it happens | The player's options |
| :--- | :--- | :--- | :--- |
| 1 | **Active Listening** | A customer opens up mid-session | Dialogue menu with stat checks (7.4). **Limit: 1 per session, 2 if extended.** Never two tables within 5 seconds of each other |
| 2 | **Extend or close?** | The session clock hits zero | [Extend +30 min (fee)] / [Close the table]. If her mood or morale is low she may refuse to extend — the popup shows her state |
| 3 | **Impatient Customer** | His drink is stuck in the pipeline too long | Comp him a snack (¥) / Hostess apologizes (small hearts loss) / Ignore (hearts keep dropping until served) |
| 4 | **Drunk Troublemaker** | Random arrival-side event (Bouncer −40%) | Bouncer ejects him (session ends early, he still pays) / Hostess calms him (Empathy check) / Do nothing (adjacent tables lose hearts — disastrous next to a CEO) |
| 5 | **Angry Customer** | Bad match or failed check | Swap the hostess (his hearts cap at 3.0 this session) / Discount his bill / Stand your ground (he leaves toward a negative review — grumpy icon shows it) |

### 7.3 Things That Never Pause the Game

Chat bubbles and emotes · toasts · gauge pops (*cha-ching!*) · house drink orders · lady's-drink bubbles · waiter call icons · customers arriving and leaving · low-energy and bad-mood warning icons · a hostess passing out (banner + chaos-comedy pratfall — no decision, so the floor keeps moving).

### 7.4 Active Listening Example (era-checked)

```text
+---------------------------------------------------------------------------------+
|  CUSTOMER (Salaryman): "Man... my section chief blamed me for HIS ledger        |
|                         mistake in front of the whole department today..."      |
+---------------------------------------------------------------------------------+
|  [CHOICE A: "That's terrible! Everyone can see how hard you work." ]            |
|  -> (Needs: Empathy 30+)                                                        |
|  -> Great success! +1.5 Hearts. The gauge speeds up.                            |
|                                                                                 |
|  [CHOICE B: "Maybe it's time your office bought one of those NEC computers."]   |
|  -> (Needs: Wit 20+)                                                            |
|  -> Neutral. +0.5 Hearts. Customer says, "Yeah... maybe..."                     |
|                                                                                 |
|  [CHOICE C: "Let's forget about work! Cheers to a fun night! *Clink*"]          |
|  -> (Needs: nothing)                                                            |
|  -> Miss. -0.5 Hearts. He feels ignored. The hostess loses energy.              |
+---------------------------------------------------------------------------------+
```

Correct choices show sparkle animations and floating smile emotes over the booth, keeping the mood cozy even under pressure.

---

## 8. Backstage Events (between day and night)

Small story vignettes (cel portraits, AA staging) that fire during the day-to-night transition, so they never touch the pause rule. Each is a money-versus-morale choice. Core cast only.

### "The Birthday Showcase Sabotage"
It is Yuki's birthday showcase tonight, but Mia spilled an iced café au lait on Yuki's custom dress. Yuki is crying backstage.
- **A: Lend her a spare vintage dress from storage.** (¥30,000. Yuki gets "Grateful": +20% charisma tonight. Mia loses 15 energy from guilt.)
- **B: The basic backup uniform.** (¥0. Yuki's mood drops, and her tables cap at 4 hearts tonight.)
- **C: Rush-order professional styling.** (¥80,000. Yuki and Mia gain "Teamwork": +10% gauge speed when seated at neighboring tables.)

### "The Midnight Snack Raid"
The team is wiped out after a holiday weekend. They ask the club to sponsor a big street-food delivery.
- **A: Treat everyone.** (¥15,000. All staff start with +25% energy and "Sugar Rush": dialogue popups resolve 10% faster. Small morale gain.)
- **B: Green tea and rice crackers.** (¥2,000. No energy change. The girls grumble to the neighborhood gossip circuit and the weekly buzz dips slightly.)

*(MVP target: ~8 events. Content counts: 14-B #5.)*

---

## 9. The Campaign: Calendar, Reviews, and Winning

### 9.1 The Calendar *(new — resolves old item 19)*

**The campaign is one compressed year: 4 months × 28 days = 112 days.** Each month is a season — **Spring · Summer · Autumn · Winter** — ending on New Year's Eve. *(Supersedes v0.3's ~60-day guess. Target play time ~10–13 hours.)*

- **Week rhythm**: Fridays and Saturdays run ×1.5 arrival volume *(placeholder)* and richer mixes. The Friday achievements (9.5) key off this.
- **Seasons** shift ambience (cherry blossoms at the door, summer festival yukata night, autumn rain, year-end lights) and the event calendar.
- **Marquee dates** *(slots reserved — event-to-date mapping is an open item, 14-B #2)*: cherry-blossom viewing (Spring), summer festival & Obon (Summer), moon-viewing (Autumn), **bōnenkai season** (year-end salaryman floods, all Winter), **Christmas Eve** (the bubble's biggest date night), and the **Golden Star Gala on New Year's Eve — Day 112**.
- Nightly greeting ritual (1.5) dresses up on marquee dates.

### 9.2 Reviews & Buzz *(proposed — resolves old item 5)*

**Reviews**: every departing customer leaves one, deterministically from his exit Hearts (2.0): ≥4.0 positive / 2.5–3.9 neutral / <2.5 negative. A customer trending negative shows a grumpy icon while still seated — every bad review is announced before it lands, and can be fixed at the table.

**The Gala metric**: trailing **14-day average of positive-review share**, shown on the dashboard at all times. Target: ≥95% (9.3). *(Confirmed over "14 perfect days in a row" — one unlucky night can no longer erase two weeks.)*

**Buzz** (weekly, 0–100): the word-of-mouth score — gossip circuits, nightlife magazine blurbs, TV mentions. Updated at each week's close from the review average, TV Producer exits, and events. Effects, visible on the dashboard: next week's walk-in volume (±20% *(placeholder)*) and the chance-weighting of rare customer types in arrival generation. High buzz also brings walk-in applicants (3.1).

### 9.3 Main Goal: "The Golden Star Gala"

Become the No. 1 Luxury Lounge of the Year, crowned on New Year's Eve. Four requirements:
1. Own the Tier 4 club (The Apex Penthouse).
2. Raise at least three hostesses to S-Rank.
3. Hold the 14-day positive-review average at ≥95%.
4. Pass the surprise inspection by the mysterious **"Nightlife & Gourmet Critic."**

**The Critic** *(proposed — resolves old item 21)*: once requirements 1–3 are met, the Mama warns you: *"He'll come within the week."* On one of the next 7 nights, an unassuming man in an old coat takes a table — his tell, for attentive players: **he orders green tea first**. He is scored on his session, all rules visible in hindsight: exit hearts ≥ 4.5, no unresolved incident at an adjacent table, no drink Jammed over threshold at his table. Pass → the Gala fires on the next New Year's Eve marquee. Fail → he shrugs, "*a promising room*," and returns the following week. No punishment beyond the wait.

### 9.4 After the Credits

**Credits → endless.** The Gala plays, the credits roll over the OP reprise, and the club reopens the next evening — same save, endless seasons, achievements and collections as the long tail. The bubble never pops.

### 9.5 Fun Side Achievements

- **"The Tea Party"** *(redefined v0.4)*: finish a Friday night with revenue ≥ ¥100,000 in which **no alcohol was served** — every lady's drink a mocktail via The Switch, and zero bottle pops. *(Reward: pastel-green velvet couch skin.)*
- **"Legendary Synergy"**: seat three Best-Friends-linked hostesses at neighboring tables and trigger a chain of three bottle orders in one night. *(Reward: golden record player decor.)*
- **"The Sleepy Lounge"**: finish a full-house Friday with nobody passing out. *(Reward: cat-ear headbands — portrait accessory. [Full Vision for floor-sprite overlay])*

---

## 10. First 10 Minutes: Tutorial Script *(rewritten v0.4)*

**Cold open**: the OVA-style opening (stills-with-motion in v1, 1.5) — 1986, neon, city pop — ends on a hand pushing the club door. Match-cut: the door opens in-engine.

### Act 0: Name & Face
A paper contract on a desk, a pen, and two staff photos. *Player enters a name and picks one of two avatars (M/F).* The pen signs; the Mama's hand stamps the hanko beside it.

### Act I: The Inheritance (Daytime)
- **Visual**: dim basement bar, boxes in corners, dusty cassette lofi.
- **Mama Reiko** *(name placeholder)*, silk scarf, unimpressed, warm: *"So. You're the nephew—ah, forgive me—the new* Tenchō. *Your uncle left me this basement, three good girls, and his debts of gratitude. I pour the wisdom; you make the calls. Deal?"*
- **Prompt**: *Open the [Daytime Dashboard].*
- **Mama**: *"First lesson: the club is only as strong as its people. Mia worked herself flat moving boxes yesterday. Send her to the spa — money spent on your girls is never wasted."*
- **Prompt**: *Drag Mia's card into [Spa Day] (¥20,000, −1 AP).*
- **Mama**: *"Good instinct. Now — set tonight's roster. All three girls. A small club has no bench."*
- **Prompt**: *Confirm the roster. Open the doors.*

### Act II: Irasshaimase (Night)
- **Visual**: the neon sign hums on. The line forms — Aoi, Yuki, Mia bow in unison: **"Irasshaimase!"** First walk-in: a Salaryman icon, with a wanted-trait icon: **Cute**.
- **Mama**: *"Read him. Office man, tired eyes, wants someone sweet who'll listen. Yuki-chan, don't you think?"*
- **Prompt**: *Drag Yuki (Cute, Empathy) onto Table A.*
- **Visual**: hearts start at 2.5 (match bonus shown as **+1.0 ♥**), session clock 60s, empty Bottle Gauge.
- **Mama**: *"See the hearts? Happy guests fill that little bottle gauge faster. Watch."*

### Act III: The First Conversation, the First Bottle
- **Visual**: after 10 seconds, a glowing speech bubble. **The whole club freezes.**
- **Mama**: *"He's opening up. Everything waits when there's a choice to make — take your time. Always."*
- *Options: Choice A (Empathy check, success) / Choice B (Wit check, neutral).* **Player picks A.**
- **Visual**: sparkles; hearts jump. A `🥂 [!]` bubble appears — **Mama**: *"Quick, that little glass — he wants to buy her a drink. Just click it. Small money, but small money is rent— ah. Forget I said rent."* The gauge fills and **pops** — *Cha-ching!* — bottle served, Yuki toasts, a sliver of her energy drains. *(Tutorial night runs scripted accelerated gauge values; the 2.1 formula resumes from night 2.)*
- **Mama** *(sparkly eyes)*: *"There it is. Bottles are the jackpot; the seat charge and the little drinks are the salary. Now finish the night, and we count it* together.*"*

---

## 11. Art & Audio Direction

### 11.1 Visual Identity Anchor

- **Duality**: pixel-art dollhouse floor (16-bit warm neon) × **late-80s cel-anime portraits** for all dialogue, vignettes, and character art. Touchstones for *feel, never copy*: Char's Counterattack (Nanai), Golden Boy, early Evangelion. Soft faces, cel shading, muted era palettes, VHS-warm grading.
- **Proportions**: grounded and balanced. No exaggerated fan-service anatomy — elegance over exposure, per the pastel ceiling and period-straight rule.
- **Presentation constraint (binding)**: period-authentic 1986 throughout — fashion, hair, signage, tech (no smartphones, no flatscreens; CRTs, cassettes, brick phones for the Trader). Classical presentation, no contemporary editorializing.
- **Emotes**: expressive floating pixel emotes carry the floor's feelings (the cozy juice layer); portraits carry the story's.

### 11.2 Pixel-Art Prompts (era-corrected)

- **Prompt 1 (Tier 1 Venue)**: `Cozy retro pixel art, 16-bit, interior of a small underground Japanese lounge bar in 1986, purple and pink neon ambient lighting, low ceilings, three leather booths, wooden bar counter, cassette deck behind the bar, warm and inviting, side-scrolling management game style, high detail --ar 16:9`
- **Prompt 2 (Tier 4 Venue)**: `Elegant luxury penthouse lounge interior, pixel art, 16-bit, floor-to-ceiling glass windows over the neon Tokyo skyline of 1986, bubble-era opulence, gold and dark marble, upscale booths, grand piano, city pop aesthetic --ar 16:9`
- **Prompt 3 (Tired Salaryman)**: `Pixel art character sheet, 16-bit, Japanese salaryman 1986, boxy 80s suit, loose tie, expressions: tired, sighing, drinking happily, smiling with floating heart icon, cute stylized game asset, isolated background`
- **Prompt 4 (Elite Hostess, S Rank)**: `Pixel art character asset, 16-bit, elegant Japanese hostess 1986, vintage evening dress, sleek updo, expressions: welcoming smile, laughing, pouring champagne, winking with sparkle emote, late-80s anime styling, isolated background`
- **Prompt 5 (Portrait style test)**: `1980s cel anime portrait, Japanese hostess in evening dress, soft cel shading, muted palette, film grain, style of late-80s OVA animation, bust shot, warm club lighting, tasteful and elegant --ar 3:4`

### 11.3 Music & Sound *(resolves old item 27)*

- **Identity**: original OST in **city pop / 80s J-fusion** style (era tracks are unlicensable at this budget; the future-funk composer scene is the hiring pool). One **vocal theme** for the OP/credits [Full Vision commission].
- **Per tier**: T1 cassette-warm city pop B-sides → T2 smooth jazz-fusion piano → T3 vintage city-pop vocal era → T4 orchestral "night drive at the top of the world."
- **SFX bar**: Dave the Diver — chunky, punchy, warm. The *cha-ching* of a bottle pop is the game's signature sound and gets tuned like an instrument. Era-flavored foley: cassette clunks, rotary dials, ice in crystal, the door chime before "Irasshaimase!"
- **Mix rule**: BGM ducks under vignette dialogue blips (AA-style voice beeps *(proposed)*).

---

## 12. Save File Format (reference, JSON)

```json
{
  "save_version": "0.4.0",
  "timestamp": "2026-08-05T14:30:00Z",
  "profile": {
    "player_name": "Ming",
    "avatar_id": "avatar_f_01",
    "club_name": "Neon Dreams",
    "calendar": { "month": "Winter", "day": 12, "campaign_day": 96, "post_credits": false },
    "action_points_remaining": 3
  },
  "economy": {
    "club_cash": 1450000,
    "total_revenue_earned": 8420000,
    "current_venue_tier": 2,
    "mamas_purse": { "outstanding": 0, "rescues_this_month": 0 },
    "weekly_buzz": 62,
    "review_window_14d": { "positive": 121, "neutral": 9, "negative": 3 },
    "floor_staff_payroll": [
      { "staff_id": "w_ken", "role": "waiter", "wage": 1500, "unpaid_nights": 0, "morale": 80 },
      { "staff_id": "b_taro", "role": "bartender", "wage": 4000, "unpaid_nights": 1, "morale": 55 }
    ]
  },
  "club_state": {
    "active_decor_skins": { "couch_skin_id": "velvet_red_02", "music_player_id": "vintage_vinyl" },
    "unlocked_menu_items": ["green_tea_pot", "house_highball", "premium_craft_gin", "sparkling_rose"]
  },
  "hostess_roster": [
    {
      "hostess_id": "h_yuki_01",
      "name": "Yuki",
      "is_core_cast": true,
      "trait": "Cute",
      "rank": "S",
      "experience_points": 4500,
      "current_energy": 82.5,
      "mood": 70,
      "morale": 85,
      "bond_level": 3,
      "status": "Ready",
      "scheduled_tonight": true,
      "consecutive_nights": 2,
      "commission_cut": 0.22,
      "drink_craft_tier": 3,
      "iron_grace_used_tonight": false,
      "pending_hungover": false,
      "stats": { "empathy": 45, "wit": 35, "refinement": 50, "alcohol_tolerance": 60 },
      "unlocked_backstory_nodes": [1, 2, 3]
    },
    {
      "hostess_id": "h_gen_0113",
      "name": "Sakura",
      "is_core_cast": false,
      "trait": "Party",
      "rank": "B",
      "experience_points": 1200,
      "current_energy": 12.0,
      "mood": 30,
      "morale": 62,
      "bond_level": 0,
      "status": "Backstage",
      "scheduled_tonight": true,
      "consecutive_nights": 4,
      "commission_cut": 0.14,
      "drink_craft_tier": 1,
      "iron_grace_used_tonight": false,
      "pending_hungover": true,
      "stats": { "empathy": 20, "wit": 40, "refinement": 15, "alcohol_tolerance": 25 }
    }
  ],
  "unlocked_achievements": ["ach_tea_party", "ach_first_bottle"]
}
```

*(Removed from v0.3: `equipped_items` — outfit system deferred. Added: avatar, calendar, trait, bond, scheduling, buzz, review window, Mama's Purse, core-cast flag.)*

---

## 13. Steam Achievement Cards

### Card 1: "The Tea Party" *(redefined)*
```text
+-------------------------------------------------------------------------+
| [🎨 ICON: A pixel-art, pastel-green teapot surrounded by sparkle stars] |
|                                                                         |
| **THE TEA PARTY** (Hidden Achievement)                                  |
| *Flavor*: "Who needs bubbles when you have dynamic conversation?"       |
|                                                                         |
| **Requirement**: Finish a Friday night with revenue over ¥100,000 in    |
| which no alcohol was served — every lady's drink a mocktail via The     |
| Switch, and not a single bottle popped.                                 |
|                                                                         |
| [🔓 UNLOCKED] -> Reward: "Mint Velvet Couch Skin" added to inventory    |
+-------------------------------------------------------------------------+
```

### Card 2: "Legendary Synergy"
```text
+-------------------------------------------------------------------------+
| [🎨 ICON: Three pixel-art champagne glasses clinking with neon trails]  |
|                                                                         |
| **LEGENDARY SYNERGY**                                                   |
| *Flavor*: "The ultimate performance from the ultimate team."            |
|                                                                         |
| **Requirement**: Seat 3 hostesses linked by "Best Friends" chemistry    |
| at neighboring tables, triggering a chain of three bottle orders in     |
| one night.                                                              |
|                                                                         |
| [🔓 UNLOCKED] -> Reward: "Golden Record Player" cosmetic unlocked       |
+-------------------------------------------------------------------------+
```

### Card 3: "The Sleepy Lounge"
```text
+-------------------------------------------------------------------------+
| [🎨 ICON: A tiny pixel-art black cat sleeping soundly on a bar stool]   |
|                                                                         |
| **THE SLEEPY LOUNGE**                                                   |
| *Flavor*: "A smooth night without a single drop spilled."               |
|                                                                         |
| **Requirement**: Finish a full-house Friday night without a single      |
| hostess passing out (nobody reaches zero energy).                       |
|                                                                         |
| [🔒 LOCKED: Progress 75%] -> Reward: "Cat Ears" portrait accessory      |
+-------------------------------------------------------------------------+
```

---

## 14. Open Questions & To-Do List *(rebuilt v0.4)*

### 14-A. Resolved this version — pending Ming's review of the *(proposed)* designs
1. ~~Hearts~~ → **2.0** *(proposed)* — start/drift/ceiling/events/caps/review mapping.
2. ~~Non-bottle money~~ → **2.5** *(proposed)* — seat charge, house drinks, lady's drinks micro-task.
3. ~~Hostess growth~~ → **3.2** *(proposed)* — XP sources, rank thresholds, stat-by-use + Culture Lessons, rank caps.
4. ~~Scheduling~~ → **3.1** *(proposed)* — nightly roster, wages, consecutive-nights rule, day-off recovery.
5. ~~Reviews & hype~~ → **9.2** *(proposed)* — hearts→review mapping, 14-day window, weekly buzz effects.
6. ~~Benched hostesses~~ → **1.3** *(proposed)* — 0.4 energy/sec backstage.
7. ~~Trait frame~~ → **6.0** *(proposed)* — two layers, cozy six, sources, Best Friends, Bond ladder. **Detail session still owed** (see 14-B #1).
8. ~~Last seating~~ → **decided yes**, midnight (1.1).
9. ~~Roster hoarding~~ → **both levers** (3.1): wage + tier cap.
10. ~~Extensions~~ → confirmed one max; fees in 1.1 *(placeholder)*.
11. ~~Review target~~ → confirmed 14-day trailing average (9.2).
12. ~~Hostess origin~~ → **hybrid** (grill): written core + generated pool.
13. ~~Platform & price~~ → **paid Steam, $10–15** (grill). Currency ¥ *(proposed)*.
14. ~~Arrival tables~~ → per-tier profiles in **5** *(placeholder)*, inputs-only generation.
15. ~~Bottle prices & toast costs~~ → **2.2** *(placeholder 4-tier list)*.
16. ~~Early pull~~ → **1.3** *(proposed)* — no extra penalty; review from current hearts.
17. ~~AP scaling~~ → **3** *(proposed)* — 3/4/5/6 by tier.
18. ~~Pre-Scout hiring~~ → **3.1** *(proposed)* — start Aoi/Yuki/Mia; buzz-driven applicants.
19. ~~Calendar~~ → **9.1** — 4×28, seasons, marquee slots.
20. ~~Tier costs~~ → **5** *(placeholder)*.
21. ~~The Critic~~ → **9.3** *(proposed)*.
22. ~~Hitting ¥0~~ → **Mama's Purse, 4.2** *(proposed)*.
23. ~~Customer variety~~ → **TV Producer added** (6); Banker/Enka Singer/Developer tagged [Full Vision].
24. ~~One-pager~~ → written (front matter).
25. ~~Design pillars~~ → written (Vision & Pillars).
27. ~~Music direction~~ → **11.3**.

### 14-B. Still open — needs a decision or a session
1. **Trait & Bond detail session**: confirm the cozy six names, dislike-trait distribution, Bond numbers, Signature Move design, Best Friends pairs. (Direction set; numbers and content are not.)
2. **Event-to-date mapping**: place the marquee events and the ~8 backstage events on the 112-day calendar.
3. **Currency**: confirm ¥ (all v0.4 numbers assume it).
4. **Naming pass**: "Neon Nights" is a working title. Also: Mama's name ("Reiko" is a placeholder), rival club name, venue names sanity-check against era.
5. **Content counts / scope table** (old item 26): hostess pool size, dialogue bank size per type, event count, bottle SKUs — the MVP column decides the months timeline. Draft next.
6. **The balance pass**: every *(placeholder)* number, in one sitting, once systems are approved — wage/revenue curves per tier, XP pacing to 3 S-Ranks by Winter, buzz multipliers.
7. **OP commission budget** [Full Vision]: vocal theme + animated opening — get quotes, decide timing.
8. **Deck pass timing** [Full Vision]: after launch stability.
9. **Tutorial scripted values**: exact accelerated gauge numbers for the tutorial night.
10. **Playtest question**: is the 10-second lady's-drink window comfortable at 8 tables, or does Tier 4 need 12–15s? (Attention-rescue tuning.)

### 14-C. Deferred by design (not open — decided "later")
- **Outfit / Fashion Boutique system** (post-launch: dresses, portrait variants, gameplay bonuses).
- **Nomination (shimei)** and regulars system (V2).
- **Dinner date (dōhan)** (V2).
- **Additional customer types** beyond the four (Full Vision).
- **Fully animated OP** (post-launch marketing beat; v1 ships stills-with-motion).

---

**Suggested order of attack**: review every *(proposed)* tag above → 14-B #1 (traits detail) → #5 (content counts, which sets the real MVP) → #2 (event mapping) → #6 (the balance pass) → build.
