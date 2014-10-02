Device-specific implementation


Specific Issues:
* Will need to be able to check for when a sever crashes and maintain group organization throughout. 
* Account for local system resources when allocating clients.
* Where does the load balancer reside, and on what level? 
* How to abstract load balancer from different protocols?
* Iterate fixed function (5 mins for now), follow the leader? What if interval maintainer crashes.