# STUDIO 03 — Business and Release Plan

**Game:** Last Piece Standing  
**Studio:** Checkpoint Studios  
**Slogan:** Every move matters.  
**Status:** Classroom business plan for a game concept; not a playable product.

## 1. Team, jobs, and ownership

The studio uses four core members who share the eight required jobs. Outside specialists are paid to support the artist and animator when extra pixel-art or animation work is needed; they are not counted as additional core jobs.

| Job | Owner | Main responsibility |
|---|---|---|
| Game designer | Core member 1 | Define chess rules, battle rules, balance, and player experience |
| Producer | Core member 1 | Organize schedule, dependencies, budget, and communication |
| Programmer | Core member 2 | Build chess movement, battle system, and transitions |
| Artist | Core member 3 | Create pieces, board, arenas, and promotional visuals |
| Animator | Core member 3 | Animate movement, battles, and chess/battle transitions |
| UI designer | Core member 4 | Create menus, indicators, instructions, and result screens |
| Tester | Core member 4 | Test chess rules, battles, accessibility, and bugs |
| Sound designer | Paid specialist | Create music and sound effects |
| Pixel-art/animation specialist | Paid specialist | Provide additional art/animation support when needed |

Core team labor is treated as unpaid for this classroom estimate. A real commercial budget would need to include wages, taxes, legal/accounting costs, and other expenses.

## 2. Twelve-task production schedule

The tasks are ordered by dependency. Time estimates are planning estimates, not completed work.

| # | Task | Time estimate | Owner | Dependency / output |
|---|---|---:|---|---|
| 1 | Confirm scope, studio identity, and first-version features | 2 days | Producer + designer | Sets the project limits |
| 2 | Finalize chess rules and battle/capture rules | 1 week | Designer | Rules document for programming |
| 3 | Build a basic chess-and-battle prototype | 2 weeks | Programmer | Depends on task 2 |
| 4 | Program legal chess movement and capture handling | 2 weeks | Programmer | Depends on prototype |
| 5 | Build the top-down battle system and connect capture outcomes | 2 weeks | Programmer + designer | Depends on tasks 2–3 |
| 6 | Create the board, pieces, arenas, and interface | 2 weeks | Artist + UI designer; paid art support | Supplies game visuals |
| 7 | Animate pieces, battle actions, and phase transitions | 1 week | Animator; paid animation support | Depends on tasks 5–6 |
| 8 | Create sound effects and music | 1 week | Paid sound specialist | Uses approved game events |
| 9 | Test chess rules, capture battles, and transitions | 1 week | Tester | Depends on working systems |
| 10 | Fix high-priority bugs and adjust balance | 1 week | Programmer + designer | Uses task 9 test report |
| 11 | Prepare store page, trailer, instructions, and release materials | 1 week | UI designer + artist + producer | Uses stable game information |
| 12 | Prepare release build, publish when ready, and collect feedback | 1 week | Producer + full team | Depends on testing and final build |

## 3. Three major risks and backup plans

| Risk | Why it matters | Backup plan |
|---|---|---|
| Chess rules and battle outcomes conflict or create confusing edge cases | A battle must not make the board state unfair or invalid | Write down capture rules first; test unusual capture situations early; temporarily disable a problematic battle rule until fixed |
| Chess-to-battle transition loses a turn or the wrong piece | Players may lose progress or misunderstand who won | Save the board state before each battle; show both participants and the result; if the transition fails, return safely to the saved board state |
| Development takes longer than planned | The core game may not be ready for release | Protect time for testing; delay extra arenas, custom appearances, and extra abilities; prioritize chess, battles, and return-to-board flow |

## 4. Eight-row estimated budget

| # | Budget item | Estimated cost (USD) |
|---|---|---:|
| 1 | Paid pixel-art specialist | $500 |
| 2 | Paid animation specialist | $450 |
| 3 | Paid music/sound specialist | $350 |
| 4 | External playtesting | $250 |
| 5 | Software and asset licenses | $150 |
| 6 | Equipment and test setup | $300 |
| 7 | YouTube/TikTok promotion | $25 |
| 8 | Contingency for unexpected costs | $300 |
|  | **Total estimated budget** | **$2,325** |

The four core members' labor is assumed unpaid in this school-project estimate. The total is therefore not a complete real-world commercial budget.

## 5. Price choices and selected price

Two possible one-time prices:

- **Choice A: $4.99** — lower entry price.
- **Choice B: $7.99** — selected main price; provides more revenue per sale to help cover development costs.

**Selected store:** itch.io, as a planned storefront.

**Fee assumptions used for this classroom calculation:** 10% platform share, estimated 2.9% payment processing, and $0.30 per transaction. These are planning assumptions selected for the assignment, not a promise of current or future store fees. Actual fees and taxes must be checked before a real release.

### Estimated money kept per sale

Formula:  
**Net per sale = price − (10% × price) − (2.9% × price) − $0.30**

