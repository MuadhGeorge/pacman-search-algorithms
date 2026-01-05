# Pacman Search Algorithms

This project implements various search algorithms for the classic Pacman game, including:

- **Depth-First Search (DFS)**
- **Breadth-First Search (BFS)**
- **Uniform Cost Search (UCS)**
- **A* Search**

## Project Overview

The project involves implementing search algorithms to help Pacman navigate mazes efficiently. The algorithms are applied to different scenarios:

1. Finding a fixed food dot using search algorithms
2. Finding all corners of a maze
3. Eating all food dots in the maze
4. Finding paths to the closest dot

## Files

- `search.py` - Contains implementations of DFS, BFS, UCS, and A* search algorithms
- `searchAgents.py` - Contains search-based agents and problem definitions (CornersProblem, FoodSearchProblem)

## Running the Project

To run Pacman with different search algorithms:

```bash
# Depth-First Search
python pacman.py -l tinyMaze -p SearchAgent

# Breadth-First Search
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs

# Uniform Cost Search
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs

# A* Search
python pacman.py -l bigMaze -z .5 -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic
```

## Testing

Run the autograder to test your implementations:

```bash
python autograder.py
```

## Attribution

This project is based on the Pacman AI projects developed at UC Berkeley.

