# Project: Neon Nights - Cozy Hostess Club Manager
**Genre:** Cozy Business Management Simulator / Tycoon / RPG Lite
**Aesthetic:** Warm Neon Pixel Art, Lo-Fi Jazz/Synth Beats, Expressive Character Emotes
**Doc Version:** v0.3 (2026-08-04)

---

## How to read this document
Every system is written the same way: **what it is, when it happens, and the numbers**. Short "Why:" notes explain the reasoning only where it matters. Anything not final is marked *(placeholder)* or listed in Section 15. If the code or JSON at the end ever disagrees with the design sections, the design sections win.

## Changelog
**v0.3** — Full rewrite in plain language. No design changes.

**v0.2** —
- Time locked: 1 game hour = 60 real seconds. A night = 300 seconds (8pm to 1am). A table session = 60 seconds. One +30 second extension allowed, and the customer pays a fee for it.
- Removed the 20-real-minute lockout. Now: energy at 0 = out for the rest of the night, "Hungover" the next day. Nothing in this game ever punishes the player in real-world time.
- Replaced the random champagne roll with a visible Bottle Gauge that fills at a predictable speed.
- Added the Drink Craft skill line (Pacing / The Switch / Iron Grace).
- Wrote the full list of which popups pause the game and which don't.
- Locked waiter and bartender behavior to the Dave the Diver style: staff move by themselves, no routing control.
- Added Section 4: how staff get paid, and the Mood/Morale system.
- Changed the win condition to a 14-day review average instead of 14 perfect days in a row (proposed).

---

## 1. The Night Shift (main gameplay)

The main game happens while the club is open. The player seats hostesses at customer tables, answers popups, and keeps drinks flowing, all against the clock.

### 1.1 Time (locked)

| Rule | Value |
| :--- | :--- |
| Speed | 1 in-game hour = 60 real seconds |
| A full night | 8:00pm to 1:00am = 300 real seconds |
| A table session | 60 game minutes = 60 real seconds |
| Extension | +30 game minutes = +30 real seconds. Max one per customer. |
| Extension fee | The customer pays extra to stay. *(Placeholder: Salaryman $80 / Tech Exec $200 / Whale $500)* |
| Last seating | *(Proposed)* No new customers walk in after 12:00am. Tables still in session finish normally, even past 1:00am, like Dave the Diver. |

Why this matters: each table serves about 3 to 4 customers per night, so every seat counts. Extending a cheap customer at 10pm might block a rich one from walking in. Extending anyone after midnight is free money, because nobody new is coming anyway.

### 1.2 Screen Layout
```text
+--------------------------------------------------------------------------------------+
|  [NIGHT TIME: 22:30]  |  [CLUB CASH: $18,200]  |  [LOGISTICS: Smooth]     | [PAUSE]  |
+--------------------------------------------------------------------------------------+
| [1. THE BAR AREA]                                         | [2. ACTIVE ROSTER]       |
|  +--------------------+                                   |  HOSTESSES:              |
|  |   BARTENDER AREA   |  🍹 [Waiter Ken is Waiting]       |  - Yuki (Table A) 😊     |
|  | [Speed: High (Exp)]|  🏃‍♂️ [Waiter Leo is Running]       |  - Mia (Backstage) 😴    |
|  +--------------------+                                   |  SUPPORT STAFF:          |
|                                                           |  - Waiter Ken ($15/night)|
| [3. MAIN CLUB FLOOR VIEW]                                 |  - Waiter Leo ($25/night)|
|  +---------------------+    +---------------------+       |  - Bouncer Kenji (Aura)  |
|  | TABLE A (Whale)     |    | TABLE B (Tech Exec) |       |  - Stylist Mami (Aura)   |
|  | ⏱ 42m | 🍾 ▓▓▓░ 68% |    | ⏱ 12m | 🍾 ▓░░░ 25% |       |                          |
|  +---------------------+    +---------------------+       |                          |
+--------------------------------------------------------------------------------------+
| [4. ACTIVE STAFF AURAS]                                                              |
| 🛡️ Bouncer: Troublemaker Chance -40% | 💄 Stylist: Hostess Charisma +15%             |
+--------------------------------------------------------------------------------------+
```
Every occupied table always shows two things: the session countdown and the Bottle Gauge (Section 2.1).

### 1.3 The Rules on the Floor
- **Seating**: Drag a hostess card from the roster onto a customer's table.
- **Session clock**: Each table counts down 60 seconds. At zero, a popup appears and the game pauses: the customer either pays and leaves, or offers to extend. Extending = extension fee + 30 more seconds of gauge progress. One extension max.
- **Pulling a hostess early**: The player can remove a hostess mid-session. Example: a third bottle is about to pop on a rich customer's table and she can't afford the energy cost, so you pull her out and give up that bottle. The customer pays for everything so far and leaves. Leftover time and gauge progress are lost. *(Exact side effects still open, Section 15 item 16.)*
- **Energy**: A hostess loses a little energy just from sitting at a table, and a lot from Toasts (2.2). At 0 energy she passes out: done for the night, and she wakes up **"Hungover"** tomorrow (lower charisma, lower max energy) unless the Driver (2.4) or a Spa Day (Section 3) clears it. There are no real-world-time punishments anywhere in this game.

