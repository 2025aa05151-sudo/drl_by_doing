# DRL LAB MANUAL — VOLUME 2

## Bellman, Dynamic Programming, Policy Evaluation, Policy Improvement, Value Iteration

---

# Volume Goal

By the end of this volume you should be able to answer:

- Why does Bellman work?
- What exactly is being updated?
- What is policy evaluation?
- What is policy improvement?
- How does value iteration work?
- Where does policy come from?

without memorization.

---

# Current Progress Snapshot

| Area | Progress |
|--------|--------:|
| RL Foundations | 90% |
| Return & Discounting | 85% |
| Bandits | 75% |
| Exploration | 80% |
| Markov Property | 80% |
| Value Functions | 65% |
| Action Values | 70% |
| Bellman Intuition | 70% |
| Bellman Mathematics | 30% |
| Policy Evaluation | 0% |
| Policy Improvement | 0% |
| Policy Iteration | 0% |
| Value Iteration | 10% |
| Monte Carlo | 0% |

---

# Volume Time Estimate

Total: ~10 hours

## Lab 8 — Bellman Discovery
- Discover Bellman backups manually
- Propagate values from terminal states

## Lab 9 — Bellman Calculator
Implement:

```python
def bellman_backup(reward, gamma, next_value):
    return reward + gamma * next_value
```

## Lab 10 — Policy Evaluation
Evaluate a fixed policy without improving it.

## Lab 11 — Policy Improvement
Use values to derive better actions.

## Lab 12 — Policy Iteration
Alternate:
Policy → Evaluate → Improve

## Lab 13 — Value Iteration
Merge evaluation and improvement into one update.

## Lab 14 — GridWorld
Build and solve a small gridworld using value iteration.

---

# Key Reflection Questions

- Why does Bellman work?
- What exactly is propagating backward?
- What is the difference between V(s) and Q(s,a)?
- What is being updated?
- When is policy updated?
- Why does value iteration converge?
- Where does policy come from?

---

# Read After Completing Labs

## Sutton & Barto
- Chapter 3
- Chapter 4

## David Silver
- Lecture 2
- Lecture 3
