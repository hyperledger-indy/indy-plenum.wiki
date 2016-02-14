### Creating more nodes

Let's create the second node, Beta.

```
zeno> new node Beta
```

<pre>
Beta listening for other nodes at 127.0.0.1:8003
Beta first time running; waiting for key sharing...
<b>Beta starting key sharing</b>
Beta looking for Alpha at 127.0.0.1:8001
<b>Beta now connected to Alpha</b>
<b>Alpha now connected to Beta</b>
Beta looking for Delta at 127.0.0.1:8007
Beta looking for Gamma at 127.0.0.1:8005
</pre>

Notice the two "now connected" lines above. Now that Beta has been created, Alpha and Beta can connect.

> NOTE: The output for the CLI comes from a subset of entries in send to logs. Alpha and Beta are both running in the same Python process, but they don't know about each other except through the protocol. They may as well be 10,000 miles away. As a result, you'll see output in the CLI that looks redundant. That is because each node is logging it's activity independent of the others. The cli lets us see those lines side by side, but in a real-world implementation, they would all be in their own log files.





> NOTE: If 60 seconds had passed since Alpha was created, Alpha's key sharing would have timed out. Alpha would be able to connect to Beta, but not the other way around. Zeno employs a bi-directional join algorithm that allows either node to initiate the connection when key sharing is enabled.

> The first time a node starts, it automatically key shares. This behavior can be configured. If key sharing times out, and you want to enable it again, you can do it with the following command:

> ```
> zeno> node Alpha keyshare
> ```

Now let's create Gamma.

```
zeno> new node Gamma
```

<pre>
Gamma listening for other nodes at 127.0.0.1:8005
Gamma first time running; waiting for key sharing...
<b>Gamma starting key sharing</b>
Gamma looking for Delta at 127.0.0.1:8007
Gamma looking for Beta at 127.0.0.1:8003
Gamma looking for Alpha at 127.0.0.1:8001
<b>Gamma now connected to Beta</b>
<b>Beta now connected to Gamma</b>
<b>Gamma now connected to Alpha</b>
<b>Alpha now connected to Gamma</b>
</pre>


ELECTION STUFF SHOULD SHOW UP HERE


```
zeno> new node Delta
```

<pre>
Delta listening for other nodes at 127.0.0.1:8007
Delta first time running; waiting for key sharing...
<b>Delta starting key sharing</b>
Delta looking for Beta at 127.0.0.1:8003
Delta looking for Alpha at 127.0.0.1:8001
<b>Delta now connected to Beta</b>
<b>Beta now connected to Delta</b>
<b>Delta now connected to Gamma</b>
<b>Delta now connected to Alpha</b>
<b>Alpha now connected to Delta</b>
<b>Gamma now connected to Delta</b>
Beta completed key sharing
Delta completed key sharing
Alpha completed key sharing
Gamma completed key sharing
</pre>

## Nomination and Election of primary replica starts

> CLI output explanation (list is organised, actual CLI output sequence may differ)
***

**After all the 4 nodes are created, nodes will start adding respective replicas** (A replica is nothing but the copy of state machine on the node, and a node can have multiple such copies)...

_For F faulty nodes (in our case F =1), it must have F+1 copies (also called replicas)_
<pre>
Alpha added replica Alpha:0 to instance 0 <b>(Master Instance) </b>
Alpha added replica Alpha:1 to instance 1 <b>(Backup Instance) </b>
</pre>

**Now node will nominate its replica to become primary if it has not already received a nomination. If it has received a nomination already, it will broadcast that nomination to all other nodes...**
<pre>
Alpha attempting to nominate a replica
Alpha:1 nominating itself as primary
</pre>

**Same steps will be followed by other nodes**
<pre>
Beta added replica Beta:0 to instance 0 (master)
Beta added replica Beta:1 to instance 1 (backup)
Beta:1 nominating itself for instance 1
Beta:0 nominating Gamma:0 for instance 0
</pre>

<pre>
Gamma added replica Gamma:0 to instance 0 (master)
Gamma added replica Gamma:1 to instance 1 (backup)
Gamma:1 nominating Alpha:1 for instance 1
Gamma:0 nominating itself for instance 0
</pre>

<pre>
Delta added replica Delta:0 to instance 0 (master)
Delta added replica Delta:1 to instance 1 (backup)
Delta:0 nominating itself for instance 0
</pre>

_(On CLI, this entire list will be long and unordered because it is an asynchronous operation. Also every time user runs the CLI, a random Primary will be chosen. Below image is for representational purpose only)_
> ![Depiction of Nodes, Instances, Replicas, and Primary at View 0]    (https://api.evernym.com/api24/rest/file/ee11caaf-de11-4de1-9028-5d4fa842bba8/Nodes,%20Instances,%20Replicas,%20Primary.png)


### Now each Node selects a primary replica
<pre>
***
Alpha:0 selected primary Gamma:0 for view no 0
Beta:0 selected primary Gamma:0 for view no 0
Gamma:0 selected primary Gamma:0 for view no 0
...
***
</pre>

****What is a view?**** If the primary of the master instance is found to be malicious, then a new primary is chosen via a new election process, and the view is changed. To know more about ABFTs Monitoring Mechanism and Protocol Instance Change Mechanism of node, go through [Get Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing) 

### End result 
<pre>
Instance 0 is our master instance, and it selects <b>Gamma:0 as a primary replica</b> 
</pre>