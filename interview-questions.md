# HFT Interview Questions

A curated set of questions asked at top HFT firms (Jane Street, Citadel Securities, Virtu, IMC, Optiver, Jump Trading, Two Sigma, DE Shaw, Susquehanna).

---

## Table of Contents
1. [Brain Teasers & Mental Math](#1-brain-teasers--mental-math)
2. [Probability & Statistics](#2-probability--statistics)
3. [Market Microstructure](#3-market-microstructure)
4. [Trading Strategies & Concepts](#4-trading-strategies--concepts)
5. [C++ & Systems Programming](#5-c--systems-programming)
6. [Algorithms & Data Structures](#6-algorithms--data-structures)
7. [Low-Latency & Networking](#7-low-latency--networking)
8. [Risk Management](#8-risk-management)
9. [Options & Derivatives Pricing](#9-options--derivatives-pricing)
10. [System Design](#10-system-design)
11. [Behavioral & Situational](#11-behavioral--situational)

---

## 1. Brain Teasers & Mental Math

> These appear in nearly every HFT first-round. Speed and accuracy matter.

- **100 doors**: All 100 doors are closed. Person 1 opens all. Person 2 closes every 2nd. Person 3 toggles every 3rd. After 100 people, which doors are open? *(Answer: perfect squares)*
- **Two egg problem**: You have a 100-floor building and 2 eggs. Minimize worst-case trials to find the highest safe floor.
- **Coin flipping**: A fair coin is flipped until you get 2 heads in a row. What is the expected number of flips?
- **Ant on a rubber band**: An ant walks 1 cm/s on a 1 m elastic band. The band stretches 1 m/s. Does the ant ever reach the end?
- **Cards**: You have a shuffled deck of 52 cards. What is the expected number of cards you must turn over before seeing the first ace?
- **Martingale**: You start with $1 and double your bet on each loss (Martingale strategy). With infinite bankroll, is this profitable? What about finite bankroll?
- **Dice game**: Roll a fair die. You can stop any time and collect $n where n is the last rolled value. What is the optimal strategy and expected value?
- **Monty Hall variant**: There are 1000 doors, 1 car, 999 goats. You pick one, host opens 998 goat doors. Should you switch? What's the probability?
- **Expected value of max**: Roll 2 fair dice. What is the expected value of the maximum?
- **Counterfeit coin**: You have 12 coins, 1 may be counterfeit (heavier or lighter). Find it in 3 weighings using a balance scale.
- **Birthday paradox**: How many people do you need in a room to have >50% chance two share a birthday? How does this apply to hash collisions?
- **Envelope paradox**: Two envelopes, one has double the other. You open one ($100). Should you switch? Why is this paradoxical?

---

## 2. Probability & Statistics

- **Conditional probability**: You test positive for a disease with 1% prevalence. The test has 99% sensitivity and 99% specificity. What is the probability you have the disease?
- **Gambler's ruin**: Player A has $n, Player B has $m. They flip fair coins, $1 per flip. What's the probability A goes bankrupt first?
- **Stopping rules**: You observe a sequence of iid uniform[0,1] variables. You want to stop on the largest. What is the optimal strategy? *(Optimal stopping / Secretary problem)*
- **Correlation trap**: X and Y are uncorrelated. Does that mean they are independent? Give a counterexample.
- **Variance of sum**: If X and Y have variance σ² each, what is the variance of X + Y? Of X - Y? What if they have correlation ρ?
- **Geometric Brownian Motion**: Derive E[S_t] and Var[S_t] for dS = μS dt + σS dW.
- **Maximum likelihood**: Given n iid exponential observations, derive the MLE for λ.
- **Poisson process**: On average 10 orders arrive per second. What is the probability of 0 orders in the next 0.5 seconds?
- **Central Limit Theorem**: Explain CLT and its limitations. When does it break down for financial data?
- **Hypothesis testing**: Explain Type I and Type II errors. How do you control them in a trading signal?
- **Autocorrelation**: If tick-by-tick returns are negatively autocorrelated, what does that imply about market microstructure?
- **Regime detection**: How would you statistically detect a structural break in a time series?
- **Kalman filter**: Derive the prediction and update steps. How would you use it to estimate true price from noisy mid-quotes?
- **Hawkes process**: Explain a Hawkes process and why it is useful for modeling order book activity.
- **Fat tails**: Why are financial returns fat-tailed? How does this invalidate VaR computed under normality?

---

## 3. Market Microstructure

- **Bid-ask spread decomposition**: Break down the bid-ask spread into its components (order processing cost, inventory cost, adverse selection cost).
- **Order book priority**: How does price-time priority work? How does pro-rata allocation differ?
- **Adverse selection**: Explain adverse selection in market making. How do you measure it using PIN (Probability of Informed Trading)?
- **VWAP vs TWAP**: Explain the difference. When would you use each for execution?
- **Market impact**: How do you model permanent vs temporary market impact? What is the Almgren-Chriss model?
- **Tick data analysis**: How do you identify whether a trade is buyer- or seller-initiated from raw trade data? *(Lee-Ready algorithm)*
- **Price discovery**: Which leads in price discovery — futures or spot? How do you measure it?
- **Latency arbitrage**: Explain how latency arbitrage works. Is it "legal"? How do exchanges counter it?
- **Queue priority**: If you are 1000 orders deep in a limit order queue at price $100, and a trade of 5000 contracts clears, how many are you likely to get filled? How does this depend on the allocation mechanism?
- **Order book imbalance**: Define order book imbalance. How is it used as a predictive signal?
- **Dark pools**: Why do institutional investors prefer dark pools? What are the risks?
- **Internalization**: When a broker internalizes an order, what happens? Why is PFOF controversial?
- **Circuit breakers**: How do limit-up/limit-down (LULD) rules work in the US equity market?
- **Market maker obligations**: What obligations do designated market makers (DMMs) have on NYSE?
- **Co-location**: Why do HFT firms co-locate servers at exchanges? What is the typical latency advantage?
- **Flash crash**: Explain the May 6, 2010 flash crash. What microstructure conditions led to it?

---

## 4. Trading Strategies & Concepts

- **Pairs trading**: Walk through end-to-end implementation of a pairs trading strategy. How do you test for cointegration? How do you set entry/exit thresholds?
- **Market making P&L**: A market maker quotes $100.00 / $100.02. How does it make money? What are the risks?
- **Avellaneda-Stoikov**: Describe the AS model. What are the key parameters? How does inventory affect quotes?
- **Stat arb vs latency arb**: Distinguish between the two. Which requires more capital? Which is more sensitive to latency?
- **Alpha decay**: What is alpha decay? Why does it happen faster in HFT than in daily trading?
- **Strategy evaluation**: How do you evaluate whether a backtest is overfit? What tests do you use?
- **Sharpe ratio**: A strategy returns 15% per year with 10% volatility. What is its annualized Sharpe? Is that good for HFT?
- **Kelly criterion**: Derive the Kelly fraction for a binary bet. How does it apply to position sizing?
- **Optimal execution**: You need to buy 1,000,000 shares of a stock over 1 hour. What algorithm do you use and why? What parameters drive the decision?
- **Information ratio**: How is IR different from Sharpe ratio? Why do quants prefer IR?
- **Turn of the month**: Why do equities often drift upward at the end/start of a month? Is this an exploitable HFT edge?
- **Overfitting**: How many parameters is too many for a trading model? What statistical tests help detect overfitting?
- **Transaction costs**: A strategy makes 1 bps per trade but trades 500 times per day. What is the annual transaction cost as a fraction of AUM at 1 bps commission per side?
- **Mean reversion vs momentum**: When does mean reversion dominate? When does momentum dominate? What drives the regime?

---

## 5. C++ & Systems Programming

- **Memory model**: Explain acquire-release semantics. What is the difference between `std::memory_order_acquire` and `std::memory_order_seq_cst`?
- **False sharing**: What is false sharing? How do you detect and fix it?
- **Lock-free queue**: Implement a single-producer single-consumer (SPSC) lock-free ring buffer.
- **Volatile vs atomic**: What is the difference between `volatile` and `std::atomic`? When would you use each?
- **Cache hierarchy**: Describe L1/L2/L3 cache sizes and latencies on a modern Intel server. How does this affect data structure design?
- **Move semantics**: Explain move semantics and perfect forwarding. Write a move constructor for an order class.
- **Template metaprogramming**: Implement a compile-time Fibonacci. What is `constexpr` vs `consteval`?
- **RAII**: Explain RAII. Write a scoped lock guard that also supports early unlock.
- **Heap vs stack**: When would you avoid heap allocation in a hot path? What are the alternatives?
- **Inlining**: When does `inline` not work? What is link-time optimization (LTO)?
- **Branch prediction**: Explain how branch predictor works. How does `[[likely]]` / `[[unlikely]]` help? Give an example from an order book.
- **SIMD**: Write a function using AVX2 intrinsics to compute dot product of two float arrays.
- **Custom allocator**: Design a slab/pool allocator for fixed-size order objects. What are the trade-offs vs `malloc`?
- **std::variant vs virtual dispatch**: Compare performance. When would you prefer `std::variant` with `std::visit` over virtual functions in a low-latency context?
- **Copy-on-write**: Explain COW and where it is harmful in multi-threaded C++ (e.g., `std::string` pre-C++11).
- **Memory barrier**: What does `std::atomic_thread_fence(std::memory_order_seq_cst)` do at the hardware level?
- **Coroutines**: Explain C++20 coroutines. How would you use them in a non-blocking order submission pipeline?

---

## 6. Algorithms & Data Structures

- **Order book implementation**: Design an order book supporting: insert order, cancel order, modify order, get best bid/ask, get level-2 snapshot. What data structures would you use for O(1) operations?
- **Priority queue**: What is the time complexity of heapify, push, and pop? When would a skip list outperform a heap for an order book?
- **Hash map**: Explain open addressing vs chaining. Why might `robin_hood::unordered_map` outperform `std::unordered_map` in HFT?
- **Circular buffer**: Implement a fixed-size circular buffer without dynamic memory allocation. How do you distinguish full from empty?
- **Sorting**: Compare cache performance of quicksort vs mergesort. When is radix sort faster?
- **Binary search**: What is the branch misprediction cost in binary search? How does a branchless binary search work?
- **Trie**: How would you use a trie to store and look up ticker symbols? What is its memory overhead?
- **Segment tree**: Design a segment tree to answer "sum of all orders at price levels between P1 and P2" in O(log n).
- **Bloom filter**: Explain bloom filter. How would you use it in duplicate order detection?
- **Graph algorithms**: Explain Dijkstra's algorithm. When would you use it in smart order routing?
- **String hashing**: Implement FNV-1a hash for a symbol string. Why does it outperform `std::hash<std::string>` in some cases?
- **LRU cache**: Implement an O(1) LRU cache using a doubly-linked list + hash map.
- **Bit manipulation**: Given an integer n, write a function returning the number of set bits. Write a branchless version.
- **Order matching**: Implement a matching engine for a price-time priority order book. Handle partial fills and market orders.

---

## 7. Low-Latency & Networking

- **Kernel bypass**: Explain kernel bypass networking. How does DPDK work at a high level? What does it trade off?
- **TCP vs UDP**: Why do some HFT systems use UDP multicast for market data? What are the risks?
- **Nagle's algorithm**: What is Nagle's algorithm? Why must it be disabled for trading? How?
- **Latency budget**: You have a latency budget of 10 µs from market data receipt to order sent. Walk through the latency components.
- **Busy-polling**: What is busy-polling? How does it reduce latency vs interrupt-driven I/O? What is the cost?
- **NIC hardware timestamping**: How does hardware timestamping work? Why is it more accurate than software timestamping?
- **RDMA**: Explain RDMA. How does it reduce latency compared to TCP sockets?
- **CPU pinning**: How do you pin a thread to a CPU core in Linux? What kernel parameters isolate a core?
- **NUMA**: Explain NUMA topology. How would you ensure a trading thread's memory is allocated on the local NUMA node?
- **Huge pages**: Why do huge pages reduce TLB misses? How do you configure them on Linux?
- **Microwave networks**: Citadel Securities and Jump Trading use microwave towers for Chicago-NJ links. Why is microwave faster than fiber for this route?
- **PTP synchronization**: Explain IEEE 1588 PTP. Why is hardware timestamping essential for time sync at nanosecond precision?
- **Memory-mapped files**: How does mmap work for IPC between processes? How does it compare to shared memory (POSIX shm)?
- **Ring buffer IPC**: You need two processes to share trade events at 10M messages/sec. Design the IPC mechanism. *(LMAX Disruptor pattern)*
- **Packet capture**: How do you capture and replay live market data at line rate? What tools and NICs support this?

---

## 8. Risk Management

- **Kill switch design**: Design a kill switch that can halt all orders in < 1 µs. What data does it track? How is it triggered?
- **Value at Risk**: Explain parametric VaR. What are its weaknesses for HFT positions?
- **Drawdown**: A strategy has a 30% max drawdown over 5 years. How do you determine if this is statistically unusual?
- **Position limits**: How do you enforce hard position limits in a lock-free, multithreaded order management system?
- **Greeks hedging**: You are delta-neutral but have large gamma. A 2% gap open occurs. Explain your P&L impact and hedging response.
- **Correlation breakdown**: Two assets you are arbing suddenly become uncorrelated. How do you detect this in real-time and what do you do?
- **Order-to-trade ratio**: Your system submits 50,000 orders per second but executes only 100 trades. MiFID II limits your OTR. Redesign the system to comply.
- **Real-time P&L**: How do you compute intraday P&L for a strategy that holds positions across thousands of symbols? What data is required?
- **Rogue algo**: On May 6, 2010, a single algorithm sold $4.1B in E-Mini futures in 20 minutes. What pre-trade controls would have prevented this?
- **Margin call**: Your prime broker issues a margin call at 9:45 AM. What is your response procedure? What systems are involved?

---

## 9. Options & Derivatives Pricing

- **Black-Scholes**: Derive the Black-Scholes formula from the heat equation. What are its assumptions?
- **Delta hedging**: Explain dynamic delta hedging. Why does hedging continuously incur no cost in theory but costs in practice?
- **Implied volatility**: What is the volatility smile and skew? Why does it exist? What does it imply about the risk-neutral distribution?
- **Greeks**: Define all first-order Greeks (delta, gamma, vega, theta, rho). Which dominates for a short-dated at-the-money option?
- **Gamma scalping**: Explain gamma scalping. Under what market conditions is it profitable?
- **Put-call parity**: Derive put-call parity. If it is violated, how would you arbitrage it?
- **American vs European**: Why does early exercise of an American call on a non-dividend-paying stock never make sense?
- **Vol surface**: How is a volatility surface constructed from market quotes? What interpolation schemes are common?
- **Skew trade**: Explain a 25-delta risk reversal. What view on vol skew does it express?
- **Vega hedging**: You have large vega exposure. How do you hedge it? What instruments do you use?
- **Monte Carlo**: Implement a Monte Carlo pricer for a European call with importance sampling for variance reduction.
- **Heston model**: What does the Heston model add over Black-Scholes? How do you calibrate it?

---

## 10. System Design

- **Design an order book**: Design a high-performance order book for a single equity supporting 1M orders/sec with sub-microsecond latency. Cover data structures, memory layout, and concurrency.
- **Design a matching engine**: Design a matching engine for a crypto exchange supporting spot and perpetuals. Cover order types, priority, partial fills, fee calculation.
- **Design a market data feed handler**: Design a feed handler that consumes ITCH 5.0 from NASDAQ and maintains an in-memory order book for 500 symbols. Cover gap detection and recovery.
- **Design a risk system**: Design a pre-trade risk check system that validates each order in < 500 ns. What checks do you include? How do you avoid locks?
- **Design a backtesting engine**: Design a tick-level event-driven backtesting engine in C++. How do you model fill simulation realistically?
- **Design a smart order router**: Design a SOR that routes orders to 5 venues to minimize market impact and fees. How do you handle partial fills and venue failures?
- **Design a position tracker**: Design a real-time position and P&L tracker supporting 10,000 symbols and 1M executions/sec.
- **Design a monitoring system**: Design an alerting system for a live trading strategy. What metrics do you track? How do you detect anomalies?
- **Message bus design**: Design a low-latency pub/sub message bus for intra-process communication between strategy, risk, and order management components.
- **Crypto arb system**: Design a cross-exchange arbitrage system for BTC/USD across 5 exchanges. Consider API rate limits, latency variation, and inventory management.

---

## 11. Behavioral & Situational

- **Trade gone wrong**: "Walk me through a time you made a mistake under pressure. What did you do?"
- **On-call scenario**: It is 2 AM. Your trading system is generating excessive losses. What is your response?
- **Ethical dilemma**: You discover your strategy inadvertently front-runs client orders. What do you do?
- **Disagreement**: "Tell me about a time you disagreed with a technical decision. How did you handle it?"
- **Learning fast**: "You joined a team using kdb+. You have 2 weeks before go-live. How do you get up to speed?"
- **Market volatility**: "March 2020 — markets crash 30% in weeks. How should a market-making firm respond?"
- **Flash crash**: "Your strategy contributed to a mini flash crash. Walk me through your post-mortem process."
- **Collaboration**: "Describe how you would work with a quant researcher to take their Python prototype to production C++."
- **Priorities**: "You have 3 critical bugs and a backlog of 20 features. How do you prioritize?"
- **Staying current**: "How do you keep up with developments in market microstructure and HFT technology?"

---

## Firm-Specific Focus Areas

| Firm | Primary Focus | Language/Tech |
|------|--------------|---------------|
| Jane Street | Functional programming, OCaml, options MM | OCaml, Python |
| Citadel Securities | Equities MM, stat arb, ML | C++, Python, kdb+ |
| Virtu Financial | Latency, systematic MM, crypto | C++, FPGA |
| IMC Trading | Options, ETF arbitrage, derivatives | C++, kdb+ |
| Optiver | Options MM, vol trading | C++, Python |
| Jump Trading | Crypto, futures arb, FPGA | C++, Rust, FPGA |
| Two Sigma | Data science, ML, stat arb | Python, Scala, kdb+ |
| DE Shaw | Systematic, multi-strategy | C++, Python |
| Susquehanna (SIG) | Options, poker/game theory | C++, Python |
| Wintermute | Crypto, CEX-DEX arb | C++, Rust |

---

## Quick Reference: Common Quantitative Answers

| Question | Answer |
|---------|--------|
| Expected # of flips for HH | 6 |
| Expected # to see first ace in 52 cards | 10.6 |
| Optimal secretary problem threshold | Stop after 1/e ≈ 37% of candidates |
| Perfect square doors in 100-door problem | 10 (1,4,9,16,25,36,49,64,81,100) |
| Kelly fraction for 60% win, even odds | 2×0.6 − 1 = 0.20 (20%) |
| Variance of X+Y (independent) | σ_X² + σ_Y² |
| Annualized Sharpe of 1.5%/day, 1% daily vol | 1.5/1.0 × √252 ≈ 23.8 (daily), unrealistic — check the math |
| E[max(X,Y)] for X,Y ~ Uniform[0,1] | 2/3 |
| E[min(X,Y)] for X,Y ~ Uniform[0,1] | 1/3 |
| Birthday paradox threshold | 23 people for >50% |

---

## Preparation Tips

1. **Practice mental math** — HFT interviews often start with rapid arithmetic. Practice multiplication, percentages, and probability without a calculator.
2. **Know your C++ deeply** — Be ready to write lock-free code, explain memory ordering, and discuss compiler optimizations.
3. **Understand market structure** — Read NASDAQ ITCH documentation, understand how an exchange matching engine works.
4. **Mock interviews** — Solve problems on Glassdoor, LeetCode Hard, and quant-specific sites (Brainstellar, XOR Problems).
5. **Think aloud** — Interviewers value structured thinking over just the right answer.
6. **Read "Advances in Financial ML"** by Lopez de Prado — referenced at many firms.
7. **Know the Greeks cold** — Options interviews can go very deep, very fast.
8. **Review your projects** — Be ready to explain every design choice in your portfolio.