### 1.4 Waiters and Bartenders (Dave the Diver style, locked)
Drinks are physically carried around the club by staff who move on their own. The player never controls their paths. You hire them and they do their job, exactly like the chefs and waiters in Dave the Diver.

1. **Order**: The Bottle Gauge pops. A "Call Waiter" icon appears over the table.
2. **Pickup**: A free waiter walks to the table, takes the order, then walks to the bar.
3. **Prep**: The bartender mixes the drink while the waiter waits.
   - Expensive bartenders finish almost instantly (and hide mocktail swaps, see 2.3).
   - Cheap bartenders are slow, so waiters pile up at the counter.
4. **Delivery**: The waiter carries it back and serves. The sale is counted.

Waiters improve in two ways:
- **Speed**: how fast they walk.
- **Tray size**: carry 2 to 3 orders per trip instead of one.

If the pipeline is too slow, customers get annoyed. That fires the "Impatient Customer" popup (7.2). This is how the player feels the difference between cheap staff and good staff.

---

## 2. Bottles, Toasts, and Drink Craft

### 2.1 The Bottle Gauge (no dice rolls)
Every occupied table has a gauge from 0 to 100. It fills at a steady, visible speed:

**Fill speed (points per second) = Base Fill × (1 + Hearts ÷ 10) × Charisma**

When it reaches 100 it "pops": the customer orders a bottle, the gauge resets to 0, and a Toast happens (2.2).

The numbers:
- **Base Fill** depends on the customer type *(placeholder)*: Salaryman 0.8 / Tech Exec 1.5 / Whale 2.5 points per second.
- **Hearts** (customer happiness, 0 to 5): each heart adds 10% fill speed. 5 hearts = 1.5×.
- **Charisma** (0.8 to 1.5): from the hostess's level, her outfit, the Stylist bonus, and high morale.

What this produces in practice:

| Situation | A bottle every... | Result |
| :--- | :--- | :--- |
| Whale, 5 hearts, 1.4 charisma | ~19 seconds | 2 to 3 bottles per session |
| Tech Exec, 4 hearts, 1.2 charisma | ~40 seconds | 1 per session, 2 if extended |
| Salaryman, 4 hearts, 1.0 charisma | ~90 seconds | Only pops on a well-played, extended visit. This is on purpose, so extensions matter |

Why a gauge instead of a dice roll: the player can see a bottle coming and choose to let it land for the money, or pull the hostess first to save her energy. A random roll never gave that choice, and missing a 67% roll on a big customer just feels bad.

### 2.2 The Toast (happens on every pop)
1. The hostess drinks with the customer.
2. She loses energy based on the bottle's price *(placeholder)*: $300 bottle = 15 energy, $800 = 25, $3,000 top-shelf = 40. *(Full price list: Section 15, item 15.)*
3. Which bottle the customer picks depends on his type and how happy he is, chosen from whatever the club has unlocked.
4. If her energy hits 0, she passes out (1.3), unless Iron Grace saves her (2.3).

### 2.3 Drink Craft (skill line)
**Alcohol Tolerance** stays a normal stat: it lowers how much every Toast drains. **Drink Craft** is a 3-step skill line on top of it, learned through the Mocktail Masterclass in the daytime (Section 3). It reflects how real hostesses survive the job: pace yourself, swap for mocktails, know when to bow out.

| Step | Name | How it works |
| :--- | :--- | :--- |
| 1 | **Pacing** | Always on. Toasts drain 20% less energy. |
| 2 | **The Switch** | Turn on or off per table. She secretly drinks mocktails: Toasts drain 70% less, but the gauge fills 10% slower because customers half-notice. **Bonus rule**: with an expensive bartender the swap is seamless and there is no gauge slowdown at all. A top bartender now gives you two things: fast drinks and protected hostesses. |
| 3 | **Iron Grace** | S-Rank hostesses only, once per night. When her energy would hit 0, she politely excuses herself instead of passing out. The session ends cleanly, and no Hungover the next day. |

How customers react to The Switch:
- **Old-Money CEO**: sharp eyes. The gauge slowdown doubles (20% slower) at his table, unless she has Iron Grace or high Refinement. He expects her to really drink with him.
- **Tech Exec**: never notices. No penalty at all. The safest table for mocktails.
- **Salaryman**: normal penalty.

### 2.4 Background Staff Bonuses ("Aura Staff")
Hired in the daytime. They cost money every night (payment rules in 4.2) and give always-on team bonuses:

