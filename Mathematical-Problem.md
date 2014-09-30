Suppose there are a group of servers. 

Given a multitude of clients, allocate clients in the same 'group' to the same server.

Ideally, avoid dividing groups between different servers.

Re-balancing when a new server is introduced. 

Handling Net splits.


***
May belong in practical:
* Will need to be able to check for when a sever crashes and maintain group organization throughout. 
* Account for local system resources when allocating clients.
* Where does the load balancer reside, and on what level? 
* How to abstract load balancer from different protocols?
* Iterate fixed function (5 mins for now), follow the leader? What if interval maintainer crashes.
