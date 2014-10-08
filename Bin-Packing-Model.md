One of the mathematical models we discussed involved looking at:

* Servers as bins
* Groups as packets
* These packets need to be efficiently "packed" into these bins
* As far as possible, we would try to minimize splitting the packet between 2 servers
* We would instead, try to re-arrange packets (groups) such that communication between any 2 servers is minimal


What we need for this implementation:

* A constant value that needs to be assigned for each client that is part of a group
  1. For example, Client X would take up 25 units of load on a server
  2. Then, Client Y would also take up 25 units of load on any given server
* We need to keep track of the number of clients per group (say N) - or group size
* We need to keep track of the remaining capacity on each server
* We need to maintain an ordered list of groups according to its sizes
* We need to figure out when (how often) to run the "re-arrangement" algorithm
  1. Do we need to run this every time a new client joins a group?
  2. Do we run this when any server has very little capacity remaining?
  3. Do we run this when communication between servers has reached a certain value?
  4. When do we decide we can't re-arrange anymore -- when do we HAVE to split?
  5. What groups should we split in order to see minimal server-to-server communication -- big, small, inactive?
  6. If we want to split by activity in the groups, how do we keep track of activity?

#### H4 _Note_: The ideas compiled on this page were in part inspired by Prof. Eva Czabarka - Thank you so much for your time and patience. 