| Role | Cost | What they do |
| :--- | :--- | :--- |
| **Bouncer** | High nightly wage | "Drunk Troublemaker" popups happen 40% less often |
| **Stylist** | Medium fee per hostess | All working hostesses get +15% charisma, which speeds up every gauge |
| **Driver** | Low nightly fee | Hostesses recover 30% more energy overnight, and Hungover is cleared automatically |

---

## 3. The Daytime Phase

Before opening, the player spends **Action Points (AP)** on a menu of care and training options.

```text
+---------------------------------------------------------------------------------+
|                        [DAYTIME PHASE: 3 AP REMAINING]                          |
+---------------------------------------------------------------------------------+
|  [SPA DAY] (-1 AP, $200)       |  [ROOFTOP CAFE CHAT] (-1 AP)                   |
|  Full energy restore.          |  Raises Bond Level.                            |
|  Clears "Hungover"/"Burnout".  |  Unlocks a new backstory scene.                |
|                                |                                                |
|  [FASHION BOUTIQUE] (-1 AP)    |  [MOCKTAIL MASTERCLASS] (-2 AP, $500)          |
|  Buy dresses and accessories   |  Advances the Drink Craft line (2.3).          |
|  with real gameplay bonuses.   |  Repeat per hostess, one step per course.      |
|                                |                                                |
|  [REWARD / TREAT] (-1 AP, $)   |                                                |
|  Give a gift or cash bonus.    |                                                |
|  Raises Morale (4.3).          |                                                |
+---------------------------------------------------------------------------------+
```

- **No back-to-back training**: training the same hostess two days in a row gives her a "Fatigued" penalty.
- **Outfits matter**: clothes give real bonuses. Example: the Vintage Velvet Dress gives +15% charisma, but only against Old-Money customers.

---

## 4. Paying Your Staff, and Keeping Them Happy

### 4.1 How Hostesses Get Paid
In real Japanese hostess clubs (kyabakura), pay is usually a base hourly wage plus a commission on what the hostess sells. Pure commission is more of a host club thing. We copy the real model:

- **Base wage**: a small flat cost for every shift she is scheduled, whether she sells or not. Why: if benched hostesses were free, the player would just hoard a giant roster. *(Alternative: a hard roster size limit per club tier. Undecided, Section 15 item 9.)*
- **Commission**: she keeps a percentage of her own bottle and extension sales, taken out automatically at the moment of sale.

Commission by rank *(placeholder)*:

| Rank | Starts at | Can demand up to |
| :--- | :--- | :--- |
| C | 10% | 15% |
| B | 12% | 20% |
| A | 15% | 28% |
| S | 20% | 35% |

### 4.2 Floor Staff Wages: How the Player Feels Money Pressure
- Waiters, bartenders, and all Aura Staff get a flat wage automatically deducted when the club closes each night.
- If there is not enough cash, that person is marked **"UNPAID"** and their morale drops.
- **Miss two nights in a row and they quit.**

There is no rent and no game-over screen. Running out of cash means losing your people. That is the pressure.

### 4.3 Mood (tonight) vs Morale (long-term)
Two separate meters per hostess.

**Mood** resets every night:
- Goes down from: difficult customers, failed dialogue choices, trouble at her table, and working back-to-back sessions with no break.
- Shown as a small icon on her roster card. It never pauses the game.
- **The key rule**: making her work while her mood is in the red damages her Morale.

**Morale** is permanent and changes slowly:
- **High (80+)**: +0.05 charisma and +5 on her dialogue checks.
- **Low**: she refuses extensions and asks for raises more often.
- **Critical**: she has a warning conversation with the player. If nothing improves within a week, she quits. She always warns first. This game never blindsides the player.
- Goes up from: gifts (Reward action), Spa Days, days off, snack events, and granted raises.
- Goes down from: repeatedly working her while red, badly refused raises, and the club failing to pay floor staff (hostesses notice when the waiters go unpaid).

### 4.4 Raise Demands and Rival Clubs
- After a rank-up, a hot sales streak, or when her morale is low, a hostess may ask for a bigger commission cut.
- The player picks one: **Accept** / **Negotiate** (she gets half the raise, small morale dent) / **Refuse** (morale hit, and a rival club may try to poach her, which is very true to the real industry).
- She can never demand past her rank's ceiling (4.1), so the economy always stays solvable.

### 4.5 Saved for Version 2 (real-world features we are deliberately not building yet)
- **Nomination (shimei)**: regulars pay a fee to request a specific hostess. The natural base for a "regulars" system.
- **Dinner date (dōhan)**: a customer takes a hostess to dinner before the shift and arrives at the club already very happy.

---

## 5. Club Upgrade Path

The club grows through four venues.

```text
[Tier 1: Neon Basement] ➔ [Tier 2: Velvet Lantern] ➔ [Tier 3: Sapphire Lounge] ➔ [Tier 4: Apex Penthouse]
```

*Each tier needs its own customer arrival table: how often people walk in, and what mix. Not written yet (Section 15, item 14).*

