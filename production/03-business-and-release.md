# STUDIO 03 — Business, Release, and Player Support
**Game:** Last Piece Standing  
**Studio:** Checkpoint Studios  
**Slogan:** Every move matters.  
**Status:** Classroom business/release plan for a game concept; this is not a playable product.

This document collects the STUDIO 03 deliverables and the three explanation criteria shown in the rubric. It follows the decisions already made for the project: four core team members, paid outside specialists, PC/Desktop, two-player chess-plus-battle gameplay, a $7.99 main price, YouTube and TikTok promotion, and a $25 marketing budget.

---

## 1. Plan the work and costs

### Team structure and eight jobs

Four core members share the eight studio jobs. Outside specialists are paid for focused work.

| Job | Owner | Main responsibility |
|---|---|---|
| Game designer | Core member 1 | Defines chess rules, battle rules, balance, and player experience |
| Producer | Core member 1 | Tracks schedule, dependencies, risks, and communication |
| Programmer | Core member 2 | Builds chess movement, battles, transitions, and game systems |
| Artist | Core member 3 | Creates pieces, board, arenas, and promotional visuals |
| Animator | Core member 3 | Creates piece movement, battle animation, and transitions |
| UI designer | Core member 4 | Designs menus, instructions, indicators, and result screens |
| Tester | Core member 4 | Tests chess rules, battle outcomes, accessibility, and bugs |
| Sound designer | Paid specialist | Creates music and sound effects |
| Pixel-art/animation specialist | Paid specialist | Provides extra art and animation support when needed |

The four core members cover the eight ongoing roles; the two specialists are paid external support rather than additional core members.

### Twelve-task schedule

Tasks are listed in dependency order. Durations are estimates, not guaranteed deadlines.

| # | Task | Estimated time | Owner | Depends on / backup |
|---:|---|---|---|---|
| 1 | Confirm studio identity and first-version scope | 2 days | Producer | Starting task; if delayed, keep the approved concept and postpone optional branding details |
| 2 | Finalize chess and battle rules | 1 week | Game designer | Task 1; if rules are unclear, test a small number of sample capture situations before coding |
| 3 | Build a basic prototype | 2 weeks | Programmer | Task 2; if the full prototype takes too long, demonstrate one chess move and one sample battle first |
| 4 | Program legal chess movement and capture rules | 2 weeks | Programmer | Tasks 2–3; if delayed, prioritize legal movement and turn order |
| 5 | Build the top-down capture-battle system | 2 weeks | Programmer | Tasks 2–3; if delayed, start with one simple arena and a small set of piece abilities |
| 6 | Create chess pieces, arenas, and interface visuals | 2 weeks | Artist, UI designer, paid art specialist | Approved art direction; if delayed, use simple readable placeholder art |
| 7 | Add movement, battle, and transition animations | 1 week | Animator, paid animation specialist | Tasks 5–6; if delayed, use clear static feedback rather than delaying core testing |
| 8 | Create sound effects and audio | 1 week | Paid sound designer | Working prototype; if delayed, use temporary sound or silence for the test build |
| 9 | Test chess rules, battles, and transitions | 1 week | Tester | Tasks 4–8; if delayed, test the highest-risk capture and turn-change cases first |
| 10 | Fix major bugs and review balance | 1 week | Programmer, designer, tester | Task 9; if delayed, defer optional features and fix game-blocking issues first |
| 11 | Prepare store page, instructions, trailer, and ads | 1 week | UI designer, artist, producer | Stable concept/build information; if delayed, publish only accurate essential information |
| 12 | Prepare release and first-week support | 1 week | Producer and full team | Tasks 10–11; if delayed, postpone release rather than release a broken build |

### Three major risks and backup plans

| Risk | Why it matters | Backup plan |
|---|---|---|
| Chess and battle rules conflict or create unfair outcomes | Players may not understand why a capture succeeds or fails | Write clear rules, test unusual capture situations, and simplify unclear rules before adding more abilities |
| Switching between chess and battle interrupts turns or loses board state | A transition bug could stop the match or produce the wrong result | Save the board state before each battle, test both possible battle outcomes, and restore the board before the next turn |
| Development takes longer than planned | The team may not finish the core gameplay and testing | Protect the core features; postpone extra arenas, custom piece appearances, and extra battle abilities |

### Eight-row budget

These are estimated classroom-project costs. The four core members' labor is assumed to be unpaid for this exercise; a real commercial budget would also need wages, taxes, legal/accounting costs, and other operating expenses.

| Budget item | Estimated cost (USD) |
|---|---:|
| Paid pixel-art specialist | $500 |
| Paid animation specialist | $450 |
| Paid music/sound specialist | $350 |
| External playtesting | $250 |
| Software and asset tools | $150 |
| Equipment and test setup | $300 |
| YouTube/TikTok promotion | $25 |
| Contingency fund | $300 |
| **Total** | **$2,325** |

