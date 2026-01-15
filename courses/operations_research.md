# Operations Research: Optimization & Decision-Making for Business

A comprehensive guide to operations research techniques, optimization methods, and quantitative decision-making used by management consultants and business leaders.

---

## Table of Contents

1. [Introduction to Operations Research](#1-introduction-to-operations-research)
2. [Linear Programming](#2-linear-programming)
3. [Integer & Mixed-Integer Programming](#3-integer--mixed-integer-programming)
4. [Network Optimization](#4-network-optimization)
5. [Queuing Theory](#5-queuing-theory)
6. [Simulation & Monte Carlo Methods](#6-simulation--monte-carlo-methods)
7. [Decision Analysis](#7-decision-analysis)
8. [Markov Chains & Processes](#8-markov-chains--processes)
9. [Optimization Under Uncertainty](#9-optimization-under-uncertainty)
10. [Real-World Applications & Case Studies](#10-real-world-applications--case-studies)

---

## 1. Introduction to Operations Research

### What It Is
The science of using mathematical models, statistics, and algorithms to make better decisions and optimize complex systems. Born from military operations (WWII), now essential for business optimization.

### Core Philosophy

**The OR Approach:**
```
1. Define the problem clearly
2. Build a mathematical model
3. Solve the model (analytically or computationally)
4. Validate the solution
5. Implement and monitor
6. Iterate and improve
```

**Key Principle:** "All models are wrong, but some are useful" (George Box)

---

### Types of OR Problems

**1. Optimization**
- Find the best solution from feasible alternatives
- Maximize profit, minimize cost, optimize allocation
- Examples: Production planning, portfolio optimization, routing

**2. Stochastic Models**
- Incorporate uncertainty and randomness
- Probability distributions, random processes
- Examples: Inventory under uncertainty, risk analysis, queuing

**3. Simulation**
- Model complex systems and run scenarios
- When analytical solutions are intractable
- Examples: Hospital operations, call center staffing, supply chain

**4. Decision Analysis**
- Structure decisions under uncertainty
- Decision trees, expected value, sensitivity
- Examples: New product launch, M&A decisions, investment

---

### The Optimization Framework

**Standard Form:**
```
Maximize (or Minimize):  Objective Function
Subject to:              Constraints

Example:
Maximize:    Profit = 5x₁ + 3x₂
Subject to:  2x₁ + x₂ ≤ 100    (Resource constraint)
             x₁ + x₂ ≤ 80      (Capacity constraint)
             x₁, x₂ ≥ 0        (Non-negativity)

Where:
x₁, x₂ = Decision variables (what we control)
Objective = What we want to optimize
Constraints = Limitations and requirements
```

---

### OR in Business Context

**Classic Applications:**

**1. Production Planning**
- What products to make?
- How much of each?
- Which machines to use?
- Goal: Maximize profit given capacity

**2. Supply Chain Optimization**
- Where to locate warehouses?
- How to route shipments?
- How much inventory to hold?
- Goal: Minimize cost, maximize service

**3. Workforce Scheduling**
- How many employees needed each shift?
- Who works when?
- Goal: Meet demand, minimize labor cost

**4. Portfolio Optimization**
- Which assets to hold?
- How much of each?
- Goal: Maximize return, manage risk

**5. Pricing & Revenue Management**
- What prices to charge?
- How many seats to overbook?
- Goal: Maximize revenue

---

### Real-World Impact

**Examples of OR Success:**

**UPS Package Routing:**
- OR saves 10M+ miles/year
- $50M+ annual savings
- Reduced emissions

**American Airlines Yield Management:**
- OR-based pricing and overbooking
- $500M+ annual revenue increase
- Pioneered revenue management industry

**Walmart Supply Chain:**
- OR optimizes logistics network
- Saves billions annually
- Enables "Always Low Prices"

**Netflix Content Delivery:**
- OR decides what to cache where
- Reduces bandwidth costs 40%
- Improves streaming quality

**Lesson:** OR isn't just academic—it drives real business value.

---

## 2. Linear Programming

### What It Is
Optimization technique where both objective function and constraints are linear. The workhorse of OR—widely used and computationally efficient.

### Standard Form

**Canonical LP Problem:**
```
Maximize:    c₁x₁ + c₂x₂ + ... + cₙxₙ

Subject to:  a₁₁x₁ + a₁₂x₂ + ... + a₁ₙxₙ ≤ b₁
             a₂₁x₁ + a₂₂x₂ + ... + a₂ₙxₙ ≤ b₂
             ...
             aₘ₁x₁ + aₘ₂x₂ + ... + aₘₙxₙ ≤ bₘ

             x₁, x₂, ..., xₙ ≥ 0

In matrix notation:
Maximize:    c^T x
Subject to:  Ax ≤ b
             x ≥ 0
```

---

### Graphical Method (2 Variables)

**Example: Product Mix Problem**

**Problem:**
A factory makes two products: A and B.
- Product A: $40 profit, requires 2 hours labor, 1 hour machine
- Product B: $30 profit, requires 1 hour labor, 2 hours machine
- Available: 100 hours labor, 80 hours machine
- How many of each to maximize profit?

**Formulation:**
```
Variables:
x₁ = units of Product A
x₂ = units of Product B

Objective:
Maximize Profit = 40x₁ + 30x₂

Constraints:
Labor:   2x₁ + x₂ ≤ 100
Machine: x₁ + 2x₂ ≤ 80
Non-negativity: x₁, x₂ ≥ 0
```

**Graphical Solution:**
```
1. Plot constraints on x₁-x₂ plane

Labor constraint: 2x₁ + x₂ = 100
Points: (0, 100), (50, 0)

Machine constraint: x₁ + 2x₂ = 80
Points: (0, 40), (80, 0)

2. Identify feasible region (where all constraints satisfied)

Corners (vertices):
- (0, 0)
- (0, 40)
- (40, 20)  [intersection of two constraints]
- (50, 0)

3. Evaluate objective at each corner

Point       x₁    x₂    Profit = 40x₁ + 30x₂
(0, 0)      0     0     $0
(0, 40)     0     40    $1,200
(40, 20)    40    20    $2,200  ← Optimal!
(50, 0)     50    0     $2,000

Optimal solution: Make 40 units of A, 20 units of B
Maximum profit: $2,200
```

**Key Insight:** Optimal solution always at a corner (vertex) of feasible region.

---

### Simplex Method

**For Problems with Many Variables:**
- Algorithm that efficiently searches vertices
- Moves from vertex to vertex, improving objective
- Stops when no improvement possible

**Not covered in detail here** (computationally intensive), but understanding:
- Computers solve LPs with thousands/millions of variables
- Software: Excel Solver, Python (PuLP, SciPy), Gurobi, CPLEX
- Very fast (polynomial time in practice)

---

### Sensitivity Analysis

**After solving, ask:**
- How much can parameters change before solution changes?
- What's the value of additional resources?

**Shadow Prices (Dual Values):**
```
Shadow price = Change in objective value for 1-unit increase in constraint RHS

Example (from above):
Labor shadow price = $10/hour
→ One more hour of labor increases profit by $10
→ Worth paying up to $10/hour for overtime

Machine shadow price = $5/hour
→ One more hour of machine time increases profit by $5

Interpretation:
- Labor is more valuable (tighter constraint)
- Focus on increasing labor capacity
```

**Range of Validity:**
```
Shadow prices valid within a range

Example:
Labor shadow price $10/hour valid for 90-120 hours
- Below 90 hours: Different solution
- Above 120 hours: Labor no longer binding, shadow price = $0
```

---

### Real-World Example: Airline Crew Scheduling

**Problem:** Delta Airlines schedules 25,000+ crew members across 5,000+ daily flights.

**Challenges:**
- FAA regulations (max flight hours, rest requirements)
- Union rules (seniority, preferences)
- Coverage (every flight needs crew)
- Cost (minimize total crew cost)

**LP Formulation (Simplified):**

**Variables:**
```
xᵢⱼ = 1 if crew member i assigned to flight j, 0 otherwise
(Millions of variables!)
```

**Objective:**
```
Minimize Total Cost = Σ (cost of crew i on flight j) × xᵢⱼ
```

**Constraints:**
```
Coverage: For each flight j, Σᵢ xᵢⱼ = Required crew

Crew hours: For each crew i, Σⱼ (flight hours j) × xᵢⱼ ≤ Max hours

Rest requirements: Minimum time between flights

Qualifications: Only assign qualified crew to flights

And many more...
```

**Solution Approach:**
- Use specialized LP solvers (e.g., Gurobi)
- Solve daily (schedules change)
- Near-real-time optimization

**Impact:**
```
Manual scheduling: 2-3 weeks, suboptimal
OR-based scheduling: 2-3 hours, optimal

Savings:
- 5-8% reduction in crew costs
- For Delta: $100M-200M/year
- Better crew satisfaction (preferences considered)
- Faster response to disruptions
```

---

### Common LP Applications

**1. Diet Problem**
```
Minimize cost of meals
Subject to: Nutritional requirements (calories, protein, vitamins)

Used by: Hospitals, schools, military
```

**2. Blending Problem**
```
Oil refinery: Mix crude oils to produce gasoline grades
Minimize cost, meet octane/sulfur specifications

Savings: 1-2% of refining costs = Millions annually
```

**3. Transportation Problem**
```
Ship products from factories to warehouses
Minimize shipping cost
Meet demand at each warehouse

Classic supply chain application
```

**4. Portfolio Optimization (Simplified)**
```
Allocate budget across investments
Maximize expected return
Subject to: Risk limits, diversification constraints

Foundation of modern portfolio theory
```

---

## 3. Integer & Mixed-Integer Programming

### What It Is
Optimization where some/all variables must be integers. Much harder than LP (NP-hard), but essential for many real problems.

### Why Integers Matter

**Examples where fractional solutions don't make sense:**
- Can't build 2.5 factories
- Can't hire 3.7 employees
- Can't buy 0.3 of an airplane
- Binary decisions: Yes/No, Build/Don't Build

---

### Integer Programming (IP) Types

**1. Pure Integer Programming (IP)**
```
All variables must be integers

Example:
Maximize:    5x₁ + 3x₂
Subject to:  2x₁ + x₂ ≤ 10
             x₁, x₂ ≥ 0 and integer
```

**2. Binary Integer Programming (BIP)**
```
All variables are 0 or 1 (binary)

Used for: Yes/No decisions

Example:
xᵢ = 1 if project i is selected, 0 otherwise
```

**3. Mixed-Integer Programming (MIP)**
```
Some variables integer, some continuous

Example:
x₁ = Number of machines (integer)
x₂ = Hours of operation (continuous)
```

---

### Binary Variables for Logical Constraints

**Powerful Modeling Technique:**

**1. Fixed Charge Problem**
```
If we produce product i, pay setup cost Fᵢ (fixed)
Plus variable cost per unit

Variables:
xᵢ = Production quantity
yᵢ = 1 if we produce product i, 0 otherwise

Cost = Σ Fᵢyᵢ + Σ cᵢxᵢ
```

**2. Either-Or Constraints**
```
Either: x₁ + x₂ ≤ 100
Or:     x₁ + x₂ ≥ 200
(Not both)

Using binary variable y:
x₁ + x₂ ≤ 100 + My
x₁ + x₂ ≥ 200 - M(1-y)

Where M = large number
If y=0: First constraint active
If y=1: Second constraint active
```

**3. Minimum Order Quantity**
```
Either produce ≥ 50 units, or produce 0

x ≥ 50y
x ≤ 1000y  (M = large number, say max capacity)
y ∈ {0, 1}

If y=0: x must be 0
If y=1: x must be ≥ 50
```

---

### Capital Budgeting Problem

**Classic IP Application:**

**Problem:**
Select projects to maximize NPV, subject to budget constraint.

**Example:**
```
Projects:      A      B      C      D      E
NPV ($M):      15     12     10     8      6
Cost ($M):     20     15     10     8      5
Budget: $40M

Binary variables: xᵢ = 1 if select project i, 0 otherwise

Formulation:
Maximize:    15x₁ + 12x₂ + 10x₃ + 8x₄ + 6x₅

Subject to:  20x₁ + 15x₂ + 10x₃ + 8x₄ + 5x₅ ≤ 40  (Budget)
             xᵢ ∈ {0, 1} for all i
```

**Solution (by enumeration or IP solver):**
```
Select: A, C, E
Total cost: 20 + 10 + 5 = $35M (within budget)
Total NPV: 15 + 10 + 6 = $31M

Why not B instead of C+E?
B: Cost $15M, NPV $12M
C+E: Cost $15M, NPV $16M (better!)
```

**Extensions:**
- **Dependencies:** If select A, must select B: x₁ ≤ x₂
- **Mutual exclusivity:** Can't select both C and D: x₃ + x₄ ≤ 1
- **Multi-period:** Budget in multiple years

---

### Facility Location Problem

**Problem:** Where to locate facilities (warehouses, stores, factories)?

**Example: Warehouse Location**
```
Given:
- 5 potential warehouse locations
- 20 customer zones
- Fixed cost to open each warehouse
- Transportation cost from each warehouse to each customer
- Customer demand

Decide:
- Which warehouses to open?
- Which customers to serve from each warehouse?

Objective: Minimize total cost (fixed + transportation)
```

**Formulation:**
```
Variables:
yⱼ = 1 if open warehouse j, 0 otherwise
xᵢⱼ = Fraction of customer i's demand served by warehouse j

Objective:
Minimize: Σⱼ Fⱼyⱼ + ΣᵢΣⱼ cᵢⱼdᵢxᵢⱼ

Where:
Fⱼ = Fixed cost of warehouse j
cᵢⱼ = Unit transportation cost from j to i
dᵢ = Demand of customer i

Constraints:
Σⱼ xᵢⱼ = 1  for all i  (Each customer fully served)
xᵢⱼ ≤ yⱼ   for all i,j (Can't serve if warehouse not open)
yⱼ ∈ {0,1}
xᵢⱼ ≥ 0
```

**Solution:**
Use MIP solver (Gurobi, CPLEX)

**Typical Results:**
- Open 3 out of 5 potential warehouses
- Serve each customer from nearest open warehouse
- Balance fixed costs vs. transportation costs

---

### Traveling Salesman Problem (TSP)

**The Classic Combinatorial Problem:**

**Problem:**
Visit n cities exactly once, return to start. Minimize total distance.

**Why Hard:**
- n cities → (n-1)!/2 possible tours
- 10 cities: 181,440 tours
- 20 cities: 60,822,550,204,416,000 tours (60 quadrillion!)
- Can't enumerate all possibilities

**IP Formulation:**
```
Variables:
xᵢⱼ = 1 if travel from city i to city j, 0 otherwise

Objective:
Minimize: ΣᵢΣⱼ dᵢⱼxᵢⱼ  (Total distance)

Constraints:
Σⱼ xᵢⱼ = 1  for all i  (Leave each city once)
Σᵢ xᵢⱼ = 1  for all j  (Enter each city once)
Subtour elimination constraints (complex)
xᵢⱼ ∈ {0,1}
```

**Solution Approaches:**
1. **Exact:** Branch-and-bound, cutting planes (works up to 1000s of cities)
2. **Heuristic:** Nearest neighbor, 2-opt, genetic algorithms (fast, good solutions)
3. **Metaheuristic:** Simulated annealing, tabu search

**Real-World Variant: Vehicle Routing Problem (VRP)**
- Multiple vehicles
- Capacity constraints
- Time windows
- Used for: Delivery routing (UPS, FedEx, Amazon)

---

### Real-World Example: Amazon Same-Day Delivery Routing

**Challenge:**
- 1000s of packages per city per day
- Dozens of delivery drivers
- Time windows (deliver by 9pm)
- Traffic patterns
- Driver shift constraints

**MIP Formulation (Simplified):**
```
Variables:
xᵢⱼₖ = 1 if driver k goes from location i to j
yᵢₖ = 1 if driver k delivers to customer i

Objective:
Minimize: Total distance/time
(Or: Minimize number of drivers needed)

Constraints:
- Each package delivered exactly once
- Vehicle capacity (packages per van)
- Time windows (deliver when customer available)
- Driver shift limits (8-10 hours)
- Route continuity (if arrive at i, must leave i)
```

**Solution Approach:**
1. Cluster packages geographically
2. Assign clusters to drivers
3. Optimize route within each cluster (TSP)
4. Adjust dynamically (new orders, traffic)

**Impact:**
- Manual routing: 25-30 stops/day per driver
- OR-optimized: 40-50 stops/day (60% improvement!)
- Faster delivery, lower cost per package

---

## 4. Network Optimization

### What It Is
Optimization problems on networks (graphs). Nodes connected by arcs/edges. Extremely efficient algorithms exist.

### Network Problems

**1. Shortest Path**
- Find minimum-cost path from source to destination
- Algorithm: Dijkstra's algorithm
- Application: GPS navigation, network routing

**2. Maximum Flow**
- Send maximum flow from source to sink
- Algorithm: Ford-Fulkerson, Edmonds-Karp
- Application: Network bandwidth, supply chain throughput

**3. Minimum Spanning Tree**
- Connect all nodes with minimum total edge cost
- Algorithm: Kruskal's, Prim's
- Application: Network design (telecom, pipelines)

**4. Network Flow (Min-Cost Flow)**
- Send flow from sources to sinks at minimum cost
- Generalization of shortest path, max flow, transportation
- Application: Supply chain, logistics

---

### Shortest Path Problem

**Example: Navigation**

**Network:**
```
Cities (nodes): A, B, C, D, E, F
Roads (edges): With distances

A --5-- B --3-- D
|       |       |
3       2       4
|       |       |
C --1-- E --2-- F

Find shortest path from A to F
```

**Dijkstra's Algorithm:**
```
Initialize:
- Distance[A] = 0
- Distance[all others] = ∞
- Unvisited = {A, B, C, D, E, F}

Iteration 1: Visit A (closest unvisited)
- Update B: Distance[B] = 5
- Update C: Distance[C] = 3
- Unvisited = {B, C, D, E, F}

Iteration 2: Visit C (distance 3)
- Update E: Distance[E] = 3 + 1 = 4
- Unvisited = {B, D, E, F}

Iteration 3: Visit E (distance 4)
- Update B: Distance[B] = min(5, 4+2) = 5 (no change)
- Update F: Distance[F] = 4 + 2 = 6

Continue until visit F...

Shortest path: A → C → E → F
Total distance: 6
```

**Real-World:**
- Google Maps, Waze: Shortest path with traffic
- Network routing: Packets through internet

---

### Maximum Flow Problem

**Example: Supply Chain Capacity**

**Problem:**
```
Factory (source) → Warehouses → Customers (sink)
Each link has capacity (max flow per day)

Find: Maximum units that can flow from factory to customers
```

**Network:**
```
                Warehouse 1 --20-- Customer
               /                  \
Factory --30--                     --∞-- Sink
               \                  /
                Warehouse 2 --15-- Customer

Capacities on arcs
```

**Ford-Fulkerson Algorithm:**
```
Find augmenting paths (paths with available capacity)
Push flow along paths
Repeat until no more augmenting paths

Solution: Maximum flow = 35 units/day
- 20 via Warehouse 1
- 15 via Warehouse 2
```

**Applications:**
- **Network bandwidth:** Max data through network
- **Pipeline capacity:** Max oil/gas flow
- **Supply chain:** Throughput analysis
- **Matching problems:** Assign workers to tasks (bipartite matching)

---

### Minimum Cost Flow Problem

**Generalization of Many Problems:**

**Formulation:**
```
Network: Nodes and arcs
Each arc (i,j):
- Cost cᵢⱼ (per unit of flow)
- Capacity uᵢⱼ (max flow)

Each node i:
- Supply/demand bᵢ
  (bᵢ > 0: supply, bᵢ < 0: demand, bᵢ = 0: transshipment)

Variables:
xᵢⱼ = Flow on arc (i,j)

Objective:
Minimize: ΣΣ cᵢⱼxᵢⱼ

Constraints:
Flow conservation at each node:
Σⱼ xᵢⱼ - Σⱼ xⱼᵢ = bᵢ  for all i

Capacity:
0 ≤ xᵢⱼ ≤ uᵢⱼ
```

**Special Cases:**
- **Shortest path:** 1 unit from A to B, minimize cost
- **Max flow:** Maximize flow from source to sink (cost = -1 on all arcs)
- **Transportation:** Ship from m sources to n destinations
- **Assignment:** Assign n workers to n tasks (minimize cost)

**Solution:**
- Network simplex algorithm (very efficient)
- Specialized software (faster than general LP solvers)

---

### Real-World Example: FedEx Network Optimization

**Problem:**
FedEx overnight network:
- 650+ airports worldwide
- 1000s of flights nightly
- Millions of packages
- Route packages through hubs (Memphis, Paris, Dubai, etc.)

**Network Model:**
```
Nodes:
- Origin cities (package pickup)
- Hubs (sorting facilities)
- Destination cities (delivery)

Arcs:
- Flights between cities/hubs
- Sorting at hubs
- Local delivery routes

Each arc has:
- Capacity (plane size, truck capacity)
- Cost (fuel, labor, landing fees)
- Time (must deliver by 10:30am)
```

**Min-Cost Flow Formulation:**
```
Variables:
xᵢⱼ = Number of packages routed on arc (i,j)

Objective:
Minimize: Total transportation cost

Constraints:
- Flow conservation (packages in = packages out at each hub)
- Capacity (plane/truck capacity)
- Time constraints (deliver on time)
- Balance (return planes to base)
```

**Solution:**
- Solve nightly (as packages arrive)
- Dynamic optimization (adjust for delays)
- Integrates with aircraft routing, crew scheduling

**Impact:**
- Reduced costs 10-15% vs. manual planning
- Improved on-time delivery 95%+ → 98%+
- Better asset utilization (planes fly fuller)
- Savings: Billions over decades

**Key Insight:**
Network flow is perfect model for physical logistics. Efficiently solves huge problems (millions of variables).

---

## 5. Queuing Theory

### What It Is
Mathematical study of waiting lines (queues). Predicts wait times, system performance, optimal capacity.

### When to Use Queuing Theory

**Characteristics:**
- Arrivals are random (can't predict exactly when)
- Service times vary
- Limited servers
- Waiting occurs

**Examples:**
- Call centers (customers waiting for agents)
- Hospitals (patients waiting for doctors)
- Manufacturing (parts waiting for machines)
- Websites (requests waiting for servers)

---

### Basic Queuing Model: M/M/1

**Notation:**
- **M/M/1:** Markovian arrivals / Markovian service / 1 server
- **M** = Memoryless (exponential distribution)

**Parameters:**
```
λ = Arrival rate (customers per hour)
μ = Service rate (customers per hour per server)
ρ = λ/μ = Utilization (fraction of time server is busy)

Must have: ρ < 1 (otherwise queue grows infinitely)
```

**Performance Metrics:**
```
L = Average number in system (waiting + being served)
  = ρ / (1 - ρ)
  = λ / (μ - λ)

Lq = Average number waiting in queue
   = ρ² / (1 - ρ)
   = λ² / (μ(μ - λ))

W = Average time in system
  = L / λ  (Little's Law)
  = 1 / (μ - λ)

Wq = Average waiting time in queue
   = W - 1/μ
   = λ / (μ(μ - λ))
```

---

### Example: Bank Teller

**Given:**
- Customers arrive at λ = 20 per hour
- Teller serves at μ = 25 per hour
- Single teller (M/M/1 queue)

**Analysis:**
```
Utilization: ρ = 20/25 = 0.8 (80% busy)

Average in system: L = 0.8 / (1 - 0.8) = 4 customers

Average waiting in queue: Lq = 0.8² / (1 - 0.8) = 3.2 customers

Average time in system: W = 1 / (25 - 20) = 0.2 hours = 12 minutes

Average wait time: Wq = 20 / (25 × (25-20)) = 0.16 hours = 9.6 minutes
```

**Interpretation:**
- On average, 4 customers in bank (1 being served, 3 waiting)
- Customers wait ~10 minutes before being served

---

### Multi-Server Queue: M/M/c

**c servers instead of 1:**

**Example: Call Center**
```
Given:
- Calls arrive at λ = 100 per hour
- Each agent handles μ = 15 calls per hour
- c = ? agents needed

If c = 6 agents:
Total capacity = 6 × 15 = 90 calls/hour
But λ = 100 > 90 → Queue grows infinitely! Not enough agents.

If c = 7 agents:
Total capacity = 105 calls/hour > 100 → Stable

Utilization: ρ = 100 / (7 × 15) = 0.952 (95.2%)
```

**Performance:**
Use M/M/c formulas (more complex, involve Erlang-C formula):
```
With 7 agents:
- Average wait time: ~5 minutes
- 80% of calls answered within 20 seconds

With 8 agents:
- Average wait time: ~1 minute
- 90% of calls answered within 20 seconds

With 9 agents:
- Average wait time: ~20 seconds
- 95% of calls answered within 20 seconds
```

**Trade-off:**
- More agents → Lower wait times, higher cost
- Fewer agents → Higher wait times, lower cost

**Optimization:**
Choose number of agents to balance cost and service level.

---

### Queuing Decision: Capacity Planning

**Problem:** How many servers to have?

**Approach:**
```
For each possible number of servers c:
1. Calculate performance metrics (Wq, Lq, service level)
2. Calculate cost:
   - Server cost (labor, equipment)
   - Waiting cost (customer dissatisfaction, lost sales)
3. Choose c that minimizes total cost
```

**Example:**
```
Server cost: $20/hour per agent
Waiting cost: $10/hour per customer (lost goodwill)

Number of     Server      Waiting     Total
Agents (c)    Cost        Cost        Cost
7             $140/hr     $50/hr      $190/hr  ← (high wait)
8             $160/hr     $15/hr      $175/hr  ← Optimal!
9             $180/hr     $5/hr       $185/hr
10            $200/hr     $2/hr       $202/hr

Choose 8 agents (minimizes total cost)
```

---

### Real-World Example: Amazon Customer Service Optimization

**Challenge:**
- 1000s of customer service agents globally
- Calls/chats arrive 24/7
- Highly variable (peak during evenings, holidays)
- Goal: Answer 80% of contacts within 60 seconds

**Approach:**

**1. Demand Forecasting**
```
Historical data: Calls by time of day, day of week, season
Forecast: λ(t) = Arrival rate at time t

Example:
- Monday 9am: 500 calls/hour
- Monday 2pm: 300 calls/hour
- Saturday 8pm: 800 calls/hour
```

**2. Staffing Requirements**
```
For each hour t:
- λ(t) = Forecasted arrivals
- μ = Average handle time (10 minutes = 6 calls/hour)
- Service level target: 80% answered in 60 seconds

Use M/M/c model (or simulation):
Calculate c(t) = Number of agents needed at time t

Example:
Monday 9am: Need 90 agents
Monday 2pm: Need 55 agents
Saturday 8pm: Need 140 agents
```

**3. Shift Scheduling**
```
Given: c(t) requirements for each hour
Decide: Which shifts to schedule (8-hour, 10-hour, part-time)

IP formulation:
- Variables: Number of agents starting each shift
- Objective: Minimize labor cost
- Constraints: Coverage (meet c(t) each hour)

Result: Optimized shift schedules
```

**4. Real-Time Management**
```
Monitor actual arrivals vs. forecast
If λ(actual) > λ(forecast):
- Offer overtime to available agents
- Route calls to other call centers
- Extend queue (automated callback)

If λ(actual) < λ(forecast):
- Release agents early (save cost)
```

**Impact:**
- Service level: Consistently 80%+ answered in 60 sec
- Labor cost: 10-15% reduction vs. manual scheduling
- Agent satisfaction: More predictable schedules
- Customer satisfaction: Faster response times

---

## 6. Simulation & Monte Carlo Methods

### What It Is
Building computer models of complex systems and running scenarios. When analytical solutions are intractable, simulation fills the gap.

### When to Use Simulation

**Analytical OR works when:**
- Systems are simple enough to model mathematically
- Closed-form solutions exist

**Simulation needed when:**
- Systems are too complex (many variables, interactions)
- Stochastic elements (uncertainty, randomness)
- Non-linearities
- Dynamics over time

**Examples:**
- Manufacturing plant (machines break, repairs vary)
- Hospital ER (arrivals unpredictable, treatment times vary)
- Supply chain (demand uncertain, lead times variable)
- Financial risk (market movements, correlations)

---

### Simulation Process

**Steps:**
```
1. Define system and objectives
   - What to simulate?
   - What metrics to measure?

2. Build conceptual model
   - Entities (customers, parts, orders)
   - Processes (arrivals, service, departures)
   - Logic (rules, decisions)

3. Implement in software
   - Discrete-event simulation (Arena, Simio, AnyLogic)
   - Python (SimPy), R, MATLAB

4. Validate model
   - Does it match reality?
   - Compare to historical data

5. Run experiments
   - Try different scenarios
   - Vary parameters

6. Analyze results
   - Statistical analysis (mean, variance, confidence intervals)
   - Compare scenarios

7. Make recommendations
```

---

### Monte Carlo Simulation

**For Estimating Uncertain Outcomes:**

**Approach:**
```
1. Identify uncertain variables (with probability distributions)
2. Generate random samples from distributions
3. Calculate outcome for each sample
4. Repeat 1000s-10,000s of times
5. Analyze distribution of outcomes
```

**Example: Project Cost Estimation**

**Problem:**
Estimate total project cost. Three tasks with uncertain costs:
- Task A: $50k ± $10k (uniform distribution)
- Task B: $80k ± $20k (normal distribution)
- Task C: $100k ± $30k (triangular distribution)

**Monte Carlo Process:**
```python
# Pseudocode
for i in 1 to 10,000:
    cost_A = random_uniform(40, 60)
    cost_B = random_normal(80, 20)
    cost_C = random_triangular(70, 100, 130)

    total_cost[i] = cost_A + cost_B + cost_C

# Analyze results
mean_cost = average(total_cost)
std_dev = standard_deviation(total_cost)
percentile_90 = 90th_percentile(total_cost)
```

**Results:**
```
Mean cost: $230k
Standard deviation: $25k
90% confidence: Project will cost less than $262k

Interpretation:
- Expected cost: $230k
- But significant uncertainty
- Budget $262k to have 90% confidence of staying under
```

---

### Discrete-Event Simulation

**For Systems with Events:**

**Example: Hospital ER**

**Entities:**
- Patients (arrive, wait, get treated, depart)
- Doctors (treat patients)
- Nurses (assist)
- Rooms (limited capacity)

**Events:**
- Patient arrival
- Start treatment
- End treatment
- Patient departure

**Simulation Clock:**
```
Time progresses as events occur (not continuous)

Example sequence:
t=0:   Patient 1 arrives → joins queue
t=5:   Doctor becomes free → Patient 1 starts treatment
t=15:  Patient 2 arrives → joins queue
t=20:  Patient 1 finishes → departs
       Patient 2 starts treatment
t=35:  Patient 2 finishes → departs
...
```

**Random Elements:**
- Arrival times: Exponential distribution
- Treatment times: Lognormal distribution (varies by condition)

**Metrics to Track:**
- Average wait time
- Average length of stay
- Doctor utilization
- Number of patients waiting

---

### Simulation Optimization

**Combine Simulation with Optimization:**

**Problem:**
Use simulation to find best system configuration.

**Example: Call Center Staffing**
```
Question: How many agents per shift to minimize cost while meeting service level?

Approach:
1. Build simulation model of call center
2. For different staffing levels, run simulation
3. Measure service level and cost for each
4. Choose staffing that meets service level at lowest cost

Results:
Staffing    Service Level    Cost
80 agents   75% (miss target)  $1600/hr
85 agents   82% (meets target) $1700/hr  ← Choose
90 agents   88% (exceeds)      $1800/hr
```

**Advanced:**
- Use optimization algorithm (genetic algorithm, simulated annealing)
- Search space of configurations
- Simulation evaluates each configuration
- Converge to near-optimal solution

---

### Real-World Example: Toyota Production System Simulation

**Problem:**
Design new assembly line:
- 10 stations
- Each station has processing time distribution
- Machines occasionally break down
- Parts arrive from suppliers with variable lead times

**Goal:**
Maximize throughput while minimizing inventory (lean manufacturing).

**Simulation Model:**
```
Entities:
- Cars (flow through line)
- Parts (inventory at each station)
- Machines (can break)

Processes:
- Assembly at each station
- Machine breakdowns (random, with repair time)
- Part replenishment (trigger orders when low)

Metrics:
- Throughput (cars/day)
- Inventory levels (parts at each station)
- Utilization (% time machines busy)
- Wait times (cars waiting for parts)
```

**Experiments:**
```
Scenario 1: Minimal inventory (pure JIT)
- Low inventory → Often starved (waiting for parts)
- Throughput: 850 cars/day

Scenario 2: High inventory buffers
- High inventory → Rarely starved
- But ties up capital, more waste
- Throughput: 920 cars/day

Scenario 3: Optimized buffers (simulation-optimized)
- Strategic buffers at bottleneck stations
- Small buffers elsewhere
- Throughput: 910 cars/day (similar to Scenario 2)
- Inventory: 40% lower than Scenario 2 ✓

Choose Scenario 3: Best balance
```

**Implementation:**
- Build line based on simulation recommendations
- Monitor actual performance
- Adjust based on data
- Continuous improvement

**Impact:**
- Throughput increased 8% vs. original design
- Inventory reduced 35%
- Less space needed (smaller factory)
- Validated approach before $500M investment

---

## 7. Decision Analysis

### What It Is
Structured approach to making decisions under uncertainty. Uses probability, utility theory, and decision trees.

### Decision Trees

**Components:**
- **Decision nodes** (squares): Points where decision maker chooses
- **Chance nodes** (circles): Points where uncertain outcome occurs
- **Outcomes** (endpoints): Final results with payoffs
- **Probabilities:** On branches from chance nodes

**Expected Value Criterion:**
Choose decision that maximizes expected payoff.

---

### Example: New Product Launch

**Decision:**
Should we launch new product?
- **Launch:** Invest $2M
- **Don't Launch:** Invest $0 (status quo)

**Uncertainty:**
Market demand (High, Medium, Low)

**Payoffs:**
```
If Launch:
- High demand (30% probability): $10M profit
- Medium demand (50% probability): $3M profit
- Low demand (20% probability): -$1M loss

If Don't Launch:
- $0 (certain)
```

**Decision Tree:**
```
                     High (0.3) → $10M
                    /
         Launch → { Medium (0.5) → $3M
        /          \
       /            Low (0.2) → -$1M
Decision
       \
        Don't Launch → $0
```

**Analysis:**
```
Expected Value of Launch:
EV = 0.3×$10M + 0.5×$3M + 0.2×(-$1M)
   = $3M + $1.5M - $0.2M
   = $4.3M

Expected Value of Don't Launch:
EV = $0

Decision: Launch (EV = $4.3M > $0)
```

---

### Value of Information

**Should we pay for market research before deciding?**

**Perfect Information (Hypothetical):**
If research could perfectly predict demand:
- If High: Launch → $10M
- If Medium: Launch → $3M
- If Low: Don't Launch → $0

```
Expected Value with Perfect Information (EVwPI):
EVwPI = 0.3×$10M + 0.5×$3M + 0.2×$0 = $4.5M

Expected Value without Information:
EV = $4.3M (calculated above)

Value of Perfect Information:
EVPI = $4.5M - $4.3M = $0.2M

Interpretation: Worth paying up to $200k for perfect information
```

**Imperfect Information (Realistic):**
Market research is 80% accurate, costs $50k.

```
Use Bayes' Theorem to update probabilities
Calculate expected value of research
If EV gain > $50k cost, do research

(Calculation omitted for brevity, but approach is same)
```

---

### Multi-Attribute Decision Analysis

**When Multiple Criteria Matter:**

**Example: Supplier Selection**

**Criteria:**
- Cost
- Quality
- Delivery speed
- Sustainability

**Suppliers:**
```
Supplier   Cost   Quality   Delivery   Sustainability
A          9      7         6          5
B          7      9         8          8
C          6      6         9          7

(Scores: 1-10, higher = better)
```

**Weights:**
- Cost: 40%
- Quality: 30%
- Delivery: 20%
- Sustainability: 10%

**Weighted Score:**
```
Supplier A: 0.4×9 + 0.3×7 + 0.2×6 + 0.1×5 = 7.4
Supplier B: 0.4×7 + 0.3×9 + 0.2×8 + 0.1×8 = 7.7  ← Best
Supplier C: 0.4×6 + 0.3×6 + 0.2×9 + 0.1×7 = 6.7

Choose Supplier B
```

**Sensitivity Analysis:**
What if weights change?

```
If Cost weight increases to 60% (Quality drops to 20%):
Supplier A: 7.8 (now best)
Supplier B: 7.0

Decision is sensitive to weight on cost!
Need to confirm cost weight with stakeholders.
```

---

### Real-World Example: Pharmaceutical R&D Decision

**Problem:**
Drug development has multiple stages:
- Preclinical testing
- Phase I trials
- Phase II trials
- Phase III trials
- FDA approval
- Market launch

At each stage:
- Invest $$ to continue
- Probability of success
- If fail, project terminates

**Decision Tree (Simplified):**
```
Start → Preclinical ($10M, 60% success)
        ↓
        Phase I ($20M, 50% success)
        ↓
        Phase II ($50M, 40% success)
        ↓
        Phase III ($200M, 70% success)
        ↓
        FDA Approval (90% success)
        ↓
        Market ($5B NPV if successful)
```

**Expected Value Calculation (Backward Induction):**
```
At Market Launch (if reach):
EV = 0.9 × $5B = $4.5B

At Phase III:
EV = 0.7 × $4.5B - $200M = $2.95B

At Phase II:
EV = 0.4 × $2.95B - $50M = $1.13B

At Phase I:
EV = 0.5 × $1.13B - $20M = $545M

At Preclinical:
EV = 0.6 × $545M - $10M = $317M

Overall probability of success: 0.6 × 0.5 × 0.4 × 0.7 × 0.9 = 7.56%

Decision: Start project (EV = $317M > 0)
But: 92.4% chance of failure along the way!
```

**Strategic Considerations:**
- **Portfolio approach:** Fund multiple drugs (diversify)
- **Option value:** Can learn and terminate early if failure likely
- **Real options:** Value of waiting for more information

**Decision:**
Pharmaceutical companies use decision trees extensively:
- Prioritize R&D portfolio
- Go/no-go decisions at each stage
- Valuation for licensing deals

---

## 8. Markov Chains & Processes

### What It Is
Models for systems that transition between states over time. Future state depends only on current state (memoryless property).

### Markov Chain Basics

**Components:**
- **States:** Possible conditions of system
- **Transition probabilities:** P(move from state i to state j)
- **Time:** Discrete periods or continuous time

**Markov Property:**
```
P(X_{t+1} = j | X_t = i, X_{t-1}, X_{t-2}, ...) = P(X_{t+1} = j | X_t = i)

Future depends only on present, not history
```

---

### Example: Customer Loyalty

**Problem:**
Customers can be in three states:
- **Active:** Currently buying
- **Lapsed:** Haven't bought recently
- **Lost:** Churned permanently

**Transition Matrix (Monthly):**
```
           To:    Active   Lapsed   Lost
From: Active       0.80     0.15    0.05
      Lapsed       0.30     0.50    0.20
      Lost         0.00     0.00    1.00

Example: 80% of Active customers stay Active
         15% become Lapsed
         5% become Lost

Lost is absorbing state (once lost, stay lost)
```

**Analysis:**

**Question 1: If 1000 customers start Active, how many in each state after 1 month?**
```
Initial: [1000, 0, 0]

After 1 month:
Active: 1000 × 0.80 = 800
Lapsed: 1000 × 0.15 = 150
Lost:   1000 × 0.05 = 50

State: [800, 150, 50]
```

**Question 2: Long-run distribution (steady state)?**
```
Solve: π = πP, where π = [π_A, π_L, π_Lost]

With absorbing state (Lost), long-run:
All customers eventually Lost (π_Lost = 1)

Time to absorption:
Average time until Lost (starting from Active): ~20 months
```

**Question 3: Impact of retention program?**
```
If increase Active→Active from 0.80 to 0.85:
Average time to Lost: ~25 months (25% longer)

Value of retention program:
Extra 5 months × $50/month average revenue = $250 per customer
If program costs < $250/customer, profitable!
```

---

### Markov Decision Processes (MDP)

**Add Decision-Making:**

At each state, decision maker chooses action.
- Each action has transition probabilities
- Each transition has reward/cost

**Goal:** Find policy (action for each state) that maximizes expected long-run reward.

**Example: Inventory Management**

**States:** Inventory level (0, 1, 2, 3, ...)

**Actions:** Order quantity (0, 1, 2, ...)

**Transitions:**
- Depend on demand (random)
- Order arrives next period

**Rewards:**
- Sales revenue (if have inventory)
- Minus ordering cost
- Minus holding cost
- Minus stockout cost

**Solution:**
- Dynamic programming (value iteration, policy iteration)
- Finds optimal order policy: When to order, how much

---

### Real-World Example: Equipment Replacement

**Problem:**
A machine can be in states: New, Good, Fair, Poor.
- Each period, machine degrades (stochastic)
- Can replace machine (cost $K, get New machine)
- Or keep using (maintenance cost depends on state)
- Revenue depends on state (Poor machines produce less)

**States:** {New, Good, Fair, Poor}

**Actions:** {Keep, Replace}

**Transition Probabilities (if Keep):**
```
           To:    New   Good   Fair   Poor
From: New          0     0.9    0.1    0
      Good         0     0.6    0.3    0.1
      Fair         0     0      0.6    0.4
      Poor         0     0      0      1.0

(If Replace: Always transition to New)
```

**Costs/Revenues (per period):**
```
State    Revenue   Maintenance   Net
New      $100      $5            $95
Good     $100      $10           $90
Fair     $90       $20           $70
Poor     $70       $40           $30

Replace cost: $500
```

**MDP Formulation:**
```
Maximize: Expected long-run profit

Policy question: When to replace?
```

**Solution (via dynamic programming):**
```
Optimal policy:
- New: Keep
- Good: Keep
- Fair: Keep
- Poor: Replace

Expected long-run profit per period: $75

Alternative policy (Replace at Fair):
Expected profit: $73/period (worse)

Alternative policy (Never Replace):
Expected profit: $50/period (much worse, machine degrades to Poor and stays)
```

**Insights:**
- Worth keeping machine until Poor state
- Replacing too early wastes money
- Replacing too late loses production

**Extensions:**
- **Discounting:** Future profits worth less (discount factor β)
- **Finite horizon:** Limited planning period
- **Multi-machine:** Coordinate replacements

---

## 9. Optimization Under Uncertainty

### What It Is
Optimization when parameters are uncertain. Different from deterministic OR where everything is known.

### Types of Uncertainty

**1. Stochastic Programming**
- Parameters are random variables with known distributions
- Optimize expected outcome

**2. Robust Optimization**
- Parameters unknown, but in some uncertainty set
- Optimize worst-case outcome (or guarantee feasibility)

**3. Dynamic Programming**
- Optimize sequential decisions
- Learn information over time

---

### Two-Stage Stochastic Programming

**Framework:**
```
Stage 1: Make "here-and-now" decisions (before uncertainty resolved)
Stage 2: Uncertainty revealed
         Make "wait-and-see" recourse decisions

Objective: Minimize expected total cost (Stage 1 + expected Stage 2)
```

**Example: Production Planning Under Uncertain Demand**

**Problem:**
- Decide production quantity before knowing demand
- After demand realized, can use overtime (expensive) or have unsold inventory

**Formulation:**
```
Variables:
x = Production quantity (Stage 1 decision)
y(ω) = Overtime production (Stage 2, depends on scenario ω)

Objective:
Minimize: c×x + E[q×y(ω) + h×unsold(ω)]

Where:
c = Regular production cost
q = Overtime cost (q > c)
h = Holding cost for unsold inventory
E[·] = Expected value over demand scenarios

Constraints:
x ≥ 0
For each scenario ω:
  x + y(ω) ≥ Demand(ω)  (Meet demand)
  y(ω) ≥ 0
```

**Solution:**
Produce more than expected demand in Stage 1 (safety stock), but not too much.

**Example Numbers:**
```
Expected demand: 100 units
Regular cost: $10/unit
Overtime cost: $20/unit
Holding cost: $2/unit

Optimal production: 110 units

Why not 100? Overtime cost is high, worth producing extra
Why not 120? Holding cost adds up, too much waste
```

---

### Robust Optimization

**When Distributions Unknown:**

**Approach:**
Optimize for worst case within uncertainty set.

**Example: Portfolio Optimization**

**Mean-Variance (Markowitz):**
```
Maximize: Expected return
Subject to: Variance ≤ σ²

Requires: Estimated expected returns and covariances
Problem: Estimates are uncertain!
```

**Robust Approach:**
```
Assume: True expected returns are within ±ε of estimates

Maximize: Worst-case return (over uncertainty set)
Subject to: Portfolio constraints

Result: More conservative portfolio
         But guaranteed to perform well even if estimates wrong
```

**Trade-off:**
- Robust solution: Lower expected return, but less sensitive to errors
- Nominal solution: Higher expected return, but risky if estimates wrong

---

### Chance Constraints

**Ensure Constraints Hold with High Probability:**

**Example: Inventory Stocking**

**Deterministic:**
```
Stock ≥ Demand
```

**Stochastic:**
```
P(Stock ≥ Demand) ≥ 0.95

Ensure 95% service level
(Allow 5% stockout probability)
```

**Solution:**
```
If Demand ~ Normal(μ, σ):
Stock = μ + 1.65σ  (95th percentile)

This is equivalent to safety stock formula!
```

---

### Real-World Example: Electric Grid Capacity Planning

**Problem:**
- Electric utility must build generation capacity
- Future electricity demand is uncertain (depends on population, economy, weather)
- Building capacity takes 5-10 years, costs billions
- Too little capacity → Blackouts (very costly)
- Too much capacity → Wasted capital

**Two-Stage Stochastic Model:**

**Stage 1 (Today):**
Decide: How much capacity to build?
- Coal plants
- Natural gas plants
- Renewables (solar, wind)
- Nuclear

**Stage 2 (Future, Multiple Scenarios):**
Demand realized (depends on economic growth, weather)
Operate plants to meet demand:
- Dispatch plants (which to run)
- Purchase from market (if shortage)
- Curtail demand (if extreme shortage)

**Objective:**
```
Minimize: Capital cost + E[Operating cost + Shortage cost]

Where E[·] is over demand scenarios
```

**Scenarios:**
```
Economic growth:   Low (30%), Medium (50%), High (20%)
Weather extremes:  Normal (80%), Extreme heat/cold (20%)
Total: 3 × 2 = 6 scenarios (with probabilities)

For each scenario:
- Demand profile (by hour, season)
- Renewable availability (solar/wind vary)
```

**Solution:**
```
Optimal capacity mix:
- Base load: Coal/nuclear (40%)
- Intermediate: Natural gas (35%)
- Peak: Gas turbines (15%)
- Renewable: Solar/wind (10%)

Rationale:
- Base load for expected demand
- Flexible gas for uncertainty
- Renewables for sustainability (and declining costs)

Result:
- 98% of scenarios: No blackouts
- 2% extreme scenarios: Minor curtailment acceptable
- Lower expected cost than deterministic plan (which would over-build)
```

**Sensitivity:**
If shortage cost increases (blackouts worse):
- Build more capacity (reduce blackout risk)
- Shift more to flexible gas (handles uncertainty better)

**Real Impact:**
Utilities use stochastic programming for $100B+ investments. Better decisions = Billions saved + More reliable grid.

---

## 10. Real-World Applications & Case Studies

### Case Study 1: Netflix Content Delivery Optimization

**Challenge:**
- Stream videos to 200M+ subscribers globally
- 15% of global internet traffic
- Minimize buffering (quality)
- Minimize bandwidth cost (money)

**Problem:**
Where to cache (store) content?

**Network:**
```
Netflix servers → CDN (Content Delivery Network) → ISPs → Users

CDN has 1000s of cache servers globally
Each can store limited content (a few TB)
Which shows/movies to cache at each server?
```

**Optimization Model:**

**Decision Variables:**
```
x_{ijt} = 1 if content i stored at server j during period t, 0 otherwise
```

**Objective:**
```
Minimize: Bandwidth cost + Latency penalty

Bandwidth cost: Data transferred from origin to CDN
Latency penalty: User wait time if content not cached (must fetch from origin)
```

**Constraints:**
```
- Storage capacity at each server
- User demand must be met (fetch from cache or origin)
- Content popularity (changes over time, new releases)
```

**Complexity:**
- 10,000s of titles
- 1,000s of servers
- User demand varies by geography, time, day of week
- Content popularity changes (new releases spike)

**Solution Approach:**
1. **Demand forecasting:** Predict popularity by geography and time
2. **Optimization:** Solve (hourly or daily) for optimal caching
3. **Adaptability:** Update as new content released or demand shifts

**Techniques Used:**
- Mixed-integer programming (binary cache decisions)
- Stochastic optimization (demand uncertainty)
- Online algorithms (real-time updates)

**Results:**
- Reduced origin bandwidth by 40% (cache hit rate >90%)
- Improved streaming quality (lower buffering)
- Saved 100s of millions annually in bandwidth costs
- Better user experience (99%+ of streams start within seconds)

**Key Insight:**
OR enables Netflix to deliver better service at lower cost—competitive advantage in streaming wars.

---

### Case Study 2: Walmart's Logistics Network Optimization

**Background:**
- 5,000+ stores in US
- 150+ distribution centers
- 100,000+ trucks
- $500B+ annual sales
- "Always Low Prices" = Need lowest logistics costs

**Problem:**
Optimize entire logistics network:
1. Where to locate distribution centers?
2. Which stores does each DC serve?
3. How to route trucks?

**Model:**

**Part 1: DC Location (Facility Location Problem)**
```
Given:
- Potential DC locations (100+ options)
- Store locations and demands
- Fixed costs to open DCs
- Transportation costs

Decide:
- Which DCs to open?
- Which stores assigned to each DC?

Objective: Minimize total cost (fixed + transportation)

MIP formulation (covered in Section 3)
```

**Part 2: Truck Routing (VRP)**
```
Given:
- Stores to serve each day
- Truck capacity
- Driver regulations (hours)

Decide:
- Assign stores to trucks
- Route each truck

Objective: Minimize total distance/time

Solved daily (demand changes)
```

**Historical Context:**
**1980s: Manual planning**
```
- District managers decided DC locations (intuition)
- Truck routes planned by dispatchers (experience)
- Suboptimal but manageable
```

**1990s: OR adoption**
```
- Hired OR teams
- Built optimization models
- Invested in computing infrastructure
- Deployed across network

Results:
- Reduced DCs by 20% (consolidation)
- Increased efficiency of remaining DCs
- Reduced transportation costs 10-15%
- Savings: $500M-1B/year
```

**2000s-2010s: Continuous optimization**
```
- Real-time tracking (GPS on trucks)
- Dynamic routing (adjust for traffic, delays)
- Integrated inventory and transportation optimization
- Machine learning for demand forecasting

Further savings: 5-10% cost reduction
```

**Current (2020s): Omnichannel optimization**
```
Challenge: E-commerce growth
- Ship from stores (not just DCs)
- Last-mile delivery
- Same-day delivery

New OR problems:
- Where to hold inventory (store vs DC)?
- Which store ships online orders?
- Last-mile routing (Uber-like complexity)

Ongoing optimization critical to compete with Amazon
```

**Total Impact:**
OR saves Walmart billions annually. Enables "Always Low Prices" strategy—without OR, couldn't compete.

---

### Case Study 3: Uber's Dynamic Pricing & Dispatch

**Challenge:**
- Match millions of riders and drivers daily
- Real-time decisions (seconds)
- Balance supply and demand
- Maximize utilization, minimize wait times

**OR Problems:**

**1. Dynamic Pricing (Surge Pricing)**
```
Problem: More riders than drivers available (demand > supply)

Options:
A) Fixed prices → Long wait times, riders give up
B) Surge pricing → Higher prices attract more drivers, balance market

Model:
Price elasticity: How demand responds to price
Supply response: How drivers respond to higher earnings

Optimization:
Maximize: Total trips (riders served)
OR: Maximize revenue
Subject to: Wait time acceptable, supply-demand balance

Implementation:
- Real-time demand sensing
- Predict driver response
- Set surge multiplier (1.5x, 2x, etc.)
- Update every few minutes
```

**2. Driver Dispatch (Matching)**
```
Problem: Which driver to assign to which rider?

Naïve: Nearest driver → Not optimal!

Why? Consider future demand:
- Send driver A to rider X (5 min away)
- Driver B is closer to airport (high demand)
- Better: Send B to X, keep A near airport

Model:
State: Driver locations, rider requests, demand predictions
Action: Assign driver to rider (or tell driver to reposition)
Objective: Minimize total system wait time (not just current rider)

Approach:
- Markov Decision Process (MDP)
- Approximate dynamic programming
- Real-time heuristics (must decide in <1 second)
```

**3. Driver Repositioning**
```
Problem: Drivers cluster in one area (say, after sports event)
Next demand spike will be elsewhere (say, bars closing)

Proactive repositioning:
- Predict future demand hotspots
- Incentivize drivers to move (show "high demand area")
- Balance demand and supply spatially

Model:
- Demand forecasting by zone and time
- Queuing theory (expected wait times)
- Optimization: Where to position drivers
```

**Solution Approach:**

**Hierarchical Optimization:**
```
Every minute:
1. Forecast demand (next 15-30 minutes)
2. Optimize prices (surge multipliers by zone)
3. Match available drivers to current riders
4. Suggest repositioning to idle drivers

Solve 1000s of times per second globally
```

**Techniques:**
- **Machine Learning:** Demand forecasting, price elasticity
- **Optimization:** Matching algorithms (network flow), dynamic programming
- **Simulation:** Test new policies before deploying

**Results:**
- Wait times: Avg <5 minutes (vs. 15-20 for taxis)
- Utilization: Drivers have rider 50-60% of time (vs. 30-40% for taxis)
- Coverage: Serve areas without taxi stands
- Growth: Dominant market share in ride-sharing

**Controversies:**
- Surge pricing criticized (price gouging?)
- But economically sound: Balances market, attracts supply
- Alternative: Wait times spike to 30-60 minutes (worse experience)

**Key Insight:**
Uber is fundamentally an OR company. The app is interface; the value is optimization.

---

### Case Study 4: Amazon Fulfillment Center Design

**Challenge:**
Design new fulfillment center (1M+ sq ft facility).
- Where to locate? (Covered in Section 2: Supply Chain)
- How to layout? (Warehouse design)
- What technology? (Automation level)

**OR Problems:**

**1. Layout Optimization**
```
Given:
- Building dimensions
- Product catalog (size, velocity)
- Order patterns (which items ordered together)

Decide:
- Where to place each product category
- Where to place picking stations
- Where to place packing/shipping

Objective: Minimize average pick time per order

Model:
- Quadratic assignment problem (QAP)
- Minimize Σ flow_ij × distance_ij

Where:
flow_ij = Frequency items i and j ordered together
distance_ij = Distance between locations
```

**2. Capacity Planning**
```
Forecast: Daily order volume by season
Peak (Q4 holidays): 3-5x baseline

Decide:
- Picking stations (permanent)
- Packing stations (permanent + temporary)
- Conveyor capacity
- Number of robots (if using Amazon Robotics)

Model:
- Queuing theory (M/M/c queues at each station)
- Discrete-event simulation (complex interactions)

Objective: Meet service level (ship 99% orders same day) at minimum cost
```

**3. Technology Investment**
```
Options:
A) Manual picking (low capex, high labor)
B) Goods-to-person robots (high capex, low labor)
C) Hybrid

Analysis:
- Build financial model (NPV over 10 years)
- Consider labor costs (rising), automation costs (falling)
- Factor in flexibility (can robots handle variable demand?)

Decision: Hybrid approach (robots for fast-movers, manual for long-tail)
```

**Solution Process:**

**Phase 1: Simulation**
```
Build discrete-event simulation of entire FC
- Receiving, put-away, storage, picking, packing, shipping
- Model each process with actual distributions (not averages)
- Run 100s of scenarios (demand patterns, staffing levels, layouts)

Output: Bottlenecks, utilization, throughput
```

**Phase 2: Optimization**
```
Use simulation to evaluate different designs
Optimize:
- Layout (via QAP or heuristics)
- Staffing (via queuing + optimization)
- Technology mix (via financial analysis)

Iterate until convergence
```

**Phase 3: Validation**
```
Before building $100M+ facility:
- Prototype in existing FC
- Test new technology
- Validate simulation predictions

Adjust design based on learnings
```

**Results:**
- Throughput: 150,000 units/day (peak)
- Labor productivity: 3x vs. non-optimized FC
- Cost per unit: 30% lower than industry average
- Accuracy: 99.9%+ (critical for customer satisfaction)

**Ongoing Optimization:**
- Slotting updates (place fast-movers in best locations)
- Dynamic labor allocation (shift workers to bottlenecks)
- Continuous improvement (kaizen)

**Key Insight:**
OR not just for operations—critical in design phase. Get design right → Years of cost savings.

---

## Key Takeaways for Business Applications

### 1. OR Drives Real Value
- Not academic exercises—billions in savings for companies
- Competitive advantage: Walmart, Amazon, UPS, airlines

### 2. Right Tool for Right Problem
```
Deterministic, linear → LP (fast, scalable)
Integer decisions → MIP (harder, but essential)
Routing/networks → Network optimization (very efficient)
Queues/waiting → Queuing theory (analytical insights)
Complex systems → Simulation (flexibility)
Uncertainty → Stochastic programming, robust optimization
Sequential decisions → Dynamic programming, MDPs
```

### 3. Models Are Approximations
- "All models are wrong, but some are useful"
- Start simple, add complexity only if needed
- Validate with real data
- Iterate and improve

### 4. Implementation Matters
- Optimal solution on paper ≠ success
- Need buy-in from stakeholders
- Training (people must use the system)
- Integration with IT systems
- Change management

### 5. Data is Foundation
- Garbage in, garbage out
- Invest in data quality
- Historical data for validation
- Real-time data for operations

### 6. OR + Technology
- OR provides brain, technology provides muscle
- Cloud computing: Solve bigger problems
- AI/ML: Better inputs (forecasts, predictions)
- IoT: Real-time data for dynamic optimization

### 7. Continuous Optimization
- One-time optimization → Savings
- Continuous optimization → Sustained competitive advantage
- Build OR capability in organization

---

## Practice Exercises

### Exercise 1: Product Mix LP
A company makes products A and B.
- A: $50 profit, 2 hr labor, 3 hr machine
- B: $40 profit, 3 hr labor, 1 hr machine
- Available: 120 hr labor, 90 hr machine

Formulate and solve graphically. What's optimal production and profit?

### Exercise 2: Capital Budgeting IP
5 projects with NPV and cost:
| Project | NPV ($M) | Cost ($M) |
|---------|----------|-----------|
| 1 | 20 | 30 |
| 2 | 15 | 20 |
| 3 | 12 | 15 |
| 4 | 10 | 12 |
| 5 | 8 | 10 |

Budget: $50M. Projects 1 and 2 are mutually exclusive. Formulate IP.

### Exercise 3: Queuing
Bank teller: λ = 30 customers/hr, μ = 40 customers/hr. Calculate average wait time and number waiting.

### Exercise 4: Decision Tree
Investment decision:
- Invest $100k
  - Success (60%): $300k
  - Failure (40%): $0
- Don't invest: $0

Calculate expected value. Would you invest?

### Exercise 5: Real-World Application
Pick a company and identify:
1. An OR problem they face
2. Which OR technique would help
3. Estimate potential impact ($, %, competitive advantage)

---

## Recommended Resources

**Books:**
- "Introduction to Operations Research" - Hillier & Lieberman (comprehensive textbook)
- "Operations Research: Applications and Algorithms" - Wayne Winston (applied focus)
- "Model Building in Mathematical Programming" - H.P. Williams (formulation techniques)

**Software:**
- **Excel Solver:** Basic LP/MIP (free, good for learning)
- **Python:** PuLP, SciPy, OR-Tools (free, powerful)
- **Commercial:** Gurobi, CPLEX (industry-standard, free academic licenses)
- **Simulation:** Arena, Simio, AnyLogic, SimPy

**Online Courses:**
- MIT OpenCourseWare: Operations Research
- Coursera: Optimization specializations (discrete, stochastic)
- edX: Supply Chain Analytics (OR applications)

**Organizations:**
- INFORMS (Institute for Operations Research and the Management Sciences)
- Analytics magazine, OR/MS Today

---

## Final Thoughts

Operations Research is the **science of better decision-making**. It combines:
- **Mathematics:** Rigorous models
- **Statistics:** Handle uncertainty
- **Computer Science:** Solve large problems
- **Economics:** Understand incentives
- **Domain Expertise:** Apply to real problems

**The OR Mindset:**
1. **Structure the problem** (What are we optimizing? What are constraints?)
2. **Model mathematically** (LP, IP, network, simulation, etc.)
3. **Solve computationally** (Algorithms, software)
4. **Validate and refine** (Does it match reality?)
5. **Implement and monitor** (Get value from solution)
6. **Iterate** (Continuous improvement)

**For Your DBA/Consulting Career:**
OR is essential for:
- **Strategy consulting:** Market entry, capacity planning, M&A analysis
- **Operations consulting:** Supply chain, manufacturing, service operations
- **Digital transformation:** Optimization is how you extract value from data
- **Leadership:** Quantitative decision-making skills

Master OR, and you'll bring immediate, measurable value to any organization. You'll speak the language of optimization, data, and impact—exactly what companies need.

Good luck optimizing! 📊🎯

