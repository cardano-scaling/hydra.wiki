# Plutus Feedback

Currently gathering notes about programming Hydra smart-contracts in Plutus.

- summarize experience about the eUTXO model for a broader experience, using Hydra as an interesting use case
  - Work-in-progress by Matthias on a blog post describing how he wrote Hydra OCV using Plutus
- how does it work, what you put in context, how to build TX
- what's difficult in Plutus is the  backward validation logic, feels like a lot of duplication (on-chain code is close to off-chain), sufficiently common to be a pain to maintain but sufficiently different ot have 2 code bases
  - Validators is the only code that provides guarantees
  - But they can be "composed", eg. checking only some part of a complete trnasaction and not irrelevant parts
- SN watching Lars' video from Plutus Pioneers program
  - Actually pretty good, great training material and lot of insightful resourfces
  - He makes complicated things (eg. `EmulatorTrace`) look simple for end-users
- How to structure contracts with "non-trivial" validators and "application logic"
  - At the core we have a state-machine and this is a model that's exposed by `StateMachine` module
  - this leads to packing everything in a single validator, is it a good idea? Is it even possible?
  - design practice ?
    - multiple validators => multiple addresses
    - single validator => multiple branches
  - ambivalency between building tx and validate tx (`TxConstraints`) => feels like double work, confusing on/off-chain
    - it's also good to have the same tools enabling both the validation and creation part, without the need to go into detailed (eg. imperative) description of how to build a transaction
  - blurring the line is hard but there's redundancy by keeping it separate
  - parallel with [isomorphic JS](https://en.wikipedia.org/wiki/Isomorphic_JavaScript) => doable, but does it really payoff? useful for serialising stuff but does it really pays in the application dev?
  - nice analogy
  - There are arguments against sharing types/code between layers (generating FE code from BE code...): This leads to strongly coupled components and layers, dependencies update nightmare and generally stiff software that's hard to change
- Lars explained why `INLINEABLE` is needed => TH is used to compile Plutus and the whole expression needs to be pulled in for compilation
- Why is plutus not compileed in a separate step?
  - interleaved magically inside Haskell?
  - could be a "main" function and pass that to a separate Plutus compiler?
  - sharing should not be the default, sharing types is fine in a closed immutable world
- what about changes in off-chain code? By having "magic" deserialisation/serialisation
  - Plutus is doing the same thing as ASP.Net, GWT for Java -> making everything as a closed world
- think of a life-insurance smart contract? =>
- taking control of the binary formats to preserve backward compatibility -> make everything a ByteString

- `Contract` monad is like `IO`, very powerful but probably not constraining enough so that it "eats" all code
  - How to apply known architectural/design practics from functional world?
  - At the end of the day, a Plutus application is _just_ an application -> use monadic code sparingly
  - It can be confusing to have very different features like posting a transaction and observing/being notified of transactions in the chain, mixed together => have separate interfaces/effects for "logically different" aspects of the chain interaction?
