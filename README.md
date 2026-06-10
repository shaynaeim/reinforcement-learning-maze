# Reinforcement Learning: Robot Maze Navigation

A hands-on Q-learning project where an agent learns to navigate a 10×10 maze from start to goal through trial and error. 

## Overview

The agent (robot) begins at the top-left corner of a maze and must reach the bottom-right goal while avoiding walls and obstacles. It learns by interacting with the environment over many episodes, receiving rewards for good moves and penalties for bad ones.

The project is delivered as a Jupyter notebook with saved outputs, including visualizations of the learned path and training progress.

## How It Works

1. **Environment** — The maze is a 2D grid where `0` is a safe cell and `1` is an obstacle.
2. **Actions** — The agent can move left, right, up, or down.
3. **Rewards**
   - `+50` for reaching the goal
   - `-10` for hitting a wall or obstacle
   - `-1` for each step (encourages shorter paths)
4. **Learning** — A Q-table stores expected rewards for each state-action pair and is updated using the Q-learning rule.
5. **Exploration** — Epsilon-greedy policy balances trying new actions (exploration) with using learned knowledge (exploitation).
6. **Results** — After training, the optimal path is extracted from the Q-table and plotted alongside a rewards-per-episode chart.

## Project Structure

```
reinforcement-learning-maze/
├── reinforcement_learning_maze.ipynb   # Main notebook (with executed outputs)
├── requirements.txt                    # Python dependencies
└── README.md                           # This file
```

## Technologies & Tools

| Category | Technology |
|----------|------------|
| Language | Python 3 |
| Algorithm | Q-Learning (tabular reinforcement learning) |
| Numerical computing | [NumPy](https://numpy.org/) — maze grid, Q-table, training loop |
| Visualization | [Matplotlib](https://matplotlib.org/) — maze plot, learned path, reward curves |
| Notebook environment | [Jupyter Notebook](https://jupyter.org/) |
| Kernel | [ipykernel](https://ipython.readthedocs.io/en/stable/) |

## Requirements

- Python 3.10+
- Dependencies listed in `requirements.txt`

## Setup

```bash
cd src/reinforcement-learning-maze
pip install -r requirements.txt
```

## Run the Notebook

**Option 1 — Jupyter Notebook**

```bash
jupyter notebook reinforcement_learning_maze.ipynb
```

**Option 2 — JupyterLab**

```bash
jupyter lab reinforcement_learning_maze.ipynb
```

**Option 3 — Cursor / VS Code**

Open `reinforcement_learning_maze.ipynb` and use **Run All** to execute every cell.

**Option 4 — Execute from the command line**

```bash
jupyter nbconvert --to notebook --execute reinforcement_learning_maze.ipynb --output reinforcement_learning_maze.ipynb
```

## Expected Output

After training (5,000 episodes), the notebook displays:

- A maze visualization with start, goal, and the learned path
- A rewards-per-episode plot showing learning progress over time
- Console output confirming the agent reached the goal

## Key Hyperparameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `num_episodes` | 5000 | Number of training episodes |
| `alpha` | 0.1 | Learning rate |
| `gamma` | 0.9 | Discount factor for future rewards |
| `epsilon` | 0.5 → 0.01 | Exploration rate (decays over training) |


