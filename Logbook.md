-*- eval: (git-auto-commit-mode 1) -*-

This page records a log of the team’s work, thinking, discussions, pains, joys,
events, and experiences that happen on a daily basis. It’s supposed to be a kind
of [Stream of
consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can
later be searched, analyzed, reviewed in more formal retrospectives.

## 2021-03

### 2021-03-02

* Slack discussions
  - idea of a team log: related to zettelkasten, roam research principles (knowledge sharing, linking) -> positive reponse, let's do it
  - where to document? confluence vs. github wiki; online, collaborative editing vs. proper markup + editor support -> *Decision*: We will use github wiki for the log for now as it's something we will edit / write often and that's easier from an editor.
  - monorepo vs. multiple repos? *Decision:* mono-repo all the way
  - argued on the rationale behind the `wait` close in the `on (ReqTx, tx)` handler of the head protocol => allows for parties to wait for in-flight transactions which may happen due to the very concurrent nature of the protocol. 
  - challenging the idea of representing the hydra head protocol as state machines. The protocol feels more like an event machine with event handlers reacting to specific messages.
* SN: research into node-to-node IPC of the cardano-node
  - Design documents: [network-design](https://hydra.iohk.io/build/5657770/download/1/network-design.pdf) and [network-spec](https://hydra.iohk.io/build/1011577/download/1/network.pdf)
  - outlines requirements and design decisions; a lot related to hard real-time and adversarial behavior of nodes (e.g. DoS)
  - as for code, `txSubmissionOutbound` looks related to what we will be doing in Hydra, i.e. it retrieves tx from a mempool and responds with them in the `txSubmission` protocol

### 2021-03-01

* Meetings with the extended “team”: Had a discussion with Philipp Kant and then daily check-in with @Sebastian Nagel and @Matthias Benkort, mostly high level discussions about the project, what would be our first steps, what short-term goals would look like.
  - discussing “competition”,
    + https://lightning.network/ 
    + https://docs.ethhub.io/ethereum-roadmap/layer-2-scaling/plasma/ : seems more like a framework than a protocol as the actual consensus is defined upon communications initiation

* AB: Created IOHK specific handle on Github, abailly-iohk and joined private repos for hydra

* AB: Going through the Hydra paper again, trying to build a somewhat detailed view of the various steps of the protocol in order to try to map that to future components/services/actors/things focusing on “simple” protocol first should be way enough to get us plenty of work in the next months

* AB: Thoughts on things we could start working on soonish:
  - Setting up a dedicated testnet of “hydra” nodes: Could be as simple as starting up with a bunch of plain cardano nodes with random TXs generators, the important thing being that we set up a running network early on and then deploy whatever implementation we build on this always-on network
  - Reap out a “model” from Hydra simulator code and use it as a generator and oracle to test our implementation
  - Setup a way for hydra nodes to talk to each other directly
  
* SN: reviewed hydra-sim protocol logic
  - `handleMessage` is the central part which does a `State -> Message -> Decision/State` transformation
  - mixes Node state (e.g. confirmed utxo) with protocol state (i.e. message responses)
  - also: "invalid" tx vs. invalid protocol state transitions
  - many guards, remind me of structured operations semantics (SOS) rules -> ledger rules are also done that way?
