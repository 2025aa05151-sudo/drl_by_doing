# DRL LAB MANUAL — VOLUME 1

## RL Foundations, Bandits, Exploration, and Markov Property

# How To Use This Manual

This is not a reading assignment.

This is not a note sheet.

This is a sequence of labs.

For every lab:

1. Make predictions before coding.
2. Implement.
3. Observe.
4. Explain observations.
5. Connect observations to theory.

Maintain a notebook called:

RL Mental Models

For every algorithm answer:

- What is stored?
- What is updated?
- What is the policy?
- Why does learning happen?

---

# Learning Objectives

After Volume 1 you should be able to answer:

- What is learning in RL?
- What is exploration?
- What exactly is Q?
- What does a policy do?
- Why do greedy methods fail?
- What makes a state Markov?

without looking at notes.

---

# LAB 0 — RL Mental Model

No coding.

## Story

Imagine a robot.

Observe state → Choose action → Receive reward → Observe next state → Repeat

This loop is RL.

## Terminology

### State
Current situation.

### Action
Decision taken.

### Reward
Immediate feedback.

### Return

G_t = R_(t+1) + γR_(t+2) + γ²R_(t+3) + ...


### Policy
Rule for choosing actions.

## Questions

1. Why isn't reward enough?
2. Why do we need return?
3. If reward now = 1 and reward later = 100, would an intelligent agent care about the future? Why?

---

# LAB 1 — Treasure World

## Goal

Understand:

- State
- Action
- Reward
- Return
- Policy

through code.

## Environment

[S] -- [A] -- [B] -- [T]

### Actions

LEFT, RIGHT

### Rewards

Treasure = +10

Everything else = 0

### Terminal State

Treasure

## Before Coding

### Prediction 1

Will a random agent reliably reach treasure?

### Prediction 2

If treasure reward changes from 10 → 100, what changes?

### Prediction 3

If γ = 0, what changes?

## Implementation

Create:

```python
class TreasureWorld:
    def reset(self):
        pass

    def step(self, action):
        pass
```

## Required Output

Print:

Current State, Action, Reward, Next State

## Reflection Questions

1. What information is visible?
2. What information is hidden?
3. What is the policy?
4. What changes if the policy becomes "Always move right"?

---

# LAB 2 — Return Calculator

## Goal

Develop intuition for discounting.

## Task

Implement:

```python
def compute_return(rewards, gamma):
    pass
```

## Test Cases

```python
rewards=[10]
gamma=0.9
```

```python
rewards=[2,4,8]
gamma=0.5
```

```python
rewards=[1,1,1,1]
gamma=1
```

```python
rewards=[1,1,1,1]
gamma=0
```

## Reflection

1. What does gamma control?
2. Why is γ→0 short-sighted?
3. Why is γ→1 long-term thinking?

---

# LAB 3 — Bandit Discovery

## Story

You own a casino.

Five slot machines.

Unknown probabilities.

## Environment

Create:

```python
class BanditEnv:
    pass
```

Suggested probabilities:

```python
[0.2,0.4,0.5,0.7,0.3]
```

Reward:

```python
1  # success
0  # failure
```

## Goal

Discover the best arm.

## Agent 1

Pure Greedy

### Initialization

```python
Q = [0,0,0,0,0]
```

### Update Rule

Q ← Q + α(R − Q)

## Required Logging

After every pull:

- Action
- Reward
- Updated Q

## Reflection

1. What is Q?
2. What does learning mean?
3. Is Q the truth or a belief?

---

# LAB 4 — Exploration Failure

Modify probabilities:

```python
[0.6,0.61,0.62,0.95,0.63]
```

Run Greedy multiple times.

## Questions

1. Did greedy always find arm 4?
2. Why not?
3. What information was missing?

---

# LAB 5 — Epsilon Greedy

## Goal

Add exploration.

```python
if random() < epsilon:
    explore()
else:
    exploit()
```

Run:

- epsilon = 0
- epsilon = 0.01
- epsilon = 0.1
- epsilon = 0.5
- epsilon = 1

## Plots

- Cumulative reward
- Optimal action %

## Reflection

1. When did exploration help?
2. When did it hurt?
3. What is the exploration-exploitation tradeoff?

---

# LAB 6 — UCB

Formula:

Q(a) + c * sqrt(ln(t)/N(a))

Run:

- c = 0.5
- c = 1
- c = 2

## Questions

1. Why are rarely chosen actions favored?
2. What happens as N(a) grows?
3. Is UCB random exploration?

---

# LAB 7 — Markov Detective

## Problem

Drone Rescue

### State Version 1

```python
(x,y)
```

Can two identical positions produce different futures?

### State Version 2

```python
(x,y,battery)
```

Still any ambiguity?

### State Version 3

```python
(x,y,battery,rescue_mask)
```

Why is this closer to Markov?

## Deliverable

One page:

"What makes a state Markov?"

Use:
- Drone
- Chess
- Traffic control

---

# Volume 1 Final Assessment

## Foundations

- Reward vs Return
- Policy vs Value

## Bandits

- What is Q?
- Why exploration?

## MDPs

- What makes a state Markov?

## Coding

Implement:

- TreasureWorld
- BanditEnv
- Greedy Agent
- Epsilon-Greedy Agent
- UCB Agent

---

# Read Only After Finishing Volume 1

## Sutton & Barto

- Chapter 1
- Chapter 2
- Chapter 3 (first pass)

## Videos

- David Silver Lecture 1
- David Silver Lecture 2
- Gonkee RL Introduction

Watch after the labs, not before.
