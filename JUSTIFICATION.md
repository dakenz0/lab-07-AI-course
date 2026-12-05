# JUSTIFICATION — which route, and why

For a manager who pays 300 tenge per delivery and can cheaply simulate shop days, I would choose Q-learning if the demand table is unavailable. For a manager who already has a reliable table, I would use value iteration.

## 1. What was held identical

Every policy starts with 5 units on the shelf. Its score is the exact expected sum of daily profit in tenge, with future days discounted by 0.95. The shop keeps trading. The delivery fee is paid once on a day with a positive order. It is the only shop setting I changed. In each shop the sweep and Q-learning used the same 10 seeds, from 0 to 9. Value iteration is deterministic and ran once per comparison.

With Codex, I filled in the Bellman backup, the choice of a legal order and the Q update. The course supplied the shop, the drivers, the tests and the scorer. Each stock row in a finished policy table puts all its probability on one order. Reading that order from every row gives the order vector in my plan. The scorer evaluates each finished table in the same way.

Both notebook checks passed. The backup check tests zero and constant future values, then compares a less regular set of values with a direct sum over daily demand. The Q-learning check tests greedy and random choices, their mix, and an update where only the chosen entry should change. These checks cover the steps of the algorithms. The seed runs show how well the finished rules perform.

## 2. Why each route behaves as it does

**The shelf-target sweep** tries each target in the simulator. It picks the target with the best mean discounted profit over its short runs. The candidates face the same demand draws within each seed. With free delivery, filling to 4 was the optimal rule and every seed picked it. With the 300-tenge fee, the optimum waits until stock is 1 or lower, then fills to 6. A single shelf target cannot express both decisions. More days can help the sweep choose within its family of rules.

**Value iteration** adds today's expected profit to the discounted value of tomorrow's possible stock levels. It does this for every legal order and keeps the best choice at each stock level. With a fixed model and a discount below one, the effect of an error in future values gets smaller with each full update. This method found the waiting rule because it could compare paying the fee today with keeping the option to order tomorrow. Its answer depends on the demand and reward tables being right.

**Q-learning** sees one day at a time. It moves the value of the order it tried towards today's profit plus the discounted value of the best legal order tomorrow. It sometimes tries another legal order, so it can learn that waiting pays. The step size falls as the same stock and order are seen again. Rare choices can still have poor estimates. When a training episode reaches its calendar limit, the update still uses the next stock because the business continues. A shop that closed for good would have zero future profit.

## 3. What was measured

The main comparison used 30 episodes of 100 days for each of 11 sweep targets. Q-learning used 100,000 days per seed. Its initial step size was 0.5, its visit half-life was 50, and its chance of a random legal order was 0.2. The notebook prints these settings under the free-delivery comparison. The fixed-fee comparison uses them again.

The table shows the two shops. The random routes each have 10 runs. Using the same seed list stops us from picking easier seeds for one route. SD is the sample standard deviation across seeds. Each finished policy has an exact score. The spread comes from which policy was found. Regret is the optimum for that shop minus the score. It shows the money lost to the choice of policy, even if all policies lose money. All values and differences are rounded after calculation.

| Fee | Route | Days per run | Backups per run | Mean score (SD) | Lowest to highest score | Mean regret |
|---:|---|---:|---:|---:|---|---:|
| 0 | Sweep | 33,000 | 0 | 8,460.2 (0.0) | 8,460.2 to 8,460.2 | 0.0 |
| 0 | Value iteration | 0 | 25,476 | 8,460.2 | one model result | 0.0 |
| 0 | Q-learning | 100,000 | 100,000 | 8,421.0 (41.5) | 8,341.5 to 8,460.2 | 39.2 |
| 300 | Sweep | 33,000 | 0 | 3,393.2 (0.0) | 3,393.2 to 3,393.2 | 1,896.2 |
| 300 | Value iteration | 0 | 24,618 | 5,289.4 | one model result | 0.0 |
| 300 | Q-learning | 100,000 | 100,000 | 5,255.0 (51.1) | 5,126.0 to 5,289.4 | 34.4 |

