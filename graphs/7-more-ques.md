1. some questions are in the form of grids and you have to imagine each grid cell as a node to solve
- if you need to do a dfs to club 1s for eg
- way1: start dfs at any 1, inside each dfs have 4 dfs calls for 4 directoins -> time compleity 4^ (n*m) using recursive tree
- way2: visit each grid call and look at 4 directions and club (eg: using kruskal's) time complextity = n*m

2. start spreading something in shortest time form a node - use bfs since dfs can't guarantee shortest time

3. least number of reversals needed to reach from source to destination - simply add edges from a to b with wt=0 and b to a with wt=1
then get the shortest path using bfs

then use 0-1 bfs:
The difference is the data structure and supported weights:

Dijkstra uses a priority queue and works for any nonnegative weights.
0–1 BFS uses a deque and works specifically for weights 0 or 1, placing zero-weight updates at the front and one-weight updates at the back.
complexity O(V+E) unlike Dijkstra which is O((V+E)*logV)

4. similar logic
https://leetcode.com/discuss/post/483660/google-phone-currency-conversion-by-anon-upqo/
