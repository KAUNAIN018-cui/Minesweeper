# Minesweeper Solver with a Genetic Algorithm

A 10×10 Minesweeper board with a genetic-algorithm agent that evolves a population of genomes to predict safe cells and mines.

See [`minesweeper_genetic_algorithm.ipynb`](minesweeper_genetic_algorithm.ipynb).

**Stack:** Python, NumPy

## How it works

1. A 10×10 board is generated with 10 randomly placed mines.
2. Each genome is a 100-bit vector with one bit per cell: `1` means "safe", `0` means "mine". Genomes start with exactly 10 zeros.
3. Fitness rewards correct guesses and penalises calling a mine safe most heavily.
4. A population of 1,000 genomes evolves for 100 generations. Parents are chosen in proportion to fitness. Crossover builds a child with 10 mine guesses, picked from cells where either parent guessed a mine. A `mutation()` operator is defined but disabled in the main loop.
5. The best genome then plays: it reveals cells it marked safe, using flood-fill on empty areas, until it reveals all 90 safe cells or hits a mine.

**Note:** fitness is scored against the hidden mine layout, so this project demonstrates the genetic-algorithm mechanics (encoding, fitness, selection, crossover) rather than a solver that only sees revealed cells. Making fitness depend only on the visible board is the natural next step.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook minesweeper_genetic_algorithm.ipynb
```

It runs top to bottom in about 10 seconds on a laptop CPU and needs no dataset.
