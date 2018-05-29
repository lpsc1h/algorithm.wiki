summary: BFS多用于寻找最短路径的问题，DFS多用于快速发现底部节点
http://www.cnblogs.com/developerY/p/3323264.html

# 1. key concepts for BFS:
  * queue (FIFO): enqueue() and dequeue()
  * graph adjacent nodes G.adj(u)
  * quite while-loop condition: when the queue is empty
  * coloring the nodes
  * complexity: O(V+E)

# 2. key concepts for DFS:
  *  stack (LIFO):