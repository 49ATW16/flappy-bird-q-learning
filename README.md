# Flappy Bird Q-Learning Agent

A reinforcement learning project in which an agent learns to play Flappy Bird using tabular Q-learning.

## Demo

![Flappy Bird Q-Learning Agent](media/flappy-demo.gif)

## Overview

This project implements a Q-learning based agent for Flappy Bird.

The agent observes a discretized game state consisting of the bird's vertical velocity, its relative position to the next pipe, and the pipe's horizontal distance. Based on the learned Q-table, it decides whether to flap or not.

The project contains both a headless training environment for faster learning and a visual Pygame environment for running the trained agent.

## Features

- Tabular Q-learning implementation
- Custom state discretization for a continuous game environment
- Reward shaping with positive survival reward and strong crash penalty
- Headless training mode for faster simulation
- Pygame-based visual execution of the trained agent
- Saved Q-table for running a pretrained agent
- Demo GIF for quick visual inspection

## Reinforcement Learning Setup

### State

Each state consists of:

- bird vertical velocity
- vertical distance between the bird and the next upper pipe
- horizontal position of the next relevant pipe

The continuous game values are discretized to keep the Q-table finite.

### Actions

The agent chooses between two actions:

- `0`: do not flap
- `1`: flap

### Reward

- `+1` for staying alive
- `-10000` for crashing

### Q-Learning Update

The agent updates its Q-values according to the standard Q-learning rule:

```text
Q(s, a) <- (1 - alpha) Q(s, a) + alpha * (reward + gamma * max Q(s', a'))
```

In this project:

- `alpha = 0.1`
- `gamma = 1`
- `rewardAlive = 1`
- `rewardDead = -10000`

## Installation

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Run Pretrained Agent

To run the trained Q-learning agent visually:

```bash
python src/flappy_execution.py
```

The script loads the pretrained Q-table from:

```text
models/230000.pickle
```

## Train Agent

To train the agent from scratch:

```bash
python src/qlearning.py
```

During training, the agent updates its Q-table based on game states, chosen actions, survival rewards, and crash penalties.

## Project Structure

```text
.
├── assets/
├── media/
│   └── flappy-demo.gif
├── models/
│   └── 230000.pickle
├── src/
│   ├── flappy.py
│   ├── flappy_execution.py
│   ├── flappy_headless.py
│   └── qlearning.py
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies

- Python
- NumPy
- Pygame
- Reinforcement Learning
- Q-Learning

## What I Learned

- How to model a game as a Markov decision process
- How to design a compact state representation for a continuous game environment
- How state discretization affects learning behavior
- How reward shaping influences agent performance
- How to separate training logic from visual execution
- How to save and load trained Q-tables