**Checked total:** $500 + $450 + $350 + $250 + $150 + $300 + $25 + $300 = **$2,325**.

---

## 2. Compare prices and check sales math

### Two price options

| Option | Price | Purpose |
|---|---:|---|
| Lower comparison price | $4.99 | Lower-cost option for comparing sales outcomes |
| Main selected price | **$7.99** | Selected planned price for the store page |

### Assumed store/payment fees

For this classroom estimate, use the selected assumptions: 10% platform share, 2.9% payment processing, and $0.30 per transaction. These are planning assumptions, not a promise of current store fees.

**Estimated money kept per sale**  
Price − (10% × price) − (2.9% × price) − $0.30

| Price | 10% platform fee | 2.9% processing | Fixed fee | Estimated kept per sale |
|---:|---:|---:|---:|---:|
| $4.99 | $0.499 | $0.14471 | $0.30 | $4.04629 (about $4.05) |
| $7.99 | $0.799 | $0.23171 | $0.30 | $6.65929 (about $6.66) |

### Two sales scenarios

| Scenario | Gross sales | Estimated amount kept after listed fees |
|---|---:|---:|
| 250 sales at $4.99 | 250 × $4.99 = $1,247.50 | 250 × $4.04629 = **$1,011.57** |
| 100 sales at $7.99 | 100 × $7.99 = $799.00 | 100 × $6.65929 = **$665.93** |

The lower-price scenario earns more in this example because it assumes 250 sales instead of 100. It does not prove that the lower price will sell more copies. Both scenarios are estimates.

Compared with the $2,325 project budget, the estimated amount kept would leave:
- 250 sales at $4.99: $1,011.57 − $2,325 = **−$1,313.43**.
- 100 sales at $7.99: $665.93 − $2,325 = **−$1,659.07**.

These are not full profit forecasts. They exclude taxes, refunds, chargebacks, wages for the core team, and other costs. The calculation shows why the team would need more sales or a lower development budget to cover the estimated costs.

---

## 3. Store page and four advertisements

### Pretend store page

# LAST PIECE STANDING
**Checkpoint Studios**  
*Every move matters.*

### Chess meets battle!
Plan smart. Fight hard. Protect your pieces.

Last Piece Standing combines classic chess strategy with top-down battles. When a capture is attempted, the two involved pieces enter a battle. The defender can win and prevent the capture. If the attacker wins, the capture succeeds. The overall goal is still checkmate.

### Features
- Classic chess movement and strategy.
- Top-down battles that decide attempted captures.
- Two-player competition.
- Check and checkmate.
- Return to the chessboard after each battle.

**Platform:** PC / Desktop  
**Players:** 2  
**Genre:** Strategy / Action  
**Planned price:** $7.99

*AI gameplay concept — not a playable game.*

### Four advertisements

The four ad concepts below use only the approved game idea and the selected YouTube/TikTok channels.

#### Ad 1 — Vertical video (TikTok, 9:16)

**Length:** 15 seconds  
**Visual sequence:**
1. (0–3 sec) A knight moves toward a pawn. Text: “You tried to capture my pawn…”
2. (3–5 sec) Gold banner: “CAPTURE BATTLE!”
3. (5–11 sec) Knight and pawn face off in the overhead arena.
4. (11–13 sec) Defender wins; show that the pawn stays on the board.
5. (13–15 sec) Logo and slogan: “LAST PIECE STANDING — Every move matters.”

**Caption:** “A capture isn't guaranteed. Can you defend your piece?”

#### Ad 2 — Wide image advertisement (YouTube banner / landscape graphic)

**Headline:** ONE CAPTURE. ONE BATTLE.  
**Supporting text:** “Plan smart. Fight hard. Protect your pieces.”  
**Visual:** A cream knight with a blue scarf faces a red pawn with a red scarf. Place a small chessboard on one side and the overhead battle arena on the other. Use navy, blue, cream, gold, and red with bold readable outlines.  
**Footer:** “Last Piece Standing | Checkpoint Studios | Every move matters.”  
**Disclaimer:** “AI gameplay concept — not a playable game.”

#### Ad 3 — Text post (YouTube community post or TikTok caption)

**Copy:**  
“Chess meets battle! In Last Piece Standing, every attempted capture starts a top-down battle. The defender can fight back and prevent the capture. Plan your moves, choose your battles, and protect your pieces.  
**Last Piece Standing — Every move matters.**  
AI gameplay concept — not a playable game.”

#### Ad 4 — 20-second video cut

| Time | Shot |
|---|---|
| 0–3 sec | Opening chessboard and game title |
| 3–6 sec | Blue knight approaches red pawn; attempted capture |
| 6–8 sec | Gold “CAPTURE BATTLE!” transition |
| 8–14 sec | Short overhead battle sequence |
| 14–17 sec | Defender wins; capture is prevented |
| 17–20 sec | Return to chessboard, logo, and slogan |

