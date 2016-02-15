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

<pre>
abft> status client Ralph
Status for client: Ralph
    status: 2
    age (seconds): 1252
    connected to: AlphaC, GammaC, DeltaC, BetaC
    identifier: Ralph
    verification key: 9C/O9IrTgI9Cd/G9vqwa+1SRWXIqi8nLx8usaNl59PQ=
    submissions: 0
</pre>
