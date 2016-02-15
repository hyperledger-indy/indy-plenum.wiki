We can check the status of clients and nodes.
```
zeno> status
```

<pre>
<b>Following node(s) are up and running: </b>
Alpha
Beta
Gamma
Delta
<b>Following client(s) are up and running: </b>
Ralph
</pre>

We can also see the status of a specific client.

```
zeno> status client Ralph
```

<pre>
Status for client: Ralph
    age (seconds): 12
    connected to: AlphaC, GammaC, DeltaC, BetaC
    identifier: Ralph
    verification key: 9C/O9IrTgI9Cd/G9vqwa+1SRWXIqi8nLx8usaNl59PQ=
    submissions: 0
</pre>