Keep the disclaimer visible throughout: **“AI gameplay concept — not a playable game.”** This is an editing plan; an MP4 export must be created separately.

### Two selected places to reach players

1. **YouTube:** Use the longer concept trailer, gameplay-explanation clips, and community posts. It gives the team room to explain the chess-to-battle mechanic and show how the result affects the board.
2. **TikTok:** Use short vertical clips showing one clear capture situation and its battle result. It is suited to quick discovery and short feedback, but comments need active moderation.

The team should use both channels to explain the game clearly, not promise features that are not in the concept.

---

## 4. Release kit

### Release announcement (draft)

**LAST PIECE STANDING — A NEW WAY TO PLAY CHESS**

Chess meets battle! Last Piece Standing combines chess strategy with top-down battles that decide attempted captures. The defender can win and protect a piece, so every capture attempt becomes a new challenge.

Created by Checkpoint Studios.  
**Every move matters.**

*This is a concept announcement for a classroom project. The game is not currently playable or released.*

### Pretend publisher email (draft — do not send)

**Subject: Last Piece Standing — Game Concept Submission**

Hello,

I’m sharing Last Piece Standing, a two-player game concept from Checkpoint Studios. It combines traditional chess strategy with top-down battles that determine whether an attempted capture succeeds. The defender can win a battle and prevent the capture, while the overall objective remains checkmate.

The planned platform is PC/Desktop. The concept focuses on readable chess gameplay, clear battle transitions, and a balance between strategic planning and action.

Thank you for taking the time to review the concept.

Checkpoint Studios  
*Every move matters.*

*This email is a classroom draft and has not been sent.*

### Nine release steps

**Before release**
1. Finish the core chess and battle systems, then test legal moves, capture outcomes, and transitions.
2. Check the store page, price, screenshots, instructions, and disclaimer for accuracy.
3. Prepare the YouTube trailer, TikTok vertical clip, and support/FAQ materials.

**On release day**
4. Publish the build and store page only after the team confirms the product is ready.
5. Post the trailer and a short explanation on YouTube.
6. Post the vertical capture-battle clip on TikTok and monitor comments.

**During the first week**
7. Review player questions and bug reports; remove spam or harmful comments.
8. Group reports by severity and reproduce important issues before changing the game.
9. Share a short status update and prioritize fixes for the next update.

These are planned steps, not evidence that a real product has been released.

---

## 5. Player-support kit

### Five frequently asked questions

**1. What kind of game is Last Piece Standing?**  
It is a two-player strategy concept that combines chess with top-down shooter battles.

**2. What is the goal?**  
The overall goal is still to checkmate the opposing king.

**3. What happens when I try to capture a piece?**  
The two pieces involved enter a battle. The battle result decides whether the capture succeeds.

**4. Can the defender stop a capture?**  
Yes. If the defender wins the battle, the capture is prevented and the defending piece stays on the board.

**5. What platform is planned?**  
The planned platform is PC/Desktop. This is currently a concept, not a playable release.

### Bug-report form template

Use this template if a playable test build is ever provided. Do not include passwords, home addresses, phone numbers, or other private information.

- **Game version/build:**  
- **Device/operating system:**  
- **Where did the issue happen?** (chessboard / battle / transition / menu / other)  
- **Steps to reproduce:**  
- **What did you expect to happen?**  
- **What happened instead?**  
- **Does it happen every time?** (yes / no / unsure)

### Help-reply template

“Thanks for reporting this issue. We’ll review the steps and try to reproduce it. If we can confirm the problem, we’ll add it to the bug list and prioritize it based on how much it affects gameplay. Please don’t send passwords or private personal information. — Checkpoint Studios Support”

### Three community rules

1. **Be respectful:** Criticize ideas and game features without insulting other players.
2. **Keep feedback useful:** Explain what happened and how the game could be clearer or fairer; do not spam.
3. **Protect privacy:** Do not post personal information, passwords, private messages, or someone else’s details.

### First update plan — Version 0.2

1. Fix high-impact chess movement, capture, and turn-order bugs.
2. Improve the chess-to-battle transition and make the winner/result easier to understand.
3. Review feedback about battle fairness and adjust unclear rules.
4. Retest the core match from the opening move through checkmate.
5. Keep extra arenas, custom appearances, and extra abilities out of this update unless the core experience is stable.

### Three accessibility options

1. **Remappable controls:** Let players change key bindings to controls that are comfortable for them.
2. **More than color cues:** Pair blue/red colors with labels, symbols, and clear outlines so information is not communicated by color alone.
3. **Adjustable presentation:** Offer subtitles, separate volume controls, and reduced screen-shake/flash effects.

