# DECOMPOSITION — finding an order rule for the shop

## 1. The subproblems

The manager needs an answer to a daily question. Given the stock on the shelf this morning, how much should the shop order?

| Part | Work it owns |
|---|---|
| Set up the shop | Fix the prices, demand, stock limits, starting stock and discount. Prepare a case with free delivery and a case with a fee on each order day. |
| Try shelf targets | Use the simulator to try rules of the form “fill the shelf up to this level”. Pick a target from those tried. |
| Plan from the model | Use the table of possible next states and rewards. At every stock level, compare legal orders and keep the best one once the values settle. |
| Learn from days | Let the learner try legal orders and update its estimates from the days it sees. At the end, turn those estimates into a fixed order rule. |
| Score the rules | Give each finished rule the same exact test. Record both its return and the work it took to find it. |
| Compare and advise | Compare the routes on each shop and at each sample budget. Use the gaps, the spread between runs and the manager's access to data to make a recommendation. |

Each of the three middle routes must hand over the same object, a policy with one order per stock level. This gives a simple check for missing work. Every route needs a policy, every policy needs a score, and every recommendation must point to those scores. Only the setup changes the shop. Only the scoring part gives a policy its final score.

## 2. Inputs, outputs and data flow

Let `n` be the number of stock levels and `m` the number of possible order sizes. A policy is an integer vector of length `n`. Its entry for a stock level gives a legal order there.

| Part | What goes in | What comes out and what to check |
|---|---|---|
| Set up the shop | Shop settings, fee in tenge, discount, starting stock, a seed list and day budgets | A simulator, legal orders for each stock level and a model for planning and scoring. Check that probabilities for each legal stock/order pair sum to one. Charge the fee only on a day with a positive order. |
| Try shelf targets | Simulator, legal targets, seed and sample budget | A chosen target, its policy and the days used. Give each candidate a trial. If the minimum trial needs more days than requested, record the actual cost. |
| Plan from the model | For each legal stock/order pair, its mean daily reward and a probability vector of length `n` for tomorrow's stock. Also the discount and a stopping rule | A value vector of length `n`, a policy and a count of state/order backups. If values fail to settle, flag that run before using it as the reference. |
| Learn from days | Each observed stock, order, profit and next stock. Also legal orders, the discount, the seed, the exploration rate and the step size | An `n` by `m` table of estimates, its greedy policy and the days used. Use legal orders for exploration and for the next-state maximum. A training episode ending on the calendar still has a next-day value. |
| Score the rules | The same shop model, starting stock and discount, plus one finished policy at a time | One exact expected return in tenge per policy. Check its length and all its orders first. A missing order or a non-finite value makes the run unusable. |
| Compare and advise | Returns, exact model optimum, fee, seed, actual days, backup counts and time per run | Group results by shop, route and budget. Report the mean, spread and regret (optimum minus return). Check that each random route has the full seed list before comparing it. |

First set up the free-delivery shop. Pass its simulator to the sweep and the learner, and its model to the planner. Pass all finished policies to the scorer. Repeat with a positive fee and then rerun the sample-based routes at the stated day budgets. Keep the chosen fee and actual days next to each result so the manager can trace a claim back to the right run.

## 3. Constraints, assumptions and the reason for the split

The sweep may try only its family of shelf targets. The planner needs the full model. Q-learning may use only the days it sees and the set of legal orders. The scorer can see the model after training in all cases. Keeping the scorer separate stops the learner from using tomorrow's probabilities when it chooses today's action.

All routes face the same demand law, stock limits, discount and starting stock within a comparison. The two random routes use the same seeds. I will compare actual days as well as backups. A planner can use no sampled days and still need a costly model. A fixed delivery fee may favour waiting and placing a larger order. The second shop tests that idea while keeping the other settings fixed.

I also considered splitting the whole task by shop, with one complete analysis for free delivery and another for paid delivery. That is a shorter list of parts, but it duplicates the scorer. One analysis could then quietly change the time horizon or the way it counts a training day. Sharing setup and scoring keeps those choices visible and makes the fee comparison easier to trust.

The most important assumption is that the demand model represents the shop the manager will face. If demand changes with the season, even an exact score from this model can recommend the wrong order. The recommendation must say when the manager should check demand again.
