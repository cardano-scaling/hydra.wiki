# April 2021

## 2021-04-30

:information_source: [Monthly report](https://input-output.atlassian.net/wiki/spaces/HYDRA/pages/2575630462/Monthly+report+-+April+2021)

#### Weekly report

What did the team achieve this week?
* Worked more on plutus contracts, covered most of our use case with and without the Plutus.Contract.Statemachine library
* Digested some experiments we made individually on writing the hydra protocol logic
* Engineering meeting on multi-signatures and identified MuSig2 with schnorr-compatible signatures (includes Ed25519) and a non-interactive additional round to sign things as a good starting point
* Created a monthly report https://input-output.atlassian.net/wiki/spaces/HYDRA/pages/2575630462/Monthly+report+-+April+2021

What are the main goals to achieve next week?
* Formulate a demonstrative use case which we'll use during prototype development (e.g. poker game)
* Re-imagine our integration test suite and work our way from the outside in to implementing a hydra-node prototype

#### Plutus Experiment Report

- summarize experience about the eUTXO model, using Hydra as an interesting use case
- how does it work, what you put in context, how to build TX
- what's difficult in Plutus, backward validation, feels like a lot of duplication (on-chain code is close to off-chain), sufficiently common to be a pain to maintain but sufficiently different ot have 2 code bases
- need to see Lars' video again? -> introduction
- multiple contracts? => non-trivial validators
  - contract state-machine
  - package everything in a single validator, is it a good idea? Is it even possible?
  - design practice ? multiple validators => multiple addresses or single validator => multiple branches
  - ambivalency between building tx and validate tx => feels like double work, confusing on/off-chain
  - blurring the line is hard but there's redundancy by keeping it separate
  - // with isomorphic JS => doable, but does it really payoff? useful for serialising stuff but does it really pays in the application dev?
  - nice analogy
  - arguments against sharing types/code between layers (generating FE code from BE code...)
- Lars explained why `INLINEABLE` is needed => TH is used to compile Plutus and the whole expression needs to be pulled in for compilation
- Why is plutus not compileed in a separate step?
  - interleaved magically inside Haskell?
  - could be a "main" function and pass that to a separate Plutus compiler?
  - sharing should not be the default, sharing types is fine in a closed immutable world
- what about changes in off-chain code? By having "magic" deserialisation/serialisation
  - Plutus is doing the same thing as ASP.Net, GWT for Java -> making everything as a closed world
- think of a life-insurance smart contract? =>
- taking control of the binary formats to preserve backward compatibility -> make everything a ByteString

#### Mob session

Revisiting yesterday's code on `abort`

How do we unit test validators?
- building a ValidatorCtx/ScriptContext for unit testing purpose of specific validators?
- we need some combinators to easily build a Tx that can serve as a context for a specific validator or validators to be run

The onchain and offchain contracts are alreayd too large and complicated to be properly understandable. The tests failure are extremely hard to grok because we are testing a ccomplete trace of execution, and there is not much support to unit tests validators and endpoints apparently?
- Got errors from passing the wrong datum in one contract, `Datum` is an opaque type and we deserialised it in _another contract_ so we ended up with a validation error
- types are checked within the context of a single "contract"?
- How to TDD both on-chain and off-chain contracts?

Struggling to get collectcom validator passing, would passing the `Redeemer` from off-chain code might makes things code simpler?
- the commit validator could check the redeemer passed by the collectcom or abort contains its own output
- in order to things "in parallel", concurrency is captured by tokens being distributed to parties
- lot of ways to construct txs and validators, but not much way to test it
- if a validator is just enough, its easier to write and test
- use FOL to prove the validators? => theorem about the "context" in which the validator runs
- commits can constrain the output of the tx they are consumed
- the commit could only check that it is part of tx where the ouptut is the "right script", hence delegating trust to this script

## 2021-04-29

- Wrapping up [spike](./Spikes#bdd-property-test) on writing BDD-style tests for Hydra Node(s) combined with Property-Based Testing in order to drive our design and development of the nodes


## 2021-04-28

#### Engineering meeting

- Inigo prepared a [document](https://github.com/input-output-hk/hydra-poc/wiki/Multi-signatures) with multiple constructions
- Multisig glossary
  - Pairing = scheme that relies on pairing means that it is not Schnorr-compatible.
  - Schnorr-compatible = verification procedure of the signature is the same as the one used for Ed25519  (analogous to how extended vs non-extended keys work on mainchain)
  - Commitment = a random nonce generated and shared by each participant, for *every* signature.
- Trade-offs regarding multi-signatures algorithms
  - Interactive rounds vs non-interactive rounds (interactive = members must exchanges commitments)
    - Schnorr-compatible schemes require however multiple rounds of interactions between members. So it makes the Hydra head more complicated (could be done with several rounds of broadcast 'ack')
  - Pairing / Schnorr-compatibility
  - Size of the signatures
  - Complexity of the signature verification
  - Implementation and usage of the scheme
    - Schnorr-compatible scheme are more easily implemented, especially on top of libsodium.
- There's no way to verify cryptographic signatures in on-chain contract at the moment, but validators can verify that transactions do include some specific signatures checked by the ledger.
- Requirements from the node:
  - Using Schnorr-compatible scheme is really nice / bonus
  - Relying on libsodium to implement new multisig primitives is still okay
  - Requiring the use of new crypto libraries is a big deal
- Musig2 seems to be a likely candidate, although it's fairly new and the security proof would have to be checked with more details.


## 2021-04-27

#### AB

In order to complete my ETE tests, I need to modify property checked so that it only takes care of what nodes are sending to the outside world, eg. on-chain TX for the `Init` and `Close` which should contain the final confirmed UTxO set

- Detached some components of Node from being tied to IO and instead use [io-sim-classes](https://github.com/input-output-hk/ouroboros-network/tree/master/io-sim-classes), so that we can use [IOSim](https://github.com/input-output-hk/ouroboros-network/blob/master/io-sim/src/Control/Monad/IOSim.hs) runner to simulate IO
- Got stuck in the Model trying to use `runIOSim` because the `IOSim` monad requires an existential `s` type parameter, eg. like `ST` does, in order to ensure thread safety and local use, so I cannot return paramaterized `Model` with the underlying monad. Solution is probably to return some result independent of the `Model` data type.
- Managed to workaround the existential `s` but now I have a problem with my tests as I need to observe some results from the nodes but I cannot do that because I don't have the nodes available anymore in the outcome of `runModel`. This is actually a good thing as it highlights a flaw in the way the tests are writtent: They should depend on observed behaviour during the run and not on the the nodes which won't exist anymore at the end of the run.
  Next step: Transform the test and model so that it captures the on-chain transactions sent by the nodes and accumulate those in the state so that the final proeprty check is independent on having an interface over each node.
The `Model` is setup but still need to flesh out actual work to handle various actions, and fill in the mocks to handle inter-node and on-chain communications
- At first, I can have `HydraNetwork` not relay messages and only ensure the `OnChainClient` propagates `Init` and `Close` to both nodes?
- handling `NewTx` is pretty straightforward, just need to issue the command to the `Node`, no need to care about serialization and what not as everything is in RAM
- My idea is that `Init` callback should propagate the initial UTxO set to each node, and `Close` will introspect the nodes to retrieve their current UTxOs and store them in the HEad State
- When this error surfaces, it's kinda scary as it means I don't really understand how TX generation works:
  ```
           Exception thrown while showing test case: 'FatalError {fatalErrorMessage = "Should not happen as the tx is guaranteed to be valid?"}'
  ```
  This certainly warrants more discussions with the ledger team in order to fully understand how to use the generators
- Interestingly, the test now triggers an `undefined` inside the Node's code proper:
  ```
          Exception thrown while showing test case:
             Prelude.undefined
             CallStack (from HasCallStack):
               error, called at libraries/base/GHC/Err.hs:79:14 in base:GHC.Err
               undefined, called at src/Hydra/Ledger.hs:42:25 in hydra-node-0.1.0-inplace:Hydra.Ledger

  ```
- Replaced the `undefined` in `Ledger` with a default value which previously was built inside the `Model`. I moved the corresponding function to `Ledger` where it makes sense, allowing us to "easily" build a `LedgerState` from `Utxo`.
  I now have another error from the Node:
  ```
           Exception thrown while showing test case: 'FatalError {fatalErrorMessage = "TODO: Not in OpenState"}'
  ```
  which is interesting as it points to the missing parts of the `Node`'s logic!
- I should also implement basic shrinking of the `Actions` in order to reduce noise in the trace and get the simplest errors first
  Also, the property and generator are pretty naive, which is fine as the current `Model` is simple. The actions generation should be interleaved with execution and not completely produced up-front as it makes double work when it comes to defining what actions can be generated from current model's state
- Simplifying the model to focus on `Init`/`Close` logic, making sure I can observe the initial UTXO being passed across the nodes. I should probably have done that from the get-go, and that's also probably how we should approach the building of the node: Start from a very simple transition system, maybe even one state, then add more meaningful transitions, split and refine state as mandated by the protocol _and_ the tests
- Making progress towards initialising the ledger's state with whatever comes from the on-chain client, hence simulating `Init --> CollectCom` sequence and properly setting the starting state of the head with the UTXO generated. The Model does not yet propagate that event but should be relatively simple to wire, then I can decomment the NewTx handling which should work out of the box (famous last words). Still facing an issue though as the failure shows I don't get _any_ confirmedLedger from the nodes which is annoying... Will sort that out tomorrow.

## 2021-04-26

#### Mob session

* We showcase what we did on Friday and this morning on our own
  - SN did explore a "monadic" way of writing the business logic
    + We like the `OpenState -> m OpenState` part of signatures
    + State handling is still messy, but we think we could write helpers (similar to `mtl`)
    + Results/errors would need to be composed quite verbosely
  - MB did draft the business logic as a DSL + interpreter
    + We think it's cool but likely overkill
    + Faces the same problems as other approaches
  - AB did take a step back and crafted an integration test suite which works just "under the skin" of a `hydra-node` and uses Quickcheck for generating transactions
    + Groups all handles into `HydraNode` type
    + We like the level at which this is testing as it's easy to interact with a `HydraNode`, but still allows stitching multiple instances into a network (as multiple threads, connected using in-process channels or local sockets)

* We revisit how `hydra-sim` is doing things
* Seems like a pure "reactor" function like the handleMessage in SimpleProtocolHandler is a good idea:
  - It basically as 3 outcomes: either transition and send some message, wait which effectively reenqueues the event, or reject the transition
  - We want to implement the Head protocol that way
* The doubts are more: How does this interact with the "higher level" state machine, and the otehr commands that can come from various sources, incluing the init and close
* Seems like no-one has a definitive argument on which approach is better to do this
Proposed solution is to implement a dead-simple Hydra node which includes the Init -> Open -> Close logic, in a simplified way, and with proper tests, with one way of structuring the code (eg. the monadic one let's say) and evaluate how it looks like once implemented
* This means:
  - Init message comes from the "client" and sets the initial state, it also triggers on-chain message which then defines the UTxO set the head starts in
  - Open state is implemented using simple protocol version (or coordinated one if it's faster) and the pure SM approach
  - Close message comes form the client at any time and generates also a "fan-out" transaction with all confirmed UTxOs from the head
* We can write high-level test observing that:
  - _Given_ some intiial UTxO set
  - _When_ we sand Init then a seqeunce of NewTx posted from either nodes
  - _Then_ we observe a fanout transaction which contains the expected UTxOs

#### AB

Morning goals:
- Generate a valid tx from an existing UTxO set
- Define a Node client interface that can be called for actions
- Wire nodes using hydra-sim's fake network?

Got side-tracked into configuring emacs projectile to correctly recognize `haskell-cabal` project and switch between test and prod files, following https://docs.projectile.mx/projectile/projects.html
- `haskell-cabal`  project type should be recognized by default : https://github.com/bbatsov/projectile/blob/master/projectile.el#L2671 because the project is a multi-packages cabal project, with `cabal.project` at root of directory and _not_ a `*.cabal` file, it cannot
- Interestingly, `hydra-sim` is recognized as a `nix` project type, becasue of the `default.nix` file at the top-level, and unfortunately _not_ as a `haskell-cabal` project
- It's possible to force the project type to be recognised using `.dir-locals.el`  but this seems kind of evil
- Another problem is that for projectile's build and test command to work, it would need to be run within `nix-shell` which takes a while to startup.
- Entering `nix-shell` in `hydra-poc` takes > 18s => should check `nix-direnv` behaviour as this should not be the case

Trying to generate a random starting state for the ledger, which has as complex structure
- Tere exist generators for all parts though, only have to find them...
- There is a `LedgerEnv` and a `LedgersEnv` in `STS` that differ only by the addition of an index in the former. Seems like a `MemPool` is comprised of several ledgers which are somehow indexed?
- Turns out the `applyTxsTransition` needed a specific import to compile:
  ```
  import Shelley.Spec.Ledger.PParams (PParams' (..))
  ```
  The error message was moderately helpful even though it provided some hints about a missing instance, yet it's pretty hard to guess where the instance is or could be defined (could be in several placeS).
- Refactoring hydra-node to extract a workable interface for a single hydra node

## 2021-04-23

#### Mob Session

* Merged back `ledger-test` branch work into `master`
  * `LedgerState` is a _type family_ indexed by the concrete ledger used
* Starting mob with 20' sessions, did 5 rounds
  * Wired a "real" cardano ledger into a test checking an invalid tx was actually rejected
  * Refactored code to use `handleNextEvent` function without a queue, passing a `ClientEvent` and handling it down into `update` function
  * This lead to some more `tx` variable percolating all over the place, then some design discussion on how to best handle
* Follow-up Exploration paths:
  1. DSL for head state logic (Matthias)
  2. Monadic / handles style  (Sebastian)
  3. State-machine modelling (Arnaud)
* What to implement to be "represensative enough"?
  - Init:
    - Main state transition from Init to Open
  - NewTx:
    - Validate tx
    - Needs feedback to client
    - Modifies the ledger state
  - ReqTx:
    - Wait for tx on the confirmed ledger
    - Confirms tx directly (no intermediate 'seen' ledger)

* Revisiting "story board"
  - greening some stuff around contracts writing
  - we are not green on tx observing because we want to really wire it in the HN
  - interleaved dependencies between Plutus and us, because if we want to support contracts in Heads, we need:
    - to be able to validate those txs
    - expose an API for clients to submit txs w/ contracts, possibly in a way that they believe it's a cardano node
  - still unsure about how to validate UTXO sets on-chain -> we need to write a fan-out contract/validator
    - we might want to limit the size of the state in the head and reject TXs that make it grow too large
  - Networking?
    - Using Ouroboros/cardano-node directly to channel txs between nodes?
    - Use PTP using simple "sockets"

#### AB

* Minutes from Plutus Q&A developers meeting: https://docs.google.com/document/d/1pxDwuFfAHBsd9BKGm0sILHASXVHqGL1uZjlOyh73qnw/edit
* Implemented basic CI based on [GitHub actions](https://github.com/input-output-hk/hydra-poc/actions)
  - [This gist](https://gist.github.com/domenkozar/42311c302da74c10089a8ac28afd7bbc) seems promising as it referenced `haskell.nix` and IOHK's infrastructure, but it's a bit outdatted. Workflow failed at nix installation and referenced some issues about `ACTIONS_ALLOW_UNSECURE_COMMANDS`, which led to this [page](https://github.blog/changelog/2020-10-01-github-actions-deprecating-set-env-and-add-path-commands/) but this is caused by the versions of actions used being old
    - Upgraded cachix action: https://github.com/marketplace/actions/cachix
  - Tried defining `default.nix` to be able to run `nix-build -A hydra-poc` but it built way too much stuff, I reverted to use `nix-shell --run ...` just like I do in Dev VM
  - Generated a new auth token for https://hydra-node.cachix.org to be used by Github, then set the secret in the repository's `secrets` section: https://github.com/input-output-hk/hydra-poc/settings/secrets/actions
  - Using https://markkarpov.com/post/github-actions-for-haskell-ci.html for configuring Haskell cache, also https://github.com/actions/cache/blob/main/examples.md#haskell---cabal is useful as reference on how to setup cache for Haskell
  - With cabal caching setup, build time dropped from 40 to 5-6 minutes

#### Weekly summary & outlook

What did the team achieve this week?
- Explore the code architecture and how we would write the prototype business logic
- Draft some command line interface (REPL) to play with it
- Discuss ledger integration in the engineering meeting
- Create a smoke test using a MaryTest ledger

What are the main goals to achieve next week?
- Reflect on the three approaches in writing Hydra logic and pick one for the prototype
- Discuss multi-sig cryptography (incl. next steps on that) in the engineering meeting
- Have a walking skeleton executable with stubbed / simulated communication paths

## 2021-04-22

#### Mob Session

- Started "mobbing" on [ledger-test](https://github.com/input-output-hk/hydra-poc/tree/ledger-test) branch following some cleanup work by SN
- the goal was to write tests (and code) to expose the ledger's interface from the POV of the Hydra Node, as client requests (and possibly other messages) come in and requires interaction with the ledger for validating/applying TXs
- We started with `newTx` which is the "first" place where we need to validate/apply a TX
  - First test was fine as we did not need a concrete TX representation
  - Second test led us into a compiler errors fixing rabbit hole once we realised we needed to parameterize the Head with the transaction or ledger type and only make it concrete at the last moment, eg. in the `main` or in the tests.
  - Turned out sprinkling `tx` all over the place and having some handle to hide the concrete `validateTx` hidden in the `HeadState` was not good
- After 2 overran cuckoos, we stopped and reflected:
  - We should have stopped when the tests need changes because of missing `Show` `Eq` handles
  - It's easy to lose track of timn when piloting and in a rabbit hole
  - Questioning mocking strategy when it comes to the ledger as it seemed to have adversarial effects
- Some interesting takeaways:
  - We need to take _smaller steps_ and rotate the keyboard more often to give everyone the opportunity to take a step back and think about what's going on
  - Actually, the "best" and "most important" position in an _Ensemble_ (or _Mob_) programming setting is the _Navigator_ role: One does not have the keyboard so is free to focus on the meaning and the big picture. Having the navigator(s) get lost in the weeds of details of typing and fixing compiler errors is a _smell_
  - When in _Pilot_ role it's very easy to get lost and frantically try to fix things
  - We should probably stick to _smaller_ coding slices, eg. 15 minutes instead of 25
- Also, discussing design from gathered insights while coding together:
  - We don't want the `handleNextEvent` function, or top-level "reactor" to be tied to a queue, abstracting away from the various "handles" it depends on to do its job, this function should really just be `Event -> m [Result]`
  - There will be some queuing at the limits of the system, eg. to handle received messages from other Nodes or Mainchain
  - The client will access the `handleEvent` function directly and retrieves some feedback about what's been done
  - The inner "pure" core will really express what needs to be done given some state and some event, and the outer "inmpure" shell will act on this by eg. dispatching messages to relevant interfaces

Made the tests compile and run without too much changes from what we did together:
- reverted back to using `EventQueue` in the `handleNextEvent` function
- sprinkling Show and Eq worked fine
- Kept the `Ledger` handle which probably is not super useful
- Use `MockLedger` and `MockTx` to mock the ledger's interface from the Hydra head/node

## 2021-04-21

##### Engineering meeting notes

- Matthias introduces the new component diagram and kicks off some of our questions
  + Quick discussion about the setup logic component separation interleaved
- Ledger being a black box / parameterized by Ledger?
  + Consensus is also done that way
  + Caution: If not easy, maybe not worth it.
  + We abstract it away, maybe using parametric polymorphism or just by discipline -> to keep it replacable.
  + Benefit: Be explicit what we require (from the ledger, from txs, ...)
- Consistency between chain and the ledger
  + Run hydra in hydra / inception note
  + Be able to run same contract on hydra as on chain
  + Make sure the logic matches
- Does the hydra node (or contracts validated in it!) need to introspect transactions?
  + 95% no, *but* some exceptions
    - time -> validity ranges
    - fees? killing isomorphism?
      + Could create synthetic fee inputs in the ledger state?
      + Related: check whether scripts see fee inputs.
      + Have different fees via protocol parameters? - does this not cause a problem with the PP hash?
  + Related to the plutus cost model
  + Do we want to hide anything to plutus scripts to make Hydra possible?
  + Shall we merge inputs to plutus?
  + **-> Talk to michael**
- What subset of ledger rules applies in a Hydra head?
  + No Certificates
  + No governance operations
  + No withdrawals
  + (Transaction metadata needs to be preserved)
  + (Minting: should be possible, but maybe a protocol problem? maybe not all monetary policies? similar to contract not commit-able limitation)
- How should we integrate the ledger into our project?
  + Ledger provides an API we should use
  + Similar to the Mempool API
  + Responsibility that it's consistent with main chain is on the ledger side
- Observation: Transactions are in more validation states in a hydra head -> different to the ledger on the main chain
  + Ordering is not total / not fully sequentialized -> sets of transactions vs. contiguous
    - Ledger relies on ordering (mempool is ordered)
    - Mempool does revalidate and is re-filtered occasionally
  + Conflict resolution
  + Obituary set based on validity ranges (easter protocol)
  + (None of these is affecting the coordinated protocol variant; But maybe already relevant architecturally)

#### Completing Hydra SM in Plutus

- Finishing writing a proper `README.md` for [Haskell Dev VM](https://github.com/abailly-iohk/nix-haskell-dev-vm) machine on IOHK's GCP project
- Started implementing a `HydraModel` following Plutus tutorial from: https://docs.cardano.org/projects/plutus/en/latest/plutus/tutorials/contract-testing.html
  * `ContractInstanceSpec` is a data family that's used to build the list of contract instances that will be part of the test.
    In our case, all parties are supposed to be equivalent so we need a single type that will use a single schema and `Contract` endpoints
  * Rest of the code seems relatively straightforward: define valid transitions, provide `precondition` for uninteresting actions
  * There is `Spec` monad whose name unfortunately conflates with hspec's own `Spec` thing
  * `nextState` method is used to provide specification for transitions (actions) at some state
- Coding with MB to complete Hydra SM:
  - We could have 2 endpoints for committing:
    - 1 endpoint `commit` that takes a UTXO
    - 1 endpoint `commitSomeValue` that takes a value and creates the needed UTXO
  - How to extend the `Open` state to contain the UTXO set. See https://input-output-rnd.slack.com/archives/C21UF2WVC/p1618327948196800 for a discussion on the topic in `#plutus` Slack's channel. The issue is more at a testing level: How can we observe the changed Open state from the "outside", e.g once the `EmulatorTrace` got executed?
  - Answer is that one needs to:
    -  use `assertAccumState` to be able to check some part of the _Observable state_ of a contract's instance (contract + wallet)
    -  This "state" can be updated in a `Contract` by using `tell` effect (`Writer` monad). The type of the writer is the first argument to `Contract`
    - It's straightforward to set to a `[HydraState]` (we need a monoid) and then use `tell` in a client _after_ we observe the confirmation of a transaction to have the state observable off-chain from the emulator's trace (and possibly from clients too)

```
collectCom ::
  (AsContractError e) =>
  MonetaryPolicy ->
  [PubKeyHash] ->
  Contract [OnChain.HydraState] Schema e ()
collectCom policy vks = do
  ...
  tell [mkOpenState committed]
```

## 2021-04-20

- Call between AB and SN to discuss what we created the last two days
  + Reconsidering the "client commands as events" approach as it would force us
    more into supporting that asynchronous interaction model (which may be
    good?)
  + Discussing how the client would "query" the head state using a "whatnext"
    example (which eventually would present possible client commands?)
  + Drafted a `HydraHeadQuery` sub-handle to have a more constraint function
    `whatNext` which needs access to the `HydraState` but obviously should not
    modify it
  + Verdict: It's more about how we *want* to structure our business logic ->
    let's have a full-team discussion on this

- SN: re-visited some exception handling resources and draft an [error
  handling](https://github.com/input-output-hk/hydra-poc/wiki/Coding-Standards#draft-error-handling)
  coding standard -> to be discussed

#### Cardano Developers Forum

- Plutus Q&A Dev Call #019 (Jimmy and Colin Hobbins from Obsidian)
- Talked about Plutus pioneers, producing lectures
- https://github.com/input-output-hk/plutus-starter provides a starter kit containers to isntall and configure stuff, others prefer nix
- In case of pbs, people should post issues in plutus main repo (https://github.com/input-output-hk/plutus)
- Plutus is a moving target, engineers are busy working on it
  - Marlowe -> making use of PAB
  - "Haskell is the best imperative programming language" ???
- "Why Haskell?"
    - SCs have access to limited information, constrained interactions with the world => good match for pure FP language
      dealing with money -> take that pretty seriously, learning is steep but seems to payoff
    - Haskell community is happy to answer questions
    - Haskell is different, but once it's structured correctly it does eliminate certain kinds of bugs ??
- https://github.com/input-output-hk/plutus-pioneer-program has links to training and showcases videos
- Marlowe is made for financial engineers, not good for arbitrary apps
- "Alternatives to Haskell?"
  - Plutus does not requrie the SCs to be written in Haskell, nothing Haskell specific in the VM
  - one can write a new plutus compiler
    IELE VM running on sidechain, similar to LLVM: https://developers.cardano.org/en/virtual-machines/iele/about/the-iele-virtual-machine/
- Q: On-chain vs. off-chain activity?

## 2021-04-19

#### Pairing Session

- Exploring a bit further the overall Hydra node application architecture. The
  original idea was to model every interaction with the outside world as events
  (client commands, on chain events, hydra events). However, I (Matthias) felt a
  bit uneasy with having client commands as events: having an extra indirection
  and queue felt wrong and makes error handling unpractical / difficult. Client
  commands are very much more of the request/response kind, and clients would
  expect to know whether a command succeeded or failed. Unlike other events from
  on-chain transactions or, from Hydra peers for which not responding (at least
  immediately) isn't a problem. The latter are observable by peers (and the
  user) through events generated as result and application state changes. So
  even though modelling everything as events is appealing from an external
  perspective (makes testing more uniform), it feels awkward when writing the
  actual application logic and it makes error handling difficult.

- We've tried therefore to keep the core logic "pure pure", and moved the client
  commands as actions using the various handles to drive the application. This
  creates a top-level interface for driving the Hydra application which can be
  used by various type of clients (command-line, http server, etc ...) that is
  also relatively easy to test (by mocking the handles). Still remains however
  another logical unit to process events from the hydra network or from the
  chain.

- For more fun, we've also attempted to consider error handling in this setup
  and distinguished between two types of errors:
  - Business logic / client errors (i.e. when a client try to make an action that is impossible in the given state)
  - Outside-world effects errors (e.g. failing to broadcast a transaction
    because of network connectivity issues)

  For the former, we want explicit error handling and error passing using Either
  / MonadError / ExceptT. For the latter, we opted for using exceptions, thrown
  directly in the code creating the handle so that consumer downstream do not
  have to worry about those exceptions. For some errors, it would be possible to
  define handles on top of handles to provide additional exception handling
  behavior (e.g. retrying on network error), without having to change anything
  in the business logic.

## 2021-04-16

#### Pairing Session

- AB is off today
- After a quick discussion, we started to detail the `runHydraProtocol` function of the `Hydra.Model`
- We identify a similarity to the Elm architecture
- Some parts of our logic might not lead to any outputs, but only a subset of its
- We name the former `Output`s as `Effect`s
- We pick the Head protocol itself as such a subset and try to enumerate the `State`, `Event` and `Effect` types of this "sub-module" using the pseudo code of the paper -> `Hydra.Logic.SimpleHead` module
  + `require` leads to "stopping execution" of a routine -> can drop `Event`
  + but `wait` requires some kind of "re-schedule" until a condition holds ->
    interesting to model that into our pure function
- Copy types and create an overall `Hydra.Logic` module with the central `update :: State -> Event -> (State, [Effect])` function
- We discuss that there likely is more "context" required, i.e. an additional `Env` argument (like a Reader)
- We try-out and debate about various ways of composing the main logic, especially
  when interleaving the "head logic" with "overal opening / closing logic"

## 2021-04-15

#### Mob Session

- AB presented some architectural drawings based on [C4 Model](https://c4model.com/) of Software Architecture, then "heated" discussions ensued. Some takeaways from the discussion:
  - [System View](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457357258782603&cot=14) highlights the fact the _roles_ for operating a Hydra system, operating a _Head_ and using a _Head_ to do some transactions are different, even though of course they could be fulfilled by a single entity
  - [Containers View](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457357262983513&cot=14)
    - Having additional containers beyond `Hydra Node` seems YAGNI. There is no convincing argument to build those now so we'll let those emerge from incremental evolution of the Hydra node, if need be
    - Even having PAB as a separate container is debatable. It probably makes sense right now as it is the way it's packaged but it could as well be embeded inside the node itself
    - _Messaging Middleware_ technology is unknown, but we would like the Hydra node to be pretty much agnostic about which messaging platform it uses to talk to other Hydra nodes as long as it provides pub/sub and PTP capabilities
  - We updated [Components view](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355451602409&cot=14) merging things that seemed relevant from the proposed one, which lead to the following insights:
    - `Ledger` should be an opaque component that's used for validating TX
    - `Setup logic` is separate from `Head Protocol` logic, as it really allows the latter to create a Head instance. It could also be provided externally, by another tool, and does not need to be built up-front
    - `Logging` and `Monitoring` are cross-cutting concerns that are pervasive in all components
    - The `Cryptography` component has a shared dependency with the `Cardano node` on cryptography primitives
- [Archived](./Graveyard#2021-04-15) our old _Components View_ of Hydra node following architectural discussion
- We did an impromptu [retrospective](./Retrospectives#2021-04-15)

## 2021-04-14

##### Engineering meeting

- Where do UTXOs to be committed are coming from?
  - Your own pay-to-pub-key UTxO
  - A Daedalus extension for Hydra with "Commit to Head" or "Pay to Head" comes to mind
  - Generally speaking you cannot push any arbitrary ongoing contract, because it would change the datum.
  - In some special cases, for example, if a contract involves all the members of the head and have the ability to be somewhat committed to the head may be committed to the head.
  - Where the funds come from is however really a product / user question which is yet to define. Some use-cases:
    - A large exchange or bank for internal operations.
    - A consortium of financial institutions which don't necessarily fully trust each others.
    - Custodians managing funds on the behalf of some users.
  - Typically, when using the PAB the UTxO to commit will belong to the wallet attached to the PAB.
  - Having a "Hydra wallet" (e.g. in daedalus) to which funds need to be moved for use with hydra was given as example
  - Manuel: "You are going to have a wallet anyway, so why not use it?"
  - Script UTXOs could be given as parameters to commit (the system would need to figure out how to unlock them then?)
  - What about external handling, "finalizing" commit txs externally?
    + Ex- and import of unbalanced txs thinkable
    + But, in order to have committed funds usable in the hydra contract, the "external party" would need to know the script's address and update the datum accordingly, i.e. involves Hydra-specific knowledge -> infeasible
  - Instead, locking funds up-front (using whatever wallet) into a staging script which may then commit those funds into a hydra head (may time out) -> **side-loading**
  - A custodian contract could be built upon the side-loading concept

#### AB

Some simulation results for various configurations. All nodes are located in same DC so internode latency is minimal.

| # nodes | # tx/node | Bandwidth (kbp/s) | Avg. confirmation (s) | tps | Simulation time |
|---------|-----------|-------------------|-----------------------|-----|-----------------|
| 5       | 500       | 800               | 0.88                  | 279 |                 |
| 10      | 200       | 800               | 1.9                   | 255 |                 |
| 20      | 100       | 800               | 3.5                   | 241 |                 |
| 20      | 200       | 2000              | 1.58                  | 563 |                 |
| 50      | 100       | 800               | 9.7                   | 228 |                 |
| 100     | 200       | 2000              | 8.6                   | 522 | 175 min         |

- Definitely the bandwidth has an impact on confirmation time. Is the simulation realistic in having the same bandwidth limitation per node whatever the topology of the network may be?
  - The contention in the network at each node is taken into account in the hydra-sim model: For each message sent or received, there is an additional delay that's dependent on the `mpWriteCapacity` or `mpReadCapacity` of the node, which is configured by the `Node`'s `nodeNetworkCapacity`.
- Within a single DC nodes are interconnected through switches which have a limited bandwidth, which is different depending on the location of the nodes (See https://arxiv.org/pdf/1712.03530.pdf for a thorough overview of network traffic in DCs):
  - _Top-of-Rack_ switches connect all nodes in the same rack
  - _Aggregation_ switches interconnect some racks
  - _Core_ or _Spine_ switches interconnect a group of _Aggregation_ switches
  This means the overall available bandwidth in a network of nodes is capped somewhere in the network.
- However, 20 nodes x 2Mb/s = 40 Mb/s traffic maximum which is way below the capacities of a ToR (several 10s of Gb/s), so from a practical standpoint, it seems like the bandwitdh needs of even a large number of Hydra heads will be modest when compared to modern DCs capabilities.
- Would be interesting however to compute and factor in the inter-DCs bandwidth as some limitations in the model?
- Noticed the execution time for the 100 nodes simulation is huge. Simulation code is run in `IOSim` pure monad so it's single-threaded.
  We can get multithreaded code by running the simulation in IO but then we lose the trace recording.
  Could we run it using `IO` and still get a recording of the traces? This would require a specific interpreter, possibly using `Par` monad to distribute pure computations across cores, which seems kind of odd as IOSim is simulating concurrent execution of multiple threads.

## 2021-04-13

##### Pairing Session

- Set off by looking into the ledger specs, finding a function which could be used for our `validateTx`/`applyTx`: The type class `Shelley.Spec.Ledger.API.Mempool.ApplyTx` and more specifically `applyTxsTransition` seems suitable
- Created a new module in `hydra-node` and try to implement `validateTx` using the `Ledger.applyTxsTransition`
- Wrestled with cabal dependencies and picking source-repository hashes
- Pulled in Nicholas Clarke the the call from #ledger
  + Quickly introduced Hydra and that we should have him on a future Engineering Meeting
  + Roughly discussed some likely limitations of the ledger when used in Hydra, e.g. Delegation certs, Withdrawals
  + Depending on whether we need a "custom subset" of the ledger, a Hydra-specific API (similar to that `Mempool` module) would be possible
  + 2-phase validation as used for Alonzo will likely change the interface; isValidated flag; who is setting this? "when is the smart contract run?" needs to be defined for Hydra
- We used the cardano-node tag `1.26.1` and all its dependency hashes and made `Hydra.Ledger` compile
- Next step: write tests for `validateTx` and obviously parameterize it; Where to get the `Tx` from?
- Also, we reduced scariness of tx validation without Plutus to orange

##### AB

- Completed my own personal experiment with Plutus and baking the Init/Commits/CollectCom dance into contracts
- I went down the route of having 2 contracts/validators:
  - one representing the `ν_com` validator from the paper which is used to discriminate the transactions of interest that `collectCom` will indeed collect
  - the other one for the whole Hydra OCV state machine
- It's pretty hard to wrap one's head around the programming model, and to keep clear what should be posted and where, what to verify...
- Managed to work around the SM's limitation preventing adding `ScriptLookups` element to the transition being posted. This is necessary to make sure the transaction can consume other outputs and "run" validator scripts
- Plutus has proper support for model-based testing using [QC](https://github.com/input-output-hk/plutus/blob/master/doc/plutus/tutorials/contract-testing.rst) which is great. Next step would be to start writing a proper _model_ of the OCV part of the Hydra head and use that to drive the tests and the development. Could be actually relevant to use the hydra-sim for that, and write the model there for proper validation from the R&D Team.
- Code is available on a personal branch https://github.com/input-output-hk/hydra-poc/tree/abailly-iohk/commit-collectCom

## 2021-04-12

##### Mob Session

- Discuss the Plutus Application Backend / Framework, when will it be available?
  + There are two things, the EUTXO (Alonzo) Cardano node and the Plutus framework
  + The former is a hard dependency, while around the latter we could work around in the worst case
- Start discussing commit user experience / usecase (UML) diagrams
  + First dive into comitting script outputs, how this would work
    - Any component really which can spend a script output (wallet, plutus client?) would need to add that input + witness (redeemer) to "our" commit tx draft
    - Observation: At least `Plutus.Statemachine` script outputs would not be able to be committed to a head, because they restrict the address used for tx outputs.
  + When focusing back onto the two depicted scenarios, we struggle with the viewpoint of such diagrams; maybe a more concrete example use case (not to confuse with the diagram name) would help
- We reach out to Charles and product management about product guidance and opening a stage for discussing expectations on how hydra would be used
- Updated story map
  + Constructing protocol transactions per se is well understood now (given we would use the PAB) -> managed/internal scenario; This would also go well with the sequential committing on-chain state machine
  + Added a postit for constructing unmanaged/external commit transactions
  + Increased risk of the off-chain tx validation / ledger integration as we want to explore this area next (but do not expect too much problems)

## 2021-04-09

##### Mob Session

- Started working on the implementation of the sequential version of the `commit` transactions
- We stopped at the point of setting up the transactions in such a way the poster defines which UTxOs are committed to the Hydra head
- A heated debate ensued on how to create and define those `commit` transactions
- We parted ways with the goal of spending time on Monday together to settle the debate, based on individual experiments and elements:
  - Possible use cases we can imagine
  - Coding trials
  - Design proposals

#### AB

- Still figuring out how to spin up Dev VMs on IOG's GCP instance. I am missing some permissions related to service accounts and storage access, notably. Requested them from Charles Morgan
- Started scribbling some boxes-and-arrows diagrams and coding Hydra SM with commits separated from the main SM
  - Idea is to provide a specific contract and endpoint to create 2 (or possibly more) transactions: 1 to inject some value from the wallet and create a UTxO, the other to create the commit transaction itself
  - It seems the PTs are not actually necessary, but there must be a way to uniquely identify the Head instance in order for the SM to make progress with the right set of transactions

## 2021-04-08

##### Mob session

- Continued our discussion about what 'instances' are and whether and how the Game contract is flawed
- Added `setup` and `init` endpoints to our `ContractStatemachine` to investigate how the participation tokens could be forged
- Created test cases to inspect tx's values and assert number of participation tokens being present
- When trying to satisy the test, it seems like the `StateMachine` abstraction
  does not allow to emit `TxConstraint` which result in forging of new tokens
  + After a quick discussion with Manuel, we came to the conclusion that
    extending the library to cater for the general concept of concurrent
    transitions / transactions is likely required for a holistic take on this
  + Just doing the commit in a sequential fashion is likely also something we
    can do (to start with)

- Discussed state of the Hydra roadmap:
    - Assuming Plutus and PAB means more stuff on the board is less scary: HN to CN communications, reacting to TX
    - Also, PAB assumes some deployment environment and available resources, eg. a wallet, a connection to a node, chain indexa nad metadata services...
      This simplifies other things we thought we would need like TX signing and balancing, fees payment (at least the actual payment, not the policy or reward scheme)
    - Some stuff we are going to experiment with on our own (yellow stickies on the board):
      - Coordinated protocol in simulator
      - plumbing of the PAB inside an application
      - Enhacing Plutus SM framework with MP creation or even parallel transitions

#### AB

How could we embed PAB in another system/application?
- Jann provided an example for Marlowe: https://github.com/input-output-hk/plutus/pull/2889/commits/7cc843bc7d17bfe95a54a372155d3f4560d7bb5b
  We can probably embed it, ie. use it as a library and call haskell functions and not expose the API: The `runServer` function is just an `Eff`ect, or rather a stack of effects.
- It would also make sense to keep it as a separate service or component and have the `hydra-node` talk to it through a REST API. In the long run, this will ensure we keep both "contexts" decoupled: The context of the Hydra (Head or other) protocols, and the context of On-chain state machine handling.

Started discussion and work to recreate my development VM on IOG's GCP account:
- Infra admins created project `iog-hydra` on IOHK's organisational account in GCP to which I have some limited access
  Currently stuck because of the lack of permissions... waiting for the admins to unlock access to next level

## 2021-04-07

#### Engineering meeting notes

- Ad-hoc reschedule in our Agenda because Jann is running late
- We showed our Contract experiments in plutus playground and test suites
- Touched on some questions around PlutusTx and how to find out about max size
  - cost model is still in flux
  - relative comparison with e.g. Marlow examples as a baseline would make sense though
  - tx size is likely not changing much, maybe 2x
- Jann joined and we gave a quick overview about the architecture and the Hydra head protocol
- Question: Use the Plutus Application Backend for our "Chain client" component or not? (Option a, b from agenda)
  + rather use whats there, but only if it fits our requirements
  + Plutus team is currently creating a way to run the PAB in a specialized way, i.e. running a single contract
  + Marlow is in a similar situation
  + The PAB would provide an HTTP+Websockets API which we could use
- Option c from agenda is likely infeasible
  + rollbacks, keeping state in sync between offchain/onchain is hard
- Each contract instance is connected to a wallet, e.g. to balance transactions
- Continued discussion about wallets
  + dedicated Hydra wallet
  + not wanting to depend on a wallet
  + ability to pay fees "from a hydra head"
  + fees need to be payed by public key UTXOs?

#### MB

- Looking into the source code for Plutus' State-machine, noting a few interesting points:
    - Seems like a given state machine can only be run once at a time. This conclusion is drawn from three aspects:
        - There's a default 'stateChooser' which determines in which state is the SM. That chooser is quite naive and only succeeds when there's only one state to chose from.
        - To determine states to chose from, the code does lookup all UTxO at the contract address, which it then pass on to the state chooser.
        - Since there are no parameters to the SM contract, the script address is 'constant' and therefore, all state machines running via this contract share the same address.
    - Also, the implementation forces all state-machine transaction to be single-output transactions only.
    - Rest of the code is mostly about boilerplate, but doesn't really do anything complicated. Somewhat useful yet also easily done.

- Looking into how tx looks like in Alonzo
    - TxOut are exended to now contain a datum hash. That is, an output is a product type: (Addr, Value, Datum hash)
    - Transaction witnesses can now include new types of witnesses:
        - Datum
        - Contract Script
        - Redeemer pointers (?)
    - Some notes from the alonzo specifications:
        - "Scripts and datum objects are referred to explicitly via their hashes, which are included in the UTxO or the transaction. Thus, they can be looked up in the transaction without any key in the data structure."
        - "We use a reverse pointer approach and index the redeemer by a pointer to the item for which it will be used."

- I've asked on slack some clarification about what the heck are redeemer pointers ^.^ https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1617810165239200

#### SN

Investigating Plutus, "How to get our hands on a tx?", Two avenues:

1. test predicates can assert txs:
   + assertions are done on a folded stream of `EmulatorEvents`
   + `validatedTransactions` does extract `TxnValidate :: ChainEvent`
   + wallet emulator creates such events when processing blocks from a tx pool
   + `handleChain` does add txs to that pool on `QueueTx :: ChainEffect`
   + where are `PublishTx` effects emitted?

2. plutus application backend does send txs to wallet/node:
   + mocked and real chain client implementations for `PublishTx :: NodeClientEffect` use `queueTx`
   + `makeEffect ''NodeClientEffect` generates a `publishTx` (this TH function is used in multiple places)
   + `handleWallet` re-interprets `SubmitTxn` using `publishTx`
   + `submitTxn` is used by `signTxAndSubmit`, from `handleTx`, from `handlePendingTransactions`
   + that function is ultimately used from either the
     `Plutus.Contract.Trace.handlePendingTransactions` or from the
     `PAB.Core.ContractInstance.processWriteTxRequests`

Both scenarios kind of handle the `WriteTx` contract effect, which is somehow
provided by the `Contract` using some row-type black magic (`HasWriteTx`)
generic input/output facility

## 2021-04-06

#### AB

- Michael provided some answer to our issue with contract's types not being compiled correctly: We need to add `-fno-strictness` as a GHC options to prevent strictness analysis of the code.
  As I understand it from Michael's explanations, strictness analysis leads the compiler to
  > turn some of your tuples into unboxed tuples for you if it can prove they're used strictly
  It should probably be enabled selectively and globally on the project as I did it.
- Extracted `Hydra.Contract.Types` to its own module in `plutus` package, but it should probably move up the dependency chain and be part of a `hydra-core` package or something as it exposes types which are relevant for both on- and off-chain parts of Hydra protocol.
- Just discovered one can expand TH splices using lsp-mode which provides some insights in the errors given by the plugin:
  In Emacs:
  ```
  (use-package lsp-treemacs
    :ensure t)
  ```
  then type `s-l g e` _et voilà_

- Had a look at the `IOSim` monad from [io-sim](https://github.com/input-output-hk/ouroboros-network/tree/master/io-sim) which maintains a state of all the threads and concurrency related stuff (like TVar, MVar and the like) andrecords a trace of this state changes over time, as IO actions are evaluated.

#### Mob Session

- Discussed next Engineering meeting's agenda which will be focused on Plutus and how to structure Hydra node in order to take most advantage of it.
  - How can we integrate Plutus contracts into our system? i.e. how can we post hydra (mainchain statemachine) txs onto the chain?
      - use the plutus application backend "as a client"
      - use plutus as a library to construct txs (like the playground) and submit them on our own
      - construct txs by hand and just use plutus to compile scripts
  - Would it make sense of us being Plutus Pioneers?
  - What factors are relevant to what can be computed "in a contract" or when is a "builtin" required?
      - What's possible to implement, what's impossible?
      - How can we find out the size and cost of a transaction is?
      - Our computing examples: Multi-signature verification, merkle-patricia trees, UTXO processing
  - How to represent the hydra UTXO set to process it reasonably efficient (e.g. in the "fanout" transaction)? -> Is the Merkle-Patricia-Trees magic efficient enough to use in the fanout validator?
  - How can we use other modules in contract code? We failed to move type definitions (for sharing with offchain code).
  - (Is there a way to emulate a plutus-enabled ledger until there is a plutus-enabled cardano node?)
- Discussion about how to deal with work done by a single dev, and how to keep everyone in the team aligned?
  - Rule 1: Code can go directly into "production" repository when produced by at least 2/3rd of the team
  - Rule 2: It's fine to code and experiment on one's own, but this code should be presented and reviewed by the team in a mob session before integration into "production"

## 2021-04-02

#### Mob session

We plan to continue investigating how to build a valid `Init` transaction, following up on yesterday's work:
- Verify the _State token_ UTxO. This implies checking the contract's address and the well-formedness of the `Datum`
- Verify there is an input that's consumed to produce the _monetary policy id_

- There is a dependency on the _Plutus contract_'s  code as we want to ensure we encode the right script reference, which means building an address from the script's address
- We tried to avoid depending directly on `Plutus` types and build our own simpler structures for `Transaction`, `TransactionOutput`, `MonetaryPolicyId`...
  We provide conversion functions to translate from one layer to the other
- The `OnChainTransaction` module and logic should probably not depend on Plutus-specific types and build an "abstract" transaction that will be made concrete in the module responsible for actually posting the transaction on the wire.
  - Idea for next week: Provide this "concrete" mainchain handler in the form of a _handle_ that we can stub/mock, and test one that generates realistic alonzo transactions (using Plutus infrastructure to build/check it?)

#### AB

- Did some refactoring from the morning session:
  - Extracted various modules to have a somewhat cleaner and clearer dependency structure (still not perfect as Plutus is still used where it shouldn't)
  - Separated transaction building test from the node's ETE tests
  - Turn those tests into a QuickCheck property in order to cover more parameters (even though those are quite dummy right now)
- I tried to generate coverage information from the tests execution but failed, will have a look next week

## 2021-04-01

#### Mob session

**Goal**:
- "Start" a node with list of peer's public keys
- Send Init command from "client"
- Check we create Init transaction with PTs and outputs for peers to post their commit transactions

- The explanations about the SM in the Hydra paper is quite unclear or awkwardly explained in the paper: The "output" corresponding to the CEM execution is always left implicit in the transactions description. Perhaps we should find a better way to visualise those?
- We should not care about the complications of the ledger, like certifications, or withdrawals, or specific structure of transaction for backward compatibility with Cardano network eras. Plus, some stuff is simply impossible inside Hydra Head protocol like withdrawals. This implies having our own `Transaction` type and own UTXO
- While checking the details of outputs for peers, we stumble upon the issue of where does the `cid` comes from?
  This leads to quick discussion with research team (see below)
- We managed to write a test case validating uniqueness of PTs and this lead us to interesting insights on the on-chain behaviou:
  **there is some "Step 0" transaction to be posted that initialises the MP script with a _unique_ value by creating a dedicated UTXO**

##### R&D Clarification Monetary Policy script

- We don't know exactly what the monetary policy shoudl contain, we don't have enough experience with Plutus smart contracts yet
  There is an example in Plutus use cases for [forging currency](https://github.com/input-output-hk/plutus/blob/master/plutus-use-cases/src/Plutus/Contracts/Currency.hs)
  - the `Currency` parameter is not passed in the transaction that forges the tokens, but is used to create the `Contract` itself
  - the contract does not implement _burning_ of tokens forged
  - There are 2 steps in the forging: one step where we create a unique UTXO which is consumable by the monetary script,
    another step to actual forge the currency, consuming the unique UTXO.
    There can be multipe pairs of txs to instantiate contract
  - Each validation script gets a `TxInfo` which contains all `Datum`s from all UTXOs consumed by the transaction which
    the input is part of
- The SM should do automatically the handling of the MP script
- Some constraints on MP script from the paper:
  - there is a new MP for every head, so probably makes sense to have hash of a nonce
  - we could hash the pub keys of members but they might reuse keys across head instances
- Forging only can happen on the Initial transaction, hence: There must be a hardcoded UTXO to be spent/consumed by the Initial tx and validated by MP script (see `Currency` example)
  - no 2 UTXOs with same TX hash can happen, so the CID can be the Transaction Id of the consumed UTXO
- SM token is also forged in this initial transaction and its behaviour is similar to how MP is used to forge participant tokens
  - There was a decision to keep PT and ST separate but we could use the same MP, forge n+1 PTs where the first one is used as ST for the SM
- Concept of _Forwarding MP script_: The SM validator could do everything the MP script does
  - But: MP would be more involved in the future as we could forge new PTs for adding members
- Haskell types are slightly different for both scripts in Plutus: A MP script does not have a _redeemer_ argument whereas validator has one
  - We could use same script for both, with different arguments passed -> if redeemer is `Nothing` we are in MP mode
  - This is all contingent on decisions from ledger team which are still being discussed
- Burning should also control it's part of the correct SM

#### AB

- Created a first property test in hydra-sim to assert all transactions are confirmed in the Simple protocol
- I tried to express a property for snapshots but there are not guarantees in this case, so it's hard to express something interesting.
  However, asserting all transactions are confirmed in snapshots could be an interesting property for hte `Coordinated protocol` case, which I plan to tackle tomorrow afternoon.