### Tier 1: "The Neon Basement" (starter)
- **Look**: cozy retro pixel art, tight layout, lo-fi synth, dark purple lighting.
- **Capacity**: 3 small tables, 1 bar counter.
- **Crowd**: local salarymen, office clerks, indie game developers.
- **Revenue cap**: $2,000 per night.

### Tier 2: "The Velvet Lantern" (mid)
- **Look**: warm wood, red velvet booths, smooth jazz piano.
- **Capacity**: 5 tables, 2 bar counters, 1 semi-private booth.
- **New feature**: *The Nightlife Scout*. Pay street recruiters to find hostesses with specific rare stats.
- **Crowd**: department managers, local influencers, boutique owners.

### Tier 3: "The Sapphire Lounge" (premium)
- **Look**: indoor waterfall walls, glass furniture, vintage city-pop, light-blue wash.
- **Capacity**: 6 tables, 3 private VIP booths.
- **New feature**: *The Live Stage*. Hire a jazz singer or pianist. Live music adds +1 heart to the baseline of every active table.
- **Crowd**: tech founders, corporate lawyers, minor celebrities.

### Tier 4: "The Apex Penthouse" (end-game)
- **Look**: floor-to-ceiling glass over a neon skyline, soft orchestral lo-fi, gold marble.
- **Capacity**: 8 tables, 4 luxury super-VIP suites.
- **New feature**: *The Global Import Menu*. Ultra-expensive vintage bottles for massive single-night paydays.
- **Crowd**: international CEOs, multi-millionaires, legendary "Whales."

---

## 6. Customer Types (Matchmaking)

The core skill of the game: read who just walked in, and seat the right hostess.

```text
  [SALARYMEN]           [TECH EXECS]          [THE WHALES]
  Prefers: Empathy      Prefers: Wit          Prefers: Charisma
  Dislikes: Drama       Dislikes: Quietness   Dislikes: Cheap Drinks
```

### Type 1: The Tired Salaryman (common, from Tier 1)
- **Wants**: to vent about work over a cheap highball and be listened to.
- **Best hostess stats**: Empathy and Active Listening.
- **The trap**: tiny budget. Push expensive bottles early and his happiness crashes to zero. He leaves angry. His gauge only pops on a well-played, extended visit (2.1). Patience is the whole play.

### Type 2: The Hype-Beast Tech Exec (uncommon, Tiers 2 and 3)
- **Wants**: energy. To show off his portfolio, talk trends, take stylish photos.
- **Best hostess stats**: Wit and Pop Culture Knowledge.
- **The trap**: he drinks fast. A hostess with low Alcohol Tolerance and no Drink Craft will pass out at his table. Upside: he never notices The Switch. The safest table for mocktails.

### Type 3: The Old-Money CEO (rare, Tier 4)
- **Wants**: quiet, refined company. Speaks softly, spends enormously.
- **Best hostess stats**: Refinement and high Charisma.
- **Trap 1**: hates noise. A loud incident at the next table craters his happiness.
- **Trap 2**: sharp eyes. The Switch penalty doubles at his table unless she has Iron Grace or high Refinement (2.3). He expects her to really drink with him.

---

## 7. Popups: Which Ones Pause the Game

### 7.1 The Rule (locked)
**If a popup asks the player to make a choice, the whole club pauses.** Every clock, gauge, energy bar, and waiter freezes. If something resolves by itself, the game never pauses for it. If two popups happen at once, they queue up and appear one at a time, oldest first.

Why: reading and choosing should never be a race. The pressure comes from the decisions, not from reading speed.

### 7.2 Popups That Pause (a choice is needed)

| # | Popup | When it happens | The player's options |
| :--- | :--- | :--- | :--- |
| 1 | **Active Listening** | A customer opens up mid-session | A dialogue menu with stat checks (7.4). **Limit: 1 per session, 2 if extended.** Never two tables within 5 seconds of each other, so the late game does not become popup spam |
| 2 | **Extend or close?** | The session clock hits zero | [Extend +30 min (fee)] / [Close the table]. If the hostess's mood or morale is low she may refuse to extend, and the popup shows her state |
| 3 | **Impatient Customer** | His drink is stuck in the pipeline too long | Comp him a snack ($) / Hostess apologizes (small hearts loss) / Ignore it (hearts keep dropping until served) |
| 4 | **Drunk Troublemaker** | Random (Bouncer makes it 40% rarer) | Bouncer throws him out (session ends early, he still pays) / Hostess calms him (Empathy check) / Do nothing (nearby tables lose hearts, disastrous next to a CEO) |
| 5 | **Angry Customer** | Bad hostess match or a failed check | Swap the hostess (his hearts are capped this session) / Discount his bill / Stand your ground (risk a bad review) |

### 7.3 Things That Never Pause the Game
Chat bubbles and emotes · toasts · gauge pops (*cha-ching!*) · waiter call icons · customers arriving and leaving · low-energy and bad-mood warning icons · a hostess passing out (just a banner, since there is no decision to make, so the floor keeps moving).