### Minimal player-data plan

Only collect information needed to operate the game and respond to a support request.

- For a bug report, ask for the game version, device/operating system, where the issue happened, and reproduction steps.
- Do not ask for a player's real name, home address, phone number, school, contacts, or passwords for routine support.
- Avoid collecting precise location or tracking behavior for this small game concept.
- Make optional feedback possible without requiring an account when practical.
- Explain what is collected and why, limit access to the team members who need it, and delete reports when they are no longer needed.
- Because the intended audience includes teenagers, use appropriate privacy safeguards and moderation; do not invite players to share personal details publicly.

---

## 6. Explain the player-support process (rubric skill: plan a game from idea through player support)

The process connects each stage to the next:

1. **Idea and planning:** Define the audience, PC/Desktop platform, chess-plus-battle concept, core rules, and first-version features.
2. **Prototype:** Test a small chessboard and one capture battle to see whether the central idea works.
3. **Production:** Build chess movement, battle mechanics, visuals, animation, sound, and interface.
4. **Testing:** Test legal chess moves, both possible battle outcomes, board-state restoration, and turn changes.
5. **Release preparation:** Prepare accurate store information, instructions, trailer, accessibility settings, and support materials.
6. **Player support:** Receive bug reports and questions, reproduce issues, prioritize fixes, communicate status, and plan updates.

**How feedback changes the plan:** If players say battles feel unfair, the designer reviews the rules. If controls are confusing, the programmer and UI designer review them. If pieces are difficult to identify, the artist improves their silhouettes and labels. The tester checks the change, and the producer updates the schedule. This creates a loop from player feedback back into development.

**Why this process matters:** It prevents the team from treating release as the end of development. Testing and support help the team decide what to fix before adding optional features.

---

## 7. Explain player privacy risks (rubric skill: explain player privacy)

Privacy risks include collecting more information than the game needs, exposing information in public bug reports, keeping support records longer than necessary, and allowing unmoderated social posts to reveal personal details. These risks are especially important because the intended audience includes teenagers.

The minimal-data plan above reduces these risks by requesting only technical details needed to reproduce a bug, avoiding sensitive personal details and precise location, limiting access to reports, and deleting information when it is no longer needed. Community rules also remind players not to post private information. The team should explain the purpose of any data collection clearly and use appropriate safeguards.

**Why minimal collection is the better choice here:** A small two-player PC game can usually troubleshoot a bug with a version number, device information, and reproduction steps. Collecting extra personal details would add privacy risk without helping solve most gameplay bugs.

---

## 8. Explain social media in game communities (rubric skill: explain social media)

| Channel | Best role for this project | Benefits | Risks / team response |
|---|---|---|---|
| YouTube | Longer trailer, mechanic explanations, progress updates, and community posts | Gives viewers time to understand the chess/battle loop and lets the team answer common questions | Viewers may expect features that are not planned; keep videos accurate and label concept material clearly |
| TikTok | Short vertical clips showing a capture attempt and battle result | Helps new viewers quickly understand the hook and gives the team a place to observe reactions | Comments can become spammy or reveal personal details; moderate comments and enforce privacy/community rules |

**How the channels support the community:** YouTube is the better place for longer explanations and update information. TikTok is useful for short discovery clips and quick reactions. Both should direct players to accurate information and safe feedback channels. The team should not ask teenage players to post personal information, and should moderate comments rather than treating every comment as verified feedback.

---

## Rubric completion checklist

| Rubric requirement | Included here |
|---|---|
| Eight jobs | Section 1 |
| Twelve tasks with time, order, and owners | Section 1 |
| Three risks with backup plans | Section 1 |
| Eight budget rows and checked total | Section 1 |
| Two price/payment choices and one selected price | Section 2 |
| Store fee assumptions and money kept per sale | Section 2 |
| Two sales scenarios with calculations | Section 2 |
| Priced store page | Section 3 |
| Four ads: vertical video, wide image, text post, 15–20 second cut | Section 3 |
| Two places/channels to reach players | Section 3 |
| One release announcement | Section 4 |
| One pretend publisher email | Section 4 |
| Nine release steps: three before, three on release day, three first week | Section 4 |
| Five FAQs | Section 5 |
| One bug-report form | Section 5 |
| One help reply | Section 5 |
| Three community rules | Section 5 |
| One first-update plan | Section 5 |
| Three accessibility options | Section 5 |
| Minimal list of player data needed | Section 5 |
| Explain the process from idea through player support | Section 6 |
| Explain player privacy risks and minimal collection | Section 7 |
| Compare social media channels and their community role | Section 8 |

**Submission note:** This file contains written plans, copy, and specifications. It does not create a playable game, publish ads, send the publisher email, or generate the MP4/video and image files. Any separate visual assets must be added as files before claiming they are stored in this repository.
