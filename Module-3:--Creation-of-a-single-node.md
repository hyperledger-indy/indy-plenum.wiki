Node is any computer that is connected to a computer network. A new node can be created using the command: `new node nodeName*`
```
zeno> new node Alpha
```
You should see something like this:

<pre>
Alpha listening for other nodes at 127.0.0.1:8001
Alpha first time running; waiting for key sharing...
<b>Alpha starting key sharing</b>
Alpha looking for Gamma at 127.0.0.1:8005
Alpha looking for Delta at 127.0.0.1:8007
Alpha looking for Beta at 127.0.0.1:8003
</pre>

Notice the bold line above. Key exchange is an important part of secure interactions. There are multiple key exchange strategies. One simple one is a 'key sharing party,' where the nodes have a coordinated time to securely exchange keys. For the CLI, we're employing a simple key exchange scheme where there is a 60-second window for keys to be exchanged. If a key exchange times out, we'll have to explicitly start a key exchange, but we'll cover that later.

Other strategies exist, including one where the verification key for each node is known ahead of time. Zeno can handle multiple consensus pool bootstrapping and key exchange strategies.

* A note about the CLI. The CLI is asynchronous. There is a message loop running in the background that services any nodes and clients that are created. As a result, the activity is shown above the prompt. And don't worry if the order seems off. In an asynchronous consensus protocol, the ordering of things can vary where it isn't important.
