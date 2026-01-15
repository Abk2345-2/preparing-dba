# Game Theory: Strategic Decision-Making for Business

A comprehensive guide to game theory principles and their applications in business strategy, negotiations, competitive dynamics, and organizational behavior.

---

## Table of Contents

1. [Introduction to Game Theory](#1-introduction-to-game-theory)
2. [Nash Equilibrium](#2-nash-equilibrium)
3. [Dominant Strategies](#3-dominant-strategies)
4. [Prisoner's Dilemma](#4-prisoners-dilemma)
5. [Sequential Games & Backward Induction](#5-sequential-games--backward-induction)
6. [Repeated Games & Cooperation](#6-repeated-games--cooperation)
7. [Signaling & Information Asymmetry](#7-signaling--information-asymmetry)
8. [Auctions & Bidding Strategy](#8-auctions--bidding-strategy)
9. [Bargaining & Negotiations](#9-bargaining--negotiations)
10. [Real-World Business Applications](#10-real-world-business-applications)

---

## 1. Introduction to Game Theory

### What It Is
The study of strategic interaction between rational decision-makers. It analyzes situations where your optimal choice depends on what others choose, and vice versa.

### Core Concepts

**Players:**
The decision-makers in the game (companies, individuals, countries)

**Strategies:**
The complete plan of action for each possible situation

**Payoffs:**
The outcomes (profit, utility, satisfaction) for each combination of strategies

**Information:**
- **Complete information:** All players know the rules, strategies, and payoffs
- **Perfect information:** All players know all previous moves
- **Incomplete/Imperfect information:** Some uncertainty exists

---

### Types of Games

**Simultaneous vs. Sequential:**
- **Simultaneous:** Players choose at the same time (or without knowing others' choices)
  - Example: Rock-paper-scissors, pricing decisions
- **Sequential:** Players move in order, observing previous moves
  - Example: Chess, entry deterrence, negotiation

**Cooperative vs. Non-Cooperative:**
- **Cooperative:** Players can form binding agreements
  - Example: Joint ventures, cartels
- **Non-Cooperative:** Each player acts independently
  - Example: Price competition, arms race

**Zero-Sum vs. Non-Zero-Sum:**
- **Zero-sum:** One player's gain = another's loss
  - Example: Poker, market share battles
- **Non-zero-sum:** Mutual gains or losses possible
  - Example: Trade negotiations, R&D collaboration

---

### Representing Games

**Normal Form (Matrix):**
Used for simultaneous games.

**Example: Price Competition**
```
                    Competitor
                High Price    Low Price
You   High Price   (10, 10)     (2, 15)
      Low Price    (15, 2)      (5, 5)

Payoffs: (Your profit, Competitor's profit) in $M
```

**Extensive Form (Tree):**
Used for sequential games.

```
                    You
                   /   \
              High      Low
              /           \
        Competitor    Competitor
        /    \         /      \
    High   Low     High    Low
    (10,10) (2,15) (15,2)  (5,5)
```

---

### Real-World Example: Airline Pricing

**Scenario:** Two airlines on same route deciding prices.

**Payoff Matrix:**
```
                    United
                $300 fare    $200 fare
American  $300  ($8M, $8M)   ($2M, $12M)
          $200  ($12M, $2M)  ($5M, $5M)

Assumptions:
- High price, both choose: Split market equally
- One goes low: Captures 80% market share
- Both go low: Split market but lower margins
```

**Analysis:**
- If United chooses $300, American's best response: $200 ($12M > $8M)
- If United chooses $200, American's best response: $200 ($5M > $2M)
- **Outcome:** Both choose $200 (even though both $300 would be better!)

**This is a Prisoner's Dilemma** - we'll explore this more in section 4.

---

## 2. Nash Equilibrium

### What It Is
A set of strategies where no player can improve their payoff by unilaterally changing their strategy. Everyone is playing a best response to what others are doing.

**Formal Definition:**
A strategy profile (s₁*, s₂*, ..., sₙ*) is a Nash Equilibrium if for each player i:
```
Payoff_i(si*, s-i*) ≥ Payoff_i(si, s-i*) for all possible strategies si
```

In plain English: Given what everyone else is doing, you can't do better by changing only your strategy.

---

### Finding Nash Equilibrium

**Step-by-Step Method:**

**1. Best Response Underlining**

For each player, underline their best payoff for each opponent's choice.

**Example:**
```
                    Player 2
                Left (L)     Right (R)
Player 1  Up (U)   (3, 2)      (1, 3)
          Down (D) (2, 1)      (4, 0)

Player 1's best responses:
- If P2 plays L: Compare 3 vs 2 → Choose U (underline 3)
- If P2 plays R: Compare 1 vs 4 → Choose D (underline 4)

Player 2's best responses:
- If P1 plays U: Compare 2 vs 3 → Choose R (underline 3)
- If P1 plays D: Compare 1 vs 0 → Choose L (underline 1)

Result:
                    Player 2
                Left (L)     Right (R)
Player 1  Up (U)   (3̲, 2)      (1, 3̲)
          Down (D) (2, 1̲)      (4̲, 0)
```

**2. Find Mutual Best Responses**

Nash Equilibrium = cells where BOTH payoffs are underlined.

In this example: **(D, L)** with payoffs (2, 1)

---

### Multiple Equilibria

Some games have multiple Nash Equilibria.

**Example: Coordination Game (Technology Standards)**
```
                    Company B
                Format A    Format B
Company A  Format A  (10, 10)    (0, 0)
           Format B  (0, 0)      (10, 10)

Nash Equilibria: (A, A) and (B, B)
```

**Real-World:** VHS vs. Betamax, Blu-ray vs. HD-DVD
- Both companies benefit from choosing the same format
- But which one? First-mover advantage or negotiation needed

---

### No Pure Strategy Equilibrium

Some games have no pure strategy Nash Equilibrium, only **mixed strategy equilibrium** (randomizing between strategies).

**Example: Penalty Kick (Soccer)**
```
                    Goalie
                Jump Left   Jump Right
Kicker  Kick Left   (0, 1)     (1, 0)
        Kick Right  (1, 0)     (0, 1)

Payoffs: (Goal scored?, Save?)
```

**Mixed Strategy Equilibrium:**
- Kicker: Kick left 50%, right 50%
- Goalie: Jump left 50%, jump right 50%

**Business Analog:** Security patrols, quality inspections, audits
- Must be unpredictable (random) to be effective

---

### Real-World Application: Price Matching Guarantees

**Scenario:** Retailers like Best Buy offer "We'll match any competitor's price."

**Intuition:** Seems pro-competitive, right? Actually facilitates higher prices!

**Game Without Price Matching:**
```
                    Competitor
                $100        $90
You      $100   (50, 50)    (20, 80)
         $90    (80, 20)    (45, 45)

Nash Equilibrium: Both charge $90
```

**Game With Price Matching:**
```
If competitor charges $90, you match it automatically.
Customers have no reason to shop around.

                    Competitor
                $100        $90
You      $100   (50, 50)    (50, 50)  ← Changed!
         $90    (45, 45)    (45, 45)

Now Nash Equilibrium: Both charge $100 (higher profits!)
```

**Real-World Evidence:**
- Study of tire retailers: Price matching led to 5-10% higher prices
- FTC views this as potential anti-competitive behavior

**Lesson:** Game theory reveals counterintuitive effects of seemingly pro-consumer policies.

---

## 3. Dominant Strategies

### What It Is
A strategy that is best regardless of what opponents do. If you have a dominant strategy, always play it.

**Formal Definition:**
Strategy si dominates strategy si' if:
```
Payoff(si, s-i) > Payoff(si', s-i) for ALL possible s-i
```

---

### Types of Dominance

**Strictly Dominant Strategy:**
Always strictly better than any other strategy.

**Example: Advertising Game**
```
                    Competitor
                Advertise   Don't Advertise
You  Advertise    (3, 3)        (5, 1)
     Don't Adv    (1, 5)        (2, 2)

Your payoffs when Advertise: 3, 5
Your payoffs when Don't: 1, 2

Advertise is strictly dominant (3 > 1 and 5 > 2)
```

**Weakly Dominant Strategy:**
At least as good as other strategies, and strictly better in some cases.

**Dominated Strategy:**
A strategy that is always worse than another. Never play it.

---

### Dominant Strategy Equilibrium

If all players have dominant strategies, the outcome is a **Dominant Strategy Equilibrium** (strongest form of Nash Equilibrium).

**Example: The Prisoner's Dilemma** (covered in detail in section 4)

---

### Iterative Elimination of Dominated Strategies (IEDS)

**Process:**
1. Identify and eliminate dominated strategies
2. Re-analyze the simpler game
3. Repeat until no more eliminations possible

**Example:**
```
                    Player 2
                L       M       R
Player 1  U    (4, 3)  (5, 1)  (6, 2)
          M    (2, 1)  (8, 4)  (3, 6)
          D    (3, 0)  (9, 6)  (2, 8)

Step 1: For Player 2, is any column dominated?
- L vs M: M gives higher payoffs (1<4, 1<4, 0<6)
- L is dominated by M → Eliminate L

Remaining:
                    Player 2
                M       R
Player 1  U    (5, 1)  (6, 2)
          M    (8, 4)  (3, 6)
          D    (9, 6)  (2, 8)

Step 2: For Player 1, is any row dominated?
- U vs D: D better when P2 plays M (9>5), worse when R (2<6)
- U vs M: M better when M (8>5), worse when R (3<6)
- No dominance for rows

Step 3: For Player 2, given simplified game:
- M vs R: When P1 plays D, R is better (8>6)
- Complex analysis needed...

Result: (D, M) with payoffs (9, 6) is Nash Equilibrium
```

---

### Real-World Application: OPEC Oil Production

**Scenario:** OPEC members deciding production levels.

**Simplified Game (2 countries):**
```
                    Saudi Arabia
                Low Output   High Output
UAE  Low Output   ($100B, $100B)  ($60B, $140B)
     High Output  ($140B, $60B)   ($80B, $80B)

Payoffs: Annual oil revenue
```

**Analysis:**
- Saudi's dominant strategy: High Output (140 > 100, 80 > 60)
- UAE's dominant strategy: High Output (140 > 100, 80 > 60)
- **Nash Equilibrium:** (High, High) = ($80B, $80B)

**Problem:** Both would be better off at (Low, Low) = ($100B, $100B)

**Real-World Dynamics:**
- OPEC tries to coordinate (cartel behavior)
- Enforcement is hard (incentive to cheat)
- Countries often overproduce → lower prices
- Saudi Arabia occasionally plays "enforcer" (floods market to punish cheaters)

**2020 Example:**
- Russia refused to cut production (play "High")
- Saudi Arabia responded with massive production increase
- Oil prices crashed to $20/barrel
- Eventually negotiated new agreement

**Lesson:** Without enforcement, dominant strategies lead to suboptimal outcomes.

---

## 4. Prisoner's Dilemma

### The Classic Story

Two criminals arrested, interrogated separately:
- If both stay silent: 1 year each (lack of evidence)
- If one confesses (defects), other silent: Confessor goes free, silent gets 10 years
- If both confess: 5 years each

**Payoff Matrix:**
```
                    Prisoner B
                Silent      Confess
Prisoner A  Silent    (-1, -1)    (-10, 0)
            Confess   (0, -10)    (-5, -5)

Payoffs: Years in prison (negative = bad)
```

**Analysis:**
- A's dominant strategy: Confess (0 > -1, -5 > -10)
- B's dominant strategy: Confess
- **Nash Equilibrium:** (Confess, Confess) = (-5, -5)
- **Pareto Optimal:** (Silent, Silent) = (-1, -1) but not achievable

**The Dilemma:** Individual rationality → collective irrationality

---

### Characteristics of Prisoner's Dilemma

1. **Dominant strategies exist** (Defect/Confess)
2. **Nash Equilibrium ≠ Best outcome** for both
3. **Cooperation improves both** but is unstable
4. **Requires trust or enforcement** to achieve cooperation

---

### Business Applications of Prisoner's Dilemma

**1. Price Competition**
```
                    Firm B
                High Price   Low Price
Firm A  High Price  (10, 10)     (2, 15)
        Low Price   (15, 2)      (5, 5)

Nash Equilibrium: (Low, Low) - Price war
Better outcome: (High, High) - Tacit collusion (illegal!)
```

**Real-World Example:** Airline fare wars
- One airline drops prices → others must match
- All end up with lower profits
- Sometimes coordinated through "price leadership" (legal gray area)

---

**2. Advertising Competition**
```
                    Coca-Cola
                Don't Advertise   Advertise
Pepsi  Don't Adv   (50, 50)        (30, 70)
       Advertise   (70, 30)        (40, 40)

Nash Equilibrium: Both advertise, profits at $40M each
If neither advertised: $50M each (better off!)
```

**Reality:**
- Coke and Pepsi spend billions on advertising annually
- Mostly cancel each other out (zero-sum for market share)
- But can't stop (first one to stop loses share)

---

**3. Arms Race / R&D Race**
```
                    Country B
                No Arms     Build Arms
Country A  No Arms    (100, 100)   (20, 140)
           Build Arms (140, 20)    (60, 60)

Payoffs: Security - Cost
```

- Both building arms: Expensive, no security gain
- But rational to build (dominant strategy)
- Cold War: USSR and USA spent trillions

**Business Analog:**
- Feature wars (Microsoft Office vs. Google Docs)
- Same-day delivery arms race (Amazon vs. Walmart)

---

**4. Environmental Pollution / Tragedy of the Commons**
```
                    Other Firms
                Pollute     Don't Pollute
Your Firm  Pollute      (5, 5)      (10, 2)
           Don't Pollute (2, 10)     (7, 7)

Payoffs: Profit (after accounting for environmental costs)
```

- Individual incentive: Pollute (saves costs)
- Collective outcome: Everyone pollutes, environment degraded
- Solution: Regulation, carbon taxes, cap-and-trade

---

### Escaping the Prisoner's Dilemma

**1. Repeated Interaction** (see Section 6)
- If playing multiple times, cooperation can emerge

**2. Reputation**
- Build reputation for cooperation
- Others more likely to cooperate with you

**3. Contracts & Enforcement**
- Legal agreements (joint ventures, partnerships)
- Penalties for defection

**4. Communication**
- Cheap talk (not binding) can help
- Coordinated strategies

**5. Change Payoffs**
- Regulation (make defection illegal/costly)
- Rewards for cooperation

**6. Merge**
- If you're one entity, no dilemma!
- Mergers eliminate competition (but face antitrust)

---

## 5. Sequential Games & Backward Induction

### What It Is
Games where players move in sequence, observing previous actions. Analyzed using **backward induction** (solve from end to beginning).

### Game Trees

**Notation:**
- Nodes: Decision points
- Branches: Possible actions
- Payoffs: At terminal nodes

**Example: Entry Deterrence**
```
                    Entrant
                   /      \
              Enter        Stay Out
              /               \
         Incumbent           (0, 10)
         /      \
    Accommodate  Fight
       /           \
   (2, 5)        (-1, 1)

Payoffs: (Entrant, Incumbent)
```

---

### Backward Induction

**Process:**
1. Start at final decision nodes
2. Determine optimal choice at each
3. Work backward to initial node

**Example Solution:**

**Step 1:** Incumbent's decision (after Entrant enters)
- Accommodate: Incumbent gets 5
- Fight: Incumbent gets 1
- **Optimal:** Accommodate (5 > 1)

**Step 2:** Entrant's decision (knowing Incumbent will accommodate)
- Enter: 2 (since Incumbent accommodates)
- Stay Out: 0
- **Optimal:** Enter (2 > 0)

**Subgame Perfect Nash Equilibrium:** (Enter, Accommodate) with payoffs (2, 5)

---

### Threats and Credibility

**Incredible Threat:**
Incumbent might threaten to "Fight," but it's not credible.

**Why?**
- If entry actually occurs, Fighting hurts Incumbent (1 < 5)
- Rational entrant ignores the threat

**Making Threats Credible:**

**1. Commitment Devices**
- Invest in capacity to make fighting cheaper
- Example: Excess capacity signals ability to flood market

**2. Reputation**
- Fight in one market to deter entry elsewhere
- Example: Predatory pricing to build "tough" reputation

**3. Change Payoffs**
- Make fighting rational through side benefits
- Example: Learning effects from aggressive competition

---

### Real-World Example: Amazon's Market Entry Strategy

**Scenario:** Amazon entering new product category (e.g., diapers)

**Game Tree:**
```
                    Amazon
                   /      \
              Enter        Stay Out
              /               \
         Incumbent (Babies"R"Us)    (0, 100)
         /              \
    Accommodate       Fight (Price War)
       /                  \
   (20, 60)            (-10, 30)

Payoffs: $ millions in NPV
```

**Analysis:**

**Traditional Backward Induction:**
- Incumbent's best response to entry: Accommodate (60 > 30)
- Amazon's decision: Enter (20 > 0)
- Outcome: (Enter, Accommodate)

**But Amazon Changed the Game:**
1. **Predatory Pricing:** Sold diapers below cost (Diapers.com acquisition)
2. **Deep Pockets:** Could sustain losses longer than incumbents
3. **Reputation Building:** Signal to all industries: "We will fight"

**Modified Payoffs with Amazon's Commitment:**
```
         Incumbent
         /              \
    Accommodate       Fight
       /                  \
   (20, 60)            (15, -5)  ← Amazon profits from reputation,
                                   Incumbent loses more
```

**Result:**
- Incumbent often exits or sells to Amazon
- Amazon establishes dominance
- Future entrants deterred

**Lesson:** Credible commitments (deep pockets, willingness to fight) change equilibrium.

---

### First-Mover Advantage

In sequential games, moving first can be advantageous.

**Stackelberg Competition (Quantity Setting):**

**Setup:**
- Firm 1 chooses quantity first
- Firm 2 observes, then chooses quantity
- Price determined by total quantity

**Example:**
```
Firm 1 produces Q1
Firm 2 observes, produces Q2
Price: P = 100 - Q1 - Q2
Cost: $10 per unit

Backward Induction:
Step 1: Firm 2's best response to Q1
Profit_2 = (100 - Q1 - Q2) × Q2 - 10×Q2
Maximize: Q2 = (90 - Q1) / 2 = 45 - 0.5×Q1

Step 2: Firm 1 anticipates this, chooses Q1
Profit_1 = (100 - Q1 - (45 - 0.5×Q1)) × Q1 - 10×Q1
Profit_1 = (55 - 0.5×Q1) × Q1 - 10×Q1
Maximize: Q1 = 45

Result: Q1 = 45, Q2 = 22.5, P = $32.50
Firm 1 profit: $1,012.50
Firm 2 profit: $506.25

First-mover advantage: 2x profit!
```

**Real-World Applications:**
- **Technology standards:** First mover sets standard (Apple iOS, Google Android)
- **Network effects:** First to scale gets advantage (Facebook, Uber)
- **Retail locations:** Best locations taken first (Starbucks corner placement)

---

### Second-Mover Advantage

Sometimes moving second is better.

**When?**
1. **Learning from first mover's mistakes**
   - Example: Google+ learned from Friendster/MySpace, still failed vs. Facebook

2. **Lower R&D costs**
   - Example: Generic drugs after patents expire

3. **Wait for technology to mature**
   - Example: iPhone wasn't first smartphone, but learned from Palm, BlackBerry

4. **Free riding on market development**
   - Example: Amazon Web Services pioneered cloud; Microsoft Azure followed with enterprise focus

---

## 6. Repeated Games & Cooperation

### What It Is
Games played multiple times by the same players. Cooperation can emerge even in Prisoner's Dilemma.

### Finitely Repeated Games

**Theorem:** If game repeated finite (known) times, backward induction leads to repeating one-shot Nash Equilibrium.

**Logic:**
- In last round, no future → play one-shot NE (defect)
- In second-to-last round, knowing last round will be defect → defect now
- Unravel backwards → defect every round

**Example:** 10-round Prisoner's Dilemma
- Theory: Defect all 10 rounds
- Reality: Some cooperation often emerges (until near the end)

---

### Infinitely Repeated Games

**Setup:** No known end date (or uncertain end date).

**Key Insight:** Future matters → cooperation can be sustained as Nash Equilibrium!

**Discount Factor (δ):**
- Measures how much you value future payoffs
- δ = 0.9 means $1 next period worth $0.90 today
- δ = 1 means perfect patience

---

### Folk Theorem

**Remarkable Result:** Almost any outcome (including cooperation) can be sustained as Nash Equilibrium if:
1. Game is repeated infinitely (or indefinitely)
2. Players are patient enough (δ high enough)
3. Punishment strategies exist

---

### Trigger Strategies

**Grim Trigger:**
- Cooperate until opponent defects
- If opponent defects once, defect forever

**Example: Cartel Pricing**
```
One-shot payoffs:
Cooperate (High Price): (10, 10)
Defect (Low Price): (15, 2) or (2, 15)
Both Defect: (5, 5)

With Grim Trigger:
If both cooperate forever:
Payoff = 10 + 10δ + 10δ² + ... = 10/(1-δ)

If you defect once:
Payoff = 15 + 5δ + 5δ² + ... = 15 + 5δ/(1-δ)

Cooperation sustainable if:
10/(1-δ) ≥ 15 + 5δ/(1-δ)
10 ≥ 15(1-δ) + 5δ
10 ≥ 15 - 15δ + 5δ
10 ≥ 15 - 10δ
10δ ≥ 5
δ ≥ 0.5

If δ ≥ 0.5 (care enough about future), cooperation works!
```

---

### Tit-for-Tat Strategy

**Most Famous Strategy:**
- Round 1: Cooperate
- Round n: Do what opponent did in round n-1

**Properties:**
- ✅ **Nice:** Starts with cooperation
- ✅ **Retaliatory:** Punishes defection immediately
- ✅ **Forgiving:** Returns to cooperation if opponent does
- ✅ **Simple:** Easy to understand and implement

**Axelrod's Tournament:**
- Computer tournament of repeated Prisoner's Dilemma strategies
- Tit-for-Tat won (submitted by Anatol Rapoport)
- Beat complex strategies through simplicity

---

### Real-World Application: OPEC Cartel Stability

**Challenge:** Maintain high oil prices through production limits.

**Prisoner's Dilemma:**
- Cooperate: Limit production → High prices
- Defect: Overproduce → Capture market share

**How OPEC Maintains Cooperation:**

**1. Repeated Interaction**
- Meet regularly (every 6 months)
- Long-term relationships

**2. Monitoring**
- Production levels tracked by independent agencies
- Detects defection quickly

**3. Punishment**
- Saudi Arabia as "swing producer"
- Can flood market to punish defectors
- Example: 2014 (punishing US shale), 2020 (punishing Russia)

**4. Side Payments**
- Larger producers (Saudi) compensate smaller ones
- Share benefits of cooperation

**Challenges:**
- High prices attract entry (US shale)
- Members have different discount factors (urgent need for cash)
- Monitoring imperfect (some cheating occurs)

**Success Rate:**
- Works when members are patient and production limits not too restrictive
- Breaks down during crises (members need cash urgently)

---

### Corporate Applications

**1. Supplier Relationships**

**One-shot game:**
- Supplier tempted to cut quality (save costs)
- Buyer tempted to delay payment

**Repeated game:**
- Long-term contracts
- Reputation matters
- Both cooperate

**Examples:**
- Toyota's supplier relationships (multi-decade partnerships)
- Apple and Foxconn (long-term, despite occasional issues)

---

**2. Strategic Alliances**

**Airline Alliances:** Star Alliance, OneWorld, SkyTeam
- Share routes, customers, lounges
- Temptation to poach customers
- But repeated interaction sustains cooperation

**Tech Partnerships:**
- Microsoft and Intel ("Wintel" alliance)
- Cooperate on standards, joint marketing
- Sustained through repeated interaction

---

**3. Competitive Forbearance**

**Tacit Collusion:**
- Airlines avoid competing on certain routes
- "You stay out of my hub, I stay out of yours"

**Example:**
- American Airlines dominates Dallas
- Delta dominates Atlanta
- Neither aggressively enters other's hub

**Mechanism:** Repeated game allows mutual forbearance.

---

## 7. Signaling & Information Asymmetry

### What It Is
Situations where one party has information others don't. Signaling is action taken to credibly reveal private information.

### Adverse Selection

**Problem:** Hidden information before transaction.

**Classic Example: Used Car Market (Lemons)**

**Setup:**
- Sellers know car quality (good or "lemon")
- Buyers cannot tell quality before purchase
- Good cars worth $10,000, lemons worth $5,000
- 50% of cars are lemons

**What Happens:**
```
Buyers' valuation: 0.5×$10,000 + 0.5×$5,000 = $7,500
Buyers offer: $7,500

Sellers with good cars: Won't sell at $7,500 (worth $10,000)
Only lemons sold → Buyers realize this → Offer only $5,000
Market collapses (or only lemons traded)
```

**This is adverse selection:** Bad types drive out good types.

---

### Signaling Solutions

**Credible Signal Requirements:**
1. **Costly:** Must cost something to send
2. **More costly for bad types:** Good types can afford it, bad types cannot

**Used Car Example:**
- **Warranty:** Good car sellers can afford, lemon sellers cannot
- **Certification:** Independent inspection (CarFax, mechanic)
- **Reputation:** Dealer brand (costs built over time)

---

### Education as a Signal

**Spence's Job Market Signaling Model:**

**Setup:**
- High-ability workers: Productive ($100k value to firm)
- Low-ability workers: Less productive ($50k value)
- Firms cannot observe ability directly

**Without Education:**
- Firms offer average wage: $75k
- High-ability workers underpaid, low-ability overpaid

**With Education (Signal):**
- Education cost for high-ability: $20k
- Education cost for low-ability: $40k (harder for them)

**Separating Equilibrium:**
- High-ability gets education, signals type, earns $100k
  - Net: $100k - $20k = $80k > $75k ✓
- Low-ability doesn't get education, earns $50k
  - Better than: $100k - $40k = $60k if educated
  - Net: $50k > $60k - education ✓

**Result:** Education credibly signals ability.

**Critique:**
- Does education create value, or just signal pre-existing ability?
- Both probably true (human capital + signaling)

---

### Real-World Business Signaling

**1. Dividends as Signal**

**Setup:**
- Management knows if profits are sustainable
- Investors uncertain

**Signal:**
- Initiating/raising dividend signals confidence
- Cutting dividend signals trouble (stock price drops 10-20%)

**Why Credible:**
- Dividends create cash obligation
- Can't fake long-term (would bankrupt company)
- Poor firms cannot afford to mimic

**Example: Apple 2012**
- Initiated dividend after 17 years
- Signaled: Cash flow sustainable, mature business
- Stock responded positively

---

**2. Warranties**

**High-quality products:**
- Offer long warranties (10 years, lifetime)
- Low defect rates → Low warranty cost

**Low-quality products:**
- Short warranties (90 days, "as is")
- High defect rates → Cannot afford long warranty

**Example:**
- Toyota/Honda: Long powertrain warranties
- Signals: Confidence in reliability
- Luxury brands: Even longer (Hyundai Genesis 10-year warranty to signal quality)

---

**3. Money-Back Guarantees**

**Setup:**
- Seller knows product quality
- Buyer uncertain

**Signal:**
- Money-back guarantee
- Good products: Low return rates
- Bad products: High returns → Cannot afford guarantee

**Example: Zappos**
- 365-day return policy
- Signals: Confidence in product and service
- Return rate ~10% (sustainable)

---

**4. Venture Capital and Skin in the Game**

**Setup:**
- Entrepreneur knows business better than VC
- VC worried about overoptimistic projections

**Signals:**
- Entrepreneur invests own money (not just sweat equity)
- Founder takes below-market salary
- Entrepreneur turns down other opportunities

**Why Credible:**
- Costly for entrepreneur
- If not confident, wouldn't sacrifice personal wealth

**Example:**
- Jeff Bezos invested $10k of own money (substantial in 1994)
- Signaled belief in Amazon's potential
- VCs more willing to invest

---

**5. Certification and Third-Party Endorsements**

**Examples:**
- **ISO 9001:** Quality management system certification
- **LEED:** Green building certification
- **Fair Trade:** Ethical sourcing certification
- **Michelin Stars:** Restaurant quality

**Why Work:**
- Independent verification
- Costly to obtain (compliance, audits)
- Can be revoked (ongoing incentive)

---

### Screening

**Opposite of signaling:** Uninformed party designs mechanism to reveal information.

**Examples:**

**1. Insurance Deductibles**
```
Low-risk customers: Choose high deductible (lower premium)
High-risk customers: Choose low deductible (higher premium)

Self-selection reveals risk type
```

**2. Job Probation Periods**
```
Trial period reveals productivity
Good workers stay, bad workers leave/fired
```

**3. Tiered Pricing**
```
Business class vs. Economy
High willingness-to-pay: Choose business class
Low willingness-to-pay: Choose economy

Price discrimination based on self-selection
```

---

## 8. Auctions & Bidding Strategy

### What It Is
Competitive bidding for resources. Critical for spectrum licenses, online ads, government contracts, and corporate acquisitions.

### Types of Auctions

**1. English Auction (Ascending Bid)**
- Start low, bids increase
- Highest bidder wins
- Example: Art auctions, eBay

**2. Dutch Auction (Descending Bid)**
- Start high, price drops until someone accepts
- First to accept wins
- Example: Flower auctions, some IPOs

**3. First-Price Sealed-Bid**
- Submit sealed bids
- Highest bidder wins, pays their bid
- Example: Government contracts, oil leases

**4. Second-Price Sealed-Bid (Vickrey)**
- Submit sealed bids
- Highest bidder wins, pays *second-highest bid*
- Example: Google Ads (in spirit)

---

### Revenue Equivalence Theorem

**Remarkable Result:** Under certain conditions (risk-neutral bidders, private values), all auction formats yield same expected revenue to seller.

**But:** Different formats have different strategic properties.

---

### Optimal Bidding Strategies

**English Auction:**
- **Strategy:** Bid up to your true valuation
- **Logic:** Keep bidding while price < your value
- **Outcome:** Winner = highest value bidder (efficient)

---

**Vickrey (Second-Price) Auction:**
- **Strategy:** Bid your true valuation (dominant strategy!)
- **Logic:**
  - If you win, you pay second-highest bid (not your bid)
  - Bidding higher doesn't lower price
  - Bidding lower risks losing when you shouldn't

**Example:**
```
Your value: $100
Others' bids: $80, $70, $60

Strategy 1: Bid $100
- You win, pay $80, surplus = $20 ✓

Strategy 2: Bid $90 (shade below value)
- You win, pay $80, surplus = $20 (same!)

Strategy 3: Bid $110 (bid above value)
- You win, pay $80, surplus = $20 (same!)

What if others' high bid is $95?

Strategy 1: Bid $100
- You win, pay $95, surplus = $5 ✓

Strategy 2: Bid $90
- You lose, surplus = $0 (should have won!)

Conclusion: Truthful bidding is dominant strategy
```

---

**First-Price Sealed-Bid:**
- **Strategy:** Shade bid below valuation
- **Logic:** Higher bid = higher win probability, but lower profit if win
- **Optimal bid:** Depends on beliefs about others' valuations

**Example:**
```
Your value: $100
Believe others' values uniformly distributed on [0, 100]
With N bidders, optimal bid ≈ (N-1)/N × Your Value

With 2 bidders: Bid $50 (50% of value)
With 10 bidders: Bid $90 (90% of value)

More competition → Shade less
```

---

### Winner's Curse

**Problem:** In common value auctions (oil field, company acquisition), winner often overpaid.

**Logic:**
```
True value: $50M (unknown)
5 bidders estimate: $40M, $45M, $50M, $60M, $55M

Highest estimate: $60M → Wins
But: Winning means your estimate was highest → Likely overestimate
Expected value conditional on winning < $60M

Winner's curse: Systematic overpayment
```

**Solution:** Bid below your estimate.

**Example: Oil Lease Auctions**
- Companies with most optimistic estimates win
- On average, perform poorly (paid too much)
- Experienced bidders shade bids to account for curse

---

### Real-World Application: Google AdWords Auction

**Setup:**
- Advertisers bid for keywords
- Multiple ad slots (position 1, 2, 3...)
- Higher positions = more clicks

**Auction Type:** Generalized Second-Price (GSP)
- Not exactly Vickrey (multiple positions)
- But similar spirit

**Mechanism:**
```
Advertiser bids: $5, $4, $3, $2
Quality scores: 0.9, 0.8, 0.7, 0.6

Ad Rank = Bid × Quality
Positions assigned by Ad Rank
Price = Next Ad Rank / Your Quality Score

Example:
Position 1: Rank = $5 × 0.9 = 4.5
            Pays = $3.2 / 0.9 = $3.56 (not $5!)

Result: Incentivizes quality (better ads pay less per click)
```

**Strategy:**
- Bid more for high-value keywords
- Optimize landing pages (improve quality score)
- Not exactly dominant to bid truthfully (unlike Vickrey), but close

**Revenue:**
- Google makes $200B+/year from auctions
- Efficient allocation (high-value advertisers get premium placement)

---

### FCC Spectrum Auctions

**Challenge:** Allocate radio spectrum for mobile networks.

**Early Approach (1980s):**
- Beauty contests (FCC picks winner)
- Problems: Lobbying, inefficiency, no revenue

**Auction Approach (1994+):**
- Simultaneous multiple-round auction
- Bidders see current prices, can adjust bids
- Continues until no new bids

**Innovations:**
- **Activity rules:** Must keep bidding or lose eligibility (prevents waiting until end)
- **Package bidding:** Bid for combinations (important for complementary licenses)

**Results:**
- Raised $100B+ for US government
- Efficient allocation (spectrum goes to highest-value users)
- Copied worldwide

**Game Theory Insight:**
- Simple auctions (first-price sealed-bid) don't work well for complex assets
- Sequential, transparent auctions allow price discovery

---

## 9. Bargaining & Negotiations

### What It Is
Strategic interaction where parties negotiate to split surplus. Critical for M&A, contracts, salary negotiations, international trade.

### The Bargaining Problem

**Setup:**
- Two parties (buyer and seller, labor and management)
- Potential surplus from agreement: V
- Disagreement payoffs: d₁, d₂
- How to split surplus?

**Example:**
```
Buyer values item at $1,000
Seller's cost is $400
Surplus: $1,000 - $400 = $600

Question: How much does buyer pay?
$400: Seller gets nothing
$1,000: Buyer gets nothing
Something in between: Both gain
```

---

### Nash Bargaining Solution

**Axiomatic Approach:** What properties should solution have?

**Axioms:**
1. **Pareto Efficiency:** No other split makes both better off
2. **Symmetry:** Identical parties get equal split
3. **Independence of Irrelevant Alternatives:** Adding worse options doesn't change choice
4. **Invariance:** Choice doesn't depend on utility scale

**Nash Solution:** Maximize product of gains from disagreement.
```
Maximize: (u₁ - d₁) × (u₂ - d₂)

In symmetric case: Split surplus equally
```

**Example:**
```
Surplus: $600
Disagreement: Both get $0

Nash solution: Split 50/50
Buyer pays: $400 + $300 = $700
Seller gets: $700
Both gain: $300
```

---

### Rubinstein Bargaining (Alternating Offers)

**Setup:**
- Players alternate making offers
- Small delay cost each round (δ < 1)
- Can continue indefinitely

**Unique Subgame Perfect Equilibrium:**
```
Player 1's share: 1 / (1 + δ)
Player 2's share: δ / (1 + δ)

Example: δ = 0.9
Player 1: 1 / 1.9 ≈ 52.6%
Player 2: 0.9 / 1.9 ≈ 47.4%

First-mover advantage: ~5%
```

**Key Insights:**
1. **First-mover advantage** (but small if patient)
2. **Patience is power:** More patient player gets more
3. **Immediate agreement:** No delay in equilibrium

---

### Sources of Bargaining Power

**1. BATNA (Best Alternative to Negotiated Agreement)**

Your outside option determines your bargaining power.

**Example: Job Offer Negotiation**
```
Employer offers: $100k
Your other offer: $110k (your BATNA)
Your value to employer: $130k

Bargaining range: $110k - $130k
Your strong position: Can walk away at $110k
Likely outcome: $115k - $125k
```

**Lesson:** Improve your BATNA before negotiating.

---

**2. Patience**

- More patient party can credibly threaten to walk away
- Extracts more surplus

**Example: Real Estate**
- Motivated seller (job relocation): Weak position
- Patient investor buyer: Strong position

---

**3. Information**

**Asymmetric Information:**
- Know other party's reservation price → Extract full surplus
- Other party uncertain about yours → Bargaining power

**Example: Used Car Negotiation**
- Seller knows they need to sell by Friday (weak)
- Buyer doesn't know → Seller must concede on price

---

**4. Commitment**

Make credible commitment to limit your options.

**Example: Salary Negotiation**
- "I cannot accept less than $X" (if credible)
- Forces employer to meet X or lose you

**Schelling's Example:**
- In chicken game (two cars racing toward each other)
- Throw steering wheel out window = Commitment to not swerving
- Forces other player to swerve

**Business Example:**
- Contracts with "most favored nation" clauses
- "If we give better terms to anyone else, you get same terms"
- Commitment to not undercutting your offer

---

### Real-World Application: M&A Negotiations

**Scenario:** Private equity firm acquiring company.

**Bargaining Zone:**
```
Seller's walk-away price: $500M (based on DCF)
Buyer's max price: $750M (including synergies)

ZOPA (Zone of Possible Agreement): $500M - $750M
Surplus to split: $250M
```

**Tactics:**

**Seller's Moves:**
1. **Create competition:** Run auction with multiple bidders
   - Shifts power to seller
   - Can capture most of surplus

2. **Signal high reservation price:**
   - "We're only selling if price is right"
   - Willing to walk away

3. **Emphasize strategic value:**
   - "This asset is unique"
   - "You need this to compete"

**Buyer's Moves:**
1. **Exclusivity periods:**
   - "We need 60 days exclusive negotiation"
   - Reduces competition

2. **Due diligence findings:**
   - Uncover issues → Lower price
   - "We found $50M in liabilities"

3. **Market timing:**
   - Wait for distressed sellers (recession)
   - Shift bargaining power

**Example: Microsoft + LinkedIn (2016)**
- Price: $26.2B ($196/share, 50% premium)
- LinkedIn had multiple bidders (rumored: Salesforce)
- Auction → LinkedIn captured most of surplus
- Microsoft's BATNA: Build competing platform (costly, risky)
- LinkedIn's BATNA: Stay independent (viable, but slower growth)
- Deal price closer to Microsoft's max than LinkedIn's min

---

### Negotiation Tactics

**1. Anchoring**
- First offer sets reference point
- Subsequent negotiations revolve around anchor

**Example:**
- Salary negotiation: Employer offers $80k (low anchor)
- vs. You request $100k first (high anchor)
- Final price biased toward anchor

**Defense:** Make first offer when you have information advantage.

---

**2. FLINCH**
- React negatively to offers (even if acceptable)
- Signals "That's not good enough"
- Extracts concessions

**Example:**
- Supplier quotes $100k
- Buyer: "That's way too high! I was expecting $70k."
- Supplier might lower to $90k to keep deal alive

---

**3. Good Cop / Bad Cop**
- One negotiator is unreasonable (bad cop)
- Other is reasonable (good cop)
- Creates pressure to agree with "good cop"

**Example:**
- CFO: "We can't possibly pay more than $X"
- CEO: "Let me see what I can do..." (extracts small concession)

---

**4. Time Pressure**
- Create deadlines to force agreement
- "Offer expires Friday"
- Reduces other party's patience (δ)

**Defense:** Be aware of artificial deadlines.

---

**5. Salami Slicing**
- Ask for many small concessions
- Each seems minor, but adds up

**Example:**
- After agreeing on price, ask for:
  - Free shipping
  - Extended payment terms
  - Volume discounts
  - Maintenance included

---

**6. Walk Away Power**
- Demonstrate willingness to walk away
- Most powerful tactic (if credible)

**Example: Apple's Negotiation Style**
- Suppliers: "Take it or leave it" terms
- Credible because Apple can switch suppliers
- Extracts very favorable terms

---

## 10. Real-World Business Applications

### Case Study 1: Uber vs. Lyft – Price War Dynamics

**Background (2014-2018):**
- Both competing for riders and drivers
- Two-sided platform (more riders attract more drivers and vice versa)
- Massive VC funding ($20B+ combined)

**The Game:**
```
                    Lyft
                High Price   Low Price
Uber  High Price  (5, 5)      (-2, 8)
      Low Price   (8, -2)     (-5, -5)

Payoffs: Annual profit/loss in $B
```

**Reality:**
- Both chose "Low Price" (subsidize rides, boost driver pay)
- Nash Equilibrium: Both lose money
- Classic Prisoner's Dilemma

**Subsidy War:**
```
Uber strategy:
- $1B+/quarter in rider discounts and driver bonuses
- Goal: Achieve dominance before running out of money

Lyft strategy:
- Match Uber's subsidies (can't let them win market share)
- Raise more capital to sustain

Result: $15B+ cumulative losses combined
```

**Why Didn't They Cooperate?**
1. **Antitrust:** Explicit coordination is illegal
2. **Market share:** Network effects mean winner-takes-most
3. **VC pressure:** Investors wanted growth over profits
4. **Credibility:** Hard to commit to "peace" without mechanism

**Endgame (2019-2020):**
- Both went public (IPO)
- Public market pressure for profitability
- Subsidies reduced (prices increased)
- Both started approaching profitability
- Market share stabilized (~70% Uber, 30% Lyft in US)

**Lessons:**
1. Prisoner's Dilemma is real in business
2. Without cooperation mechanism, rational players destroy value
3. Deep pockets (VC funding) enable longer wars
4. Market structure changed equilibrium (public → need profits)

---

### Case Study 2: Intel's Entry Deterrence Strategy

**Background (1980s-2000s):**
- Intel dominated CPU market (>80% share)
- Potential entrants: AMD, Cyrix, VIA

**Intel's Strategy: Commitment to Fight**

**1. Massive R&D Investment**
```
Annual R&D: $8B-12B (15-20% of revenue)

Effect:
- Stay ahead technologically (Moore's Law)
- High cost for followers to catch up
- Credible threat: "We will out-innovate you"
```

**2. Manufacturing Capacity**
```
Build excess fabrication plants ("fabs")
Cost: $5B+ per fab

Effect:
- Can flood market with chips if needed
- Makes price war credible threat
- Changes payoff matrix for entrants
```

**3. Partnerships and Loyalty Programs**
```
"Intel Inside" campaign
Co-marketing with PC makers (Dell, HP)
Volume discounts (but not illegal rebates... mostly)

Effect:
- Lock in customers
- Raise switching costs for PC makers
```

**Game Theory Analysis:**

**Without Commitment:**
```
                    Intel
                Accommodate   Fight
AMD    Enter      (3, 7)      (0, 3)
       Stay Out   (0, 10)

Backward induction: Enter (Intel will accommodate)
```

**With Commitment (Excess Capacity):**
```
                    Intel
                Accommodate   Fight
AMD    Enter      (3, 7)      (-2, 5)  ← Intel payoff higher
       Stay Out   (0, 10)                (values fighting more)

AMD's calculation:
- Enter → Intel fights → AMD loses money
- Stay out → AMD gets 0 (not terrible)

Result: Stay out (entry deterred)
```

**Actual History:**
- AMD survived as credible #2 (~20% share)
- Intel occasionally fought aggressively (price cuts)
- Legal issues: EU fined Intel €1.06B for anti-competitive rebates
- 2020s: AMD gaining share (Intel manufacturing issues)

**Lessons:**
1. Commitment to fight can deter entry
2. Requires costly, irreversible investments
3. Balance: Deter entry without attracting antitrust scrutiny
4. Even strong commitments can fail if execution falters

---

### Case Study 3: Apple's App Store – Platform Power

**Background:**
- Apple controls iOS app distribution
- 30% commission on app sales and subscriptions
- Developers and customers on two-sided platform

**Game Theory Dynamics:**

**Apple's Advantage:**
1. **Platform monopoly:** Only App Store on iOS
2. **High switching costs:** Users locked into ecosystem
3. **Network effects:** More apps attract more users, vice versa

**Developers' Position:**
```
                    Apple
                30% Fee      15% Fee
Dev   Submit App  (7, 10)     (9, 8)
      Stay Off   (0, 0)

Payoffs: (Developer profit, Apple profit) in arbitrary units

Developer's dominant strategy: Submit (even at 30%)
Why? BATNA is 0 (can't reach iOS users otherwise)

Apple's power: Can set high fee because developers have weak BATNA
```

**Epic Games Challenge (2020):**

**Epic's Move:**
- Implemented direct payment (bypassing 30% fee)
- Apple removed Fortnite from App Store
- Epic sued for antitrust

**Epic's Strategy:**
```
Options:
1. Accept 30% fee: Profitable but less than potential
2. Challenge Apple: Risky but could change industry

Epic calculated:
- Fortnite on iOS: $100M+/year
- Potential savings if win: $30M+/year
- Value of precedent: Huge (affects all developers)
- Probability of success: Low but non-zero

Expected value: (0.3 × $500M) - (0.7 × $100M) = $80M > accept 30%
```

**Outcome:**
- Epic mostly lost (court upheld App Store rules)
- Small win: Apple must allow links to external payment
- But 30% fee on digital goods largely remains

**Other Developers' Dilemma:**
```
                    Other Devs
                Support Epic   Don't Support
You  Support Epic   (?, ?)        (-1, 0)
     Don't Support  (0, -1)       (0, 0)

Coordination problem: All benefit if Apple's fees drop
But individual risk: Apple could retaliate against supporters
Result: Most developers stayed neutral (free rider problem)
```

**Regulatory Response (2023-2024):**
- EU Digital Markets Act: Forces Apple to allow alternative app stores
- Changes bargaining power: Developers gain outside option
- Apple's response: Charge alternative fees (game continues)

**Lessons:**
1. Platform power creates bargaining asymmetry
2. Collective action problems prevent developer coordination
3. Regulation can change game structure (add outside options)
4. Platforms will find creative ways to maintain power

---

### Case Study 4: OPEC vs. US Shale – Repeated Game Breakdown

**Background (2014):**
- US shale oil production surging (fracking technology)
- OPEC (especially Saudi) losing market share
- Oil price ~$100/barrel

**OPEC's Strategic Dilemma:**

**Option 1: Cut Production (Cooperate)**
```
Effect: Maintain $100/barrel price
Saudi production: Lower
US shale: Profitable, keeps growing
Long-term: Lose market share permanently
```

**Option 2: Maintain Production (Defect)**
```
Effect: Oil floods market, price crashes
Saudi production: Higher (revenue drops but market share maintained)
US shale: Many companies bankrupt (high production costs)
Long-term: Restore OPEC dominance?
```

**Game Theory Analysis:**

**Traditional OPEC Cartel (Repeated Game):**
```
                    Saudi Arabia
                Limit Output    Full Output
Others  Limit      (100, 100)    (60, 140)
        Full       (140, 60)     (80, 80)

Repeated game equilibrium: (Limit, Limit)
Sustained by trigger strategies
```

**With US Shale (Non-Cartel Member):**
```
The repeated game breaks down:
- US shale = new player outside cartel
- Not part of punishment mechanism
- High oil prices → US production surges
- OPEC's "cooperation" benefits non-members

Prisoner's Dilemma becomes:
Cooperate (limit) = subsidize US shale
Defect (pump more) = price war to eliminate US shale
```

**Saudi Decision (2014):**
- **Chose:** Maintain production (price war)
- **Result:** Oil crashed from $100 to $30/barrel (2016)

**Outcomes:**

**US Shale:**
- 50+ bankruptcies (2015-2017)
- Production fell but didn't disappear
- Survivors became more efficient (break-even at $40)

**OPEC:**
- Revenue crashed (low price × same volume < high price × lower volume)
- Especially hurt: Venezuela, Nigeria (needed high prices)
- Saudi Arabia: Lost $250B+ in reserves

**Repeated Game Resumed (2016):**
- OPEC + Russia ("OPEC+") coordinated cuts
- Oil recovered to $60-70/barrel
- But can't go too high → US shale returns

**New Equilibrium:**
```
Oil price band: $60-80/barrel
Below $60: OPEC cuts, US shale declines
Above $80: OPEC increases, US shale surges

OPEC lost pricing power (became oligopoly, not cartel)
```

**Lessons:**
1. Repeated game cooperation fails when new players enter
2. Punishment strategies have costs (Saudi lost billions)
3. Technology shifts (fracking) changed game structure
4. Can't fully eliminate competitors with punishment
5. New equilibrium at lower prices (bad for all producers)

---

### Case Study 5: Airbus vs. Boeing – Commitment in Strategic Investments

**Background:**
- Duopoly in large commercial aircraft
- Each new aircraft program costs $10B-20B
- 20-30 year product lifecycles

**Game: Developing New Aircraft**

**Simultaneous Decision:**
```
                    Airbus
                Develop 350   Don't Develop
Boeing  Develop 787  (-5, -5)     (15, 0)
        Don't        (0, 15)      (0, 0)

Payoffs: NPV in $B (simplified)
```

**Analysis:**
- Two Nash Equilibria: (Develop, Don't) and (Don't, Develop)
- Both developing: Losses (market split, high R&D)
- One developing: Monopoly profits for developer

**Real-World (2000s):**
- Boeing announced 787 Dreamliner (2003)
- Airbus response: Develop competing A350? Or wait?

**Airbus's Decision Tree:**
```
                    Airbus
                   /      \
              Develop      Wait
              /               \
         Boeing                Boeing
         /    \                /    \
    Commit  Stop         Commit    Stop
    /         \            /         \
(-5,-5)     (15,0)     (0,15)      (0,0)

If Boeing committed (sunk $10B), won't stop
Airbus's best response: Wait (get 0 instead of -5)

But: Boeing hasn't fully committed yet (early stage)
Airbus's counter: Develop A350 → Forces Boeing into (-5,-5)
```

**Actual History:**
1. **Boeing 787:** Launched 2003, entered service 2011 (delayed)
2. **Airbus A350:** Launched 2006, entered service 2014
3. **Result:** Both developed, both incurred huge costs

**Why No Coordination?**
- Antitrust: Can't explicitly agree to not compete
- Credibility: Hard to commit to "I won't build"
- Government support: EU subsidizes Airbus, US subsidizes Boeing (via defense contracts)
- Strategic necessity: Can't cede market to rival

**Commitment Races:**
```
Boeing's strategy:
- Early announcement (2003)
- Lock in launch customers (ANA, United)
- Commit to supply chain
→ Signal to Airbus: "We're committed, stay out"

Airbus's counter-commitment:
- Announce A350 (2006)
- Lock in launch customers (Qatar, Emirates)
→ Signal: "We're committed too, share market"

Result: Both committed, neither backed down
```

**Outcomes:**
- **Boeing 787:** 2,100+ orders, break-even ~2025 (after 20+ years!)
- **Airbus A350:** 1,000+ orders, break-even ~2023

**Lessons:**
1. Commitment games can lead to wasteful competition
2. First-mover advantage limited if rival can credibly counter
3. Government involvement distorts market equilibrium
4. Duopoly with high fixed costs → Losses on new programs
5. Long-term: Both survive because market is large enough

---

## Key Takeaways for Business Strategy

### 1. Understanding Strategic Interdependence
Your optimal action depends on competitors' actions. Always ask:
- What will competitors do if I do X?
- What do they expect me to do?
- Is there a Nash Equilibrium?

### 2. Cooperation vs. Competition
- **Prisoner's Dilemma:** Individual incentives → Bad collective outcome
- **Solutions:** Repeated interaction, reputation, contracts, mergers
- **Example:** Price wars, advertising races, arms races

### 3. Credible Commitments Matter
- Threats and promises must be credible (backed by changed incentives)
- Commitment devices: Contracts, sunk investments, reputation
- **Example:** Intel's excess capacity, price matching guarantees

### 4. Information is Power
- Asymmetric information creates opportunities and risks
- Signaling reveals information (costly and credible)
- Screening designs mechanisms for information revelation
- **Example:** Warranties, education, certifications

### 5. First-Mover Advantages (Sometimes)
- **Advantages:** Set standards, lock in customers, commit to strategies
- **Disadvantages:** Others learn from your mistakes, technology may improve
- Analyze your specific game structure

### 6. Repeated Games Enable Cooperation
- Long-term relationships sustain cooperation
- Punishment strategies (tit-for-tat, grim trigger)
- **Example:** Supplier relationships, strategic alliances

### 7. Platform Power
- Two-sided markets create bargaining asymmetry
- Control over distribution = Pricing power
- Network effects reinforce dominance
- **Example:** App stores, marketplaces

### 8. Negotiation Tactics
- BATNA determines bargaining power
- Patience is power
- Credible commitments limit flexibility (can be advantage)
- First offers anchor negotiations

### 9. Auction Strategy
- Different formats favor different strategies
- Watch for winner's curse (common value auctions)
- In second-price auctions, bid your true value

### 10. Change the Game
- If current equilibrium is bad, change the game structure
- Add players, change timing, modify payoffs
- Regulation, innovation, strategic investments
- **Example:** EU forcing Apple to allow alternative app stores

---

## Practice Exercises

### Exercise 1: Find Nash Equilibrium
```
                    Firm B
                Price $10   Price $8
Firm A  Price $10   (100, 100)  (40, 140)
        Price $8    (140, 40)   (60, 60)
```
1. Find all Nash Equilibria
2. Is this a Prisoner's Dilemma?
3. How could firms escape to (10, 10)?

---

### Exercise 2: Sequential Game
Draw game tree and solve by backward induction:
- Entrant decides: Enter or Stay Out
- If Enter, Incumbent decides: Fight or Accommodate
- Payoffs: (Enter, Accommodate) = (5, 5), (Enter, Fight) = (-2, 2), (Stay Out) = (0, 10)
- What is the subgame perfect equilibrium?

---

### Exercise 3: Repeated Game
Using the game from Exercise 1:
- If played once: What happens?
- If repeated infinitely with δ = 0.7: Can cooperation be sustained?
- Show the calculation

---

### Exercise 4: Signaling
You're selling a used car (either good or lemon):
- Good car value: $15k, Lemon value: $8k
- Buyers can't tell, willing to pay average: $11.5k
- Warranty cost: $1k for good car, $4k for lemon
- Design a separating equilibrium using warranties

---

### Exercise 5: Real-World Application
Pick a recent business move (M&A, pricing change, product launch):
1. Identify the players and strategies
2. Draw the payoff matrix or game tree
3. Find the Nash Equilibrium
4. Suggest alternative strategies

---

## Recommended Resources

**Books:**
- "Thinking Strategically" - Dixit & Nalebuff (accessible, business-focused)
- "The Art of Strategy" - Dixit & Nalebuff (updated version)
- "Game Theory 101" - William Spaniel (beginner-friendly)
- "Strategy: An Introduction to Game Theory" - Joel Watson (textbook)
- "The Evolution of Cooperation" - Robert Axelrod (repeated games)

**Online Courses:**
- Yale: Game Theory (Coursera) - Ben Polak
- Stanford: Game Theory (Coursera) - Matthew Jackson
- MIT OpenCourseWare: Game Theory

**Tools:**
- Gambit: Game theory software for solving games
- Practice with 2x2 matrices first, then more complex

**Business Cases:**
- Harvard Business School cases on competitive strategy
- McKinsey Quarterly articles on game theory applications

---

## Final Thoughts

Game theory isn't just abstract math—it's a framework for strategic thinking:

1. **Structure your thinking:** Who are the players? What are the strategies? What are the payoffs?

2. **Anticipate responses:** What will competitors do? Work backward from their incentives.

3. **Find equilibria:** Where will the game settle? Is it good for you?

4. **Change the game:** If equilibrium is bad, how can you change structure?

5. **Commit strategically:** Sometimes limiting options creates advantage.

**Remember:**
- Models are simplifications (real world is messier)
- Rationality assumption doesn't always hold
- But framework still valuable for strategic clarity

**The best strategists:**
- Think several moves ahead (like chess)
- Understand incentives (not just actions)
- Recognize game structures (PD, coordination, sequential)
- Change games when needed (don't accept bad equilibria)

Use game theory to sharpen your strategic thinking. In business, as in games, understanding the rules and your opponents' incentives is half the battle.

Good luck in your strategic decisions! ♟️
