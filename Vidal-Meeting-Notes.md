### Oct 8

Good progress on setting up the mathematical description of the problem. 

You should talk to the client so you can define l[i][j] for different applications. For now, we have:

l_ij(f) = number of groups that have members in both i and j (2. in paper)

or 

l_ij(f) = number of groups that have members in both i and j, multiplied(? or something) by the size of those groups. The idea is that in some cases there is a "master" client, so it would be better if there are many other clients from his group on his server, bad if the "master" is all alone in one server.

**The problem** is to minimize the sum of l_ij(f) for all i,j pairs. This solution assumes infinite capacity. 

**Your Job** Find the algorithm that achieves a solution? Tip: start with a greedy strategy. That is, just place the next guy in the place that minimizes l_ij(f).

The main deliverable for this team will be a simulation, in Erlang.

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
