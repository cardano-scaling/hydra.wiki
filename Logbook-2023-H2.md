- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# July 2023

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