### 7.4 Active Listening Example

```text
+---------------------------------------------------------------------------------+
|  CUSTOMER (Salaryman): "Man... my manager blamed me for his spreadsheet error   |
|                         in front of the entire department today..."             |
+---------------------------------------------------------------------------------+
|  [CHOICE A: "That's terrible! You work harder than anyone else here." ]         |
|  -> (Needs: Empathy 30+)                                                        |
|  -> Great success! +1.5 Hearts. The gauge speeds up.                            |
|                                                                                 |
|  [CHOICE B: "Maybe you should look into automated macro scripts to fix it?"]    |
|  -> (Needs: Wit 20+)                                                            |
|  -> Neutral. +0.5 Hearts. Customer says, "Yeah, I guess..."                     |
|                                                                                 |
|  [CHOICE C: "Let's forget about work! Cheers to a fun night! *Clink*"]          |
|  -> (Needs: nothing)                                                            |
|  -> Miss. -0.5 Hearts. He feels ignored. The hostess loses energy.              |
+---------------------------------------------------------------------------------+
```

Correct choices show sparkle animations and floating smile emojis over the booth, keeping the mood cozy even under pressure.

---

## 8. Backstage Events (between day and night)

Small story popups that fire during the day-to-night transition, so they never touch the pause rule. Each one is a money-versus-morale choice.

