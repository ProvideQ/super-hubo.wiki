# Building the system to support the so-called QUBO/HUBO problem components

Often, QUBO/HUBO problems consist of pieces or terms that share a common structure across different problems. Instead of manually formulating the problem as HUBO, the user would ideally be able to identify the necessary components and "click" the necessary components from a provided list. This would make problem construction a lot easier. Some of these structures are as follows.

## Hard constraint structures (validity of the solution)

These constraints have to be satisfied. A solution that does not satisfy these cannot be used.

- *k*-hot encoding, i.e., [Ocean's combinations functionality](https://docs.dwavequantum.com/en/latest/ocean/api_ref_dimod/generated/dimod.generators.combinations.html#dimod.generators.combinations)
- *k*-hot encoding with variables or interval: 
- there are many more but I have to go through some of the problem formulations

## Soft constraint structures (cost of the solution)
This is almost always simply

\[
\sum_{i \in I} w_i x_i
]\
over some subset of variables $I$