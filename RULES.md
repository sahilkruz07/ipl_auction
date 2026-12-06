# IPL 2027 Auction Prediction Game: Rule Book

## 1. The game in one paragraph

Before the IPL 2027 auction, you predict two things for each player in the auction pool: **which team buys him** and **for how much**. Once the auction starts, predictions lock. As each player is sold, you earn points for getting the team right and for getting close to the price. The highest total at the end wins.

---

## 2. Getting started

- The admin creates your account and gives you a temporary password. There is no public sign-up.
- After your first login, click your name (⚙) at the top right and **change your password**. Changing it signs you out on every other device.
- Players place predictions. Admins run the auction and do not appear on the leaderboard.

---

## 3. The two phases

| Phase | When | What you can do |
|---|---|---|
| **A. Betting open** | Before the auction | Place, edit and clear predictions. Other players' predictions are hidden. |
| **B. Auction locked** | When the admin starts the auction | No changes allowed. Everyone's predictions are revealed in the **Bet Matrix**, and the **Leaderboard** goes live. |

The admin switches between phases. Once betting locks, the server rejects every change, so finish your predictions before the auction starts.

---

## 4. Making predictions (Phase A)

### 4.1 What a prediction is

For each player you pick **one** of:

- **A team and a price in ₹ Crores** (for example, `MI · ₹6.50 Cr`). The price must be more than 0, up to 2 decimals, max ₹100 Cr.
- **UNSOLD**, if you think nobody will buy him. The price is automatically ₹0.

You don't have to predict every player, but a player you skip scores 0. The progress bar (`Completed: 14 / 20 players`) shows how many you have done.

### 4.2 Saving and editing

- Fill in the tile and click **Save**. A saved tile turns light so you can see it is done.
- To change it, click **Re-edit**, adjust it, and **Save** again. Or click **Clear** to remove the prediction.
- You can edit as often as you like until betting locks.

### 4.3 Your personal team budgets

Each team enters the auction with a fixed purse and a limited number of slots. **Your predictions must respect those limits, just like a real auction.**

| Team | Full name | Purse (₹ Cr) | Total slots | Overseas slots |
|---|---|---:|---:|---:|
| LSG | Lucknow Super Giants | 47.45 | 7 | 3 |
| KKR | Kolkata Knight Riders | 41.65 | 8 | 3 |
| SRH | Sunrisers Hyderabad | 40.15 | 7 | 3 |
| DC | Delhi Capitals | 39.50 | 9 | 4 |
| MI | Mumbai Indians | 32.60 | 9 | 2 |
| CSK | Chennai Super Kings | 28.05 | 6 | 2 |
| RR | Rajasthan Royals | 27.05 | 6 | 3 |
| PBKS | Punjab Kings | 18.60 | 6 | 2 |
| RCB | Royal Challengers Bengaluru | 14.15 | 5 | 1 |
| GT | Gujarat Titans | 8.75 | 3 | 2 |

The bar at the top of the page shows **your own** remaining budget for every team, based only on your predictions:

- **Purse left** = team purse − total of your predicted prices for that team
- **Slots left** = total slots − number of players you assigned to that team
- **Overseas left** = overseas slots − number of overseas players you assigned to that team

Overseas players count toward **both** the overseas limit and the total slot limit. For example, with LSG (7 slots, 3 overseas) you can assign at most 3 overseas players and at most 7 players in total.

### 4.4 When a prediction is rejected

A save is rejected if it would push any team below zero. The team's card turns red and you see the reason, for example:

- `Exceeds GT remaining purse of ₹3.25 Cr`
- `Cannot assign to RCB: Overseas limit (1/1) already reached`
- `Cannot assign to DC: Total slots limit (9/9) already reached`

To fix it, lower the price, choose another team, or re-edit an earlier prediction to free up purse or a slot. When you edit a player, his old prediction doesn't count against the limits.

**UNSOLD** predictions never use a team's purse or slots.

The limits are based on each team's pre-auction numbers above. They do not change during the auction.

---

## 5. During the auction (Phase B)

