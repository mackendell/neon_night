# Project: Neon Nights (working title) — Bubble-Era Kyabakura Tycoon
**Genre:** Cozy Business Management Sim / Tycoon / RPG Lite
**Setting:** Tokyo, 1986. The bubble economy at full glow — and in this game, it never pops.
**Aesthetic:** Pixel-art club floor × late-80s cel-anime portraits · City pop / 80s J-fusion OST · Expressive character emotes
**Doc Version:** v0.5 (2026-08-05)

---

## How to read this document

Every system is written the same way: **what it is, when it happens, and the numbers**. Short "Why:" notes explain the reasoning only where it matters. If the save-format JSON near the end ever disagrees with the design sections, the design sections win.

Two kinds of tags appear throughout:

- *(placeholder)* — the rule is decided, the number is a first guess awaiting the balance pass.
- **[MVP]** / **[Full Vision]** — scope tags per the months-timeline deal: every system is either in the first shippable build or explicitly not. Untagged systems are [MVP].

*(The v0.4 "(proposed)" tag is retired: every proposed system was reviewed and ruled on 2026-08-05. What survived is now design; what changed is in the changelog.)*

**Mark legend** (used everywhere): **◎ excellent · ○ good · △ weak · ✕ hopeless.** A hostess's six trait marks are the heart of the game — see 6.0.

## Changelog

