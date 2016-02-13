### Following is the method for sending a message from client to node: 
`sendmsg <clientname> <message>`

_(CLI output explanation in an organised format)_

<b>abft> `sendmsg myclient {"we":"so cool"}`</b>

<Pre>
Request submitted. Request ID: 1
</Pre>

### Client sends the request to each node...

To know more, go through the protocol overview in detail [Getting Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing)

(Source: <a href="http://pakupaku.me/plaublin/rbft/5000a297.pdf" target="_blank">RBFT: Redundant Byzantine Fault Tolerance</a>)
***

<pre>
<b>Alpha</b> received request 1 from <b>myclient</b>
<b>Beta</b> received request 1 from <b>myclient</b>
<b>Delta</b> received request 1 from <b>myclient</b>
<b>Gamma</b> received request 1 from <b>myclient</b>
</pre>

**When reception of messages from the client, nodes send the acknowledgement to the client**
<pre>
Client <b>myclient</b> got msg from node <b>AlphaC</b>: {'op': 'REQACK', 'reqId': 1}
Client <b>myclient</b> got msg from node <b>BetaC</b>: {'op': 'REQACK', 'reqId': 1}
Client <b>myclient</b> got msg from node <b>DeltaC</b>: {'op': 'REQACK', 'reqId': 1}
Client <b>myclient</b> got msg from node <b>GammaC</b>: {'op': 'REQACK', 'reqId': 1}
</pre>

### Now each node execute a 3 Phase Commit Protocol to order request
> ![3 Phase Commit Protocol](https://api.evernym.com/api24/rest/file/98292bb7-4e2f-439f-bf12-87036b003a36/COMMIT.png)

**1. Each Node Sends a PROPAGATE to other nodes**
***
<pre>
<b>Beta</b> propagating request 1 from <b>myclient</b>
<b>Delta</b> propagating request 1 from <b>myclient</b>
<b>Gamma</b> propagating request 1 from <b>myclient</b>
<b>Alpha</b> propagating request 1 from <b>myclient</b>
</pre>


**2. All Primary replicas sends a PRE-PREPARE message to all the non primary replicas of their instance.**

***

<pre>
<b>Delta:1</b> sending PREPREPARE
<b>Beta:0</b> sending PREPREPARE <b>And so on…</b>
</pre>

> ![](https://api.evernym.com/api24/rest/file/1600b36d-33bb-4004-9ede-cb1fe33173dc/PRE-prepare.png)

**3. Each replica will receive a PREPARE messages from distinct replicas of the same protocol instance**

_Primary will receive 3 PREPARE and non replica will receive 2 PREPARE_

***

<pre>
<b>Gamma:1</b> sending PREPARE
<b>Beta:1</b> sending PREPARE
<b>Delta:0</b> sending PREPARE
<b>Gamma:0</b> sending PREPARE
...<b>And so on…</b>
</pre>

> ![Prepare](https://api.evernym.com/api24/rest/file/ab405e01-fcf4-476c-ae4d-45cf8da57802/Prepare.png)

**4. Each replica will receive a COMMIT messages from distinct replicas of the same protocol instance**

_Primary will receive 3 COMMIT and non-replica will receive 3 COMMIT_

***

<pre>
<b>Beta:1</b> sending COMMIT
<b>Delta:1</b> sending COMMIT
<b>Gamma:0</b> sending COMMIT
<b>Gamma:1</b> sending COMMIT
<b>Beta:0</b> sending COMMIT
<b>Delta:0</b> sending COMMIT
<b>And so on…</b>
</pre>

<pre>
Gamma:1 sending ORDERED
Beta:1 sending ORDERED
Delta:0 sending ORDERED
Delta:1 sending ORDERED
Gamma:0 sending ORDERED
Beta:0 sending ORDERED
</pre>

### Client receives a reply from each node. 

<pre>
a. Client <b>myclient</b> got msg from node <b>DeltaC</b>: {'op': 'REPLY', 'viewNo': 0, 'reqId': 1, 'result': {'txnId': 'd5458d2f5eb491c01baeab4b5cb6192e5a7acb59c30104b393deb210bcaa7b02'}}

b. Client <b>myclient</b> got msg from node <b>GammaC</b>: {'op': 'REPLY', 'viewNo': 0, 'reqId': 1, 'result': {'txnId': 'd5458d2f5eb491c01baeab4b5cb6192e5a7acb59c30104b393deb210bcaa7b02'}}

c. Client <b>myclient</b> got msg from node <b>BetaC</b>: {'op': 'REPLY', 'viewNo': 0, 'reqId': 1, 'result': {'txnId': 'd5458d2f5eb491c01baeab4b5cb6192e5a7acb59c30104b393deb210bcaa7b02'}}
</pre>
<b>_Client verifies that the nodes are in agreement. When the client receives (f+1) VALID and matching  from different nodes, then it accepts reply as the result of the execution of the request._</b>