- The admin enters each player's official result as he is sold: **team + price**, or **UNSOLD**.
- **Bet Matrix**: every player, his official result (or `Pending`), and every participant's prediction side by side, with the points each one earned. Hover over the points to see the breakdown.
- **Leaderboard**: live ranking. Both pages refresh automatically every 10 seconds.
- If the admin corrects a result, all scores are recalculated automatically.

---

## 6. Scoring

A player is scored only once his official result is in. Players still `Pending` score nothing yet.

### 6.1 Get the status right first

Every prediction is either **SOLD** (you picked a team) or **UNSOLD**. If your status is wrong, the player scores **0**, no matter what else you picked:

| Official result | Your prediction | Points |
|---|---|---:|
| Sold | UNSOLD | **0** |
| Unsold | Any team | **0** |

### 6.2 He was sold and you said sold

**Points = Status (8) + Team (10 or 0) + Price (0 to 18)**, up to **36** per player.

| Part | Rule | Points |
|---|---|---:|
| Status | You correctly said he would be sold | **8** |
| Team | Your team matches the buying team | **10** |
| Price | Based on price accuracy (table below) | **0 to 18** |

Price accuracy is measured by how far your price is from the actual price, as a share of the actual price:

```
error    = |your price − actual price| ÷ actual price
accuracy = 100% − error        (never below 0%)
```

| Accuracy | Meaning | Points |
|---|---|---:|
| 100% | Exact price | **18** |
| 85% to under 100% | Within 15% | **10** |
| 65% to under 85% | Within 35% | **6** |
| 40% to under 65% | Within 60% | **3** |
| 15% to under 40% | Within 85% | **1** |
| Below 15% | More than 85% off | 0 |

Things to know:

- **Price points don't depend on the team.** You can get the price right with the wrong team and still earn the status and price points.
- **Guessing too high and too low are treated the same.** On a ₹10 Cr player, ₹12 Cr and ₹8 Cr are both 20% off.
- Each band includes its lower edge: exactly 85% scores 10, exactly 65% scores 6, and so on.
- Prices are compared to 2 decimal places (₹0.01 Cr).

### 6.3 He went unsold and you said UNSOLD

**Points = Status (8) + Unsold bonus (7) = 15.** There is no team or price to score.

### 6.4 Worked examples

Official result: **sold to CSK for ₹10.00 Cr**.

| Your prediction | Status | Team | Accuracy | Price | Total |
|---|---:|---:|---|---:|---:|
| CSK · ₹10.00 | 8 | 10 | 100% | 18 | **36** |
| CSK · ₹10.80 | 8 | 10 | 92% | 10 | **28** |
| CSK · ₹8.50 | 8 | 10 | 85% | 10 | **28** |
| CSK · ₹12.50 | 8 | 10 | 75% | 6 | **24** |
| CSK · ₹15.00 | 8 | 10 | 50% | 3 | **21** |
| CSK · ₹18.00 | 8 | 10 | 20% | 1 | **19** |
| CSK · ₹25.00 | 8 | 10 | 0% | 0 | **18** |
| MI · ₹10.00 | 8 | 0 | 100% | 18 | **26** |
| MI · ₹9.20 | 8 | 0 | 92% | 10 | **18** |
| UNSOLD | 0 | 0 | | 0 | **0** |
| *(no prediction)* | | | | | **0** |

Official result: **UNSOLD**.

| Your prediction | Status | Unsold bonus | Total |
|---|---:|---:|---:|
| UNSOLD | 8 | 7 | **15** |
| RR · ₹2.00 | 0 | 0 | **0** |

---

## 7. Leaderboard and tie-breaks

The leaderboard shows, for each participant:

- **Total Points**
- **Exact Team Hits**: sold players where you picked the buying team, plus unsold players you called UNSOLD
- **Exact Price Hits**: sold players where your price was exact
- **Players Scored**: how many of your predictions have an official result so far

Ranking order:

1. Most **Total Points**
2. Then most **Exact Team Hits**
3. Then most **Exact Price Hits**

Participants still level on all three share the same rank.

---

## 8. Fair play

- Keep your password to yourself, and change the temporary one.
- Predictions stay hidden from everyone until betting locks, so nobody can copy you.
- The official results the admin enters are final for scoring. If you spot a mistake, tell the admin. A correction updates everyone's score instantly.

Good luck, and may your auction instincts be sharp. 🏏
