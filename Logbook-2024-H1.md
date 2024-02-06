- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# February 2024

## 2024-02-06

### SB/SN on debugging the stuck head on preview

- Unclear what actually caused it
- Situation: Tx requestor did not sign snapshot, the others (including snapshot leader) did
- Consequence: No re-requesting of snapshot, original requestor can't do anything now?
  - Can we test this?
  - Could / should simulate this in tests (e.g. by deliberately using wrong hydra keys in BehaviorSpec)
- Manipulating `state` is hard, especially as we also have `acks` and `network-messages` which need to be consistent
  - Why are we storing non-confirmed data? e.g. things that aggregate into `localUTxO` and `localTxs`
- Coordinated reset https://github.com/input-output-hk/hydra/issues/1284?
  - Not loading in-flight information from persistence would have the same effect
  - Gossip of signed snapshots is related to this as well (and would not require persisting network messages?)
  - Use the chain to check point a snapshot to coordinatedly (safe) reset point?
- Multiple `ReqSn` for same snapshot (upon new transactions "in the mempool"?)
  - Can't recover from non-consensus
- Remove `localUTxO` to at least void "inconsistent" local views and instead do that only upon Snapshot request / validation?
- This whole thing feels super ad-hoc
- Concrete next step: Sasha pays for closing and initiates a new head

# January 2024

## 2024-01-22

### SB on Importing hydra-node transaction to eternl

- Tried removing the commit witness in order to test out if the produced cbor
  is compliant with the HW/CIP-21 but we get `ScriptFailedInWallet` when trying
  to cover the fee using internal wallet. 

- Not sure if I really want to pursue this further but at the same time it is
  interesting to see the needed changes.

- I might just do this in my free time. One option is to make the user pay for
  the fees instead of hydra-node wallet.

## 2024-01-15

### SB on Importing hydra-node transaction to eternl


- Trying to figure out how to produce commit tx from hydra-node that is
  compatible with HW.

- There is no option to import the tx into trezor-suite and simply test that it works.

- Pasting here the answer from the Eternl guys just for the reference:

```
The issue comes down to the body map ordering like I said in the beginning of
this thread. I then said that it was a requirement to have all maps sorted
canonically according to CIP21. This is the issue we face with Eternl as well.

Eternl parses the input cbor, extracts the body cbor raw as is, ie as its
sorted in original cbor. 
This raw body cbor is hashed and signed.
Eternl then needs to re-construct a final tx, for this, CSL is used to
de-serialize the tx, inject the witness Eternl creates and then outputs the new
tx cbor.
But when this is done, the body map is sorted in canonical order and thus the
body doesn't match the original one any more. 

So the witness created by Etenl is correct, but the tx cbor returned contain a
different structure for the body

Possible solutions

- Make sure that tx created follow CIP-21
- After creating hydra tx, pass it through cardano-hw-cli transaction transform
  to reconstruct body to follow CIP-21. Must be done before any witnesses are
  added.
- Change Eternl to put tx back together using the original body cbor and not CSL parsed body.

```

- `cardano-hw-cli` tool is not really acceptable to us since we should be able
  to figure out how to produce appropriate tx using cardano-api. Seems like
  what we produce is just not compatible with CIP-21.

### SB on Decrement observation 

- Continuing work on incremental decommits I wanted to add the off-chain observation code. 

- Looking at contest tx which should be similar to decrement in a sense that it
  consumes Head output and produces another one.

- I added the observation code without too much problems but need to revisit to
  make sure I didn't skip some expected checks.

- Now our test fails because of `NotEnoughFuel` which makes sense since we are
  actually setting fees to zero in `mkSimpleTx`. 

- Increasing the amount of seeded lovelace for hydra internal walled fixes this
  issue and now the only thing that fails is the last check in the test where
  we want to assert that the UTxO we just created is adopted and can be queried
  from cardano-node. 
