- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# August 2023

### 2023-08-17

### Open a head on preprod

We open a four member head on preprod. Long story short, one of the members of the head had different protocol parameters than the 3 others so that the first transaction submitted is rejected by this node, hence the node refuses to sign the snapshot that includes it. Since the other 3 nodes have accepted and signed the snapshot, the head is stuck. We fixed the misconfiguration issue but then the closing seems to be problematic. Need to see what's happening there.

* docker image for hydra node: `http://ghcr.io/input-output-hk/hydra-node@sha256:6234d12419d27456a13f68c34ed8c67468f79e3caab7dd8a3e66263023a96b43`
* docker image for cardano node: `inputoutput/cardano-node:8.1.2`
* script tx id: `e5eb53b913e274e4003692d7302f22355af43f839f7aa73cb5eb53510f564496`

# July 2023

## 2023-07-31

### Tactical

- AB:
 - Versioning persisted events
   + New ADR? 
   + Might say this version is version 1
   + https://github.com/input-output-hk/hydra/issues/191
   + Let’s groom
- SN: 
  - CH is youtubing again.. Not sure if content is relevant to us:
      https://twitter.com/i/broadcasts/1lPJqBbyBjbxb
- FT:
 - Need help to run the e2e locally (e.g. single-full-life-cycle) 
    + Arnaud comes to assistance

## 2023-07-24

### Ensemble on event sourced persistence

- We started implementing the actual changes now incorporating the knowledge from previous spikes
- Adding the first event `onInitialChainCommitTx`
  + How much logic, where? Let's keep it as close to current implementation.
  + Should we add the `headId`? We did use the one from state in current implementation, so no.
- How should the `aggregate` function handle a commit when the head is actually
  not in `Initial` state concretely and generically? Decided policy: ignore the
  event and keep the function total
- We realize that the `HeadLogicSpec` tests are asserting often on the state.
  While we could make these now assert on the `StateChanged` event (which would
  simplify things often), we do not have tests covering the `aggregate` function
  and hence these would be untested.
  + Can we come up with nice properties for `aggregate`?
  + We hope we would remove the combinatorial explosion we saw in the past

## 2023-07-21

### SB on Remove commit from internal wallet

- It is a nice Friday afternoon and I wanted to start investigating related code changes.

- I'll start by leveraging the GHC here. So if I remove the `Commit` client
  input I should get compilation errors all over the place.

- Looking at BehaviorSpec - can we alter the `Commit` occurences to use
  externalCommit function and commit externally? 

- `externalCommit` is part of the hydra-cluster package so we need to move it
  to hydra-node package and use it in hydra-cluster and hydra-tui.

-  Seems like we would need to also run the api server as part of this piece of
   code to be able to commit externally and keep the specs pretty much the
   same.

- These tests are valuable and I wouldn't want to just nuke them because they
  are tied to _internal_ commits.

- It seems like the most tricky changes will need to land in the test code.
  I'll keep the changes related to library changes since we will need to do
  them anyway and than have a pairing session where we will think what is the
  best course of action for the tests.

## 2023-07-20

