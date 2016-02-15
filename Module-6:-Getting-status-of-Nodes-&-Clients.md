We can check the status of clients and nodes.
```
zeno> status
```

<pre>
The following nodes are up and running: 
Alpha
Beta
Delta
Gamma
The following clients are up and running: 
Ralph
</pre>

We can also see the status of a specific client.

```
zeno> status client Ralph
```

<pre>
Status for client: Ralph
    age (seconds): 45
    connected to: GammaC, DeltaC, BetaC, AlphaC
    identifier: Ralph
    verification key: b'5ae1f81394426a1c81c6ecface1b98b016145608fee0b030d5db7d7d0daa92fa'
    submissions: 0
</pre>


We can also see the status of a specific node.

```
zeno> status client Alpha
```

<pre>
Status for node: Alpha
    status: started
    age (seconds): 185
    connected nodes: Delta, Beta, Gamma
    connected clients: Ralph
    client verification keys: {'Ralph': b'5ae1f81394426a1c81c6ecface1b98b016145608fee0b030d5db7d7d0daa92fa'}
</pre>

Please notice Ralph's verification key is known by Alpha. Client verification keys were discussed in [6. Client creation](https://github.com/evernym/Zeno/wiki/6.-Client-Creation)

