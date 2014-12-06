The **purpose** of the Simulator is to spawn Servers and Clients for us to test the algorithm we've designed.

Currently, the simulator spawns 10 actors to be Servers.
* They'll be in *listen* mode as long as the simulator is running.
* When the server receives a REQUEST message, it responds to the client with how many clients are on that server. That is, it tells each client the **HIT COUNT**.

The simulator also spawns about 700 client actors.
* Each client is assigned a group ID (random number between 1 and 7)
* Then, waits for a random period of time before it spawns the next client.
* For each client - when spawned, it sends a **REQUEST** message to any one of the 10 servers (random assignment again)

Other actors implemented include 2 file i/o actors that help us output the data we need to generate the graphs. These actors do no pass any messages with other actors.