I chose the fee from the exact fee scan. At 200 tenge the best possible shelf target already lost 983.3 tenge. At 300 the loss grew to 1,896.2, and the best time to order moved from stock 2 or lower to stock 1 or lower. The scan used the model and zero sampled days. This let me pick a shop where the form of the rule makes a clear difference.

**Equal days.** The supplied budget table requests 1,000 and 3,000 days in its first rows. In both rows the sweep actually uses 2,200, because it needs complete episodes at each target. A hard limit of 1,000 days cannot buy that sweep. I ran Q-learning again at each actual sweep count, at fee 300 with the same 10 seeds. The gain below is the reduction in regret from using Q-learning, paired by seed. The two methods can visit different stock levels even with the same seed number.

| Days for each route per seed | Q regret, mean / worst | Sweep regret, mean / worst | Mean gain for Q (SD) |
|---:|---:|---:|---:|
| 2,200 | 475.6 / 1,121.1 | 1,973.0 / 2,434.2 | 1,497.4 (378.3) |
| 9,900 | 102.3 / 201.4 | 1,919.3 / 2,126.4 | 1,816.9 (99.1) |
| 29,700 | 99.7 / 235.7 | 1,896.2 / 1,896.2 | 1,796.6 (75.1) |
| 99,000 | 42.8 / 163.5 | 1,896.2 / 1,896.2 | 1,853.4 (65.6) |

## 4. The choice, and what would reverse it

Suppose the manager has the 300-tenge fee, a trusted simulator and time for 9,900 simulated days. A simulated order takes computer time. A real order ties up stock and can leave a customer without goods. I would train Q-learning in the simulator. At this exact budget it gained 1,816.9 tenge on average over the sweep. Even its worst run lost only 201.4 tenge against the optimum. The best possible single shelf target loses 1,896.2 in this shop. The manager gives up the sweep's simple rule and has to keep an order table.

If the manager has a checked transition and reward table, I would switch to value iteration. It recovers the Q learner's mean shortfall of 102.3 tenge at that budget. In the paid shop it used 24,618 expected backups and zero sampled days. A Q backup uses one observed day. The times in the main paid-shop run were 0.01 seconds for the planner, 0.18 for the sweep and 0.94 for Q-learning per run on this laptop. Those times cover computation. Building a reliable demand table has a separate cost.

If deliveries become free and the manager wants a rule staff can use on paper, I would choose the sweep. At 33,000 simulated days it found the optimal target on all 10 seeds. If only old sales records are available, orders that staff rarely tried may be missing. I would check that coverage before asking anyone to use a learned rule with real stock.

## 5. What this comparison cannot settle

The model optimum is known for these shops. The outcome of the next training run is less certain. With free delivery the learner's mean regret of 39.2 was smaller than its score SD of 41.5. At fee 300 the same is true of 34.4 and 51.1 at 100,000 days. Some seeds reached the optimum. The large advantage over shelf targets at the paid fee is clearer than a claim about the exact gain on a new seed.

The learned rule sometimes got worse with extra days. At fee 300, over the same 10 seeds, Q-learning's mean regret was 102.3 after 9,900 days and 302.5 after 10,000. A few updates can change which order has the highest estimate. SD describes the runs we saw. A new run can fall outside their range.

The shops shared the same demand pattern, prices, capacity and starting stock. I kept the exploration and step-size settings fixed. A real change in demand or delivery time could make the simulator a poor guide. Next I would repeat the equal-day comparison on fresh seeds, then test the selected policies on demand from a different season. A manager with only sales records would also need a small monitored trial to check the predicted savings.

## 6. AI-use declaration

I used OpenAI Codex to help with the plan, the code, the measurements and the writing. Codex read the assignment and the course README. It wrote the decomposition and saved it as the first change in my fork before opening the notebook. That plan set out what each route could use and how the policies would be scored.

Codex wrote the Bellman backup and the two Q-learning functions. It ran the course notebook on a local CPU with Python, NumPy and Jupyter. It paused at the fee scan and used that output to choose the delivery fee. It also added the equal-day check because the sweep trains in complete episodes. All the shop results in this report come from the saved notebook run.

Codex drafted the English text, including the advice for the manager and this declaration. It checked the printed figures against the report, rebuilt the daily profit calculation to check the model results, and repeated the notebook in a fresh session to check that the measurements could be reproduced.
