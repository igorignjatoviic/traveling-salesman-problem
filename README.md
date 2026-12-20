# Genetic Algorithm – Traveling Salesman Problem (TSP)

## Course
Nonlinear Programming and Evolutionary Algorithms

## Project Topic
Implementation of a Genetic Algorithm for solving the Traveling Salesman Problem (TSP).

## Problem Description

The Traveling Salesman Problem (TSP) involves finding the optimal route through a given set of cities such that:

- Every city is visited **exactly once**.
- The total travel distance is **minimized**.
- The journey **ends in the city where it started**.

The coordinates of the cities are provided in the `data_tsp.txt` file.

The distance between two cities is calculated using the Euclidean distance formula:

\[
d(g_1, g_2) = \sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}
\]

## Program Structure

The program is implemented in Python and consists of the following modules and functions:

- `loadCities(filename)` – Loads cities and their coordinates from a file.
- `generateInitialPopulation(size)` – Generates the initial population of routes (permutations of cities).
- `totalDistance(route, cities)` – Calculates the total distance of a given route.
- `tournamentSelection(cities, population, chromosomes)` – Selects parents using tournament selection.
- `orderCrossover(parent1, parent2)` – Creates an offspring from two parents using the Order Crossover (OX) operator.
- `swapMutation(route, mutationRate)` – Swaps two cities in a route with a given probability.
- `elitis(cities, population)` – Preserves the best individual using elitism.
- `generateNewPopulation(cities, population)` – Generates a new population from the current one.
- `generateGenerations(numGenerations, cities)` – The main algorithm loop that iterates through generations and tracks the best solution.

## Optimization Criterion

The optimization criterion is the **minimum total travel distance** required to visit all cities.

The best individual is the route with the lowest `totalDistance` value.

## Genetic Operators

### Mutation – Swap Mutation

The algorithm uses the **swap mutation** operator:

- Two randomly selected cities in a route are swapped with a probability defined by `mutationRate`.
- This introduces diversity into the population and allows the algorithm to explore new possible routes.
- The permutation validity is preserved, ensuring that every city appears exactly once.

### Crossover – Order Crossover (OX)

The algorithm uses the **Order Crossover (OX)** operator:

- A segment of the first parent is copied into the offspring.
- The remaining positions are filled with cities from the second parent, preserving their relative order and avoiding duplicates.
- This guarantees that the offspring is a valid permutation of cities.

## Parent Selection Strategy

The algorithm uses **tournament selection** to select individuals for crossover:

1. Randomly select `k` individuals from the population.
2. Evaluate their fitness based on total route distance.
3. Select the individual with the shortest route as a parent.
4. Repeat the process to select the second parent.

## Algorithm Parameters

The following parameters can be used to configure the genetic algorithm:

| Parameter | Example Value | Description |
|---|---:|---|
| Population size | 100 | Number of individuals in each generation |
| Number of generations | 500 | Number of iterations |
| Mutation rate | 0.2 | 20% probability of mutation per individual |
| Tournament size | 3–10 | Number of candidates in each tournament |
| Elitism | 1 | Number of best individuals preserved per generation |

## Results

The program outputs the best route found in each generation along with its total travel distance.

The goal is to progressively improve the solution and find a route with the minimum possible total distance.
