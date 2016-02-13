In this tutorial, we will stand up a very small consensus pool consisting of four independent nodes. _(Four is the minimum number of nodes required for a consensus pool that can tolerate one malicious or non-performing node.)_ In this tutorial, we will demonstrate the process of initial bootstrapping (including key sharing), creation of Replicas, and the election of Primaries for each Instance. We will then see how a client is bootstrapped, how it can send a request to the pool, how the individual nodes propagate the requests and execute the request using a three-phase commit. 

This tutorial assumes that you have a basic understanding of distributed systems, and a little knowledge of terms used in the BFT protocols. If not, then We recommend going through [Getting Started](https://docs.google.com/document/d/1MtGYbf9EtIGKHZ8g_RaoXVutegTnXu2Lzb09mJGtyxA/edit?usp=sharing) doc before jumping on to this tutorial.

![ABFT Model](https://api.evernym.com/api24/rest/file/292fa197-9104-4176-87f8-4f75e30f28cd/ABFT_Schema.png)

**Some of the key points to remember:**

* At most **`f = ⌊(N-1)/3⌋ nodes`** (physical machines) are faulty, i.e. lower bound of (N-1)/3  e.g If **`Nodes (N) = 4`**, then **faulty node `(f) = 1`**
* Each node runs f+1 protocol instances. If there are 4 nodes, then faulty node(f) = 1 and protocol **instances will be 2**

**For ABFT to correctly work it is important that at least one “correct” node receives the client request. For this reason, the client should send to at least f + 1 nodes.**
