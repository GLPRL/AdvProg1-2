# AdvProg1-2: vector distance metrics

Assignment 2 of Advanced Programming 1 (Bar-Ilan University, 2022). A C++ program that reads two vectors from standard input and prints the distance between them under five metrics.

These metrics are the base of the KNN classifier built in [AdvProg1-3](https://github.com/GLPRL/AdvProg1-3).

## Metrics

| Code | Metric | Formula |
|---|---|---|
| `AUC` | Euclidean | $\sqrt{\sum_i (p_i - q_i)^2}$ |
| `MAN` | Manhattan | $\sum_i \lvert p_i - q_i \rvert$ |
| `CHB` | Chebyshev | $\max_i \lvert p_i - q_i \rvert$ |
| `CAN` | Canberra | $\sum_i \frac{\lvert p_i - q_i \rvert}{\lvert p_i \rvert + \lvert q_i \rvert}$ (a term with $p_i = q_i = 0$ counts as 0) |
| `MIN` | Minkowski | $\left(\sum_i \lvert p_i - q_i \rvert^p\right)^{1/p}$, run with $p = 2$ |

## Build and run

```bash
g++ -std=c++11 MainDistance.cpp Algorithms.cpp -o distance
./distance
```

Enter two lines of space-separated numbers of the same length. The program rejects non-numeric values, repeated spaces and vectors of different sizes.

## Layout

- `MainDistance.cpp`: input parsing, validation and output
- `Algorithms.cpp` / `Algorithms.h`: the five metrics

Authors: Gal Pearl, Dekel Schreiber
