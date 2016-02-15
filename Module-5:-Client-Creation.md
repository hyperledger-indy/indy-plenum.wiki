Let's create a client.

```
zeno> new client Ralph
```

<pre>
Client initialized with the following node registry:
    AlphaC listens at 127.0.0.1 on port 8002
    BetaC  listens at 127.0.0.1 on port 8004
    GammaC listens at 127.0.0.1 on port 8006
    DeltaC listens at 127.0.0.1 on port 8008
...
</pre>

Notice that the registry is a bit different for a client. The node name has a letter 'C' appended to it, and the ip address is different. This is because every node has two network interfaces, one for communicating with nodes, and one for communicating with clients.

<pre>
...
Ralph listening for other nodes at 127.0.0.1:8101
Ralph looking for AlphaC at 127.0.0.1:8002
Ralph looking for GammaC at 127.0.0.1:8006
Ralph looking for DeltaC at 127.0.0.1:8008
Ralph looking for BetaC at 127.0.0.1:8004
Ralph now connected to AlphaC
Ralph now connected to GammaC
Ralph now connected to DeltaC
Ralph now connected to BetaC
</pre>

A client in Zeno uses the same secure protocol for connecting to nodes as the nodes use to communicate with each other. In addition to secure communication between a client and the nodes, a client digitally signs its transactions. In order for that signature to be verified, the verification key should be securely bootstrapped into the consensus pool using an out of band mechanism. Several strategies exist for bootstrapping clients. For example, an existing client, trusted and authenticated by the consensus pool, could on-board a new client by submitting the new client's verification key to the consensus pool. For the purposes of demonstration, the cli bootstraps the client's identifier and verification key directly into the node's client authenticator.

> NOTE: The client doesn't necessarily need to connect to every node. It could safely submit transactions and receive replies with **`f + 1`** nodes. In this case with **`f = 1`**, it could send it to only 2 nodes. However, sending it to all nodes offers redundancy.