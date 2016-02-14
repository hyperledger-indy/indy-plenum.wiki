In this tutorial, we will stand up a very small consensus pool consisting of four independent nodes. _(Four is the minimum number of nodes required for a consensus pool that can tolerate one malicious or non-performing node.)_ In this tutorial, we will demonstrate:

1. initial bootstrapping (including key sharing)
1. creation of Replicas,
1. the election of Primaries for each Instance,
1. bootstrapping a client,
1. client submitting a request, 
1. nodes propagating the request,
1. nodes execute the request using a three-phase commit, and
1. nodes replying to the client

This tutorial assumes that you have a basic understanding of Byzantine Agreement, and a little knowledge of terms used in BFT protocols. If you're finding you need a bit more information on the protocol, feel free to go through the [Getting Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing) document.

![ABFT Model](https://api.evernym.com/api24/rest/file/292fa197-9104-4176-87f8-4f75e30f28cd/ABFT_Schema.png)

#### Some protocol definitions and rules:

_Don't worry if you don't fully understand the first time through; a full understanding isn't required to see it in action. Just refer back to this list if you need to as you go through the tutorial._

* A **node** is a physical machine that holds one replica per instance. The nodes are known to each other, and a registry of known nodes is shared before starting a consensus pool.
* A **consensus pool** is a collection of nodes that execute requests a submitted by **clients**, pursuant to the rules of the protocol.
* A **replica** is one node's representative to an instance. A replica lives at the intersection of a node and a protocol instance. It lives on one node, and is dedicated to one and only one instance.
* A protocol **instance** is a logical construct that spans across all nodes, consisting of a replica from every node. Only one instance is the "Master" at a time.
* One replica per instance must be a Primary, and that replica is decided in an election.
* A node cannot have more than one Primary replica.
* At most **`f = (N-1)/3`** nodes are faulty, i.e. lower bound of (N-1)/3  e.g If nodes **`N = 4`**, then the max number of faulty nodes is **`f = (4-1)/3 = 1`**.
* From the other perspective, the number of nodes needed to tolerate **`f`** faulty nodes is **`N = 3f + 1`**.
* Each node runs **`f + 1`** protocol instances. If there are nodes **`N = 4`**, then faulty nodes **`f = 1`** and protocol instances will be **`i = 1 + 1 = 2`**.
* Almost every decision made in the protocol is made through consensus of a quorum of replicas. Given that **`f`** is the maximum number of faulty nodes, the number required for a quorum is **`q = N - f`**. Given from above that **`N = 3f + 1`**, through substitution we can see that **`q = (3f + 1) - f`**. Simplified, we see that a quorum is **`q = 2f + 1`**.
* A client submits requests to all nodes, but through Propagation, it only needs to send it to **`f + 1`** nodes.
* A client can trust a reply is correct if it gets replies from at least **`f + 1`** nodes, and the replies are consistent.


**For ABFT to correctly work it is important that at least one “correct” node receives the client request. For this reason, the client should send to at least f + 1 nodes.**
