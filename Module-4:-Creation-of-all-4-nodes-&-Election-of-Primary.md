### Similar to node Alpha, we will create 3 more nodes - Beta, Gamma and Delta

**abft>` new node Beta`**
<pre>
...
Beta connected to Alpha
Alpha connected to Beta 
<b>Nodes Gamma, and Delta are unreachable, will continue to retry in the background...</b>
</pre>

**abft> `new node Gamma`**
<pre>
…
Gamma connected to Alpha
Gamma connected to Beta
Alpha connected to Gamma
Beta connected to Gamma
<b>Node Delta is unreachable, will continue to retry in the background...</b>
</pre>

**abft> `new node Delta`**
<pre>
…
Delta connected to Alpha
Delta connected to Beta
Delta connected to Gamma
Alpha connected to Delta
Beta connected to Delta
Gamma connected to Delta
</pre>

### Addition of Replicas on each Node

> CLI output explanation (list is organised, actual CLI output sequence may differ)
***

After all the 4 nodes are created, nodes will start adding respective replicas (replica is nothing but the copy of state machine on the node, and a node can have multiple such copies)...

_For F faulty nodes (in our case F =1), it must have F+1 copies (also called replicas)_
<pre>
Alpha added replica Alpha:0 <b>(Master Instance) </b>
Alpha added replica Alpha:1 <b>(Backup Instance) </b>
</pre>

Now node will nominate its replica to become primary if it has not already received a nomination. If it has received a nomination already, it will broadcast that nomination to all other nodes...
<pre>
Alpha attempting to nominate a replica
Alpha:1 nominating itself as primary
</pre>

Same steps will be followed by other nodes
<pre>
Beta added replica Beta:0
Beta added replica Beta:1
Beta attempting to nominate a replica
Beta:1 nominating itself as primary
...
</pre>

> ![Depiction of Nodes, Instances, Replicas, and Primary at View 0]    (https://api.evernym.com/api24/rest/file/ee11caaf-de11-4de1-9028-5d4fa842bba8/Nodes,%20Instances,%20Replicas,%20Primary.png)

### Nomination and Election process

<b>a. Now each node sends a message and NOMINATES a  random replica as  Primary </b>

****What is a view?**** If the primary of the master instance is found to be malicious, then a new primary is chosen via a new election process, and the view is changed. To know more about ABFTs Monitoring Mechanism and Protocol Instance Change Mechanism of node, go through [Get Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing) 
 
_(Showing only selective results from CLI here in this tutorial. On CLI, this list will be long and unordered because it is an asynchronous operation)_

<pre>
Beta received node message from Alpha: NOMINATE(name='Alpha:1', instId=0, viewNo=0)
Gamma received node message from Beta: NOMINATE(name='Beta:0', instId=1, viewNo=0)
Delta received node message from Gamma: NOMINATE(name='Gamma:0', instId=0, viewNo=0)
Alpha received node message from Delta: NOMINATE(name='Delta:1', instId=1, viewNo=0)
Alpha received node message from Delta: NOMINATE(name='Beta:0', instId=0, viewNo=0)
Beta received node message from Delta: NOMINATE(name='Beta:0', instId=0, viewNo=0) <b>and so on..</b>
</pre>

<b>b. Now each node sends a message and ELECTS a  chosen replica as  Primary</b>
<pre>
Gamma received node message from Beta: PRIMARY(name='Alpha:1', instId=0, viewNo=0)
Delta received node message from Beta: PRIMARY(name='Alpha:1', instId=0, viewNo=0)
Alpha received node message from Beta: PRIMARY(name='Alpha:1', instId=0, viewNo=0)
Beta received node message from Alpha: PRIMARY(name='Beta:0', instId=1, viewNo=0)
Delta received node message from Beta: PRIMARY(name='Beta:0', instId=1, viewNo=0) <b>and so on..</b>
</pre>


### Now each Node sets primary replica
<pre>
***
Alpha:1 **setting primary** to: <b>Alpha:1</b>
Beta:1 setting primary to: <b>Alpha:1</b> so on...
And,
Beta:0 setting primary to: <b>Beta:0</b>
Gamma:0 setting primary to:<b>Beta:0</b>
Alpha:0 setting primary to:<b>Beta:0</b>
...
***
</pre>

### End result 
<pre>
Instance 0 is our master instance, and it selects <b>Beta:0 as a primary replica</b> 
Instance 1 is our backup instance, and it selects <b>Alpha:1 as a primary replica</b>
</pre>