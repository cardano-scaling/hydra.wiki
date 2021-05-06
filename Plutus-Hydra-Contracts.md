# Introduction

In this article, I'll cover how to build a Plutus smart-contract which drives a simplified version of the Hydra head protocol. I'll go over code examples, talk about the EUTxO model and also cover some of the current pitfalls or hard-to-graps details we have discovered during our journey into Plutus. We hope that this article will give some interesting perspectives to DApp developers looking into Plutus by covering a real non-trivial use-case.

# Hydra: Head Protocol, High-Level Overview

I'd like to start by giving a little overview of the (simplified) Hydra head protocol we'll be considering in this walk-through. I do not expect readers to have an extensive knowledge of Hydra though I'd highly invite you to read the paper if you're interested on topic: [Hydra: Fast Isomorphic State Channels](https://iohk.io/en/research/library/papers/hydrafast-isomorphic-state-channels/).

In Hydra, multiple participants want to securely lock a set of UTxO they own to enable fast-pace transactions using dedicated communication channel, out of the main chain. In Hydra words, we say that the participants are _opening a head_ and _committing UTxO into a head_. With Hydra, we want to gives strong guarantees about security and in particular that:

- A head participant cannot lose funds he hasn't specifically agree to spend,
- While a head is running, the UTxOs committed by the participants are locked and unusable on the main chain,
- A head can be closed or aborted by any of the participant.

We like to think of the head as a poker game: several participants may decide to gather for a game, bringing their chips with them. Chips will change hands on the table as the game progresses and participants are free to leave at any time with their chips. The slight difference between hydra and poker is that if someone decides to leave the table, everyone must leave. Then it is recorded on the mainchain only the final state and how many chips participants walk away with; not the details of all transfers that happened during the entire game.

In this walk-through, we'll mainly focus on the part that establishes the head (opening the table). Once established, most of the communication happens outside of the main chain and it'll be a topic for another time. To open a head, participants must go through the following step:

- One participant must **initialize** the protocol by sending a transaction to the mainchain forging and assigning participation tokens to each participants,
- Each participant must then **commit** one or more UTxO to the head,
- Once all commits are done, one participant must then **collect** all commits and form the initial state of the head.

After the `initial` transaction, it should also be possible for any participant to _abort_ the head in which case commits should be refunded and participation tokens destroyed. Let's consider a scenario with two head participant, each committing a single UTxO to the head:

![](https://i.imgur.com/Yk1W0HN.png)

There are 4 transactions involved in the process, one `Init`, two `Commit` and one `CollectCom`. The tokens (⦿) created by the initial transaction entitles participants to redeem one output of the init transaction and commit UTxOs. One output of the initial transaction is also used to keep track of the head state, and the `CollectCom` transaction evolves that state into a new one, which records the UTxOs that were committed in earlier transactions. The `CollectCom` transaction enforces that all minted participation tokens are present.

We'll divide that contract in three on-chain validators:

- One initial validator checking that only targeted participant can commit a UTxO and redeem the participation token intended for them.
- One commit validator checking that a commit from a participant can only be redeemed by a collectCom transaction, in the context of a Hydra head.
- One hydra validator checking that the head is established according to a state machine with well-defined transitions.

> **Key takeaways**
>
> - A Hydra head follows a state-machine where transitions are instrumented by transactions.
> - Participants must commit (and therefore lock) funds to a Hydra head to participate.
> - The commits can happen in any order and the `CollectCom` transaction must wait for all participants' `Commit` transactions.
> - A Hydra head can be closed or aborted by any of the participants at any time.

# A practical view of the EUTxO model

Before diving in, I want to share how I visualize EUTxO, and why this helps me for writing smart-contracts. So let's remind ourselves what a UTxO is. Fundamentally, transactions are made of inputs and outputs. An input is a reference to a previous unspent transaction output, which is what we call in short a 'UTxO'. An output carries some value and defines who / what is allowed to spend it; we also call that an address. The address can be either referencing a public key, or a script / smart-contract. The EUTxO model introduces two extra elements in the classic representation: a datum and a redeemer. The datum is provided alongside the address and value when the output is created whereas the redeemer must be provided only later, when the output is being spent. The technical details of the EUTxO model are exposed in a [research paper](https://iohk.io/en/research/library/papers/the-extended-utxo-model/).

Conceptually, I like to think of the datum as a configuration or a setting for the smart-contract. When sending to a smart-contract address, we specify in the output itself the code that will need to run (and validate!) for spending the output. This is quite rigid in itself because it means that changing the code also changes the address. Imagine for instance that you're writing a contract which says that an output can only be redeemed if spent after the 14th of July 2021. Surely, if you wanted to re-use the contract but with a different date, you should not need to change any of the logic; it'd be nice for the code to say roughly the same but, be configurable. This is where the datum kicks in because it allows you to specify a parameter to your contract when attaching it to an output. Therefore, the contract can be configured with different settings without need to alter the code.

The redeemer however is more like an argument or a proof that you are entitled to redeem the output. In essence it's a user input expected by the contract. Many contract won't need a redeemer because they may be able to figure out those conditions from the transaction itself. Indeed, the validator of the contract has access not only to the datum and redeemer but can inspect the entire transaction, its inputs, outputs, signatures and whatnot. To some extend, a contract is like a locked chest. The size and shape of the keyhole are defined by the address and the datum; whereas the redeemer is the key itself that has to fit into the keyhole. Perhaps there's no keyhole (and therefore no key) and the chest may only open when certain conditions are met (for instance, if you flip it while wearing pink clothes) because the chest is able to observe its surrounding environment.

So, what can be somewhat hard to grasp when working with EUTxO at first is this whole validation dance which only occurs when an output is being spent. There's no global state, there's no contract instantiation. The conditions for spending an output are fully created with the output itself. Which also means that it is very much possible to create an output that will be forever non-spendable if we aren't careful. On the plus side, it makes also easier to reason about smart-contracts in the EUTxO model because the context of validation solely depend on the transaction spending a UTxO.

> **Key takeaways**
>
> - Smart-contracts are executed when _spending_ an address they protect, and they are able to inspect the entire surrounding transaction for validation.
> - EUTxO refers to an unspent transaction output, made of an address (possibly owned by a smart-contract), a value and a datum.
> - A datum allows for configuring a smart-contract for better re-usability of logic.
> - A redeemer is user input given to the contract for extra validation.

# About Writing Smart-Contracts

Throughout the rest of the article, I will follow a bottom-up approach, starting from the on-chain code and up to the off-chain client code. The reasons for doing this in my opinion are similar to what's TDD (Test-Driven Development) tries to prevent: do not influence yourself into writing validation which only complies with what you expect. As a matter of fact, remember that the off-chain code cannot be trusted; it may as well have been written by another malicious application. You can't expect that every transaction seen by your on-chain code will be structured according to your off-chain code. This is of the utmost importance for really only the on-chain code matters when it comes to _guarantees_. That code must be a little bit paranoid and be extremely picky about the validations it performs on a transaction.

Hence the bottom-up approach, writing validations first and what I expect a transaction to satisfy before actually writing the code that will construct such a transaction. In the end, when the validation code has been well written, constructing the transaction in the off-chain code feels a bit like redundant. Doing the opposite can be misleading for we'll tend to only validate the bits we have thought about constructing. I hope this will get more concrete as I go through the on-chain code for Hydra.

In terms of code organization, we'll divide the source code in mainly two modules: `OnChain` vs `OffChain`. Although both codes are written in Haskell, the on-chain code is special on many aspects and we ought to treat it differently to avoid confusion. Firstly, remember that the on-chain code must include all the code necessary for its execution and has only access to a restricted set of built-in functions and types. The Plutus framework comes with several [primitives and data-structures](https://docs.cardano.org/projects/plutus/en/latest/plutus/tutorials/plutus-tx.html#the-plutus-tx-prelude) built on top of those primitives and although they've been named similarly to the common Haskell data-structure found in the base prelude, they aren't the same ones. This is incidentally why almost every function used in the on-chain code has to be "inlineable" by compiler; they must fit in the contract code itself! On the other hand the off-chain code can be full-fledged Haskell and rely on common abstractions and data-structures. Mixing up on-chain and off-chain code as part of the same module can be therefore awkward and lead to rather unfriendly error messages. Keeping them separated works well.

TODO: Note about compiler plugin and interaction with build + dev env setup?

> **Key takeaways**
>
> - Keep a separation between on-chain and off-chain code clear.
> - Keep in mind that on-chain code must include everything it needs in the contract; complex data-structures and high-level abstractions are therefore costly.

# The Monetary Policy

A Hydra head uses a monetary policy to issue participation tokens and to some extent authenticate each head participant with that token. It is therefore important for that tokens to have a few properties:

- Each token must be unique per participant, across all possible heads.
- Tokens must only be minted _all at once_ during the `init` transaction.
- Tokens must only be burned _all at once_ during the `fanout` transaction.

Said differently, the monetary policy can be used as an identifier for the head, and participation tokens as identifiers for each participant. In theory, we may imagine the same participants starting different heads so relying solely on the participant's public keys for creating the monetary policy (or identifying participants) will not work. Ideally we need a good source of randomness and a global index which enforces that a chosen identifier is unique. Unfortunately, these sort of primitives do not exist in the on-chain code and would be expensive to build. There's however a nice source of unique one-time _things_ at reach: the Cardano blockchain. We can in fact leverage the UTxO model and piggy-back on the ledger which already enforces that UTxO are unique and can only be spent once.

Fundamentally, a Plutus monetary policy is like a smart-contract with no datum and redeemer whatsoever. It must fully validate from the minting (resp. burning) transaction as context. Yet, since monetary policies are create on-the-fly, we can embed a certain UTxO reference into the policy's validator making it unique (for the UTxO reference itself is unique), and giving us an easy way to enforce that minting can only happen once:

<p align="right"><strong>Hydra/OnChain.hs</strong></p>

The validator is parameterized by the public keys of the participants, as well as a reference to a particular UTxO. A minting transaction will be considered valid if it is able to spend that UTxO (automatically ensuring that minting can only happen *once*).

What it not necessarily transparent here is that, the on-chain code is really made of the curried function `ScriptContext -> Bool`, after the first parameter has been partially applied. This is similar to what is called 'closures' in some languages. Fundamentally, the parameter `TxOutRef` is embedded within the policy and is part of the on-chain code itself!

*NOTE*: The scope of this walkthrough does not cover the final `fanout` of the Hydra head, we therefore need not to worry about this validation _yet_ and will simply leave it to `False` which do not affect the semantic of the validator but still, leaves a visual indicator about the validation for burning token.

```hs
validateMonetaryPolicy
  :: TxOutRef
  -> ScriptContext
  -> Bool
validateMonetaryPolicy outRef ctx =
  validateMinting || validateBurning
 where
  validateBurning =
    False
  validateMinting =
    let
      constraints = mustSpendPubKeyOutput outRef
    in
      checkScriptContext constraints ctx

hydraMonetaryPolicy
  :: TxOutRef
  -> MonetaryPolicy
hydraMonetaryPolicy outRef =
  mkMonetaryPolicyScript $
    $$(PlutusTx.compile [|| Scripts.wrapMonetaryPolicy . validateMonetaryPolicy ||])
      `PlutusTx.applyCode` PlutusTx.liftCode outRef

--
-- Helpers
--

mustForgeParticipationToken
  :: forall i o. ()
  => MonetaryPolicyHash
  -> PubKeyHash
  -> TxConstraints i o
mustForgeParticipationToken policyId vk =
  let
    tokenName = mkParticipationTokenName vk
  in
    mustForgeCurrency policyId tokenName 1
    <>
    mustPayToPubKey vk (mkParticipationToken policyId vk)
{-# INLINEABLE mustForgeParticipationToken #-}

mkParticipationToken
  :: MonetaryPolicyHash
  -> PubKeyHash
  -> Value
mkParticipationToken policyId vk =
  Value.singleton (Value.mpsSymbol policyId) (mkParticipationTokenName vk) 1
{-# INLINEABLE mkParticipationToken #-}

mkParticipationTokenName
  :: PubKeyHash
  -> TokenName
mkParticipationTokenName =
  TokenName . getPubKeyHash
{-# INLINEABLE mkParticipationTokenName #-}
```

Note that, as extra conditions, we could require that the minting transaction is also initiating a Hydra head and sends money to the Hydra contract (see sections below), or, that minting indeed create exactly one token per participant of the head. This is however superfluous here. I said earlier that the on-chain validation code had to be quite paranoid, but we also do not have to make our lives more complicated than necessary. In this particular case, we are picking that UTxO, and since the policy require to spend it then necessarily we must fully own that UTxO. Remember that the complete policy is only disclosed during the init transaction that we are constructing ourselves. Since we are also chosing the UTxO at that moment we can also make sure the init transactions is well-constructed and send participation tokens to each participant. What our on-chain code really ought to prevent and validate is that, no other participation tokens can be minted whatsoever beyond the first init transaction. This is indeed the case because a same UTxO cannot be spent twice!

In brief, we _could_ add extra validation in the validator here to make sure that we are constructing the init transaction correctly; this would be merely a safety net to guard us from doing silly mistakes in our off-chain code but it doesn't provide any extra security guarantees. I prefer keeping the on-chain code simpler and easier to reason about, only to check for silly mistake through property testing. Let's now continue with the off-chain code corresponding to that policy but keep it mind that it'll be currently incomplete and only cover the creation and distribution of participation tokens, the rest will follow:

<p align="right"><strong>Hydra/OffChain.hs</strong></p>

An `init` transaction must forge a participation token for each participant of Hydra head. Tokens are uniquely identified by a monetary policy and each participant's public keys. We do not worry yet about other constraints which we will handle later.

```hs
init
  :: (AsContractError e)
  => [PubKeyHash]
  -> MonetaryPolicy
  -> Contract [] Schema e ()
init vks policy = do
  endpoint @"init" @()
  void $ submitTxConstraintsWith lookups constraints
 where
  policyId =
    monetaryPolicyHash policy

```

Constraints are used to specify how the Plutus application backend should construct a transaction. At this stage, we only require that a participation token is forged for each participant, using the given `policyId` derived from our Hydra monetary policy.

```hs
  constraints =
    foldMap (OnChain.mustForgeParticipationToken policyId) vks
```


Lookups gives some context to the Plutus application backend in order to construct a transaction and lookup information needed by the constraints. At the moment, we only really need to specify the mapping between our policy and its corresponding `policyId`.

```hs
  lookups = mempty { slMPS = Map.singleton policyId policy }
```

Finally, we can put everything together and define the off-chain contract interface foundation as such:

```hs
type Schema = BlockchainActions
  .\/ Endpoint "init" ()

contract
  :: (AsContractError e)
  => MonetaryPolicy
  -> [PubKeyHash]
  -> Contract [] Schema e ()
contract policy vks = forever endpoints
 where
  endpoints =
    init vks policy
```

We'll add more endpoints in the next sections, but for now this is sufficient to invoke our off-chain code and forge participation tokens for a list of participants. Great!

> **Key takeaways**
>
> - We can piggy-back on the ledger's rules and re-use UTxO as a good source of uniqueness.
> - On-chain validation must look for adversarial behaviours and make sure that a contract cannot be misused if invoked outside of the context of our off-chain code.

# The `Init` Transaction

The init transaction really has three goals: forging participation tokens, initialize the Hydra head state-machine and reaching out to head participants. So far, we only have forged participation tokens but we aren't sending them anywhere. Also, we aren't initializing the Hydra on-chain state-machine which is driving the head establishment. Since we'll re-use the on-chain state-machine for writing other validators, let's start with that.

Remember that the we want the head instance to be unique and we achieved by defining a custom monetary policy for each. We also need to restrict the participation to the head to a set of known participants, identified by some public keys. We'll therefore define some `HeadParameters` embedded in each contract:


<p align="right"><strong>Hydra/OnChain.hs</strong></p>

```hs
data HeadParameters = HeadParameters
  { participants :: [PubKeyHash]
  , policyId :: MonetaryPolicyHash
  }

PlutusTx.makeLift ''HeadParameters
```

It is also time to define our simplified state machine. As stated in introduction we currently only consider three states, `Initial`, `Open` and `Final` with two transitions from `Initial` to `Open` (`CollectCom`) and from `Initial` to `Final` (`Abort`).

<p align="right"><strong>Hydra/OnChain.hs</strong></p>

```hs
data State
  = Initial
  | Open [TxOut]
  | Final
  deriving stock (Generic, Show)
  deriving anyclass (ToJSON)

PlutusTx.makeLift ''State
PlutusTx.unstableMakeIsData ''State

data Transition
  = CollectCom
  | Abort
  deriving (Generic, Show)

PlutusTx.makeLift ''Transition
PlutusTx.unstableMakeIsData ''Transition
```

Ideally, we want to send them to addresses that can only be redeemed by head participants under one of the two scenarios:

- It is redeemed by an abort transaction, burning all participation tokens and reimbursing clients who have already committed.
- Or, it is redeemed by a commit transaction effectively locking some UTxO to the head

To achieve this, we can create an on-chain validator which will check for those details.





# The `Commit` Transaction(s)

TODO

# The `CollectCom` Transaction

TODO

[Hydra: Fast Isomorphic State Channels]: TODO
