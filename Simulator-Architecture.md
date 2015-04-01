The **purpose** of the Simulator is to spawn Servers and Clients for us to test the algorithm we've designed.
So this project currently operates as a framework cluster managing protocol, written in Erlang. 

The source code consists of several Erlang modules. Currently they simulate a cluster/server environment that receives incoming clients and attempts to arrange them in an ideal configuration by way of a chosen algorithm. This facilitates comparisons between allocation algorithms to calibrate an expedient and efficient solution.  

The overseer module presides on the surface level, invoking both simulation operations and the allocation algorithms. It first spawns the specified number of servers, followed by a pseudo-random sequence of connecting clients over an interval of time. It runs the specified algorithm (firstworst or greedy, currently), outputting the resulting allocation to a csv, as was as its initial state.

These outputs are used to compose a visualization a la D3.  


---Older verison---

Currently, the simulator spawns 10 actors to be Servers.
* They'll be in *listen* mode as long as the simulator is running.
* When the server receives a REQUEST message, it responds to the client with how many clients are on that server. That is, it tells each client the **HIT COUNT**.

The simulator also spawns about 700 client actors.
* Each client is assigned a group ID (random number between 1 and 7)
* Then, waits for a random period of time before it spawns the next client.
* For each client - when spawned, it sends a **REQUEST** message to any one of the 10 servers (random assignment again)

Other actors implemented include 2 file i/o actors that help us output the data we need to generate the graphs. These actors do no pass any messages with other actors.


