# A genetic algorithm from scratch

**Selection, crossover and mutation in about 25 lines of NumPy, watched while they evolve random bits into the best possible string.**

![Left: best and mean fitness rise from 50 to nearly 100 over the generations. Middle: heat map of the positions that have learned to be 1. Right: the best result for different mutation rates.](images/genetic-algorithm.png)

## What it shows

- **From coin flips to the optimum in 43 generations.** 100 strings of 100 random bits start with 50 ones on average; the first perfect string appears in generation 43.
- **Progress is uneven.** In the heat map some positions turn white first: a 0 spread through nearly the whole population by hitchhiking on otherwise good strings, and only a mutation brought the 1 back.
- **Mutation is a balance.** Without it the search gets stuck at 88 of 100 on average, because lost variety never returns. One flip per string (1 %) reaches 100 in all ten runs. At 10 % good strings are destroyed as fast as they appear, and the search ends at 74.

The code is in [Genetic-Algorithm.ipynb](Genetic-Algorithm.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The algorithm and the OneMax test problem follow Jason Brownlee's tutorial [Simple Genetic Algorithm From Scratch in Python](https://machinelearningmastery.com/simple-genetic-algorithm-from-scratch-in-python/).
