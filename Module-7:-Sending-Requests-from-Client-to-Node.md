### Following is the method for sending a message from client to node: 
`sendmsg <clientname> <message>`

_CLI output explanation in an organised format)_

<Pre>
<b>abft> sendmsg myclient {"we":"so cool"}</b>

Request submitted. Request ID: 1
</Pre>

### Client sends the request to each node...

To know more, go through the protocol overview in detail [Getting Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing)

***

<pre>
<b>Alpha </b> received CLIENT message: Request: {'operation': 'mymessage', 'reqId': 1, 'clientId': 'myclient', 'signature': 'D68qfa840LlkgavHvmY8rTBmoMkaAvkA6+0Cd1BZvisXzSLTwaOWeB/n+tv2biQGytQa5Bxj8ktYhAJ32h5dBQ}
<b>Beta </b> received CLIENT message: Request: {..
<b>Gamma </b> received CLIENT message: Request: {... <b>And so on…</b>
</pre>

### Now each node execute a 3 Phase Commit Protocol to order request
> ![3 Phase Commit Protocol](https://api.evernym.com/api24/rest/file/98292bb7-4e2f-439f-bf12-87036b003a36/COMMIT.png)

**1. Each Node Sends a PROPAGATE to other nodes**
***

<pre>
<b>Beta</b> received node message from <b>Alpha</b>: PROPAGATE(request={'operation': 'mymessage', 'reqId': 1, 'clientId': 'myclient', 'signature': 'D68qfa840LlkgavHvmY8rTBmoMkaAvkA6+0Cd1BZvisXzSLTwaOWeB/n+tv2biQGytQa5B)

<b>Gamma</b> received node message from <b>Alpha</b>: PROPAGATE(request={'operation': 'mymessage', 'reqId': 1, 'clientId': 'myclient', 'signature': 'D68qfa840LlkgavHvmY8rTBmoMkaAvkA6+0Cd1BZvisXzSLTwaOWeB/n+tv2biQGytQa5)

<b>Gamma</b> received node message from <b>Beta</b>: PROPAGATE(request={'operation': 'mymessage', 'reqId': 1, 'clientId': 'myclient', 'signature': 'D68qfa840LlkgavHvmY8rTBmoMkaAvkA6+0Cd1BZvisXzSLTwaOWeB/n+tv2biQGytQa5B)

<b>Alpha</b> received node message from <b>Beta</b>: PROPAGATE(request=...<b>And so on…</b>
</pre>


**2. All Primary replicas (In our case Alpha:0 and Beta:1) sends a PRE-PREPARE message to all the non primary replicas of their instance.**

_i.e Alpha will send PRE-PREPARE to its replicas Beta:0, Gamma:0, Delta:0_

_Beta will send PRE-PREPARE to its replicas Alpha:1, Gamma:1, Delta:1_


***

<pre>
<b>Gamma</b> received node message from <b>Beta</b>: PREPREPARE(instId=0, viewNo=0, ppSeqNo=1, clientId='myclient', reqId=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>Delta</b> received node message from <b>Beta</b>: PREPREPARE (instId=0….

<b>Alpha</b> received node message from <b>Beta</b>: PREPREPARE (instId=0…. <b>And so on…</b>
</pre>
<pre>
<b>Beta</b> received node message from <b>Alpha</b>: PREPREPARE(instId=1, viewNo=0, ppSeqNo=1, clientId='myclient', reqId=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>Gamma</b> received node message from <b>Alpha</b>: PREPREPARE(instId=1..

<b>Delta</b> received node message from <b>Alpha</b>: PREPREPARE(instId=1, v.. <b>And so on…</b>
</pre>
> ![](https://api.evernym.com/api24/rest/file/1600b36d-33bb-4004-9ede-cb1fe33173dc/PRE-prepare.png)

**3. Each replica will receive a PREPARE messages from distinct replicas of the same protocol instance**

_Primary will receive 3 PREPARE and non replica will receive 2 PREPARE_

***

<pre>
<b>Delta</b> received node message from <b>Gamma</b>: PREPARE(instId=0, viewNo=0, ppSeqNo=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>Alpha</b> received node message from <b>Gamma</b>: PREPARE(instId=0, viewNo=0, ppSeqNo=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>Beta</b> received node message from <b>Gamma</b>: PREPARE(instId=0, viewNo=0, ppSeqNo=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5') <b>And so on…</b>
</pre>
> ![Prepare](https://api.evernym.com/api24/rest/file/ab405e01-fcf4-476c-ae4d-45cf8da57802/Prepare.png)

**4. Each replica will receive a COMMIT messages from distinct replicas of the same protocol instance**

_Primary will receive 3 COMMIT and non-replica will receive 3 COMMIT_

***

<pre>
<b>Alpha</b> received node message from <b>Delta</b>: COMMIT(instId=0, viewNo=0, ppSeqNo=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>Beta</b> received node message from <b>Delta</b>: COMMIT(instId=0, viewNo=0, ppSeqNo=1, digest='c1c529a113dc829ada82e2c4a67c34438577ed30724c37f1c38dc4123e1a23d5')

<b>And so on…</b>
</pre>