### SB on [Return Protocol parameters in REST
endpoint](https://github.com/input-output-hk/hydra/issues/735)

- To please our users hydra HTTP server needs to have one extra endpoint which
  provides protocol parameters to the callers.

- We didn't groom this user issue but it seems pretty straight forward.

- We could perhaps advertise issues like this on discord so somebody from the
  community takes a stab at this? Feels like you could do it even if not very
  familiar with hydra protocol but only some haskell?
  
- Steps:
 + Writing a test that will issue a request to this new endpoint and see it fail.
 + Pass protocol parameters to the api code in the main.
 + This brings the question of why are we having so many arguments to the function that 
 runs the websocket/rest server? Reader?
 + Simply json encode protocol parameters and return it from the server.
 + Adjust the test to make sure response body contains appropriate PP.

### Tactical

- PG:
 + Scaling tribe final plan review, what is it? Make sure we are aligned in our goals for the next quarter.
 + Muda of the day: #982
   + Description: trying to figure out why the seenSnapshot wouldn’t be the same thing in two different contexts
   + Category: motion
   + Hypotheses: none
   + Experiment: none
- SN:
  + SundaeSwap shared a tentative ADR
  + Scary situation / protocol?
  + Suggested they should do a PR instead as well
  + There are 32 catalyst proposals mentioning Hydra!
  + https://cardano.ideascale.com/c/search?query=hydra

## 2023-07-19

### Tactical

- PG:
 + Automatically add draft PR in the in review column: done already?
- SN:
 + Flip the metric to a "days without accident" ->
    "days without an incident" enabled. We will see the higher numbers now hopefully

### ensemble on emit-snapshot refactoring perf issue

The [emit snapshot refactoring PR](https://github.com/input-output-hk/hydra/pull/980) gives poor performances.

For instance this is the output when running on master:

```
#> git switch master 
...
#> cabal bench bench-e2e --benchmark-options="datasets datasets/3-nodes.json  --output-directory $(pwd)/benchmarks --timeout 1000s"
...
Running 1 benchmarks...
Benchmark bench-e2e: RUNNING...
Test logs available in: /tmp/bench-2ba5d061db070e82/1/test.log
Starting benchmark
Seeding network
Initializing Head
Comitting initialUTxO from dataset
HeadIsOpen
Client 1 (node 0): 0/300 (0.00%)
Client 2 (node 1): 0/300 (0.00%)
Client 3 (node 2): 0/300 (0.00%)
Client 1 (node 0): 62/300 (20.67%)
Client 2 (node 1): 63/300 (21.00%)
Client 3 (node 2): 65/300 (21.67%)
Client 1 (node 0): 125/300 (41.67%)
Client 2 (node 1): 131/300 (43.67%)
Client 3 (node 2): 131/300 (43.67%)
Client 1 (node 0): 191/300 (63.67%)
Client 2 (node 1): 197/300 (65.67%)
Client 3 (node 2): 192/300 (64.00%)
Client 1 (node 0): 249/300 (83.00%)
Client 2 (node 1): 257/300 (85.67%)
Client 3 (node 2): 261/300 (87.00%)
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
Closing the Head
Finalizing the Head
Writing results to: /tmp/bench-2ba5d061db070e82/1/results.csv
Benchmark bench-e2e: FINISH
```

When running on the branch:

```
#> git switch ensemble/emit-snapshot
...
#> cabal bench bench-e2e --benchmark-options="datasets datasets/3-nodes.json  --output-directory $(pwd)/benchmarks --timeout 1000s"
...
Running 1 benchmarks...
Benchmark bench-e2e: RUNNING...
Test logs available in: /tmp/bench-6e16725638a73b65/1/test.log
Starting benchmark
Seeding network
Initializing Head
Comitting initialUTxO from dataset
HeadIsOpen
Client 2 (node 1): 0/300 (0.00%)
Client 3 (node 2): 0/300 (0.00%)
Client 1 (node 0): 0/300 (0.00%)
Client 2 (node 1): 51/300 (17.00%)
Client 3 (node 2): 50/300 (16.67%)
Client 1 (node 0): 52/300 (17.33%)
Client 2 (node 1): 84/300 (28.00%)
Client 3 (node 2): 86/300 (28.67%)
Client 1 (node 0): 90/300 (30.00%)
Client 2 (node 1): 109/300 (36.33%)
Client 3 (node 2): 112/300 (37.33%)
Client 1 (node 0): 116/300 (38.67%)
Client 2 (node 1): 134/300 (44.67%)
Client 3 (node 2): 136/300 (45.33%)
Client 1 (node 0): 137/300 (45.67%)
Client 2 (node 1): 149/300 (49.67%)
Client 3 (node 2): 154/300 (51.33%)
Client 1 (node 0): 153/300 (51.00%)
Client 2 (node 1): 166/300 (55.33%)
Client 3 (node 2): 169/300 (56.33%)
Client 1 (node 0): 169/300 (56.33%)
Client 2 (node 1): 181/300 (60.33%)
Client 3 (node 2): 185/300 (61.67%)
Client 1 (node 0): 183/300 (61.00%)
Client 2 (node 1): 194/300 (64.67%)
Client 3 (node 2): 197/300 (65.67%)
Client 1 (node 0): 198/300 (66.00%)
Client 2 (node 1): 206/300 (68.67%)
Client 1 (node 0): 210/300 (70.00%)
Client 3 (node 2): 210/300 (70.00%)
Client 2 (node 1): 217/300 (72.33%)
Client 3 (node 2): 221/300 (73.67%)
Client 1 (node 0): 222/300 (74.00%)
Client 2 (node 1): 226/300 (75.33%)
Client 1 (node 0): 233/300 (77.67%)
Client 3 (node 2): 231/300 (77.00%)
Client 2 (node 1): 236/300 (78.67%)
Client 1 (node 0): 243/300 (81.00%)
Client 3 (node 2): 241/300 (80.33%)
Client 1 (node 0): 253/300 (84.33%)
Client 3 (node 2): 251/300 (83.67%)
Client 2 (node 1): 246/300 (82.00%)
Client 1 (node 0): 263/300 (87.67%)
Client 3 (node 2): 261/300 (87.00%)
Client 2 (node 1): 255/300 (85.00%)
Client 3 (node 2): 269/300 (89.67%)
Client 1 (node 0): 272/300 (90.67%)
Client 2 (node 1): 263/300 (87.67%)
Client 3 (node 2): 278/300 (92.67%)
Client 1 (node 0): 279/300 (93.00%)
Client 2 (node 1): 272/300 (90.67%)
Client 1 (node 0): 286/300 (95.33%)
Client 2 (node 1): 281/300 (93.67%)
Client 3 (node 2): 286/300 (95.33%)
Client 2 (node 1): 288/300 (96.00%)
Client 1 (node 0): 292/300 (97.33%)
Client 3 (node 2): 294/300 (98.00%)
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
Client 2 (node 1): 296/300 (98.67%)
All transactions confirmed. Sweet!
Closing the Head
Finalizing the Head
Writing results to: /tmp/bench-6e16725638a73b65/1/results.csv
```

We tried:
* Changing the order of the effects to mimic master: no improvement
* Changing the if with a if/guard to mimic master: no improvement
* Putting all the Effects in a single list instead of Combining them: no improvement
* building with ghc-9.2.7: performance improve drastically but still not as good as on master

### ensemble on emit-snapshot refactoring perf issue with GHC 2.9.7

We tried our new branch with GHC 2.9.7, the original GHC 2.9.7 branch being the reference implementation to compare performance.

Running the bench on abailly-iohk/ghc-9.2.7:

```
#> git switch abailly-iohk/ghc-9.2.7
...
#> cabal bench bench-e2e --benchmark-options="datasets datasets/3-nodes.json --output-directory $(pwd)/benchmarks --timeout 1000s"
...
Running 1 benchmarks...
Benchmark bench-e2e: RUNNING...
Test logs available in: /tmp/bench-fd90dc5a088b5aba/1/test.log
Starting benchmark
Seeding network

Initializing Head
Comitting initialUTxO from dataset
HeadIsOpen
Client 1 (node 0): 0/300 (0.00%)
Client 2 (node 1): 0/300 (0.00%)
Client 3 (node 2): 0/300 (0.00%)
Client 1 (node 0): 64/300 (21.33%)
Client 2 (node 1): 68/300 (22.67%)
Client 3 (node 2): 65/300 (21.67%)
Client 1 (node 0): 130/300 (43.33%)
Client 2 (node 1): 142/300 (47.33%)
Client 3 (node 2): 133/300 (44.33%)
Client 1 (node 0): 196/300 (65.33%)
Client 2 (node 1): 210/300 (70.00%)
Client 3 (node 2): 206/300 (68.67%)
Client 1 (node 0): 263/300 (87.67%)
Client 2 (node 1): 278/300 (92.67%)
Client 3 (node 2): 274/300 (91.33%)
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
Closing the Head
Finalizing the Head
Writing results to: /tmp/bench-fd90dc5a088b5aba/1/results.csv
Benchmark bench-e2e: FINISH
```

Running the bench on the emit-snapshot branch after rebasing it to use GHC 9.2.7:

```
#> git switch ensemble/emit-snapshot
...
#> cabal bench bench-e2e --benchmark-options="datasets datasets/3-nodes.json --output-directory $(pwd)/benchmarks --timeout 1000s"
...
Running 1 benchmarks...
Benchmark bench-e2e: RUNNING...
Test logs available in: /tmp/bench-ff2c8c6fafeae1a0/1/test.log
Starting benchmark
Seeding network
Initializing Head
Comitting initialUTxO from dataset
HeadIsOpen
Client 2 (node 1): 0/300 (0.00%)
Client 1 (node 0): 0/300 (0.00%)
Client 3 (node 2): 0/300 (0.00%)
Client 2 (node 1): 55/300 (18.33%)
Client 1 (node 0): 56/300 (18.67%)
Client 3 (node 2): 58/300 (19.33%)
Client 2 (node 1): 106/300 (35.33%)
Client 1 (node 0): 92/300 (30.67%)
Client 3 (node 2): 108/300 (36.00%)
Client 2 (node 1): 149/300 (49.67%)
Client 1 (node 0): 123/300 (41.00%)
Client 3 (node 2): 149/300 (49.67%)
Client 2 (node 1): 181/300 (60.33%)
Client 1 (node 0): 145/300 (48.33%)
Client 3 (node 2): 180/300 (60.00%)
Client 2 (node 1): 214/300 (71.33%)
Client 1 (node 0): 174/300 (58.00%)
Client 3 (node 2): 211/300 (70.33%)
Client 2 (node 1): 245/300 (81.67%)
Client 1 (node 0): 204/300 (68.00%)
Client 3 (node 2): 240/300 (80.00%)
Client 2 (node 1): 274/300 (91.33%)
Client 1 (node 0): 228/300 (76.00%)
Client 3 (node 2): 264/300 (88.00%)
Client 1 (node 0): 254/300 (84.67%)
Client 3 (node 2): 281/300 (93.67%)
All transactions confirmed. Sweet!
All transactions confirmed. Sweet!
Client 1 (node 0): 286/300 (95.33%)
All transactions confirmed. Sweet!
Closing the Head

Finalizing the Head
Writing results to: /tmp/bench-ff2c8c6fafeae1a0/1/results.csv
```
## 2023-07-18

### Tactical

- SN:
  + Module compile time tool
  + Discussion on how to split things
  + Also recompilation is necessary
  + File sizes are a concern as well (e.g. for vscode / franco)
  + https://www.parsonsmatt.org/2019/11/27/keeping_compilation_fast.html

## 2023-07-17

* Found this to time module compile times: https://github.com/codedownio/time-ghc-modules

### SN on protocol logic

- Investigate how we could write a test to not drop transactions from
  `allTxs`{.verbatim} upon ttl going to zero.
- The key seems to be that we want to have conflicting transactions and each
  node see one of them first, the other one timing out (ttl).. only then, we
  should request a snapshot of them. In this situation, we would expect that the
  leader could decide which one is the valid transaction.
- A first test was to pause a node processing events for some time, but that
  does not play out well.
- Another idea would be to \"disconnect\" the simulated network and reconnect
  it, only delivering messages later. But that would model a behavior which is
  not present in the current networking stack (buffering and/or retransmission).
- Another idea I had was to make two conflicting transactions first stay invalid
  until expiry (internally only kept in `allTxs`{.verbatim}), then upon
  unlocking them, the leader to decide which one they want to have snapshotted.
  This is kind of a \"resurrecting\" semantic of previously deemed invalid
  transactions.. which is super weird to have!?

### Tactical

FT:
  Why do we send ReqSn during AckSn handling?
   + If we remove it, all tests are still passing
   + Should also check if this is the case on master
   + There is also snapshot emission when handling ReqTx (the other situation)
   + Intuitively: we need to request snapshots on new transactions and also after a snapshot got signed by everyone
   + Snapshot emission logic may be sensitive to order and timing of L2 messages received
   + Maybe create tests where messages are artificially delayed or shuffled?

SB:
  Test failure on our new PR https://github.com/input-output-hk/hydra/actions/runs/5555603860/jobs/10180521542 
SN:
  How to progress #974?
   + Updating the LaTeX to match implementation v.s. logic based on TTL
   + Using seenTxs to resolve would change high-level behavior to before (as we were resolving conflicts with ReqSn)

## 2023-07-13

### Tactical

* Had a team learning session about waste today, what's next?
   + Ideas
     + Something on nix
     + Specification / code equivalence
     + Agda - overview and some intuition
     + Explore more the cardano ecosystem (tools, products, ideas, catalyst proposals?)
     + Something on GHC?
   + Schedule
     + On demand
* Draft PRs not covered by metrics .. I think they are waste, shall we track them?
  + Update the metric to include them?
  + We decided to put them in progress instead and tackle them now

## 2023-07-12

### Tactical

* What to do if the refactor to the emit snapshot logic does not go as expected?
  + I.e. what if we cannot take the decision on the not-yet-updated state
  + emitSnapshot was done “outside” of update at one point in the past
  + Emitting snapshot is also changing the state
  + Not strictly against modeling snapshotting as a event/command + logic acting on it

## 2023-07-11

### Tactical

* Worried about diverging the spec from implementation
  + #974 for instance
  + Parts of code and spec don’t look aligned now (snapshot emitting for instance)
  + The best we have now is reading spec and code line by line to check they align
  + Alternative to ease this alignment?
  + Formal tool (Agda) from which to derive Haskell code
  + Really small and clear Haskell core code directly used in the spec

* Let's tackle the `emitSnapshot` concern
  + weird already on master, let’s simplify it to make persistency easier
  + Need to  change the spec accordingly?
* Remove commit client input vs. new endpoint to submit tx?
  + shall we do both?

## 2023-07-10

### Tactical


* side stepping head logic -> architecture change, where to discuss? ADR?
  + https://github.com/input-output-hk/hydra/pull/969/files#diff-d33f38dff3cd4435d33c1f7a0f717b40b4b6a901f83fd8d61ab87ac9ccddc14bR122-R127
  + Are we missing an ADR?
  + Shall we update some picture somewhere?
  + https://hydra.family/head-protocol/core-concepts/architecture/
* security issue? Links? https://github.com/input-output-hk/hydra/wiki/Logbook-2023-H1#2023-07-07
  + this? https://github.com/input-output-hk/hydra-ghsa-c8qp-cv4h-vcc4/pull/1
* No weekly update on https://input-output-hk.github.io/cardano-updates/tags/hydra?
  + PR is in review
* https://github.com/input-output-hk/hydra/pull/904 not updated the spec .. follow-up?
* How to get the uptime robot to send slack notifications again?
  + See that together with PG this afternoon


## 2023-07-07

### Ensemble session on [#904](https://github.com/input-output-hk/hydra/pull/904)

* As always, it's been a bit painful to keep rebasing the PR on top of master as other stuff touching the Head logic was merged
  * We really should stop having this kind of long running branches and stick to PRs lasting at most a couple of days
  * There's no need to wait for some "feature" to be completed as long as it's not wired in the Node
* While reviewing the code we uncover a couple issues related to multisignatures that lead us to submit a security report
  * We kept it in draft to experiment with the process of qualifying and handling these type of issues
  * There's a PR in a private dedicated repository that fix the issues. along with unit tests manifesting it
* Docker builds take ages which increase the lead time for the CI to stratospheric values (eg > 1.5 hour)
* Issue is ultimately merged :tada:

## 2023-07-06

### Ensemble session on [#727](https://github.com/input-output-hk/hydra/issues/727)

* With the heartbeat decorrelated from the `Message tx`, we are now ready to implement the separation between `Signed` and `Authenticated` message in the `Authenticate` network "middleware"
* We can remove the `Party` from the `Message` and put it in the `NetworkEvent`. It's injected as part of the "wiring" of the various layers, in teh [`Main` file](https://github.com/input-output-hk/hydra/blob/2cfe136fc353d33be193b52fb8b13b46b1f61fbe/hydra-node/exe/hydra-node/Main.hs#L107)
* Change is pretty mechanical and ripples over various modules, mainly in `HeadLogic` and `HeadLogicSpec`
  * We should refactor the latter to introduce _builders_ in order to reduce the number of occurences relying on the detials of how a `NetworkEvent` is built
* Everything is fine but some tests end up being stuck (`BehaviorSpec` and `ModelSpec`) => need to fix the messages dispatching in the mock networks we are using

## 2023-07-05

#### Ensemble session on [#969](https://github.com/input-output-hk/hydra/pull/969)

* We realise that to introduce `Signed`/`Authenticated` messages separation cleanly, we need to refactor `Heartbeat` which uses hardcoded `Message tx` and could be made more polymorphic.
* We introduce a `ConnectionMessage` handle that will "listen" to `Connected/Disconnected` notifications  as a first baby step, to disconnect from the `HeadLogic`.
  * As a first step, we simply use the same logic than for network messages, eg. wrapping the `Connected/Disconnected` messages into `NetworkEvent` and putting them in the queue
* In the `HeadLogic` we see that those `Message` are just passed directly as `ClientEffect` and the `HeadLogic` has nothing to do with them, so we could do that directly in the `Heartbeat` handler.
  * We can then separate the `Connected` messages from the core network `Message`, which cleans up the `HeadLogic` of the handling
  * Last step is to wire in the direct transformation of `Connectivity -> ServerOutput` into the `withHeartbeat`
* `withHeartbeat` now becomes independent of `Message tx` and can wrap arbitrary messages coming from the underlying transport layer, so its type becomes much cleaner:
  ```
  withHeartbeat ::
    NodeId ->
    NetworkComponent m (Heartbeat msg) a ->
    NetworkComponent m msg a
  ```

## 2023-07-03

### SB on Smoke test failed to recollect funds#960

- The issue appeared in our smoke tests where in the end, upon successful run
  we are sending back all the actor funds back to our faucet. This makes sense
  since we would like to reuse this sweet tADA.

- All of the sudden we started experiencing things like:

```
FaucetFailedToBuildTx {reason = TxBodyErrorAdaBalanceTooSmall (TxOutInAnyEra BabbageEra (TxOut (AddressInEra (ShelleyAddressInEra ShelleyBasedEraBabbage) (ShelleyAddress Testnet (KeyHashObj (KeyHash "9783be7d3c54f11377966dfabc9284cd6c32fca1cd42ef0a4f1cc45b")) StakeRefNull)) (TxOutValue MultiAssetInBabbageEra (valueFromList [(AssetId "c0f8644a01a6bf5db02f4afe30d604975e63dd274f1098a1738e561d" "Mona Lisa by Leonardo da Vinci",20)])) TxOutDatumNone ReferenceScriptNone)) (Lovelace 1124910) (Lovelace 0)}
```

- This started happening after our work on external commits and the way we
  generate utxos, so here we see that some "Mona Lisa" token  is present in the
  output but this output has got no ada but we need to have at least 1124910
  Lovelace.

- Since we are selecting all of the lovelace when sending back funds to the
  faucet the most simple solution can be to just also send all arbitrary tokens
  back to the faucet.

- More durable solution would be to burn the tokens we don't want to see in the
  faucet or to send them back to the actor.

### Tactical

- AB:
  - Meeting with SundaeSwap
     - Catalyst proposals for Hydra additions (overview of needed features)

- PG:
  - Hydraw alternative
      - Should we run other hydraw instances? Arnaud will check if head is live.
  - 6/4 in review items
      - More reviews needed.

### SB on Authenticate network messages

- We had the whole ensemble today and complete change of plans occured.

- Plan changed and what we did is implement a middleware in the newtworking
  part of hydra-node. This middleware would accept all incoming messages and
  verify them and at the same time sign all outgoing messages.

- We did proper TDD and had fun implementing this feature in like an hour or
  two.
