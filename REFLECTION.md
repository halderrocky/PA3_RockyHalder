1. The [] trap. indexOf uses count and at. Say someone changed it to return index [name];.
   What would your program do when a user types a name that is not in the network? Be specific
   about what happens to index .
* When a user types in a name that isn't contained in the network, then the program returns -1. 
If a user inputs a random name that is outside the network, like "Zach" or "Zoe", the program would
treat the names as a people existent in the network. So the program would automatically insert a new
key value pair but the additional names would be vertex 0. No corresponding vertex would be created.
2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network.
   Which one does your program print? Explain why, using what you know about addEdge and
   BFS.
* The two shortest paths are Kai -> Luz -> Milo -> Nia and Kai -> Jade -> Milo -> Nia. My program
prints Kai -> Luz -> Milo -> Nia. BFS explores all neighbors in levels. So my function addEdge() adds a in front of b's chain
and b in front of a's chain. That's why after Kai, the program processed Luz instead of Jade and picked that route. So the
difference is order.
3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network where DFS would print a longer path.
* BFS works in levels, so it accesses the ones that are immediately connected. It visits the short possible path. If the program were to use 
DFS, it would traverse the longer path all the way to the dead end and would backtrack. If A is directly connected to D, the BFS path is A->D
while the DFS path would be A->B->C->D, the long path possible.
4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation?
   Your load looks up two names in index for every FRIENDS line. With P people and F friend-
   ships, what is the Big O of load on average? What would it be if every name landed in the
   same bucket?
* The big O for one call to degreesOfSeparation is O(V+E) because each vertex is visited once and the graph is undirected, so every friendship 
path is evaluated twice. The big O with P people and F friendships is O(P+F) because if one person looks up 2 names, which makes it
O(P+2F), that simplifies to O(P+F), and every lookup is an average of O(1). If every name landed in the same bucket, then the time complexity 
would be longer. It takes O(P) due to the traversal of the entire bucket, inserting P takes O(P^2), and looking up names of  F friendships takes
O(PF). So the total time complexity is O(P^2 + PF).
5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is
   the same about them, and what is different? Why is adj sized to capacity and not to the
   number of friendships?
* What's the same about Node<int>** and Scene<T>** is that they both use double pointers, but what's different is that adj is initialized
to a certain size while choices starts as an empty array. Another difference is that adj points to a linked list while choices points to a scene object.
adj is sized to capacity because every vertex needs a pointer to a linked list of neighbors.
6. Your network. Describe your network in two or three sentences. Run all three questions
   on it. What did the program tell you that you did not expect?
* In my network, I came up with random names and assigned each person a bio. Some people work at SDSU and some are students. When I chose option 2 and 
typed in Fiona as the person, the program prints that there are no friend 
suggestions for Fiona. It's because Fiona is already friends with Dee and Gaby, who have 0 friends outside their group.

## Hash Report

## Sample Network (sdsu_network.txt)
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3

## My Network (my_network.txt)
Names: 16
Buckets: 29
Load factor: 0.551724
Bucket 0: # Parker
Bucket 1: ## Kyle Nathan
Bucket 2: # Alex
Bucket 4: ### Dee Lisa Mateo
Bucket 10: # Olivia
Bucket 12: # Jasmine
Bucket 17: # Bob
Bucket 18: # Isaac
Bucket 19: ## Fiona Hunter
Bucket 20: ## Caleb Ethan
Bucket 28: # Gaby
Longest chain: 3

### Rehashing Experiment (my_network_copy.txt)

Names: 29
Buckets: 29
Load factor: 1
Bucket 0: ## Parker Wynn
Bucket 1: ## Kyle Nathan
Bucket 2: # Alex
Bucket 4: ### Dee Lisa Mateo
Bucket 6: ### Sara Xavier Alice
Bucket 8: # Dave
Bucket 10: ### Olivia Quin Rich
Bucket 12: # Jasmine
Bucket 14: # Victor
Bucket 16: # Brad
Bucket 17: # Bob
Bucket 18: # Isaac
Bucket 19: ### Fiona Hunter Tony
Bucket 20: ## Caleb Ethan
Bucket 25: # Yvon
Bucket 26: ## Zach Chloe
Bucket 28: # Gaby
Longest chain: 3

Names: 30
Buckets: 59
Load factor: 0.508475
Bucket 0: # Parker
Bucket 3: # Rich
Bucket 4: # Olivia
Bucket 7: # Brad
Bucket 20: # Isaac
Bucket 22: # Lisa
Bucket 24: # Caleb
Bucket 25: # Alex
Bucket 28: # Ethan
Bucket 29: ## Wynn Chloe
Bucket 30: # Fiona
Bucket 31: ## Victor Dave
Bucket 33: # Yvon
Bucket 34: # Gaby
Bucket 36: ## Bob Jasmine
Bucket 37: # Eric
Bucket 39: # Dee
Bucket 43: # Xavier
Bucket 46: # Nathan
Bucket 47: # Tony
Bucket 48: ## Mateo Sara
Bucket 52: # Zach
Bucket 53: # Quin
Bucket 54: ## Hunter Alice
Bucket 56: # Kyle
Longest chain: 2



### Explanation
When I added person 30, the bucket capacity increased because the capacity of 29 is filled, meaning that 
the load factor met or exceeded 1. That's why the program rehashes the bucket count from 29 to 59 in order
to decrease the load factor. So the load factor decreased to 0.508475 and longest chain went from 3 to 2.