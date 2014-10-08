### Oct 8


Define l[i][j] for different applications.

l_ij(f) = number of groups that have members in both i and j (2. in paper)

or 

l_ij(f) = number of groups that have members in both i and j, multiplied(? or something) by the size of those groups.

A Solution: minimize the sum of l_ij(f) for all i,j pairs. This solution assumes infinite capacity. 
Question: what's the algorithm that achieves a solution? Start greedy, 

Program will be a simulation? 

TODO for next meeting:

1. Work on building a simulator. You should have an implementation in Erlang of actors sending/receiving messages, maybe groups?
2. Better description of the problem. Cleanup.
3. Keep working on algorithm. 

### Sep 24

Team is researching and building load balancing algorithms for use with WebSocket, MQTT, and other protocols.

This project is not building a specific product. It is a research project. As such, you will follow the standard research methodology:

1. Describe the problem in (mathematical) detail. Explain why its an important problem.
2. Describe what a solution looks like. Provide an equation that measures the quality of a solution (say, 'total network load').
3. Come up with various algorithms to solve the problem.
4. Implement them.
5. Test them, under different inputs.
6. Analyze the results. Pretty graphs are required.

TODO for next meeting.

Instead of the Rough/Detailed Design milestones, this team will produce documents (wiki pages) which describe the problem. Specifically

1. A mathematical description of the problem.
2. A couple of sample scenarios using real technologies of where these types of problems arise.

Learn Erlang.
