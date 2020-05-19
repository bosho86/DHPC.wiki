_Hamilton Carrillo-Nuñez and Paulina Aguirre_

_Lecture: Design of parallel and high computer performance_
_Department of Computer Science, ETH, Zürich_

**ABSTRACT**
The aim of this project is to develop and implement a parallelization scheme, based on the Message-Passing-Interface (MPI), of two different algorithms to find the shortest path,given a source node, to all other nodes in a graph. The well- known Dijkstra’s [1] and Bellman-Ford’s [2, 3] algorithms are considered. Our findings suggest that the former requires more communication, leading the latter to a better
scaling when the number of processors increases.

**1. INTRODUCTION**
Given an initial point A and a target point B, what is the shortest path (SP) between them? Human-beings will try
an intuitive and heuristic approach in order to answer this questions. However, the SP problem is very general and can take many forms. For instance, in the case of a route map the SP can be represented as the shortest distance or the faster route. On daily basis, SP algorithms are widely used in many route map applications such as Google or Apple maps, or any software helping to choose a route uses some form of a SP algorithm.
In this project, the classical Dijkstra’s [1] and the Bellman-Ford’s [2, 3] algorithms are considered. Dijkstra’s algorithm iteratively extracts one node from a min-priority queue and
performs relaxations to this node’s neighbors. The algorithm requires many iterations, being more robust to any
parallelization. The latter is not the case of Bellman-Ford which involves fewer iterations, making it highly parallelizable. Many attempts to develop parallel versions of Dijkstra’s [4, 5] and Bellman-Ford’s [6, 7] algorithms can be found on the literature. In spite of their successful implementation, there is room for improvement in terms of speed-up and scalability [6, 7].
In order to understand the limitation in parallelization of the aforementioned algorithms, this paper is organized as follows. In section 2, the SP algorithms are introduced.
In section 3, the graph generation is described, as well as its transformation to an adjacency matrix notation which is more convenient for the parallelization strategy adopted from Ref. [8]. The latter has been implemented using the MPI library and details are given in section 4. Benchmarking and discussion of our simulations are presented in section 5. Finally, conclusions are drawn in section 6.


**References**

[1] E. W. Dijkstra, “A note on two problems in connexion with graphs,” Numerische Mathematik, vol. 1, pp. 269–271, 1959.
[2] R. Bellman, “On a routing problem,” Quarterly of Applied Mathematics, vol. 16, pp. 87–90, 1958.
[3] L. R. Ford, “Network flow theory,” Rand Corporation,p. 923, 1956.
[4] N. Edmonds, A. Breuer, D. Gregor, and A. Lumsdaine,“Single-source shortest paths with the parallel boost graph library,” .
[5] X. Han, Q. Sun, and J. Fan, “Parallel dijkstra’s algorithm based on multi-core and mpi,” Applied Mechanics and Materials, vol. 441, pp. 750–753, 2013.
[6] V. T. Chakaravarthy, F. Checconi, F. Petrini, and Y. Sabharwal, “Scalable single source shortest path algo-
rithms for massively parallel systems,” in 2014 IEEE 28th International Parallel and Distributed Processing
Symposium, May 2014, pp. 889–901.
[7] K. Nikas, N. Anastopoulos, G. Goumas, and N. Koziris, “Employing transactional memory and helper threads
to speedup dijkstra’s algorithm,” in In ICPP, 2009, pp.
388–395.
[8] A Grama, A. Gupta, G. Karypis, and V. Kumar, Introduction to Parallel Computing, chapter 10, p. 429, Pearson, 2 edition, 2003.
[9] A. A. Hagberg, D. A. Schult, and P. J. Swart, “Exploring network structure, dynamics, and function us-
ing networkx,” in Proceedings of the 7th Python in Science Conference (SciPy2008), August 2008, pp. 11–15.