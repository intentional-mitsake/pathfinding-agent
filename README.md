# Pathfinding Simulation – A* and Dijkstra

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-00A000?style=for-the-badge&logo=python&logoColor=white)
![Perlin Noise](https://img.shields.io/badge/Perlin_Noise-Procedural_Generation-orange?style=for-the-badge)
![Algorithms](https://img.shields.io/badge/Algorithms-A*_%26_Dijkstra-purple?style=for-the-badge)

A grid-based pathfinding simulation built with **Python and Pygame**, demonstrating two popular search algorithms: **A* Search** and **Dijkstra's Algorithm**.

The simulation generates a terrain-based environment using Perlin noise, allowing an agent to navigate between a starting point and a destination while avoiding obstacles and accounting for different terrain costs.

## Features

- **A* Search:** Uses the distance heuristic to find an efficient path toward the destination.
- **Dijkstra's Algorithm:** Explores nodes based on accumulated movement cost without using a heuristic.
- **Procedural Map Generation:** Generates randomized terrain using Perlin noise.
- **Weighted Terrain:** Muddy terrain introduces additional movement costs, influencing the path selected by the algorithms.
- **Obstacle Avoidance:** Prevents the agent from traversing blocked tiles.
- **Eight-Directional Movement:** Supports horizontal, vertical, and diagonal movement.
- **Interactive Map Editing:** Change terrain types directly using mouse clicks.
- **Multiple Map Modes:** Switch between procedurally generated terrain and a plain grid.
- **Visual Pathfinding:** Watch the algorithms explore the grid and visualize the resulting path in real time.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/intentional-mitsake/pathfinding-agent.git
```

### 2. Navigate to the project directory

```bash
cd pathfinding-agent
```

### 3. Install dependencies

```bash
pip install pygame perlin-noise
```

### 4. Run the simulation

```bash
python main.py
```

## How to Use

When the application launches, a procedurally generated terrain map appears.

### Setting Start and Goal

1. Left-click on a walkable tile to set the starting position.
2. Left-click on another walkable tile to set the destination.
3. Choose an algorithm using the keyboard controls.

### Keyboard Controls

| Key | Action |
|---|---|
| `SPACE` | Run A* Search |
| `D` | Run Dijkstra's Algorithm |
| `R` | Reset the simulation |
| `M` | Toggle display mode |
| `SHIFT + M` | Switch between procedural and plain maps |

### Mouse Controls

| Action | Function |
|---|---|
| Left Click | Set the starting point and destination |
| Right Click | Change the terrain type of a tile |

Right-clicking cycles through the following terrain types:

1. Grass → Mud
2. Mud → Obstacle
3. Obstacle → Grass

## Algorithms

### 1. A* Search

A* is an informed search algorithm that combines the actual cost of reaching a node with an estimated cost of reaching the destination.

It uses the evaluation function:

**f(n) = g(n) + h(n)**

Where:

- `g(n)` represents the actual cost from the starting point to the current node.
- `h(n)` represents the estimated distance from the current node to the goal.
- `f(n)` represents the total estimated cost.

This implementation uses Euclidean distance as its heuristic, making it suitable for the eight-directional movement supported by the grid.

### 2. Dijkstra's Algorithm

Dijkstra's Algorithm finds the shortest path by exploring nodes in increasing order of their accumulated movement cost.

Unlike A*, Dijkstra's Algorithm does not use a heuristic.

Its priority is based on:

**f(n) = g(n)**

This allows it to find the minimum-cost path when movement costs are non-negative.

## Terrain and Movement Costs

The environment consists of three types of tiles:

| Terrain | Description | Movement Cost |
|---|---|---|
| Grass | Normal walkable terrain | 16 (straight), 22 (diagonal) |
| Mud | Walkable terrain with additional cost | Normal movement + 50 |
| Obstacle | Blocked terrain | Not traversable |

The algorithms account for both movement distance and terrain penalties when determining the path.

## Project Structure

```text
pathfinding-agent/
│
├── main.py
│
├── enviroment.py
│
├── pathfinding.py
│
└── README.md
```

### File Descriptions

- **main.py:** Initializes Pygame, handles user input, manages the simulation loop, and visualizes the search process.
- **enviroment.py:** Implements the Node class, procedural terrain generation, neighbor detection, start and goal selection, and terrain editing.
- **pathfinding.py:** Contains the A* and Dijkstra search implementations, distance calculations, and path reconstruction.

## How It Works

1. The application generates a terrain grid using Perlin noise.
2. The user selects a starting position and destination.
3. The selected search algorithm explores the grid.
4. Each algorithm evaluates neighboring nodes based on movement costs.
5. Obstacles are excluded from exploration, while muddy terrain introduces additional costs.
6. Once the destination is reached, the algorithm reconstructs the path by following the predecessor references of each node.
7. The resulting path is displayed on the Pygame window.

## Project Objective

The objective of this project is to demonstrate how informed and uninformed search algorithms solve pathfinding problems in a grid-based environment.

By implementing A* and Dijkstra's Algorithm in the same simulation, the project provides an interactive way to understand their differences in exploration strategies, cost evaluation, and pathfinding behavior.

It also demonstrates how terrain weights and procedural environment generation can influence the paths selected by search algorithms.

---

**Built with Python, Pygame, and Perlin Noise.**