| Price | Platform share (10%) | Processing (2.9%) | Fixed fee | Estimated kept per sale |
|---:|---:|---:|---:|---:|
| $4.99 | $0.499 | $0.145 | $0.30 | **$4.05** |
| $7.99 | $0.799 | $0.232 | $0.30 | **$6.66** |

More precisely, the estimates are $3.74629 (about $3.75) at $4.99 and $6.65929 (about $6.66) at $7.99.

### Sales scenarios and cost recovery

| Scenario | Gross sales | Estimated kept after listed fees | Difference from $2,325 budget |
|---|---:|---:|---:|
| 100 copies at $7.99 | $799.00 | $665.93 | **−$1,659.07** |
| 250 copies at $4.99 | $1,247.50 | $936.57 | **−$1,388.43** |

The calculation multiplies the estimated amount kept per copy by the number of copies. It then subtracts the $2,325 estimated budget. Both examples are below the break-even point.

### Estimated break-even copies

- At $7.99: $2,325 ÷ $6.65929 = 349.14, so approximately **350 copies**.
- At $4.99: $2,325 ÷ $3.74629 = 620.62, so approximately **621 copies**.

These are estimates before income taxes, refunds, chargebacks, or expenses not listed in the budget. Actual storefront fees may differ.

## 6. Store page draft

# LAST PIECE STANDING
**Checkpoint Studios**  
*Every move matters.*

### Chess meets battle!

Plan smart. Fight hard. Protect your pieces.

Last Piece Standing combines classic chess strategy with fast-paced top-down battles. When a player attempts a capture, the two involved pieces enter a battle. The defender can win and prevent the capture, so every capture attempt carries a risk.

### Features
- Classic chess movement and strategy
- Top-down battles when captures are attempted
- Two-player competition
- Check and checkmate objective
- Battle results determine whether a capture succeeds

**Platform:** PC / Desktop  
**Players:** 2  
**Genre:** Strategy / Action  
**Planned price:** $7.99

**Concept disclaimer:** AI gameplay concept — not a playable game.

## 7. Four advertisements

### Ad 1 — Vertical video (YouTube Shorts / TikTok, 9:16)
**Length:** 15 seconds  
**Visual sequence:**
- 0–3 sec: Show the knight moving toward the pawn. Text: “A capture is never guaranteed.”
- 3–5 sec: Gold “CAPTURE BATTLE!” transition.
- 5–11 sec: Show the blue knight and red pawn in the overhead battle arena.
- 11–13 sec: Red defender wins. Text: “DEFENDER WINS!”
- 13–15 sec: Return to chessboard and show title: “LAST PIECE STANDING — Every move matters.”

**Caption:** Chess strategy meets top-down battles. Would you risk the capture?

### Ad 2 — Wide image advertisement (16:9)
**Layout:** Navy background; chessboard across the lower half; cream knight with blue scarf facing red pawn with red scarf; gold center headline.

**Headline:** ONE CAPTURE. ONE BATTLE.  
**Supporting text:** Plan smart. Fight hard. Protect your pieces.  
**Footer:** Last Piece Standing | Checkpoint Studios

### Ad 3 — Text post
**Platform:** TikTok or YouTube community post

“Think before you capture! In Last Piece Standing, every attempted capture starts a battle. The defender can fight back and prevent the capture. Would you trust your chess strategy—or your battle skills?  
**Last Piece Standing — Every move matters.**  
AI gameplay concept — not a playable game.”

### Ad 4 — 15–20-second video cut
**Target length:** 20 seconds, edited from the planned 38-second concept sequence.

| Time | Edit |
|---|---|
| 0–3 sec | Opening chessboard and game title |
| 3–6 sec | Knight approaches pawn; highlight the attempted capture |
| 6–8 sec | Gold “CAPTURE BATTLE!” transition |
| 8–14 sec | Short battle sequence |
| 14–17 sec | Defender wins; capture is prevented |
| 17–20 sec | Return to chessboard, logo, and slogan |

Keep the label **“AI gameplay concept — not a playable game”** visible throughout. This is an edit plan; an actual MP4 export must be created separately.

### Two selected places to reach players

1. **YouTube / YouTube Shorts:** The longer video can explain the chess-to-battle idea, while Shorts can show the capture moment quickly. It can reach people who watch game trailers and gameplay concepts.
2. **TikTok:** Short vertical clips can show the surprise of a defender winning a capture battle. Comments can reveal whether viewers understand the rules and find the concept interesting.

These channels have different strengths: YouTube supports longer explanations and searchable videos; TikTok is suited to short, shareable clips and quick audience reactions. Neither guarantees views or sales.

## 8. Social media plan

- **Before release:** Share the concept trailer, explain the unusual capture rule, and ask viewers which part is clearest or most confusing.
- **Release day:** Post the 20-second cut on both selected channels and link viewers to the planned store page once a real build is ready.
- **After release:** Review questions and feedback, answer common questions, and share fixes or update notes.

The producer coordinates posts; the UI designer/artist prepares readable visuals; the tester groups feedback into bugs, confusion, and feature requests. Social posts should not promise features that are not in the first version.
