# Random Walks on Networks: Bottlenecks and Random Restarts
**200A Final Project (Topic T05)**
Mana Hariri, Amanda Zhang, Bella Rodrigues

## Overview
This project studies how bottlenecks and random restarts affect the equilibrium (stationary distribution) and mixing speed of random walks on networks.

- A **bottleneck** (few edges joining two dense communities) slows mixing.
- A **random restart** (jump to a uniformly random node with probability $\alpha$)
  speeds up mixing but pulls the stationary distribution toward uniform.

The code in this repository supports the written report by:
1. Building a random graph with two communities (stochastic block model) and visualizing it.
2. Computing the transition matrix P and the restart matrix  $P_\alpha = (1-\alpha)P + \alpha J, \qquad J = \tfrac{1}{n}\mathbf{1}\mathbf{1}^\top$.
3. Computing stationary distributions iteratively and checking them against closed-form formulas:
   - No restart: $\pi_i = \frac{d_i}{2|E|}$
   - With restart: $\pi_\alpha = \frac{\alpha}{n}\mathbf{1}^T (\mathbf{I} - (1-\alpha)P)^{-1}$
4. Measuring convergence using total variation distance $‖\mu_t − \pi‖_{\text{TV}}$.

## Experiments
- **Graph 1 (bottleneck strength):** fixes $p_{\text{in}} = 0.4$ and varies $p_{\text{out}} \in \{0.01, 0.02, 0.05, 0.10, 0.5\}$. Smaller p_out gives slower mixing.
- **Graph 2 (restart probability):** fixes one graph ($p_{\text{out}} = 0.01$) and varies $\alpha \in \{0, 0.005, 0.05, 0.1, 0.4\}$. Larger α gives faster convergence.

## Setup and Reproduction

### Requirements
- Python 3.9+
- numpy, networkx, matplotlib (exact versions in `requirements.txt`)

### Installation
```bash
# (optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# install dependencies
python -m pip install -r requirements.txt
```

### Reproducibility
- Graphs are generated with `seed=42`. If the graph is disconnected, `make_connected_graph` increments the seed until a connected graph is found,
  so results are deterministic. 
- Running all cells should reproduce the figures in the report: the two-community graph, the effect of bottleneck strength on mixing, and the effect of restart probability on mixing. To reproduce with randomness, change the seed. 

## Code Structure
| Function | Purpose |
|---|---|
| `make_connected_graph(p_in, p_out, seed)` | Generates a connected two-community SBM graph (15 + 15 nodes) |
| `transition_matrix(G)` | Builds the random walk transition matrix P |
| `stationary_distribution(P)` | Finds $\pi$ by iterating $\pi = \pi P$ until convergence |
| `closed_form_stat_dist(G)` | $\pi_i = \frac{d_i}{2|E|$ for the ordinary walk |
| `closed_form_stat_dist_alpha(alpha, P)` | Closed-form $\pi-\alpha$ with restarts |
| `convergence(P, pi, start_node, steps)` | Total variation distance to $\pi$ at each step |