**v0.5** — The trait-vector redesign + full review ruling pass (2026-08-05, sessions 1–2):
- **Hearts → Happiness (2.0)**: same 0–5 scale and hooks, new face: emoji escalation (😠→😐→🙂→😄) + 5-notch bar. Starting value now comes from a **mark × mood matrix**; comfort ceiling now comes from **marks**; **Happiness never drifts down** (freeze rule).
- **Six graded traits replace Empathy/Wit/Refinement entirely (6.0)**: **Cute · Sweet · Sexy · Fun · Elegant · Clever**, every hostess marked ◎/○/△/✕ in all six. The roster card IS the compatibility grid. Alcohol Tolerance survives as the one numeric stat. Dialogue checks become trait checks; Culture Lessons train marks; **rank now caps ◎ capacity** instead of stat values. ✕ IS the dislike — separate dislike icons and type-lore dislikes are gone.
- **Innate-◎ Sexy rule**: Sexy trains to ○ (poise); **◎ Sexy is born, never trained** — the Scout's white-whale.
- **Bond system CUT; Signature Move killed.** Rooftop Cafe Chat removed from the day menu. Backstory vignettes survive, now fired by **progression milestones** (DtD-style), not a groomed meter. The orphaned "+5 dialogue check" bonuses (Bond 3, Morale 80+) are gone — checks are pure mark thresholds.
- **Review rulings**: 2.1 Charisma **accepted as written** (derived "status, not talent"; both alternative levers declined). 2.5 accepted + three fixups (any-order self-throttle wording; Producer holes filled — extension fee ¥12,000, Base Fill 1.2; lady's-drink window named as a tiered knob). 4.2 accepted + two pins (shortfall past Mama's cap → the **"Who waits tonight?"** choice; no venue upgrades while in her debt). 9.3 accepted + the **masquerade spec** (Salaryman cover icon, true wanted trait, layered coat/green-tea tells, campaign-never-fails timeline).
- **Nine quick-accepts confirmed**: ¥ currency · 45s patience · early-pull-no-penalty · backstage 0.4/s · AP 3/4/5/6 · 3.1 scheduling · arrival model (5) · 9.2 reviews & buzz · voice beeps.
- **New front matter**: "Design for the wiki" principle added to Vision. Full hostess & floor-staff **attribute sheet** added to 6.0.
- **Art rule replaced (11.1)**: "elegance over exposure" is dead; the line is now **"the line is the camera, not the neckline"** — adult grounded anatomy, glamour in, no leering framing. Sexy-register portrait prompt added to 11.2.
- Balance-pass docket seeded (14-B #5): tier-cost vs. throughput curve is ~5× off; line-item prices are era-plausible.

**v0.4** — The alignment rewrite. Product of an 8-round vision grill: era locked (1986 forever), One-Pager + Vision & Pillars, the Mama + avatar select + "Irasshaimase" ritual, 4×28 calendar, boutique deferred, proposed systems for all old open questions, rules of the fiction, v0.3 catches fixed.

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
| **MVP** | The night-shift floor puzzle, 4 customer types, 4-tier club arc, core cast of 4 + small generated pool, the six-trait vector, ~8 backstage events. If it isn't on this line, it ships later |

## Vision & Pillars

**The spine: tycoon first.** This is a business puzzle wearing a warm coat. The people-systems exist to make the economy interesting; optimal play may occasionally be a little ruthless, and the game never moralizes at the optimizer. Cozy is the **UX contract** and the **aesthetic** — never the incentive structure.

**The UX contract (binding pillars):**

1. **Never punish in real-world time.** No lockouts, no timers that outlive a session.
2. **Nothing permanent without a warning.** Every lasting consequence announces itself first.
3. **Choices pause the game.** Reading is never a race; pressure comes from decisions, not reflexes.
4. **Visible bars, never dice.** Progress is deterministic and watchable. Randomness lives **only in inputs** (who walks in, which events fire); everything downstream of an input is deterministic and visible.
5. **Money pressure comes through people, not landlords.** No rent, no game over. Failing to pay staff — and losing them — is the pressure.

**The difficulty pyramid.** A night is won or lost at three altitudes before execution matters: **Economy** (weeks — long-term health buys access to better staff) → **Roster prep** (days — field a bench with mark coverage for the expected crowd, while managing fatigue and mood) → **Matchmaking** (minutes — play the hand you built) → **Attention** (seconds — the rescue layer; sharp eyes salvage a night your prep fumbled). *You win the night during the day.*

**Design for the wiki.** Depth comes from deterministic combinatorics — tradeoffs, thresholds, synergies, unlock chains — never from hidden randomness. The bar: a fan should be able to build the wiki table for every system from what the game shows (Y0 dress-puzzle / Dave the Diver wiki culture). If the table can't be built, the system isn't finished.

**The sacred core.** If scope ever forces a choice, the night-shift floor puzzle survives at full quality. Meta and story scale around it. Scope tiebreaker question: *"What would Kairosoft cut?"*

**Rules of the fiction:**
- **1986 forever.** The bubble never pops. The campaign and endless mode live in an eternal golden evening.
- **Pastel ceiling.** The heaviest on-screen beat is a spilled drink on a showcase dress. The industry's rough edges do not exist in this world.
- **Chaos-comedy failure.** Bad nights are funny — trays drop, everyone pouts theatrically, the tally screen winces with you.
- **Warm ambiguity.** Story scenes may flutter; there are no romance mechanics, confessions, or dating.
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
| Extension fee | *(placeholder)* Salaryman ¥8,000 / TV Producer ¥12,000 / Trader ¥20,000 / CEO ¥50,000 |
| Last seating | **Decided**: no new customers walk in after 12:00am. Tables in session finish normally, even past 1:00am. |

Why this matters: each table serves about 3 to 4 customers per night, so every seat counts. Extending a cheap customer at 10pm might block a rich one from walking in. Extending anyone after midnight is free money, because nobody new is coming anyway.

> **Currency (confirmed)**: all money is ¥, converted from v0.3 at $1 ≈ ¥100 for continuity. All figures remain *(placeholder)* until the balance pass.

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
|  | 😄 ▮▮▮▮▯ | 🥂 [!]   |    | 🙂 ▮▮▮▯▯ |           |       |  [🌸 MAMA'S NOTE]        |
|  +---------------------+    +---------------------+       |                          |
+--------------------------------------------------------------------------------------+
| [4. ACTIVE STAFF AURAS]                                                              |
| 🛡️ Bouncer: Troublemaker Chance -40% | 💄 Stylist: Hostess Charisma +15%             |
+--------------------------------------------------------------------------------------+
```

Every occupied table always shows three things: the session countdown, the Bottle Gauge (2.1), and the customer's Happiness (2.0) as an emoji face + 5-notch bar. A `🥂 [!]` icon marks a live lady's-drink opportunity (2.5).

**PIPELINE**: a three-state health readout of the drink delivery chain — **Smooth** (no waiter queued at the bar), **Busy** (1–2 queued), **Jammed** (3+ queued or any order older than 20s). Jammed is the early warning for Impatient Customer popups (7.2).

### 1.3 The Rules on the Floor

- **Seating**: Drag a hostess card from the roster onto a customer's table. Each arriving customer displays his **type icon** and his **wanted-trait icon** (6.0) while waiting. *(There is no separate dislike icon — a hostess whose mark in his wanted trait is ✕ is the dislike; the roster card shows it.)*
- **Patience while waiting**: an unseated customer waits 45 seconds, visibly fidgeting for the last 15, then leaves (counts as a negative review, 9.2). The Mama calls out "guest waiting!" once. *(placeholder number)*
- **Session clock**: Each table counts down 60 seconds. At zero, a popup appears and the game pauses: the customer either pays and leaves, or offers to extend. Extending = extension fee + 30 more seconds of session (gauge keeps running). One extension max.
- **Pulling a hostess early**: The player can remove a hostess mid-session. The customer pays everything so far (seat charge + drinks + bottles) and leaves; his review is generated from his Happiness at that moment (9.2), so pulling at high Happiness is safe. Leftover session time and gauge progress are lost. There is no additional penalty.
- **Energy**: A hostess loses a little energy from table time (0.02/sec) and a lot from Toasts (2.2). At 0 energy she passes out: done for the night, **"Hungover"** tomorrow (lower charisma, lower max energy) unless the Driver (2.4) or a Spa Day (3) clears it. Passing out is staged as chaos-comedy (dramatic swoon, catch by a waiter, sympathetic "ehhh?!" from the table) — a banner, never a pause.
- **Backstage recovery**: benched or pulled hostesses recover **0.4 energy/sec** backstage *(placeholder)*. A 60-second rest ≈ +24 energy. This is what makes rotation and early pulls a real strategy, not just damage control.

### 1.4 Waiters and Bartenders (Dave the Diver style, locked)

Drinks are physically carried around the club by staff who move on their own. The player never controls their paths. You hire them and they do their job, exactly like the chefs and waiters in Dave the Diver.

1. **Order**: The Bottle Gauge pops, a house drink is ordered (2.5), or a lady's drink is accepted. A "Call Waiter" icon appears over the table.
2. **Pickup**: A free waiter walks to the table, takes the order, then walks to the bar.
3. **Prep**: The bartender mixes while the waiter waits. Expensive bartenders finish almost instantly (and hide mocktail swaps, 2.3). Cheap bartenders are slow, so waiters pile up — PIPELINE goes Jammed.
4. **Delivery**: The waiter serves. The sale is counted.

Waiters improve in two ways: **Speed** (walk pace) and **Tray size** (2–3 orders per trip). House drinks (2.5) keep this pipeline visibly busy from Tier 1 onward, so the staffing difference is felt all game.

### 1.5 Presentation, Embodiment & Input

- **The floor is a side-view pixel dollhouse.** Fixed camera per venue tier.
- **Ghost-hybrid Manager**: your avatar sprite is present and alive on the floor — greeting at the door, reacting to pops and disasters — but the player's *hands* are an instant cursor. No walking cost, no pathing. The avatar is warmth, not mechanics.
- **The nightly ritual**: every night opens with the doors, the light spilling out, the hostess line bowing — *"Irasshaimase!"* — before the first walk-in. Marquee dates (9.1) dress this beat up. This recurring image is the game's signature shot.
- **The opening** [Full Vision]: an 80s-OVA-style animated opening — VHS grain, neon reflections on a car window, city pop vocal, Shōwa-era title typography — ending on a hand pushing the club door that **match-cuts into the engine**: the door opens in pixels, the line bows, night one begins. v1 ships the stills-with-motion pastiche (pans, rack focus, grain) [MVP]; full animation is a post-launch marketing beat.
- **Input**: mouse-first (drag-and-drop native). All interactions go through an input-abstraction layer so a Steam Deck / gamepad pass (select-then-place) is a project, not a rewrite. [Deck pass: Full Vision]

---

## 2. Happiness, Bottles, Toasts, and Drink Craft

### 2.0 Happiness *(formerly Hearts — redesigned v0.5)*

Happiness is the customer's mood at the table, **0.0 to 5.0**, shown as an **emoji face that escalates (😠→😐→🙂→😄) over a 5-notch bar** (half-notches visible). It drives the Bottle Gauge, lady's-drink generosity, the exit review, and which bottle he picks. Nothing about Happiness is random.

**Starting Happiness** is set the moment she sits down, from **her mark in his one wanted trait** (6.0) crossed with **her current mood** (4.3):

| Her mark in his wanted trait | Her mood: Great | OK | Red |
| :--- | :--- | :--- | :--- |
| **◎** | **4.0 ★ perfect seat** | 3.0 | 2.5 |
| **○** | 2.5 | 2.0 | 1.5 |
| **△** | 1.5 | 1.0 | 0.5 |
| **✕** | 1.0 | 0.5 | 0.0 |

*(Underlying formula: base 1.0 + mark bonus (◎ +2.0 / ○ +1.0 / △ +0.0 / ✕ −0.5) + mood (Great +0.5 / OK 0 / Red −0.5). The ◎ × Great cell is overridden up to 4.0 — a **perfect seat** starts at the positive-review threshold with a ★ flourish. Floor 0, cap 5. All values placeholder.)*

**✕ IS the dislike.** There is no separate dislike icon and no type-lore dislikes — seating a girl who is hopeless at what he wants is the mismatch, and the matrix prices it.

**Passive drift**: Happiness climbs at **+0.02/sec** *(placeholder)* toward a **comfort ceiling** set by the same mark:

> **Comfort ceiling: ◎ 5.0 / ○ 4.0 / △ 3.0 / ✕ 2.5** *(placeholder)*
> **The freeze rule: Happiness never drifts down.** It can start above its ceiling (matrix + events) and simply holds there. Event moves can push above the ceiling; drift stops, it never decays.

**Event moves** (all deterministic):

| Event | Happiness |
| :--- | :--- |
| Dialogue trait check (7.4) | +1.5 great / +0.5 neutral / −0.5 miss |
| Lady's drink accepted (2.5) | +0.25 |
| Drink stuck in pipeline past threshold | −0.5 per 10s stuck |
| Troublemaker at adjacent table, unresolved | −1.0 (−2.0 for the CEO) |
| Live Stage active (Tier 3+) | +1.0 to starting Happiness, club-wide |

**Caps**: absolute cap 5.0. Some events cap Happiness for the session (Angry Customer swap: cap 3.0; Birthday event option B: cap 4.0). A capped table shows a small ceiling icon — visible, per the pillars.

**At exit**, Happiness converts to a review (9.2): **≥ 4.0 positive · 2.5–3.9 neutral · < 2.5 negative**. A customer heading for a negative review shows a grumpy icon while seated — you always get a warning and a chance to fix it.

### 2.1 The Bottle Gauge (no dice rolls)

Every occupied table has a gauge from 0 to 100. It fills at a steady, visible speed:

**Fill speed (points per second) = Base Fill × (1 + Happiness ÷ 10) × Charisma**

When it reaches 100 it "pops": the customer orders a bottle, the gauge resets to 0, and a Toast happens (2.2).

The numbers:
- **Base Fill** by customer type *(placeholder)*: Salaryman 0.8 / TV Producer 1.2 / Trader 1.5 / CEO 2.5 points per second.
- **Happiness** (2.0): each full notch adds 10% fill speed. 5.0 = 1.5×.
- **Charisma** (0.8 to 1.5), derived nightly:

> **Charisma = rank base (C 0.80 / B 0.95 / A 1.10 / S 1.25) + 0.05 if Morale ≥ 80, × 1.15 if the Stylist is on shift.**
> *Max in practice: S-rank, high morale, stylist = 1.30 × 1.15 ≈ 1.50.*

**What Charisma is — and is not.** Charisma is a *derived* number ("status, not talent"): recomputed each night from rank, morale, and the Stylist, never stored, never trained, identical for two girls in the same state. It touches the customer in exactly one place — this formula. It never touches his feelings, his review, or buzz: **Happiness decides how he feels; Charisma decides how fast feeling becomes money.** And it has zero pull on the door — arrivals come from tier, buzz, and calendar (5, 9.2). The "regulars come just for *her*" fantasy is the Nomination system, deliberately parked in V2 (4.5).

What this produces in practice:

| Situation | A bottle every... | Result |
| :--- | :--- | :--- |
| CEO, 5.0 Happiness, 1.4 charisma | ~19 seconds | 2 to 3 bottles per session |
| Trader, 4.0 Happiness, 1.2 charisma | ~40 seconds | 1 per session, 2 if extended |
| Salaryman, 4.0 Happiness, 1.0 charisma | ~90 seconds | Only pops on a well-played, extended visit. On purpose — extensions matter, and his money lives in 2.5 |

Why a gauge instead of a dice roll: the player can see a bottle coming and choose to let it land for the money, or pull the hostess first to save her energy. A random roll never gave that choice.

### 2.2 The Toast (happens on every pop)

1. The hostess drinks with the customer.
2. She loses energy based on the bottle's price *(placeholder)*: ¥30,000 bottle = 15 energy / ¥80,000 = 25 / ¥150,000 = 32 / ¥300,000 top-shelf = 40. *(Balance pass: 14-B #5.)*
3. Which bottle he picks depends on his type and current Happiness, chosen from whatever the club has unlocked.
4. If her energy hits 0, she passes out (1.3), unless Iron Grace saves her (2.3).

### 2.3 Drink Craft (skill line)

**Alcohol Tolerance** stays a normal numeric stat: it lowers how much every Toast drains. **Drink Craft** is a 3-step skill line on top of it, learned through the Mocktail Masterclass in the daytime (3). It reflects how real hostesses survive the job: pace yourself, swap for mocktails, know when to bow out.

| Step | Name | How it works |
| :--- | :--- | :--- |
| 1 | **Pacing** | Always on. Toasts drain 20% less energy. |
| 2 | **The Switch** | Toggle per table. She secretly drinks mocktails: Toasts drain 70% less, but the gauge fills 10% slower because customers half-notice. **Bonus rule**: with an expensive bartender the swap is seamless — no slowdown at all. A top bartender gives you two things: fast drinks and protected hostesses. |
| 3 | **Iron Grace** | Once per night. When her energy would hit 0, she politely excuses herself instead of passing out. The session ends cleanly, no Hungover tomorrow. **Rank gate**: the Masterclass only offers Step 3 to S-Rank hostesses — an A-rank cannot take the course early and sit on it. |

How customers react to The Switch:
- **Old-Money CEO**: sharp eyes. The slowdown doubles (20%) at his table unless she has Iron Grace or **Elegant ○ or better** *(placeholder)*. He expects her to really drink with him — unless she declines it *beautifully*.
- **Hotshot Trader**: never notices. No penalty. The safest table for mocktails.
- **Salaryman / TV Producer**: normal penalty.

The Switch also applies to lady's drinks (2.5) — a mocktail lady's drink drains almost nothing. This is the engine behind the Tea Party achievement (9.5).

### 2.4 Background Staff Bonuses ("Aura Staff")

Hired in the daytime. All aura staff cost a **flat nightly wage** (no per-hostess fees), deducted at close (4.2):

| Role | Nightly wage *(placeholder)* | What they do |
| :--- | :--- | :--- |
| **Bouncer** | ¥6,000 | "Drunk Troublemaker" popups happen 40% less often |
| **Stylist** | ¥5,000 | All working hostesses get ×1.15 charisma |
| **Driver** | ¥3,000 | Hostesses recover 30% more energy overnight, and Hungover is cleared automatically |

### 2.5 Seat Charges, House Drinks, and Lady's Drinks

Bottles are the jackpot layer. Three quieter streams sit underneath — era-authentic, and they make sure no customer is ever worth ¥0:

**Seat charge** (the kyabakura "set"): every customer pays for table time when he leaves, by type *(placeholder)*: Salaryman ¥3,000 / TV Producer ¥6,000 / Trader ¥8,000 / CEO ¥20,000. Doubled if extended. Automatic — no player action.

**House drinks**: seated customers automatically order a cheap drink (highball, oolong-hai, beer) every ~25 seconds *(placeholder)* **if no order of any kind is in flight for that table** — house drink, bottle, or lady's drink. Revenue ¥800–1,500 each *(placeholder)*. No player action — their job is to feed the waiter pipeline from Tier 1 so staffing quality is always felt, and to make the floor look alive.

> **Why the "any order in flight" wording is load-bearing**: a stuck order *blocks* new house-drink orders at that table, so the waiter queue physically cannot spiral — worst case is ~1 queued order per table. A slow bartender produces a Jammed warning and Impatient popups, never an unbounded death spiral.

**Lady's drinks — the micro-task** *(the idle-filler verb)*: periodically, a seated customer becomes open to buying his hostess a drink: a `🥂 [!]` bubble appears over the table for **10 seconds** *(placeholder — the window is a tuning knob; if Tier 4's 8 tables prove tight in playtest, scale it by tier: 10/10/12/15s. See 14-B #5.)*. Click it and she suggests one; he buys (¥1,500–3,000 *(placeholder)*, +0.25 Happiness, a small Toast: 5 energy, reduced by Drink Craft — with The Switch it's a mocktail, 1–2 energy). Ignore it and it quietly expires — no penalty, just money left on the table.

- Offer frequency scales with Happiness (happier customers offer more) — generous tables are self-reinforcing but drain her faster. The core trade in miniature.
- **This never pauses the game.** It is an *opportunity*, not a decision popup: one icon, one click, no reading. The pause pillar governs choices; micro-tasks are the thing your hands do between them.
- Commission applies to lady's drinks (they are "her" sales, 4.1).

Why: a non-extended Salaryman now leaves ~¥6,000–9,000 behind (seat charge + house drinks + a lady's drink or two) instead of ¥0, waiters have work at Tier 1, and idle minutes always offer a small, optional action. And the attention math self-solves by tier: the bubble's value stays flat (¥1,500–3,000) while bottle stakes climb from ¥30k to ¥300k, so the micro-task naturally fades to "gravy you skim when free" exactly as tables multiply.

---

## 3. The Daytime Phase

Before opening, the player spends **Action Points (AP)** on care and training, then sets tonight's roster (3.1).

**AP per day by venue tier**: Tier 1 = 3 / Tier 2 = 4 / Tier 3 = 5 / Tier 4 = 6. At Tier 3+, Spa Day upgrades to treat two hostesses per action *(placeholder)*.

```text
+---------------------------------------------------------------------------------+
|                    [DAYTIME — WINTER 12 · 3 AP REMAINING]                       |
+---------------------------------------------------------------------------------+
|  [SPA DAY] (-1 AP, ¥20,000)    |  [MOCKTAIL MASTERCLASS] (-2 AP, ¥50,000)       |
|  Full energy restore.          |  Advances the Drink Craft line (2.3).          |
|  Clears "Hungover"/"Burnout".  |  Repeat per hostess, one step per course.      |
|                                |                                                |
|  [CULTURE LESSONS] (-1 AP, ¥)  |  [CONSULT MAMA] (free, 1× per day)             |
|  Train ONE trait's mark        |  She reads tonight's reservations against      |
|  progress: Cute / Sweet / Sexy |  your roster and gives one concrete tip.       |
|  / Fun / Elegant / Clever.     |                                                |
|  (Sexy trains to ○ max — 6.0)  |                                                |
|                                |                                                |
|  [REWARD / TREAT] (-1 AP, ¥)   |                                                |
|  Gift or cash bonus.           |                                                |
|  Raises Morale (4.3).          |                                                |
+---------------------------------------------------------------------------------+
```

- **No back-to-back training**: training the same hostess two days in a row gives her a "Fatigued" penalty. (Applies to Culture Lessons and the Masterclass.)
- **Fashion Boutique — deferred post-launch.** The outfit system is cut from v1 for art-scope reasons; its socket is defined (14-C). Cosmetic *club* skins (couches, decor, achievement rewards) remain.
- **Story vignettes and backstage events play as dialogue scenes**: cel-anime portraits over painted backgrounds, Ace Attorney staging. No walkable daytime map. *(Rooftop Cafe Chat removed with the Bond cut — vignettes now fire from milestones, 6.0.)*

### 3.1 Roster, Hiring & Scheduling

**Scheduling (nightly)**: after spending AP, assign tonight's floor from your roster. Every scheduled hostess costs her **base wage** whether she sells or not; unscheduled hostesses take the day off (no wage, mood fully resets, +20 energy *(placeholder)*).

- **Base wage per shift by rank** *(placeholder)*: C ¥2,000 / B ¥4,000 / A ¥8,000 / S ¥15,000.
- **Consecutive-nights rule**: a hostess scheduled 3+ nights running starts the night at −10 mood, with a "needs a day off" icon at scheduling time — the warning comes *before* you commit. *(−10 to be rechecked against the mood bands in the balance pass.)*
- **Roster cap by tier**: Tier 1 = 4 / Tier 2 = 6 / Tier 3 = 9 / Tier 4 = 12 hostesses. Wages punish hoarding economically; the cap keeps the UI honest.

**Hiring before the Scout (Tier 1)**: you start with **Aoi, Yuki, and Mia**. High buzz (9.2) brings walk-in applicants on later days — a daytime card showing type, marks, and asking commission; hire or pass. Applicants are generated. The Tier 2 **Nightlife Scout** upgrades this: pay to search the generated pool *by mark* (e.g. "find me a Sweet ○+"). The Scout is also the only road to the white-whale: a natural-◎ Sexy girl (6.0).

**Why scheduling is the mid-game**: the arrival forecast (5) tells you roughly *who* is coming tonight — mark coverage, energy budgeting, and rest rotation against that forecast is where the difficulty pyramid's second layer lives.

### 3.2 Growth: XP, Ranks, and Marks

**XP is earned nightly** *(placeholder values)*: +10 per completed session · +15 per bottle popped · +10 per successful trait check · +5 per lady's drink.

**Rank-ups** happen at close-of-night when XP crosses the threshold *(placeholder)*: C→B 500 · B→A 1,500 · A→S 4,000. A rank-up is a small ceremony at the tally screen — and often triggers a raise demand (4.4), as in life.

**Marks grow two ways** (each trait has a visible progress bar toward its next mark, ▓▓░):
1. **By use**: a successful trait check in a session grants +1 progress segment to that trait *(placeholder)*.
2. **By lessons**: Culture Lessons (3) grant +1 progress segment to the chosen trait *(placeholder)*.

**Segments per step** *(placeholder)*: ✕→△ 2 · △→○ 3 · ○→◎ 5. **Sexy caps at ○ through training** — ◎ Sexy is born only (6.0).

**Rank caps ◎ capacity** (the Y0 platinum line — replaces v0.4's stat caps): a hostess can hold **trained** ◎ marks up to her rank: **C 0 / B 1 / A 2 / S 3** *(placeholder shape)*. A rank-up ceremony is, concretely, *room for another ◎*. **Innate ◎ marks are exempt from capacity** — a born star carries her star at any rank *(placeholder — traits detail session confirms; this covers the core cast's signature marks and the born-Sexy case)*.

Charisma is not trained — it derives from rank, morale, and the Stylist (2.1).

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

**Mama's Purse — the soft landing**: if close-of-night cash cannot cover payroll, the Mama covers the gap from her own savings — with a raised eyebrow and a one-liner. Terms *(placeholder)*: max ¥200,000 per rescue, max twice per month; repaid automatically as 25% of nightly profit until clear. While in debt to her, the Consult Mama tip gets pointed ("*Tonight, we don't extend Salarymen, hm?*"). No interest, no doom spiral — just her face at the tally screen. Chaos-comedy, not tragedy.

- **When the Purse isn't enough** (shortfall past her cap, or rescues exhausted): she covers what she can, then the tally screen pauses on a decision — ***"Not enough tonight. Who waits?"*** — and **the player picks who goes UNPAID**. People-pressure as an explicit, warned choice, per the pillars.
- **While in her debt, venue upgrades are locked.** You don't buy a penthouse owing Mama money. Her eyebrow enforces the fiction; one rule enforces the eyebrow.

*(Why the caps have teeth: at Tier 3–4, nightly payroll runs ¥100–200k, so one rescue ≈ one night — the Purse absorbs exactly two fluke nights a month. A structurally failing club blows through it, and UNPAID → quits still fire. The net filters flukes, not failure.)*

### 4.3 Mood (tonight) vs Morale (long-term)

Two separate meters per hostess.

**Mood** resets every night (to 60 *(placeholder)*), banded:

| Band | Range *(placeholder)* | Effect |
| :--- | :--- | :--- |
| **Great** | ≥ 70 | +0.5 starting Happiness on her seats (2.0); enables perfect seats |
| **OK** | 30–69 | neutral |
| **Red** | < 30 | −0.5 starting Happiness; working her damages Morale |

- Down from: difficult customers, failed trait checks, trouble at her table, and back-to-back sessions with no break (−5 per consecutive session after the first *(placeholder)*).
- Shown as a small icon on her roster card. Never pauses the game.
- **The key rule**: working her while her mood is Red damages Morale. This is a *cost*, not a sin — sometimes the night demands it. The game states the price and lets you pay it.

**Morale** is permanent and changes slowly:
- **High (80+)**: +0.05 charisma (2.1).
- **Low**: she refuses extensions and asks for raises more often.
- **Critical**: a warning conversation. If nothing improves within a week —
  - **Generated hostess**: she quits. Gone.
  - **Core cast (Aoi, Yuki, Mia…)**: she **goes on strike** — unavailable for scheduling until Morale recovers above 40 *(placeholder)* via rest, Spa Days, and Rewards. She never leaves. The story is protected; the capacity loss still hurts the business.
- Up from: gifts (Reward), Spa Days, days off, snack events, granted raises.
- Down from: repeatedly working her Red, badly refused raises, and the club failing to pay floor staff (hostesses notice when the waiters go unpaid).

### 4.4 Raise Demands and Rival Clubs

- After a rank-up, a hot sales streak, or at low morale, a hostess may demand a bigger commission cut.
- Options: **Accept** / **Negotiate** (half the raise, small morale dent) / **Refuse** (morale hit — and a rival club may court her).
- **Poaching is pastel and only ever lands on generated hostesses**: the rival is *Mama Ayame of Club Hibiscus*, all silk scarves and dramatic entrances. Courted core cast members turn her down on their own ("this is my home — but *pay me properly*, Tenchō") and convert the event into a raise demand instead.
- She can never demand past her rank ceiling (4.1), so the economy stays solvable.

### 4.5 Saved for Version 2

- **Nomination (shimei)**: regulars pay to request a specific hostess — the natural base for a regulars system, and the day star power finally pulls the *door* (2.1).
- **Dinner date (dōhan)**: a customer takes a hostess to dinner before the shift and arrives already very happy.
- **Fashion Boutique / outfit system**: dresses with gameplay bonuses and visible portrait changes (deferred v0.4 for art scope; socket in 14-C).

---

## 5. Club Upgrade Path

The club grows through four venues. Each venue includes its **arrival profile**: how often customers walk in and the type mix. *(All numbers placeholder.)*

**How arrivals work**: at door-open the night's full arrival list (times + types) is generated from the venue's profile and the calendar (9.1); **each arrival also rolls his wanted trait** from his type's distribution (6.0). Randomness lives here, in the inputs, and nowhere downstream. The **reservations preview** on the daytime dashboard shows tonight's expected *type mix* (not exact times), which is what roster prep plays against. Consult Mama sharpens it.

```text
[Tier 1: Neon Basement] ➔ [Tier 2: Velvet Lantern] ➔ [Tier 3: Sapphire Lounge] ➔ [Tier 4: Apex Penthouse]
```

### Tier 1: "The Neon Basement" (starter)
- **Look**: cozy retro pixel interior, tight basement layout, purple neon spill, cassette-warm city pop B-sides.
- **Capacity**: 3 tables, 1 bar counter. Roster cap 4.
- **Arrivals**: one walk-in every ~45s average; 80% Salaryman / 20% Trader. Weekends ×1.5 volume.
- **Crowd flavor**: local salarymen, office juniors, the neighborhood's regulars.
- **Upgrade to T2** *(placeholder)*: ¥3,000,000 + 7-day review average ≥ 80%. *(Flagged: see the balance-pass docket, 14-B #5 — the cost/throughput curve is ~5× off at current placeholders.)*

### Tier 2: "The Velvet Lantern" (mid)
- **Look**: warm wood, red velvet booths, smooth jazz-fusion piano.
- **Capacity**: 5 tables, 2 bar counters, 1 semi-private booth. Roster cap 6.
- **New feature**: **The Nightlife Scout** — pay street recruiters to search the generated pool by mark.
- **Arrivals**: every ~35s; 55% Salaryman / 35% Trader / 10% TV Producer.
- **Crowd flavor**: department managers, ad men, TV production crews.
- **Upgrade to T3** *(placeholder)*: ¥10,000,000 + at least one A-Rank hostess.

### Tier 3: "The Sapphire Lounge" (premium)
- **Look**: indoor waterfall walls, glass furniture, vintage city-pop vocals, light-blue wash.
- **Capacity**: 6 tables, 3 private VIP booths. Roster cap 9.
- **New feature**: **The Live Stage** — hire a jazz singer or pianist; live music adds +1.0 to every table's starting Happiness (2.0).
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

### 6.0 The Trait Vector *(redesigned v0.5 — replaces the two-layer trait/stat model)*

**Every hostess is graded ◎/○/△/✕ in all six traits. The roster card IS the compatibility grid.**

| Trait | The register (flavor text carries the JP term) | Who wants it most |
| :--- | :--- | :--- |
| **Cute** | *kawaii* — little-sister sunshine, doting energy | Salaryman |
| **Sweet** | *iyashi-kei* — the healing listener; the #1 real-world salaryman demand | Salaryman, occasional CEO |
| **Sexy** | *iro-ke* — allure, played straight, never euphemised | Trader, occasional CEO |
| **Fun** | *genki* — party spark and quick banter | Trader, Producer |
| **Elegant** | *jōhin* — the Ginza register: poise, restraint, perfect form | CEO |
| **Clever** | the Nikkei conversationalist — current affairs, sharp wit | Producer |

One vector does all the work the old trait-tag + three-stats split used to do:

- **Seating**: each arriving customer displays his **one wanted trait**; her mark in it sets his **starting Happiness** (the 2.0 matrix) and his **comfort ceiling**. **✕ is the dislike** — no separate icon, no type-lore dislikes.
- **Conversation**: dialogue checks are **trait checks** — "Needs: Cute ○+" (7.4). No hidden numbers; the check reads straight off her card.
- **Customer want-distributions** *(sketch — per-type weights tuned in the traits detail session)*: Salaryman → Sweet/Cute · Trader → Fun/Sexy · Producer → Clever/Fun · CEO → Elegant (occasional Sweet or Sexy).

**Sources and growth**: every girl is born with a six-mark spread; marks train upward through Culture Lessons and use (3.2). **Rank caps trained-◎ capacity** (C 0 / B 1 / A 2 / S 3); **innate ◎ marks are exempt** *(placeholder — traits session confirms)*. **The Sexy rule**: any hostess can train Sexy to ○ — poise and deportment, pastel fiction — but **◎ Sexy is born, never trained**. Natural-◎ girls are the Scout's white-whale chase.

- **Core cast seeds** *(full six-mark profiles owed to the traits detail session)*: Aoi = Elegant-◎ · Yuki = Cute-◎ · Mia = Clever-◎.
- **Best Friends**: fixed chemistry pairs within the core cast (and rare generated pairs). Seated at *adjacent* tables: both gauges +10%. Chains of three power the Legendary Synergy achievement (9.5).
- **Story vignettes** *(replaces the Bond ladder — cut v0.5)*: each core girl's backstory scenes fire from **progression milestones** — first night worked, each rank-up, season beats, reconciliation after a strike — DtD-style. No meter to groom, no AP to spend; the story arrives because you played. *(Exact trigger list lands with content counts, 14-B #3.)*

### The Attribute Sheet (reference)

**Stored on a hostess** (lives in the save):

| Attribute | Values | Drives |
| :--- | :--- | :--- |
| Six trait marks | ◎/○/△/✕ each + progress bars | Starting Happiness, comfort ceiling, trait checks |
| Alcohol Tolerance | number (the one numeric stat) | Toast drain reduction |
| Energy | 0–100, nightly resource | Pass-out risk |
| Mood | 0–100 nightly, banded Great/OK/Red | Starting-Happiness modifier; Morale damage when worked Red |
| Morale | 0–100, permanent, slow | +0.05 charisma at 80+; refusals, raises, strike/quit |
| Rank + XP | C/B/A/S | Charisma base, wage, commission band, trained-◎ capacity, Iron Grace gate |
| Drink Craft | steps 0–3 | Pacing / Switch / Iron Grace |
| Employment terms | commission %, base wage | Her cut, your costs |
| Flags & statuses | core-cast, Best-Friend links, scheduled, consecutive nights, Hungover/Fatigued/buffs/strike | Scheduling, adjacency, temporary modifiers |

**Derived at runtime** (recomputed nightly, never stored): **Charisma** (rank + morale + Stylist — 2.1) · **starting Happiness** (mark × mood matrix — 2.0) · **comfort ceiling** (mark — 2.0).

**Floor staff sheets** are thin — machines with a wage and feelings about being paid: Waiter (speed, tray size, wage, morale, unpaid-nights) · Bartender (prep speed, wage, morale, unpaid-nights) · Aura staff & Live Stage performer (on-shift flag, wage). Quality is bought at hire, not grown. Shared rule: UNPAID two nights running → quits (4.2).

### Type 1: The Tired Salaryman (common, from Tier 1)
- **Wants**: to vent about the office over a cheap highball and be listened to. Wanted trait: usually **Sweet** or **Cute**.
- **The trap**: tiny budget. Push bottles early and his Happiness crashes; he leaves angry. His gauge only pops on a well-played, extended visit (2.1) — but his seat charge, house drinks, and lady's drinks (2.5) mean patience still pays.

### Type 2: The Hotshot Trader (uncommon, Tiers 2+)
- **Wants**: energy. Fresh off the trading floor, jacket over one shoulder, bragging about the Nikkei and the new car. Wanted trait: usually **Fun** or **Sexy**.
- **The trap**: he drinks *fast*. A hostess with low Alcohol Tolerance and no Drink Craft will pass out at his table. Upside: he never notices The Switch. The safest table for mocktails.

### Type 3: The TV Producer (uncommon, Tiers 2+)
- **Wants**: to feel like the most interesting man in the room; casts his shows from bar stools. Wanted trait: usually **Clever** or **Fun**.
- **The hook**: leaves loud. A happy exit (Happiness ≥ 4.0) grants **+buzz** (9.2) on top of his review — he talks about you on the airwaves. An unhappy Producer is equally loud: −buzz.

### Type 4: The Old-Money CEO (rare, Tiers 3–4)
- **Wants**: quiet, refined company. Speaks softly, spends enormously. Wanted trait: **Elegant** (occasionally Sweet or Sexy).
- **Trap 1**: hates noise. An unresolved incident at the adjacent table costs him double Happiness (2.0).
- **Trap 2**: sharp eyes. The Switch penalty doubles at his table unless she has Iron Grace or Elegant ○+ (2.3). He expects her to really drink with him.

*Full Vision adds*: the Banker (nervous, deep pockets), the Enka Singer, the Land Developer. [Full Vision]

---

## 7. Popups: Which Ones Pause the Game

### 7.1 The Rule (locked)

**If a popup asks the player to make a choice, the whole club pauses.** Every clock, gauge, energy bar, and waiter freezes. If something resolves by itself, the game never pauses for it. Two popups queue and appear one at a time, oldest first.

Why: reading and choosing should never be a race. The pressure comes from the decisions, not from reading speed.

**Micro-task opportunities** — the lady's-drink bubble (2.5) — are not choices; they are one-click, icon-only, optional, and expire harmlessly. They never pause and never punish.

### 7.2 Popups That Pause (a choice is needed)

| # | Popup | When it happens | The player's options |
| :--- | :--- | :--- | :--- |
| 1 | **Active Listening** | A customer opens up mid-session | Dialogue menu with trait checks (7.4). **Limit: 1 per session, 2 if extended.** Never two tables within 5 seconds of each other |
| 2 | **Extend or close?** | The session clock hits zero | [Extend +30 min (fee)] / [Close the table]. If her mood or morale is low she may refuse to extend — the popup shows her state |
| 3 | **Impatient Customer** | His drink is stuck in the pipeline too long | Comp him a snack (¥) / Hostess apologizes (small Happiness loss) / Ignore (Happiness keeps dropping until served) |
| 4 | **Drunk Troublemaker** | Random arrival-side event (Bouncer −40%) | Bouncer ejects him (session ends early, he still pays) / Hostess calms him (**Sweet ○+** check) / Do nothing (adjacent tables lose Happiness — disastrous next to a CEO) |
| 5 | **Angry Customer** | Bad match or failed check | Swap the hostess (his Happiness caps at 3.0 this session) / Discount his bill / Stand your ground (he leaves toward a negative review — grumpy icon shows it) |

*(A sixth decision lives at the tally screen, not the floor: the Mama's Purse "Who waits tonight?" shortfall choice, 4.2.)*

### 7.3 Things That Never Pause the Game

Chat bubbles and emotes · toasts · gauge pops (*cha-ching!*) · house drink orders · lady's-drink bubbles · waiter call icons · customers arriving and leaving · low-energy and bad-mood warning icons · a hostess passing out (banner + chaos-comedy pratfall — no decision, so the floor keeps moving).

### 7.4 Active Listening Example (era-checked, trait checks)

```text
+---------------------------------------------------------------------------------+
|  CUSTOMER (Salaryman): "Man... my section chief blamed me for HIS ledger        |
|                         mistake in front of the whole department today..."      |
+---------------------------------------------------------------------------------+
|  [CHOICE A: "That's terrible! Everyone can see how hard you work." ]            |
|  -> (Needs: Sweet ○ or better)                                                  |
|  -> Great success! +1.5 Happiness. The gauge speeds up.                         |
|                                                                                 |
|  [CHOICE B: "Maybe it's time your office bought one of those NEC computers."]   |
|  -> (Needs: Clever △ or better)                                                 |
|  -> Neutral. +0.5 Happiness. Customer says, "Yeah... maybe..."                  |
|                                                                                 |
|  [CHOICE C: "Let's forget about work! Cheers to a fun night! *Clink*"]          |
|  -> (Needs: nothing)                                                            |
|  -> Miss. -0.5 Happiness. He feels ignored. The hostess loses energy.           |
+---------------------------------------------------------------------------------+
```

The check reads straight off her card — higher bars gate bigger payoffs. Correct choices show sparkle animations and floating smile emotes over the booth, keeping the mood cozy even under pressure. A successful check also advances that trait's progress bar (3.2).

---

## 8. Backstage Events (between day and night)

Small story vignettes (cel portraits, AA staging) that fire during the day-to-night transition, so they never touch the pause rule. Each is a money-versus-morale choice. Core cast only.

### "The Birthday Showcase Sabotage"
It is Yuki's birthday showcase tonight, but Mia spilled an iced café au lait on Yuki's custom dress. Yuki is crying backstage.
- **A: Lend her a spare vintage dress from storage.** (¥30,000. Yuki gets "Grateful": +20% charisma tonight. Mia loses 15 energy from guilt.)
- **B: The basic backup uniform.** (¥0. Yuki's mood drops, and her tables cap at 4.0 Happiness tonight.)
- **C: Rush-order professional styling.** (¥80,000. Yuki and Mia gain "Teamwork": +10% gauge speed when seated at neighboring tables.)

### "The Midnight Snack Raid"
The team is wiped out after a holiday weekend. They ask the club to sponsor a big street-food delivery.
- **A: Treat everyone.** (¥15,000. All staff start with +25% energy and "Sugar Rush": dialogue popups resolve 10% faster. Small morale gain.)
- **B: Green tea and rice crackers.** (¥2,000. No energy change. The girls grumble to the neighborhood gossip circuit and the weekly buzz dips slightly.)

*(MVP target: ~8 events. Content counts: 14-B #3.)*

---

## 9. The Campaign: Calendar, Reviews, and Winning

### 9.1 The Calendar

**The campaign is one compressed year: 4 months × 28 days = 112 days.** Each month is a season — **Spring · Summer · Autumn · Winter** — ending on New Year's Eve. *(Target play time ~10–13 hours.)*

- **Week rhythm**: Fridays and Saturdays run ×1.5 arrival volume *(placeholder)* and richer mixes. The Friday achievements (9.5) key off this.
- **Seasons** shift ambience (cherry blossoms at the door, summer festival yukata night, autumn rain, year-end lights) and the event calendar.
- **Marquee dates** *(slots reserved — event-to-date mapping is an open item, 14-B #2)*: cherry-blossom viewing (Spring), summer festival & Obon (Summer), moon-viewing (Autumn), **bōnenkai season** (year-end salaryman floods, all Winter), **Christmas Eve** (the bubble's biggest date night), and the **Golden Star Gala on New Year's Eve — Day 112**.
- Nightly greeting ritual (1.5) dresses up on marquee dates.

### 9.2 Reviews & Buzz

**Reviews**: every departing customer leaves one, deterministically from his exit Happiness (2.0): ≥4.0 positive / 2.5–3.9 neutral / <2.5 negative. A customer trending negative shows a grumpy icon while still seated — every bad review is announced before it lands, and can be fixed at the table.

**The Gala metric**: trailing **14-day average of positive-review share**, shown on the dashboard at all times. Target: ≥95% (9.3). *(Confirmed over "14 perfect days in a row" — one unlucky night can no longer erase two weeks.)*

**Buzz** (weekly, 0–100): the word-of-mouth score — gossip circuits, nightlife magazine blurbs, TV mentions. Updated at each week's close from the review average, TV Producer exits, and events. Effects, visible on the dashboard: next week's walk-in volume (±20% *(placeholder)*) and the chance-weighting of rare customer types in arrival generation. High buzz also brings walk-in applicants (3.1).

### 9.3 Main Goal: "The Golden Star Gala"

Become the No. 1 Luxury Lounge of the Year, crowned on New Year's Eve. Four requirements:
1. Own the Tier 4 club (The Apex Penthouse).
2. Raise at least three hostesses to S-Rank.
3. Hold the 14-day positive-review average at ≥95%.
4. Pass the surprise inspection by the mysterious **"Nightlife & Gourmet Critic."**

**The Critic — the masquerade inspection** *(spec locked v0.5)*: once requirements 1–3 are met, the Mama warns you: *"He'll come within the week."* On one of the next 7 nights, he takes a table. **He arrives masked as an ordinary Salaryman — his type icon lies, but his wanted-trait icon is true.** The test is never a guessing game (pillar 4): read the want, seat it well, and an excellent room passes even if you never spot him.

For the attentive, two layered tells:
1. **At the door**: an unassuming man in an old coat — the sprite is the whisper. Spot it and you can commit your best girl *before* anything is confirmed.
2. **At the table**: **he orders green tea first.** Confirmation — now white-glove the session: resolve any popup near him instantly, no risky plays at his table.

He is scored on his session, all rules visible in hindsight: exit Happiness ≥ 4.5, no unresolved incident at an adjacent table, no drink Jammed over threshold at his table. Pass → the Gala fires on New Year's Eve. Fail → he shrugs, "*a promising room*," and returns the following week. No punishment beyond the wait.

**The calendar never fails you**: if requirements land late or the Critic's retries push past Day 112, the year simply rolls over into the endless seasons and the Gala waits for the *next* New Year's Eve. The bubble never pops, so neither does the deadline. Credits fire whenever the Gala does.

*(Why ≥4.5 is fair: with ◎ coverage in his want the bar is comfortable — a perfect seat starts at 4.0 with a 5.0 ceiling. With only ○ it's tight and needs the dialogue win. Requirements 1–3 — three S-Ranks, up to nine trained-◎ slots — literally build the toolkit requirement 4 examines.)*

### 9.4 After the Credits

**Credits → endless.** The Gala plays, the credits roll over the OP reprise, and the club reopens the next evening — same save, endless seasons, achievements and collections as the long tail. The bubble never pops.

### 9.5 Fun Side Achievements

- **"The Tea Party"**: finish a Friday night with revenue ≥ ¥100,000 in which **no alcohol was served** — every lady's drink a mocktail via The Switch, and zero bottle pops. *(Reward: pastel-green velvet couch skin.)*
- **"Legendary Synergy"**: seat three Best-Friends-linked hostesses at neighboring tables and trigger a chain of three bottle orders in one night. *(Reward: golden record player decor.)*
- **"The Sleepy Lounge"**: finish a full-house Friday with nobody passing out. *(Reward: cat-ear headbands — portrait accessory. [Full Vision for floor-sprite overlay])*

---

## 10. First 10 Minutes: Tutorial Script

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
- **Mama**: *"Read him. Office man, tired eyes, wants someone sweet who'll listen. Look at your girls' cards — Yuki-chan shines at exactly this, don't you think?"*
- **Prompt**: *Drag Yuki (Cute ◎) onto Table A.*
- **Visual**: his face lights to 🙂 — Happiness starts at **3.0** (mark bonus shown as **+2.0**, her mood OK), session clock 60s, empty Bottle Gauge.
- **Mama**: *"See his face? Happy guests fill that little bottle gauge faster. Watch."*

### Act III: The First Conversation, the First Bottle
- **Visual**: after 10 seconds, a glowing speech bubble. **The whole club freezes.**
- **Mama**: *"He's opening up. Everything waits when there's a choice to make — take your time. Always."*
- *Options: Choice A (Sweet check — scripted success) / Choice B (Clever check — neutral).* **Player picks A.**
- **Visual**: sparkles; the face jumps a notch. A `🥂 [!]` bubble appears — **Mama**: *"Quick, that little glass — he wants to buy her a drink. Just click it. Small money, but small money is rent— ah. Forget I said rent."* The gauge fills and **pops** — *Cha-ching!* — bottle served, Yuki toasts, a sliver of her energy drains. *(Tutorial night runs scripted accelerated gauge values; the 2.1 formula resumes from night 2. Exact scripted numbers: 14-B #7.)*
- **Mama** *(sparkly eyes)*: *"There it is. Bottles are the jackpot; the seat charge and the little drinks are the salary. Now finish the night, and we count it* together.*"*

---

## 11. Art & Audio Direction

### 11.1 Visual Identity Anchor

- **Duality**: pixel-art dollhouse floor (16-bit warm neon) × **late-80s cel-anime portraits** for all dialogue, vignettes, and character art. Touchstones for *feel, never copy*: Char's Counterattack (Nanai), Golden Boy, early Evangelion. Soft faces, cel shading, muted era palettes, VHS-warm grading.
- **Figure & framing rule (replaces "elegance over exposure")**: adult, grounded anatomy in the late-80s cel register. Glamour is *in* — décolletage, slit dresses, openly sexy characters are period truth. **The line is the camera, not the neckline**: no exaggerated anatomy, no leering framing, no horny default poses. Shipping test: *would Yakuza or Ace Attorney ship this frame?*
- **Presentation constraint (binding)**: period-authentic 1986 throughout — fashion, hair, signage, tech (no smartphones, no flatscreens; CRTs, cassettes, brick phones for the Trader). Classical presentation, no contemporary editorializing.
- **Emotes**: expressive floating pixel emotes carry the floor's feelings (the cozy juice layer); portraits carry the story's.

### 11.2 Pixel-Art Prompts (era-corrected)

- **Prompt 1 (Tier 1 Venue)**: `Cozy retro pixel art, 16-bit, interior of a small underground Japanese lounge bar in 1986, purple and pink neon ambient lighting, low ceilings, three leather booths, wooden bar counter, cassette deck behind the bar, warm and inviting, side-scrolling management game style, high detail --ar 16:9`
- **Prompt 2 (Tier 4 Venue)**: `Elegant luxury penthouse lounge interior, pixel art, 16-bit, floor-to-ceiling glass windows over the neon Tokyo skyline of 1986, bubble-era opulence, gold and dark marble, upscale booths, grand piano, city pop aesthetic --ar 16:9`
- **Prompt 3 (Tired Salaryman)**: `Pixel art character sheet, 16-bit, Japanese salaryman 1986, boxy 80s suit, loose tie, expressions: tired, sighing, drinking happily, smiling with floating heart icon, cute stylized game asset, isolated background`
- **Prompt 4 (Elite Hostess, S Rank)**: `Pixel art character asset, 16-bit, elegant Japanese hostess 1986, vintage evening dress, sleek updo, expressions: welcoming smile, laughing, pouring champagne, winking with sparkle emote, late-80s anime styling, isolated background`
- **Prompt 5 (Portrait style test)**: `1980s cel anime portrait, Japanese hostess in evening dress, soft cel shading, muted palette, film grain, style of late-80s OVA animation, bust shot, warm club lighting, tasteful and elegant --ar 3:4`
- **Prompt 6 (Sexy-register portrait test)**: `1980s cel anime portrait, Japanese hostess 1986, glamorous evening dress with high slit, confident direct gaze, allure played straight, soft cel shading, muted palette, film grain, late-80s OVA style, framed like a character introduction not a pin-up, bust shot, warm club lighting --ar 3:4`

### 11.3 Music & Sound

- **Identity**: original OST in **city pop / 80s J-fusion** style (era tracks are unlicensable at this budget; the future-funk composer scene is the hiring pool). One **vocal theme** for the OP/credits [Full Vision commission].
- **Per tier**: T1 cassette-warm city pop B-sides → T2 smooth jazz-fusion piano → T3 vintage city-pop vocal era → T4 orchestral "night drive at the top of the world."
- **SFX bar**: Dave the Diver — chunky, punchy, warm. The *cha-ching* of a bottle pop is the game's signature sound and gets tuned like an instrument. Era-flavored foley: cassette clunks, rotary dials, ice in crystal, the door chime before "Irasshaimase!"
- **Mix rule**: BGM ducks under vignette dialogue blips (AA-style voice beeps, confirmed).

---

## 12. Save File Format (reference, JSON)

```json
{
  "save_version": "0.5.0",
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
      "rank": "S",
      "experience_points": 4500,
      "marks": { "cute": "◎", "sweet": "◎", "sexy": "△", "fun": "○", "elegant": "○", "clever": "△" },
      "mark_progress": { "cute": 0, "sweet": 0, "sexy": 1, "fun": 3, "elegant": 2, "clever": 0 },
      "innate_marks": ["cute"],
      "alcohol_tolerance": 60,
      "current_energy": 82.5,
      "mood": 70,
      "morale": 85,
      "status": "Ready",
      "scheduled_tonight": true,
      "consecutive_nights": 2,
      "commission_cut": 0.22,
      "drink_craft_tier": 3,
      "iron_grace_used_tonight": false,
      "pending_hungover": false,
      "unlocked_backstory_nodes": [1, 2, 3]
    },
    {
      "hostess_id": "h_gen_0113",
      "name": "Sakura",
      "is_core_cast": false,
      "rank": "B",
      "experience_points": 1200,
      "marks": { "cute": "△", "sweet": "✕", "sexy": "△", "fun": "○", "elegant": "✕", "clever": "△" },
      "mark_progress": { "cute": 0, "sweet": 0, "sexy": 2, "fun": 4, "elegant": 0, "clever": 1 },
      "innate_marks": [],
      "alcohol_tolerance": 25,
      "current_energy": 12.0,
      "mood": 30,
      "morale": 62,
      "status": "Backstage",
      "scheduled_tonight": true,
      "consecutive_nights": 4,
      "commission_cut": 0.14,
      "drink_craft_tier": 1,
      "iron_grace_used_tonight": false,
      "pending_hungover": true
    }
  ],
  "unlocked_achievements": ["ach_tea_party", "ach_first_bottle"]
}
```

*(Changed from v0.4: `stats{empathy,wit,refinement}` → `marks` + `mark_progress` + `innate_marks` (six-trait vector); single `trait` tag removed; `bond_level` removed (Bond cut — `unlocked_backstory_nodes` survives on milestone triggers); `alcohol_tolerance` promoted to its own field.)*

---

## 13. Steam Achievement Cards

### Card 1: "The Tea Party"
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

## 14. Open Questions & To-Do List *(rebuilt v0.5)*

### 14-A. Resolved this version (2026-08-05 review, all ruled by Ming)
1. ~~Hearts model~~ → **Happiness (2.0)**: rename, face display, mark × mood starting matrix, mark ceilings, freeze rule.
2. ~~Trait layer~~ → **the six-trait vector (6.0)**: Cute/Sweet/Sexy/Fun/Elegant/Clever, ◎/○/△/✕ in all six; stats deleted; ✕ is the dislike; rank = trained-◎ capacity; innate-◎ Sexy rule; growth retheme (3.2).
3. ~~Bond ladder~~ → **CUT**; Signature Move **killed permanently**; vignettes milestone-triggered; Rooftop Cafe Chat removed; orphaned +5 bonuses deleted.
4. ~~2.1 Charisma~~ → **accepted as written** (mood-term and innate-spread levers both declined; Morale-80 cliff smoothing left to the balance pass).
5. ~~2.5 revenue streams~~ → accepted + any-order self-throttle wording + Producer holes filled (¥12,000 extension / 1.2 Base Fill) + window knob named.
6. ~~4.2 Mama's Purse~~ → accepted + "Who waits tonight?" shortfall choice + upgrade lock while in debt.
7. ~~9.3 The Critic~~ → accepted + masquerade spec (cover icon, true want, layered tells, roll-over timeline).
8. ~~Nine quick-accepts~~ → confirmed: ¥ · 45s patience · early-pull · backstage 0.4/s · AP scaling · 3.1 · arrival model · 9.2 · voice beeps.
9. ~~Art proportions rule~~ → replaced with "the line is the camera, not the neckline" (11.1) + Sexy-register prompt (11.2).
10. ~~Wiki principle~~ → added to Vision.

### 14-B. Still open — needs a decision or a session
1. **Traits detail session** (next): per-type want-distribution weights, core cast full six-mark profiles (Aoi/Yuki/Mia seeds set), Best Friends pairs, confirm the innate-◎ capacity exemption, mark-segment counts, **Alcohol Tolerance growth path** (trainable or born-fixed? — never specified in any version).
2. **Event-to-date mapping**: place the marquee events and the ~8 backstage events on the 112-day calendar.
3. **Content counts / scope table**: hostess pool size, dialogue bank size per type × trait check, event count, bottle SKUs, **vignette milestone-trigger list** — the MVP column decides the months timeline. Draft after the traits session.
4. **Naming pass**: "Neon Nights" is a working title. Also: Mama's name ("Reiko" is a placeholder), rival club name, venue names sanity-check against era, **the unnamed 4th core cast member** (One-Pager promises four; only Aoi/Yuki/Mia exist).
5. **The balance pass**: every *(placeholder)* number in one sitting. **Docket seeded during review**: line-item prices are era-plausible, but the tier-cost vs. throughput curve is ~5× off (T1 ≈ ¥25k net/night vs ¥3,000,000 T2 gate ≈ 100 nights — must land nearer 15–20); AP demand reshaped by six-trait lessons + Rooftop removal; 3.1's −10 mood vs the new bands; Morale-80 charisma cliff smoothing; the 10s lady's-drink window at 8 tables (tier-scaling 10/10/12/15 if playtest says so); XP pacing to 3 S-Ranks by Winter; buzz multipliers.
6. **Waiter/bartender improvement**: the GDD says waiters "improve" in Speed/Tray — but not how. Hire-better-staff only, or do individuals grow? Decide before the staffing UI is designed.
7. **Tutorial scripted values**: exact accelerated gauge numbers for the tutorial night.
8. **OP commission budget** [Full Vision]: vocal theme + animated opening — get quotes, decide timing.
9. **Deck pass timing** [Full Vision]: after launch stability.

### 14-C. Deferred by design (not open — decided "later")
- **Outfit / Fashion Boutique system** (post-launch). **Socket defined**: dresses shift marks ±1 with tradeoffs — the Y0 dress puzzle drops into the trait vector cleanly when it lands.
- **Nomination (shimei)** and regulars system (V2) — also the day charisma finally touches the door.
- **Dinner date (dōhan)** (V2).
- **Additional customer types** beyond the four (Full Vision).
- **Fully animated OP** (post-launch marketing beat; v1 ships stills-with-motion).

---

**Suggested order of attack**: 14-B #1 (traits detail session) → #3 (content counts, which sets the real MVP) → #2 (event mapping) → #5 (the balance pass) → build.
