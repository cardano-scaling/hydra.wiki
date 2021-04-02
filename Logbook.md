This page records a log of the team’s work, thinking, discussions, pains, joys,
events, and experiences that happen on a daily basis. It’s supposed to be a kind
of [Stream of
consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can
later be searched, analyzed, reviewed in more formal retrospectives.

Log days in reverse chronological order, recent first.

- [March 2021](./march-2021)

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
  - we could hash the pub keys of participants but they might reuse keys across head instances
- Forging only can happen on the Initial transaction, hence: There must be a hardcoded UTXO to be spent/consumed by the Initial tx and validated by MP script (see `Currency` example)
  - no 2 UTXOs with same TX hash can happen, so the CID can be the Transaction Id of the consumed UTXO
- SM token is also forged in this initial transaction and its behaviour is similar to how MP is used to forge participant tokens
  - There was a decision to keep PT and ST separate but we could use the same MP, forge n+1 PTs where the first one is used as ST for the SM
- Concept of _Forwarding MP script_: The SM validator could do everything the MP script does
  - But: MP would be more involved in the future as we could forge new PTs for adding participants
- Haskell types are slightly different for both scripts in Plutus: A MP script does not have a _redeemer_ argument whereas validator has one
  - We could use same script for both, with different arguments passed -> if redeemer is `Nothing` we are in MP mode
  - This is all contingent on decisions from ledger team which are still being discussed
- Burning should also control it's part of the correct SM

#### AB

- Created a first property test in hydra-sim to assert all transactions are confirmed in the Simple protocol
- I tried to express a property for snapshots but there are not guarantees in this case, so it's hard to express something interesting.
  However, asserting all transactions are confirmed in snapshots could be an interesting property for hte `Coordinated protocol` case, which I plan to tackle tomorrow afternoon.
