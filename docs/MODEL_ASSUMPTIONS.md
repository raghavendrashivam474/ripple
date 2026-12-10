# RIPPLE — Mathematical & Simulation Model Assumptions

> **Release Target:** `v0.1.0` — The First Propagation Laboratory  
> **Topic:** Theoretical Foundations, Model Assumptions & Boundary Conditions

---

## 1. Overview of the SI Diffusion Model

In release `v0.1.0`, RIPPLE models information spreading using the **Susceptible–Informed (SI)** paradigm. 

Every individual agent in the population belongs to one of two mutually exclusive states at any discrete time step $t$:

* **Susceptible ($S$):** The agent has not yet received or adopted the information. The agent is eligible for transmission if connected to an informed neighbor.
* **Informed ($I$):** The agent has received and adopted the information. In the SI formulation, once informed, an agent remains permanently informed (no recovery, forgetting, or immunity).

```text
               ┌─────────────────┐       Transmission (β)       ┌─────────────────┐
               │ Susceptible (S) │ ───────────────────────────> │  Informed (I)   │
               └─────────────────┘                              └─────────────────┘

```

Total population size $N$ is conserved across all time:

$$S(t) + I(t) = N$$

## 2. Comparison of Modelling Approaches

RIPPLE implements two independent computational paradigms to explore diffusion dynamics:

| Dimension | Agent-Based Network Model (ABM) | Aggregate Mathematical SI Model |
| --- | --- | --- |
| **State Representation** | Discrete state per node $v_i \in \{S, I\}$ | Continuous or compartment totals $S(t), I(t) \in [0, N]$ |
| **Interaction Space** | Explicit network graph $G = (V, E)$ | Fully mixed (homogeneous mean-field) |
| **Transmission Mechanism** | Stochastic transmission across active $(S, I)$ edges with probability $\beta$ | Deterministic rate equation $\frac{dI}{dt} = \beta \frac{S \cdot I}{N}$ |
| **Path Dependency** | Strong (clustering, local bottlenecks, seed location) | None (instantaneous global mixing) |
| **Stochasticity** | Stochastic (variance across runs with different seeds) | Deterministic (identical trajectory given identical initial conditions) |
| **Execution** | Step-by-step discrete-event or discrete-time updates | Analytical logistic curve or numerical differential evaluation |

## 3. Network Topology Assumptions: Watts–Strogatz Small-World

For `v0.1.0`, network-based propagation operates on Watts–Strogatz small-world networks $WS(N, K, p)$:

* **Population Size ($N$):** Total number of nodes in the graph ($N \ge 3$).
* **Initial Degree ($K$):** Each node is initially connected to its $K$ nearest neighbors on a ring lattice ($K$ is an even integer such that $K < N$).
* **Rewiring Probability ($p$):** Each edge is rewired with probability $p \in [0, 1]$ to a uniformly random target node (avoiding self-loops and duplicate edges).
* $p = 0$: Regular ring lattice (high clustering, high average path length).
* $0 < p \ll 1$: Small-world regime (high clustering preserved, drastic drop in average path length).
* $p = 1$: Random graph limit (low clustering, short path length).



## 4. Transmission Mechanics & Parameters

* **Transmission Probability ($\beta \in (0, 1]$):**
* In the ABM, for each edge between an informed node $u$ and a susceptible node $v$ during time step $t$, transmission occurs with independent probability $\beta$.
* In the aggregate model, $\beta$ represents the effective contact rate per unit time.


* **Initial Seed Count ($I_0 \ge 1$):**
* Number of initially informed agents at $t = 0$.
* Seeding strategies: Uniformly random selection across nodes (`v0.1.0` baseline).


* **Discrete Time Bounds ($t \in [0, T_{\max}]$):**
* Simulations run until either full saturation is reached ($I(t) = N$) or maximum time limit $T_{\max}$ is reached.



## 5. Assumptions Requiring Explicit Verification During Implementation

During the implementation milestones (`R00.4`–`R00.5`), the engineering team must validate:

* **Synchronous vs. Asynchronous Updating:** The ABM update step must clearly define whether state transitions take effect simultaneously at the end of step $t$ (synchronous) or immediately during traversal (asynchronous). Synchronous updates are required for clean educational reproducibility.
* **Multiple Informed Neighbors:** If a susceptible node has $k > 1$ informed neighbors in a single step, the aggregate probability of infection per step is:
$$P(\text{infected at } t + 1) = 1 - (1 - \beta)^k$$


* **Graph Disconnectedness:** For high rewiring probabilities ($p \to 1$) or small $K$, the graph may become disconnected into separate components. The simulation engine must handle disconnected subgraphs gracefully without infinite loops.
* **Reproducibility Contract:** All simulations must produce byte-for-byte identical output vectors when supplied with identical pseudo-random number generator (PRNG) seeds.

```