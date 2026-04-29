- [x] [Quantum Bridge Analytics I: A Tutorial on Formulating and Using QUBO Models](https://doi.org/10.48550/arXiv.1811.11538)
> Read the first ~15 pages. Gave me a solid understanding about what QUBO essentially is and how various problems are formulated as QUBO. It is a nice source for seeing many problems together but it was getting a bit repetitive so I didn't fully read it. Although it would be nice to come back to it at some point. 
- [ ] [Ising formulations of many NP problems](https://doi.org/10.48550/arXiv.1302.5843)
- [ ] [A Quantum Approximate Optimization Algorithm](https://doi.org/10.48550/arXiv.1411.4028)
- [ ] [A variational eigenvalue solver on a quantum processor](https://doi.org/10.48550/arXiv.1304.3061)
- [ ] [Quantum Approximate Optimization Algorithm: Performance, Mechanism, and Implementation on Near-Term Devices](https://doi.org/10.48550/arXiv.1812.01041)
- [ ] [Adiabatic Quantum Computing](https://doi.org/10.48550/arXiv.1611.04471)
- [x] [Quantum Bridge Analytics II: Network Optimization and Combinatorial
Chaining for Asset Exchange](https://arxiv.org/pdf/1911.03036)
> Skimmed through the paper and look at the mathematical formulation. Seems useless for me, also written poorly imo.
- [x] [The Steiner Tree Problem: Novel QUBO Formulation and Quantum Annealing Implementation](https://arxiv.org/pdf/2603.04089)
> It was nice to see a real "novel" problem formulation in QUBO but the constraints were confusing. There are tons of question marks on my head and I doubt the problem is with me. Furthermore, they just did a formulation and ran it on a QA simulator and that's it. No complexity or runtime analysis. In fact, the number of variables in the QUBO instance is O(N^3) where N is the number of nodes in the graph. So I really suspect this will result in a good time complexity.
- [x] [A Simulated Annealing Algorithm for the Directed Steiner Tree
Problem](https://arxiv.org/pdf/2002.03055)
> meh, didn't read it fully but seems kind of irrelevant to me because they are doing sth else.
- [x] [Steiner Traveling Salesman Problem with Quantum Annealing](https://dl.acm.org/doi/epdf/10.1145/3712255.3734313)
> references of this paper might be useful. The formulation in this paper is OK but the preprocessing method is complete nonsense.
- [ ] [Applications of Quantum Annealing to Music Theory](https://link.springer.com/chapter/10.1007/978-3-031-13909-3_15)
- [ ] [Quadratic and higher-order unconstrained binary optimization of railway rescheduling for quantum computing](https://link.springer.com/article/10.1007/s11128-022-03670-y)
- [x] [Unconstrained binary models of the travelling salesman problem variants for quantum optimization](https://link.springer.com/article/10.1007/s11128-021-03405-5)
> I like this paper so much, not specifically the formulation but the structure of the paper and methodology is so nice. So much inspiration.
- [ ] [Compact Formulations of the Steiner Traveling Salesman Problem and Related Problems](https://arxiv.org/abs/1203.3854)
- [ ] [Sampling-based Quantum Optimization Algorithm
with Quantum Relaxation](https://arxiv.org/pdf/2504.12629)
- [x] [Comparing Quantum Annealer and Metaheuristic Methods to Solve the Steiner Tree Problem](https://link.springer.com/chapter/10.1007/978-3-032-07998-5_7)
> The formulation here suffers from the same problem that my initial formulation had: The formulation's global minima is the correct steiner tree solution but the formulation does not penalize all infeasible candidates. This is something we don't want.