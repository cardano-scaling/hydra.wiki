# Notes on "Introduction to the design of data diffusion and Networking on Cardano Shelley"

This is mostly paraphrasing/summarizing the document the way I (AB) understood it.

- The document goes into great details, sometimes repeating itself in different places, on the rationale behind the decisions made while building the network/consensus layer of Shelley
- The key constraints arise from the PoS protocol itself:
  - Nodes participating in the consensus protocol forge blocks according to their _stakes_, eg. amount of ADA they own, taking turn in a way that's deterministically computed from the current state of the chain
  - This means that nodes need to have an up-to-date chain, hence blocks dissemination must happen fast enough to reach all nodes participating in the consensus before the next block is forged in order to prevent unwanted forks
  - Current requirements are that blocks be created every 20s (this is a function of slot length and percentage of productive slots)
  - And on top of that are strong security constraints to prevent things like:
    - Eclipse attack: A node is cut from the mainchain by a network of attackers which feed it malignant information
    - Sybil attack: similar to the above?
    - DOS attack: adversarial nodes overloading a node's resources to prevent it to participate in the consensus
    - splitbrain
    - ...
- The connections need to be _stateful_ in order for the node to adapt its behaviour to the state of its connections with its peers
  - It's also _pull-based_: A node connects to a peer and request information from it depending on decisions it takes locally. This also allows by-passing firewall restrictions
  - Peers are untrusted, so everything they send should be verified
- It's infeasible to implement what's required by the consensus theoretical protocol, namely multicast/broadcast diffusion. In practice, information is sent to a limited set of peers which themselves send them to their own peers. It is expected the set of active connections makes the network fully connected with a limited diameter (5-6 ?)
  - There might be interesting links to be made with network science as the topology of the network is unlikely to be a random graph, but more probably a graph following a power law distribution (eg. a small number of highly connected nodes with a long tail of nodes with low connections) see https://barabasi.com/book/network-science
  - Nodes can act merely as _relays_, eg. to protect sensitive PoS participating nodes from being exposed to the internet: The PoS nodes connect to the relay node which is visible
- The network stack is implemented on top of TCP to provide ordering and (more) secure delivery of messages. It basically goes that way:
  - node gets an initial list of peers to connect to
  - it connects to those peers and maintains state about those peers locally (that's the _stateful_ part of the cardano networking)
  - on top of each connection, it runs a [multiplexer](https://github.com/input-output-hk/ouroboros-network/tree/master/network-mux) that itself handles several [typed protocols](https://github.com/input-output-hk/ouroboros-network/tree/master/typed-protocols) instances
  - peers are classified in different sets: cold, warm and hot, depending on various QoS and observations made by the node while communicating with them. This allows the node to adapt its connections and resousrces consumption level, for example dropping unresponsive or faulty nodes
- Network code can "transparently" provide [pipelining](https://en.wikipedia.org/wiki/Protocol_pipelining) on top of an existing protocol type thus speeding up delivery of messages and increasing throughput even with high latency.
  - note that HTTP/2 provides [multiplexing](https://developers.google.com/web/fundamentals/performance/http2) which is similar

## Consequences for Hydra

- We could reuse the same networking layer for Hydra when interconnecting hydra nodes
- OTOH, given Hydra would be closer to applications than the mainchain and requires secured communication channels, it might make sense to reuse a more standard protocol, eg. HTTP with TLS
- The typed protocols seem very useful as a way to embed the details of the protocol in the type system without dealing with nitty-gritty details of actual communications
