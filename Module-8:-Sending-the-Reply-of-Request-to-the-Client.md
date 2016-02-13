Client receives a reply from each node. This process happens automatically, but in this tutorial we have created a command that triggers the reply from the node to the client. 


To get the reply following command is used:  `getreply [clientName]`

<pre>
<b>abft> getreply myclient 1</b>

CLI command entered: getreply myclient 1
Reply for the request: {'txnId': 'd5458d2f5eb491c01baeab4b5cb6192e5a7acb59c30104b393deb210bcaa7b02'}
</pre>

<pre>
<b>Alpha</b> sends reply to client
<b>Beta</b> sends reply to client
<b>Gamma</b> sends reply to client
<b>Delta</b> sends reply to client

<b>Client verifies that the nodes are in agreement. When the client receives (f+1) VALID and matching  from different nodes, then it accepts reply as the result of the execution of the request.</b>
</pre>