### "The Birthday Showcase Sabotage"
It is Yuki's birthday showcase tonight, but Mia spilled an iced matcha latte on Yuki's custom dress. Yuki is crying backstage.
- **A: Lend her a spare vintage dress from storage.** ($300. Yuki gets "Grateful": +20% charisma tonight. Mia loses 15 energy from guilt.)
- **B: Tell her to wear the basic backup uniform.** ($0. Yuki's mood drops, and her tables cap at 4 hearts tonight.)
- **C: Rush-order professional styling.** ($800. Yuki and Mia gain "Teamwork": +10% gauge speed when seated at neighboring tables.)

### "The Midnight Snack Raid"
The team is wiped out after a holiday weekend. They ask the club to sponsor a big street-food delivery.
- **A: Treat everyone.** ($150. All staff start with +25% energy and "Sugar Rush": dialogue popups resolve 10% faster. Small morale gain.)
- **B: Green tea and rice crackers.** ($20. No energy change. The girls playfully complain online and the weekly hype score dips slightly.)

---

## 9. Winning the Game

### Main Goal: "The Golden Star Gala"
Become the No. 1 Luxury Lounge of the Year. Four requirements:
1. Buy the Tier 4 club (The Apex Penthouse).
2. Raise at least three hostesses to S-Rank.
3. Keep customer reviews at 95% positive or better, measured as the average of the last 14 days. *(Changed from "14 perfect days in a row" so one unlucky night cannot erase two weeks. Still to confirm, Section 15 item 11.)*
4. Pass a surprise inspection by the mysterious "Nightlife & Gourmet Critic."

### Fun Side Achievements
- **"The Tea Party"**: finish a busy night where every table only ordered green tea or mocktails. *(Reward: pastel-green velvet couch skin.)*
- **"Legendary Synergy"**: seat three hostesses with the "Best Friends" trait at neighboring tables and trigger a chain of three bottle orders. *(Reward: golden record player.)*
- **"The Sleepy Lounge"**: finish a full-house Friday with nobody passing out. *(Reward: cat-ear headbands for all staff.)*

---

## 10. First 10 Minutes: Tutorial Script

The player inherits a run-down basement bar from their eccentric Uncle, guided by senior hostess **Aoi**.

### Act I: The Welcome (Daytime)
- **Visual**: Dim basement bar, boxes in corners, dusty ambient lofi.
- **Aoi (smiling, waving)**: *"Whew! Welcome to the family business! Uncle left this place in a bit of a mess, but with your management skills, we'll turn it into a neon paradise. First, let's wake up our team!"*
- **Prompt**: *Click the [Daytime Dashboard] button.*
- **Aoi**: *"Before we open the doors, the girls need to prepare. See Mia over there? She's completely exhausted from moving boxes yesterday. Let's send her to get some rest."*
- **Prompt**: *Drag Mia's card into the [Spa Day] slot ($200, -1 AP).*
- **Aoi**: *"Perfect! Her stamina is fully recovered. Now we're ready for our very first night shift. Let's open the doors!"*

### Act II: The First Customer (Night)
- **Visual**: The neon sign hums on. Soft jazz. A customer sits at Table A with a "Salaryman" icon.
- **Aoi (focused)**: *"Look, our first guest! A Salaryman — tired and wanting someone to listen. Let's send Mia over."*
- **Prompt**: *Drag Mia's card onto Table A.*
- **Visual**: Mia sits down. A **60-second session clock** (one in-game hour) starts above Table A, next to an empty **Bottle Gauge**. A heart meter appears at 1.5.
- **Aoi**: *"Great match! Mia's Empathy fits his needs perfectly. Watch his hearts rise — the happier he gets, the faster that little bottle gauge fills up!"*

### Act III: The First Conversation, the First Bottle
- **Visual**: After 10 seconds, a glowing speech bubble appears over Table A. **The whole club freezes.**
- **Aoi**: *"Oh! He's opening up about his day. Everything pauses while you help Mia choose the perfect response — take your time!"*
- **Prompt**: *Click Table A to open the dialogue menu.*
- *Options: Choice A (Empathy check, success) / Choice B (Wit check, neutral).*
- **Player picks A.**
- **Visual**: Sparkles burst from the table. Hearts jump to 4. The Bottle Gauge visibly speeds up, fills to 100, and pops — *Cha-ching!* A sparkling bottle is served, and Mia toasts with the guest. A sliver of her energy bar drains.
- **Aoi (sparkly eyes)**: *"Wow, look at that! Happy guests fill the gauge fast — and see how Mia drank with him? Every toast costs her a little energy, so keep an eye on that bar. Let's finish the night and count our earnings!"*

---

## 11. Art Asset Production: Pixel-Art Prompts

### Environments
- **Prompt 1 (Tier 1 Venue)**: `Cozy retro pixel art, 16-bit, interior of a small underground Japanese lounge bar, purple and pink neon ambient lighting, low ceilings, three leather booths, a wooden bar counter with glass stools, warm and inviting atmosphere, side-scrolling management game style, high detail --ar 16:9`
- **Prompt 2 (Tier 4 Venue)**: `Elegant luxury penthouse lounge interior, pixel art, 32-bit style, floor-to-ceiling glass windows showing a sparkling futuristic Tokyo skyline at night, gold and dark blue marble textures, minimalist upscale booths, ambient glowing waterfalls, lo-fi aesthetic --ar 16:9`

### Characters
- **Prompt 3 (Tired Salaryman)**: `Pixel art character sheet, 16-bit, Japanese salaryman character, messy corporate suit, loose tie, expressions: tired, sighing, drinking happily, smiling with floating heart icon, cute and stylized game asset, isolated background`
- **Prompt 4 (Elite Hostess, S Rank)**: `Pixel art character asset, 16-bit, elegant Japanese hostess character, vintage velvet dress, sleek hair updo, expressions: welcoming smile, laughing, pouring champagne, winking with sparkle emote, cozy anime game style, isolated background`

---

## 12. Code Sketch (reference only — the design sections above are the source of truth)

```python
NIGHT_LENGTH = 300.0      # 8:00pm to 1:00am. 1 game hour = 60 real seconds
LAST_SEATING = 240.0      # 12:00am. Proposed: no new walk-ins after this
SESSION_LENGTH = 60.0
EXTENSION_LENGTH = 30.0   # one extension max, customer pays a fee

class Hostess:
    # stats: empathy, wit, refinement, charisma_base (0.8-1.5), alcohol_tolerance
    # pay: base_wage, commission_cut, rank ("C"/"B"/"A"/"S")
    # wellbeing: energy, mood (nightly), morale (long-term)
    # drink_craft: 0-3 (Pacing / Switch / Iron Grace); iron_grace_available: bool
    # status: "Ready" | "OnTable" | "Break" | "Out" | "Hungover"
    pass

class Table:
    def tick(self, dt, club_frozen):
        if club_frozen:                       # a choice popup pauses EVERYTHING
            return
        self.session_clock -= dt
        self.hostess.energy -= 0.02 * dt      # slow drain just from working

        rate = (self.customer.base_fill
                * (1 + self.customer.hearts / 10)
                * self.hostess.charisma())    # includes outfit, stylist, morale bonus
        if self.hostess.switch_active:
            rate *= self.switch_modifier()    # 10% slower; no penalty with a top bartender;
                                              # doubled at a CEO table unless DC3 / high Refinement
        self.bottle_gauge += rate * dt

        if self.bottle_gauge >= 100:
            self.pop_bottle()
        if self.session_clock <= 0:
            self.queue_pause_popup("extend_or_close")

    def pop_bottle(self):
        bottle = self.customer.pick_bottle()              # by type + current hearts
        self.club.cash += bottle.price * (1 - self.hostess.commission_cut)
        drain = toast_drain(bottle.price) * self.hostess.drink_craft_multiplier()
        self.hostess.energy -= drain
        self.bottle_gauge = 0
        if self.hostess.energy <= 0:
            self.handle_zero_energy()

    def handle_zero_energy(self):
        if self.hostess.iron_grace_available:             # S-rank, once per night
            self.hostess.iron_grace_available = False
            self.end_session(clean=True)                  # graceful exit, no Hungover
        else:
            self.hostess.status = "Out"                   # done for the night
            self.hostess.pending_hungover = True          # cleared by Driver / Spa Day
            self.end_session(clean=False)

def close_of_night():
    for staff in floor_staff:                             # waiters, bartenders, aura staff
        if not pay(staff.wage):
            staff.unpaid_nights += 1
            staff.morale -= UNPAID_HIT
            if staff.unpaid_nights >= 2:
                staff.quit()                              # the money-pressure rule
        else:
            staff.unpaid_nights = 0
```

---

## 13. Save File Format (reference, JSON)

```json
{
  "save_version": "0.3.0",
  "timestamp": "2026-08-04T14:30:00Z",
  "profile": {
    "player_name": "Manager",
    "club_name": "Neon Dreams",
    "current_day": 24,
    "action_points_remaining": 3
  },
  "economy": {
    "club_cash": 14500,
    "total_revenue_earned": 84200,
    "current_venue_tier": 2,
    "floor_staff_payroll": [
      { "staff_id": "w_ken", "role": "waiter", "wage": 15, "unpaid_nights": 0, "morale": 80 },
      { "staff_id": "b_taro", "role": "bartender", "wage": 40, "unpaid_nights": 1, "morale": 55 }
    ]
  },
  "club_state": {
    "active_decor_skins": {
      "couch_skin_id": "velvet_red_02",
      "music_player_id": "vintage_vinyl_player"
    },
    "unlocked_menu_items": [
      "green_tea_pot", "house_highball", "premium_craft_gin", "sparkling_rose_champagne"
    ]
  },
  "hostess_roster": [
    {
      "hostess_id": "h_yuki_01",
      "name": "Yuki",
      "rank": "S",
      "experience_points": 4500,
      "current_energy": 82.5,
      "mood": 70,
      "morale": 85,
      "status": "Ready",
      "commission_cut": 0.22,
      "drink_craft_tier": 3,
      "iron_grace_used_tonight": false,
      "pending_hungover": false,
      "stats": {
        "empathy": 45, "wit": 35, "refinement": 50,
        "charisma": 1.4, "alcohol_tolerance": 60
      },
      "equipped_items": ["item_vintage_velvet_dress", "item_sparkly_hairpin"],
      "unlocked_backstory_nodes": [1, 2, 3]
    },
    {
      "hostess_id": "h_mia_02",
      "name": "Mia",
      "rank": "B",
      "experience_points": 1200,
      "current_energy": 12.0,
      "mood": 30,
      "morale": 62,
      "status": "Break",
      "commission_cut": 0.14,
      "drink_craft_tier": 1,
      "iron_grace_used_tonight": false,
      "pending_hungover": true,
      "stats": {
        "empathy": 20, "wit": 40, "refinement": 15,
        "charisma": 0.9, "alcohol_tolerance": 25
      },
      "equipped_items": ["item_basic_uniform"],
      "unlocked_backstory_nodes": [1]
    }
  ],
  "unlocked_achievements": ["ach_tea_party_complete", "ach_first_bottle"]
}
```

---

## 14. Steam Achievement Cards

### Card 1: "The Tea Party"
```text
+-------------------------------------------------------------------------+
| [🎨 ICON: A pixel-art, pastel-green teapot surrounded by sparkle stars] |
|                                                                         |
| **THE TEA PARTY** (Hidden Achievement)                                  |
| *Flavor*: "Who needs bubbles when you have dynamic conversation?"       |
|                                                                         |
| **Requirement**: Complete any high-traffic Friday night shift with a    |
| total revenue exceeding $1,000 where customers only ordered green tea   |
| or mocktails.                                                           |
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
| **Requirement**: Seat 3 hostesses sharing the "Best Friends" trait at   |
| neighboring tables, triggering a chain of three bottle orders in one    |
| night.                                                                  |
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
| [🔒 LOCKED: Progress 75%] -> Reward: "Equipable Cat Ears" for staff     |
+-------------------------------------------------------------------------+
```

---

## 15. Open Questions & To-Do List

### 15-A. Things the doc mentions but never defines (fix these first)
1. **How hearts move.** Hearts power the whole Bottle Gauge, but the only written rule is the dialogue popup (±0.5 to 1.5). Missing: how many hearts a customer starts with, whether hearts climb on their own when the match is good (the tutorial implies yes), whether they drop when he is ignored, whether trouble at the next table lowers them, and the cap. No other number in the game can be balanced until this exists.
2. **Money that isn't bottles.** Right now a non-extended Salaryman earns the club $0, because his gauge cannot reach 100 in 60 seconds. The real-world fix: a **seat charge** (every customer pays just for the table time), cheap regular drink orders, and **"lady's drinks"** (the customer buys the hostess a drink: small money, a small toast, and a natural fit with Drink Craft). This also keeps waiters busy at Tier 1, so the delivery gameplay isn't dead until Tier 3. *(Also: 1.4 originally mentioned a "drink check" from the old version. Rewrite that line when this is designed.)*
3. **How hostesses grow.** The save file has XP and ranks C to S, and winning needs three S-Ranks, but nothing says how XP is earned, what a rank-up requires, how stats grow, or where the stat-training button even is in the daytime menu. (The "no training two days in a row" rule limits a training action that does not exist yet.)
4. **Scheduling shifts.** Morale depends on "how tight her shift is" and the base wage is "per scheduled shift," but there is no schedule system: how many hostesses work per night, rest-day rules, and how the player actually assigns them.
5. **Where reviews and hype come from.** Winning needs 95% positive reviews, and popups threaten "bad reviews," but nothing says how a leaving customer turns into a review (his hearts at exit?), or what the weekly hype score actually changes (more walk-ins? richer ones?).
6. **What benched hostesses do.** When pulled off a table, does she recover energy backstage, or just stop losing it? The whole rotation strategy, and the point of pulling early, depends on this one number.
7. **Trait system (Yakuza 0 Cabaret Club style) + Bond.** *(Direction set by Ming, 2026-08-04. Needs its own design session.)* Hostesses get personality type tags like Y0's Club Sunshine (*Cute, Beauty, Funny, Party, Intellectual, Sexy*) on top of their number stats. To decide together:
   - Which types, and how many? Keep Y0's six, or make our own cozy set (for example, swap *Sexy* for *Elegant*)?
   - Do customers show a "wanted type" icon before seating, like Y0, with a bonus for a match and a penalty for a miss? And how does that live alongside the Section 6 stat preferences: two layers (stats = dialogue checks, types = seating bonus) or one merged system?
   - Where do traits come from: born with them (the Tier 2 Scout could then search by trait, ties to item 12), from outfits, from Bond level, or a mix?
   - One type per hostess, or a main plus a secondary?
   - Fold in the loose ends: the "Best Friends" trait (an achievement needs it), outfit "passive traits," and what Bond level actually does (the Rooftop Cafe raises it, toward what?). Related: items 12 and 23.

### 15-B. Needs a decision
8. **Last seating at midnight**: yes or no?
9. **Stopping roster hoarding**: base wage, a hard roster cap per tier, or both?
10. **Extensions**: confirm one-per-customer max, and set the fee per customer type.
11. **Review target**: confirm the 14-day average (changed from 14 perfect days in a row).
12. **Where hostesses come from**: a fixed, hand-written cast; randomly generated ones; or a mix (a core written cast plus generated extras)? Backstories and bond scenes only work with written characters, but the Tier 2 Scout implies generated ones.
13. **Platform and price.** Removing the real-time lockout quietly decided this is a paid PC game on Steam. Write it down, because it shapes every money-related decision.

### 15-C. Needs numbers
14. **Customer arrival table per club tier**: how often people walk in, and what mix of types. Nothing can be balanced before this exists.
15. **Bottle price list**, plus how much energy each price level costs at the Toast.
16. **Pulling a hostess early**: any downside? Does the customer leave happy above a certain hearts level?
17. **AP at higher tiers**: 3 AP cannot cover a 12-hostess roster at Tier 4. More AP per tier, or actions that cover several hostesses at once?

### 15-D. Systems that don't exist yet, but must
18. **Hiring before Tier 2**: the starting roster size, and how the player hires before the Scout unlocks.
19. **The calendar**: weekday vs weekend crowds (the Friday achievements and "holiday weekend" event assume they exist), plus a target campaign length. Rough guess: about 60 in-game days, roughly 10 hours of play.
20. **What each club tier upgrade costs and requires.**
21. **The Critic's inspection**: win condition #4 has no rules at all. What is scored? Is it a scripted special night? Does the player get any warning?
22. **Hitting $0**: what actually happens beyond staff quitting? Cozy games usually give a soft landing (for example, the Uncle lends emergency money, with strings attached) instead of a game-over screen. Decide and write it.
23. **More customer types**: three types across four club tiers is thin, and the tier descriptions promise influencers, lawyers, and celebrities that do not exist as gameplay. Reskins, or 2 to 3 genuinely new types? (An "Influencer" who wants photos would plug straight into the hype system.)

### 15-E. Missing document sections
24. **A one-page summary**: the pitch, who it is for, similar games (Yakuza 0's club minigame / Dave the Diver / Overcooked), platform, and price.
25. **Design pillars**: write down the rules we keep ruling by, so future decisions stay consistent. So far: never punish in real-world time; always warn before something bad becomes permanent; choices pause the game, reading is never a race; visible progress bars instead of dice rolls.
26. **A content count table**: how many hostesses, events, bottles, traits, achievements. For scoping the work, not for design.
27. **Music direction**: the tier descriptions imply a soundtrack plan (lo-fi synth → jazz piano → city-pop → soft orchestral). It needs its own half page.

### 15-F. Saved for Version 2
28. **Nomination (shimei)** — paid requests for a specific hostess, plus a regulars system — and **dinner dates (dōhan)**. See 4.5.

---

**Suggested order of attack**: 1 → 2 (every other number depends on them) → 3 → 4 (the whole mid-game) → 14 (the arrival table) → the decisions in 15-B → the rest.
