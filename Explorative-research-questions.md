# Building the system to support the so-called QUBO/HUBO problem components

Often, QUBO/HUBO problems consist of pieces or terms that share a common structure across different problems. Instead of manually formulating the problem as HUBO, the user would ideally be able to identify the necessary components and "click" the necessary components from a provided list. This would make problem construction a lot easier. Some of these structures are as follows.

## Hard constraint structures (validity of the solution)

These constraints have to be satisfied. A solution that does not satisfy these cannot be used.

- *k*-hot encoding, i.e., [Ocean's combinations functionality](https://docs.dwavequantum.com/en/latest/ocean/api_ref_dimod/generated/dimod.generators.combinations.html#dimod.generators.combinations)
- *k*-hot encoding with variables or interval: this formulation evaluates true whenever we have any number of variables selected true in some interval of numbers, e.g., 1, 2, or 3. This is a little bit like an inequality constraint.
- There are many more, but I have to go through some of the problem formulations

## Soft constraint structures (cost of the solution)
This almost always falls into one of the two cases when we consider QUBO formulations. 

1. The cost encoding constraint is simply $\sum_{i \in I} w_i x_i$ over some subset of variables $I$, where $w_i$ are some problem-dependent weights.
2. Almost the same as the previous one, except that we compute the cost over quadratic terms as $\sum_{(i,j) \in I} w_{i,j} x_ix_j$, where $I$ is now a set of pairs and the weights depend on both variables. For example, $w_{i,j} = w_{i}*w_{j}$. One example of this formulation is MaxCut.
