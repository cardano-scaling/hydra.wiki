# Technical Architecture

> This document is constant work-in-progress which serves as raw material for more formal documents that would be published as part of the release lifecycle of Hydra node.

## Principles

> **TODO**: This should really be [ADRs](https://adr.github.io/)?

### Reactive core

At its heart the hydra-node is a reactive loop that:
1. Consumes _input events_ sequentially from an internal queue,
2. Applies each _event_ to the current _state_ yielding potentially an _updated state_ and a sequence of _effects_,
3. Execute each _effect_ sequentially.

This design is basically identical to React's [redux](https://react-redux.js.org/) behaviour which in turn is inspired by [The Elm Architecture](https://guide.elm-lang.org/architecture/) which itself is a simplification of [Functional Reactive Programming](https://en.wikipedia.org/wiki/Functional_reactive_programming) principles.

### Asynchronous Duplex Client API

The _reactive_ nature of the Hydra node means _Request-response_ paradigm is not a good fit to provide a _Client API_: Clients input a _stream_ of _commands_ to a node which in turns issues a stream of _responses_ representing the observable outcome of previous commands and interaction with peers in the network.

Therefore, the main API is exposed using the [Websocket](https://datatracker.ietf.org/doc/html/rfc6455) protocol with inputs and outputs conforming to some textual representation of `Command`s and `Result`s.

> **TODO**: Rename ClientRequest -> Command and ClientResponse -> Result to be consistent?

This implies client software should be implemented accordingly and most notably cannot rely on any kind of synchronous response to give feedback to potential users or higher-level clients.

> **COMMENT(SN)**: These responses might also be sent unfacilitated by a client, e.g. when some other hydra-node initializes a Head and "your" hydra-node sees that init transactions on chain, it would send a response indicating such without an explicit request

### Effects

* Effects pertaining to the Hydra domain are implemented using the [Handle](https://jaspervdj.be/posts/2018-03-08-handle-pattern.html) pattern
* System-level effects and general IO are used via the [io-sim-classes](https://github.com/input-output-hk/ouroboros-network/tree/master/io-sim-classes) package which provides typeclasses abstracting over basic IO operations.
* Instantiation to concrete IO is pushed at the outermost layers

### With-pattern for Duplex Channels

* _With pattern_ or _bracket pattern_ is a functional programming idiom, a particular instance of _Continuation-Passing Style_, whereby one component that controls some resource that is consumed by another component of the system, is created via a function that takes as argument a function consuming the resource, instead of returning it.
* We use this pattern to provide implementations of various interfaces to components of the system with which the Node exchanges messages:
  ```


## Hydra Node

The following diagram represents the internal structure of the HydraNode and the interactions between its components.

![](hydra-components.jpg)

**Legend**:
- Grayed boxes represent components which are not developed yet
- Black boxes represent components which are expected to be used as _black box_, eg. without any knowledge of their inner workings.
- Arrows depict the flow of data (Requests, messages, responses...)
- We represent some components that are not part of the Hydra node proper for legibility's sake

### Hydra Node

* The [HydraNode](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Node.hs) is a handle to all other components' handles
* This handle is used by the main loop to `processNextEvent` and `processEffect`

### Head Logic

* It implements the Head Protocol's _state machine_ as a _pure function_.
* The protocol is described in two parts in the [Hydra paper]():
  * One part detailing how the Head deals with _clients input_, eg. [ClientRequest](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Logic.hs#L47):
    ![](hydra-head-protocol-client.png)
  * Another part detailing how the Head reacts to _peers input_ provided by the network, eg. [HydraMessage](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Logic.hs#L68):
    ![](hydra-head-protocol-network.png)

### OnChain Client

* The OnChain client implements the _Head-Chain Interaction_ part of the protocol:
  ![](hydra-head-chain-interaction.png)
* Incoming and outgoing on-chain transactions are modelled as an [OnChainTx](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Logic.hs#L77) data type that abstracts away the details of the structure of the transaction.
* The `ChainEffect` produced by the Head Logic's state machine contains representing a transaction to be posted on-chain. The node delegates the actual posting of the transaction to a `OnChain` handle wrapping a single `postTx` function.
* Incoming transactions from the chain are handled using a similar _Callback_ function which is passed to the actual _chain client_ upon initialisation of the node.
  * Typically, this function wraps incoming `OnChainTx` as `ChainEvent` and put them into the _Event queue_

### Network

### Head State

* The main component of the Head is an interface to the [Ledger](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Ledger.hs) which allows the head to maintain and update the state of _Seen_ or _confirmed_ transactions and UTxOs according to its protocol.

### Logging

* Structured logging is implemented using [IOHK monitoring framework](https://github.com/input-output-hk/iohk-monitoring-framework) which provides backend for [contra-tracer](https://hackage.haskell.org/package/contra-tracer) generic logging
* Each component defines its own tracing messages as a datatype and they are aggregated in the [HydraLog](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Logging/Messages.hs) datatype. Specialized `Tracer`s can be passed around from the top-level one using `contramap` to peel one layer of the onion
* Configuration of the main tracer is done via the [withTracer](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Logging.hs) wrapper function

### Monitoring

* Metrics and monitoring are piggy-backed on tracing events:
  * Monitoring collection is configured at start of the hydra-node
  * Traced events can be interpreted as contributing to some specific metric value without trace producers needing to be aware of how this process happens
* Metrics are exposed using [Prometheus](https://prometheus.io/docs/instrumenting/exposition_formats/) format over URI `/metrics` from an HTTP server started on a configurable port.

## Chain Client & Smart Contracts

### Hydra Plutus Smart Contracts

### Mock Chain
