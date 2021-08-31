This page records a log of the team’s work, thinking, discussions, pains, joys,
events, and experiences that happen on a daily basis. It’s supposed to be a kind
of [Stream of
consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can
later be searched, analyzed, reviewed in more formal retrospectives.

Rules:
- Log days in reverse chronological order, recent first
- Add monthly link to last day of a month to make it easier to navigate through the file
- Move (and link) recurring sections to relevant dedicated pages, currently:
  - [Graveyard](./Graveyard) for archiving part of Miro board, or actually anything else
  - [Retrospectives](./Retrospectives) for retrospective meetings' minutes

- [July 2021](#july-2021)
- [June 2021](#june-2021)
- [May 2021](#may-2021)
- [April 2021](#april-2021)
- [March 2021](#march-2021)

## 2021-08-31

#### SN Solo work on TUI

* Current goal: be able to iterate the full life-cycle of a Head
  - but keep commands static and only later make the client aware which is possible when.
* Committing some value in Hydra-TUI could act as some kind of "faucet", but I opted for simply committing `mempty`
  - Maybe we could have a [brick dialog](https://hackage.haskell.org/package/brick-0.64/docs/Brick-Widgets-Dialog.html) to ask users how much ADA (or other assets) they would like to commit?
* Adding command and server output handlers was really easy and quickly done. Although I refrained from rendering `Utxo` sets.
* When head was closed, client does not really know when the contestation period ends and this felt very unresponsive
  - The `ServerOutput` should provide a point in time when this is (roughly) ends
  - The UI can then show a countdown or so
  - So when the `HeadIsClosed` should hold a `contestationDeadline`, the `OnChainTx` handling in `Hydra.HeadLogic` needs to know the current time.. or is given the deadline as well.
  - The latter seems to be easier as the chain client would also know best about "what time really means" on the respective blockchain

## 2021-08-30

#### AB Solo Programming

##### Completing the Transaction description in the api.yaml

...And then add some tests for it

* Got failures in the APISpec tests, unsurprisingly. Seems like `AuxiliaryData` produces a `None` when not present which is unexpected?
* Do `StrictMaybe` fields whose value is `SNothing` generates `None` instead of `null`?
  Strict maybe's `ToJSON` instance is defined here: https://github.com/input-output-hk/cardano-base/blob/eb58eebc16ee898980c83bc325ab37a2c77b2414/strict-containers/src/Data/Maybe/Strict.hs#L91 and it's defined in terms of `Maybe`s instance which _must_ produce a `null` if `Nothing`: https://github.com/haskell/aeson/blob/master/src/Data/Aeson/Types/ToJSON.hs#L1244
* Trying to generate a transaction and check manually the validity against api.json => Surprisingly, generated transaction is valid against schema. Trying to generate more but if I try to validate the generated tx from `encode` it works fine.
* Trying to save the input file to see if there's a discrepancy. The list of `CardanoTx` in the temporary directory is empty, seems like its content is not correctly updated upon shrinks perhaps?
* Saw https://github.com/Julian/jsonschema/issues/623: Json schema outputs the cryptic `None: None is not of type 'string'` when a `string` field has a `null` value, which is really not obvious from the output. Seems like a PR fixed it but unsure if we have it in our version
* => Found the solution to allow `null` values for `auxiliaryData` and `auxiliaryDataHash`:
  - For the hash, it's simply an enumeration of possible types:
    ```
    auxiliaryDataHash:
      type: [ "string", "null"]
      description: >-
        Hex-encoding of the hash of auxiliary data section of the transactions.
      examples:
      - "9b258583229a324c3021d036e83f3c1e69ca4a586a91fad0bc9e4ce79f7411e0"
    ```

  - For the data, I had to resort to use `oneOf` keyword to either have a `Cbor` value or `null`:
    ```
    auxiliaryData:
      description: >-
        Hex-encoding of CBOR encoding of auxiliary data attached to this transaction. Can be null if
        there's no auxiliary data
      oneOf:
      - type: "null"
      - $ref: "#/definitions/Cbor"
    ```

  Got bitten by the fact jsonschema is implemented in Python and actually relies on a mapping between the JSON schema specification and the Python type system. The value `null` is mapped to the value and type (?) `None` in Python leading to some cryptic error messages. I am mildly convinced by the model-first approach especially if the tooling trips us. Also, tests are somewhat intricate as we need to pass through a layer of transformation from YAML to JSON, then call an external process to validate a schema.

##### Added documentation for log entries.

While working on adding a validation test of log entries against JSON schema, I am hitting a snag: Importing both the `Logging` module and the `Cardano` module leads to conflicting JSON instances on `UTxO`, which has a JSON instance defined in `Cardano.Api.Orphans`.

Instead of custom types for string encoding, we should use media-types to represent various encoded pieces of data: https://json-schema.org/understanding-json-schema/reference/non_json_data.html

## 2021-08-27

#### Pair Programming

Start documenting in more details the structure of the Cardano transactions as exposed by Hydra node API.
* Got a bit puzzled by how to represent dynamic keys which are needed for assets' representation.

Playing with better formatting of errors in the benchmark, using hspec => We can use `runSpec` to run the bench, making it a `Spec` simply using `it`

Goals for today:
* Validate `NewTx` against confirmed snapshot and not submit `ReqTx` if it fails
* Let the client (benchmark) handle resubmission

We simply drop the transaction if it cannot be submitted by the benchmark => if it happens early then a lot of transactions will be dropped later
* We see the error message for the TxInvalid and the benchmark keeps running but we don't see any snapshot confirmed
* Node 1 sents a `AckSn` for its signature but it does not get processsed, Seems like we don't process our own `ReqSn` ??
* We need to improve our tooling for exploring the logs

Trying to modify wait so that we don't throw away messages =>  we can simply consume messages and dump them
* We still don't see snapshot confirmed messages
* **Just happens we forgot to loop in the `TxInvalid` case :facepalm:**

Benchmark succeeds but only 16 out of 526 transactions suceeded
* When having an InvalidTx we simply resubmit it. Resubmitting transaction immediately hits hard on the node, so trying to increase the delay between initial submission => much better, see a lot of snapshots

We managed to run benchmark to completion with all the transactions by delaying submission time => now plotting and interpreting the results

Week's progress:
* We are getting closer to a real ledger, no real crypto but a real ledger
* It's not about TPS but about latency => we need to plot distribution of latencies providing some kind of guarantees
* We also want to test with more nodes, seeing how the cluster behaves with more participants
  Load testing = saturate resources (CPU/Memory) and observe response time => need to be able to tune throughput to saturate the nodes
* Need to trim down the logs:
  * remove some network logs which are very verbose ? => _need to confirm if the network logs are actually a problem_
  * do not log full event/effect, log the end events/effects using ids
  * Logs are written in a tmpfs now, we should parameterize it to be able to store more of them. tmpfs is limited in size. Later on, use some cloud storage or log ingestion system

There are infinitely many possibilities with the logs, what do we really need now?
* Confirmation of simulation?
* Is latency increasing when adding more nodes in an exponential/quadratic way?
* Keep a transaction set around that we can use as reference, rather than generating one on the fly every time. We need 2 different tools, we can have 2-3 different scenarios to becnhmark
* Extension to load testser: make the number of nodes dynamic, submit transactrions to multiple nodes instead of a single one
* We also want to check CPU/RAM load of each node to ensure they are saturaed (also network bandwidth?)

#### Solo SN

* Do some cleanup work and make tests green again
* Debugging APISpec failures is somehow possible by temporarily adding more specs for sub-types and corresponding top-level properties to the schema, e.g. "utxo"
```
  specify "Utxo" $ \(specs, tmp) ->
    property $ prop_validateToJSON @(Utxo CardanoTx) specs "utxo" (tmp </> "Utxo")
```
and
```
  utxo:
    type: array
    items:
      $ref: "#/definitions/Utxo"
    additionalItems: false
```
* I kept these :point_up: entries for `Utxo CardanoTx` and `CardanoTx` to differentiate test failures
* Realized that a `HUnitFailure` is not properly formatted in `BehaviorSpec` -> red bin
* Found the bug in `NewTx` for the failing `BehaviorSpec`:
```
case canApply ledger utxo tx of
 Valid -> \[ClientEffect $ TxValid tx, NetworkEffect $ ReqTx party tx\]
 Invalid err -> \[ClientEffect $ TxInvalid{utxo = utxo, transaction = tx, validationError = err}\]]]
```

 We had been validating against the confirmed ledger, but not reporting it being
 invalid using the seenUTxo, so the expectation was wrong.

 This now also requires the test to wait for a `SnapshotConfirmed` before re-submitting the `secondTx`.

 And the benchmark should likely do the same.

## 2021-08-26

* ToJSON should not contain empty objects, e.g. assets in a value
  + We did remove it for the `assets`, but there are others
  + Maybe tackle this when also documenting the API format for txs

* Is the benchmark really a load-test?
  + Using `hspec` / `runSpec` would also handle and render `HUnitFailures` properly
  + This turns out to quite simple: `runSpec (it "some context" action) defaultConfig >>= evaluateSummary` (although this kills the process)

* Created a log capture template to easily capture entries like this
```elisp
(setq org-capture-templates
        '(("l" "Log" entry
           (file+headline org-default-notes-file "Log")
           "* %? %T\n%a"))
           ;; other templates
           )
```

#### Pair Programming

We start writing a "missing" unit test for broacast-to-self in NodeSpec but we realise this is not possible as it's not directly observable -> just remove the comment about the implementation details and rely on indirect observations

We switch to complete serialisation of cardano transactions, working on adding minted values to the JSON format
* Added `mint` but it seems transactions are not generated with minted value in  `genTx` for Mary => check what's going on to Alonzo

Runing the benchmark we got errors in the validation of transactions. First error is about wrong script witness, then other errors about invalid key witnesses. Some transactions are valid, and we see 18 being processed as `TxSeen`, with 12 reported as `TxValid`

Error reporting in the benchmark is painful:
  *  we should stop as soon as we get a `TxInvalid` report
  * We are missing some information when we get a validation error, namely the details of the transaction that failed and the UTxo set to which the transaction was applied -> add it to `TxInvalid` and then we can use it as regression tests when we get a failure

Adding unit test harvesting output from the Benchmark (need some love to be more usable), got the following failures:
```
ApplyTxError [UtxowFailure (MissingScriptWitnessesUTXOW (fromList [])),
 UtxowFailure (UtxoFailure (ValueNotConservedUTxO (Value 55938162 (fromList [])) (Value 107981334 (fromList [])))),
 UtxowFailure (UtxoFailure (BadInputsUTxO (fromList [TxInCompact (TxId {_unTxId = SafeHash \"d2635419a791eef0ba694bbcb66de7c7e76a865a493e7d2cc46f5c6b1ecb7b8d\"}) 3])))]")
```

`MissingScriptWitnessesUTXOW` shows an empty difference between needed and provided

Looking at how transactions are generated, we replace the property test on single transactions with one on a sequence of transactions -> The property fails, reusing the example to check why it fails

Trying to shrink the examples we have -> works for txs but not for utxos because the shrinking is not done in relationship with the UTXO

> How can we generate a valid sequence of transactions that then fails to validate against the very same UTXO set used fir generating the transactions. What is the shrinker for lists doing by default?

**Answer**: The reason applying several transactions at once vs. applying one by one fails is that we throw away the delegation pool state between each application when we generate them, we only keep the  changed UXxO set. This is not the case in the `applyTxsTransition` which carries over both  the UTxO set and the DPState, so transactions can now fail.

Not applying the transactions as a list but one by one works!
* Seems there's something wrong with the way we are applying the transactions to the ledger?
* => changing the interfcae of the `Ledger` to only apply _one_ transaction at a time
* It's probable the failures we are seeing in the benchmark is caused by reordering of transactions?

We see more `InvalidWitnessesUTXOW` failure, with a list of public keys
* Issue probably comes from serialisastion of keys (and possibly script) witnesses, investigating from a failure, using the Haskell show instance to compare how it's serialised to JSON And back.

Managed to have a WitVKey constructed as:
```
key :: CryptoFailable (WitVKey 'Witness StandardCrypto)
key = do
  pubkey <- publicKey @ByteString "\150\f[\192l\179\v\136%\182%\137 \STX\215\229up\228$V\157?F\151i\236\144\SI;e\142"
  sig <- signature @ByteString "\160r\240\221\191\ACK\221*\193\178>\SUB\USL\252HAID0\DC1\NUL~\131\&0\DLEy\188\187\197u\236\&8\201\175aNK\150\141\224\190\EM\141\129\STX\155\231\226N'E\DLEZ\249\131,ao\156\156\CANA\t"
  pure $ Cardano.WitVKey (VKey $ VerKeyEd25519DSIGN pubkey) (SignedDSIGN $ SigEd25519DSIGN sig)
```

Writing a ToJSON/FromJSON instance for WitVKwey, unpacking what we had in Witnesses before => The `WitVKey` is correctly encoded and decoded

Trying to chase the source of the error we are seeing from a failing transaction, deserialising the JSON witnesses and checking if they match the input transaction's => they do

However, this transaction contains minted values with a `ScriptHash` value as policy ID, could be the case that we get a missing script witness because we don't pass down the mints in the body?

We are minting the value
```
mint = Value 0 (fromList [(PolicyID {policyID = ScriptHash "42c7a014a4cd5537f64e5ae8ec7349db3d8603e16765dc37f8fb6e67"},fromList [("
yellow0",134392),("yellow5",368980)])])}
```
which matches a script hash provided as part of the witnesses. Could it be we get a witness error because there are too many witnesses? OR a script provided is not matched in the body of the transaction? => **yes**
* The verification of script hashes checks that all script witnesses are used, and all required scripts are present
* Added JSON instance for assets in `Value` so that we complete the TxBody, bar the PP updates

Still having an error in the benchmark
```
ApplyTxError [UtxowFailure (UtxoFailure (ValueNotConservedUTxO (Value 309051813 (fromList [])) (Value 333277734 (fromList [])))),UtxowFailure (UtxoFailure (BadInputsUTxO (fromList [TxInCompact (TxId {_unTxId = SafeHash \"5e2921b6a85257bcdb0f2c5e9d96f0e5ed7cf199a646ce4d5d8961fa939bb126\"}) 2])))]")
```

It's perfectly possible for a submitted transaction to not be applicable at `NewTx` time, but in the `HeadLogic` we still submit it as a `ReqTx` _and_ report a `TxInvalid` to the client
* In the original paper, transactions are required to apply to the confirmed UTxO set before being propagated
* Changing the logic of `NewTx` to:
  * Validate transaction against confirmed set (from latest snapshot
  * Not send a `ReqTx` if the transaction does not apply
    The behaviorSpec test now fails
    ```
           FailureException (HUnitFailure (Just (SrcLoc {srcLocPackage = "main", srcLocModule = "Hydra.BehaviorSpec", srcLocFile = "test/Hydra/BehaviorSpec.hs", srcLocStartLine = 248, srcLocStartCol = 15, srcLocEndLine = 248, srcLocEndCol = 31})) (Reason "Test timed out after 1s seconds"))
    ```
    which is to be expected

Two things for tomorrow/next session:
* Change in the HeadLogic and adapt the tests
* Adapt the benchmark to use hspec to run it so that we get better error reporting. It's not really a benchmark anyway, it's more a load test.

## 2021-08-25

#### Pair Programming

We should change the names of the `witnesses` fields:
* `scripts` is fine
* `addresses` -> `keys` (and break it down into a `vkey` and a `signature` part)

We discussed the perceived awkwardness of the `NodeSpec` test as it is now:
* We should test at the boundaries and stub the effects, no more, and use the same `createHydraNode` function for all tests
* This means we should move the `BroadcastToSelf` wrapper _into_ the node and not configure it outside as it is an integral part of the behaviour of the node
* Alternative would be to bake reinjection of `Event` from `Effect` into the `HeadLogic` protocol itself
* Writing a test exposing `Wait` of some event: We injet out of order AckSn/ReqSn and expect to see our own AckSn
But we see the AckSn with a weird signature... => Refactoring Node code to have a dedicated  createHydraNode function that does the wrapping
* There is a problem in our  `createHJydraNode` function: `withHeartbeat` and `withBroadcastToSelf` require and produce `NetworkComponents` which contain both sending and receiving part of the network. Solution is to refactor `createHydraNode` to `withHydraNode` as a with pattern =>  Let's take a step back and not focus too much on this refactoring => keep the test pending for now and refactor later in solo mode

We then turn our attention towards benchmark errors again:
* Fixing the test output to be less verbose so that we get a better error reporting
  Pondering if we should not write the messages into a file, but it makes things more complicatred, going for the simple thing of truncating the list of messages when displaying the error

We were waiting for `snapshotConfirmed` and we changed the serialisation format to use `Generic` which emits `SnapshotConfirmed` with a _capital C_ :facepalm:

Scaling bench again we have the timeout on waiting for confirmations again, but with more snapshots produced => Extracting the snapshot number from the confirmed ones and reporting it, instead of throwing an error and giving information, let's report progress from the benchmark
* We should use our `Tracer` to show progress in the benchmark

Investigating another failure, we see that node-3 gets a `ReqSn` that it drops because it is still processing another one. This case is actually incorrect, we should `Wait` if we get a `ReqSn` that _could_ be valid in the future:
Writing a unit test in HeadLogic:
* Send 2 ReqSn in a row, should wait the 2nd one
* Receiving a ReqSn which is from the past should fail

Added some tests to cover the case of snapshots "from the future", re-running the benchmarks works on AB's machine, yielding 50-70 snapshots whereas it fails on SN's machine which is faster

Node 1 ends up not emitting snapshots, seems like it is not emitting a network effect to send `ReqSn` message
Trying to drop the `null (seenTxs )` condition works => the condition should be at the level of the guard so that we don't "consume" The `DoSnapshot` event without either waiting or emitting a `ReqSn`
* There is a property waiting to be written there, expressing snapshot strategy invariants in terms of variation of state/sequence of events.

Benchmark now runs to completion without failing :tada:

Discussing the snapshot strategy as it's getting somewhat cumbersome now

## 2021-08-24

#### AB Solo Programming

> (Cont'ed work on Tx generator)

Setting most values to 0 lead to an error in the generator, with `all frequencies set to 0`. `QC.frequency` is used in different sections of the generator:
* To generate credentials registration => some `XXCred` must be non 0
* To generate delegation => `frequencyKeyCredDelegation` or `frequencyScriptCredDelegation` must be non 0, or there must not exist a stake pool to delegate to (in `DPState` ?)
* To generate withdrawals => we use defaults so should be fine?

Got another error now:
```
ApplyTxError [UtxowFailure (MissingScriptWitnessesUTXOW
```
So the transactions are generated sometimes with script addresses which obviously require a script witness, which we simply drop when creating the witnesses... => Going to add handling of script witnesses in the `CardanoWitness` data structure
* The script witnesses field is actually a `Map ScriptHash Script`, trying to serialise it as an object?
  Interestingly there's a `ToJSON` instance for `ScriptHash` but no `ToJSONKey` which is somewhat sad
* => Added scripts witnesses to the `ToJSON` instance for witnesses, and `ToJSONKey/FromJSONKey` instances for `ScriptHash`, now testing to see if I get failures in golden and roundtrip for witnesses, which should be the case...
* Added JSON instances for `Timelock` so that the JSON instance for witnesses is simpler

All serialisation tests now pass, now having an even more complex error with several issues:
```
Left (ValidationError {reason = "ApplyTxError [
UtxowFailure (MissingScriptWitnessesUTXOW (fromList [])),
UtxowFailure (InvalidWitnessesUTXOW [VKey (VerKeyEd25519DSIGN (PublicKey \"\\177g\\EM@R\\DC2\\251\\129\\GS\\175\\211+t\\146\\161\\205\\174\\138\\247\\154S\\244>\\r\\f%\\195U\\141\\166\\234\\&9\")),VKey (VerKeyEd25519DSIGN (PublicKey \"\\252]=\\212&\\139\\138\\240\\185\\ESC\\185\\GS\\186Dk\\164\\ESC`\\249I\\186\\163\\224K\\r\\SI\\192KT\\204\\160\\SO\")),VKey (VerKeyEd25519DSIGN (PublicKey \"\\150\\f[\\192l\\179\\v\\136%\\182%\\137 \\STX\\215\\229up\\228$V\\157?F\\151i\\236\\144\\SI;e\\142\")),VKey (VerKeyEd25519DSIGN (PublicKey \"o9\\174\\133\\251V\\252\\247\\210j\\187\\DC4\\178\\223@\\225\\182\\&9\\148\\a\\229\\\"4{\\185XR\\210<\\245\\154\\255\")),VKey (VerKeyEd25519DSIGN (PublicKey \"J\\219\\247.<\\203\\238\\216\\162\\EMhY{\\ESCk#\\214\\155\\170\\206J\\210\\FS\\206\\130\\209\\158s\\255\\&4\\255\\ETB\")),VKey (VerKeyEd25519DSIGN (PublicKey \"\\EOT0\\ETBo\\183\\n\\138\\182\\143\\192#\\172\\183\\243\\245\\215Sp\\201\\220\\DLE)\\SYNQ\\167\\ETB\\251\\218e\\ETX\\132\\196\")),VKey (VerKeyEd25519DSIGN (PublicKey \"h\\239\\210sTVfp\\NAK2-\\130\\STX\\253a\\DC2\\209\\204n\\245\\188\\213\\138cG\\136\\186I\\r\\249\\173\\143\"))]),
UtxowFailure (UtxoFailure (ValueNotConservedUTxO (Value 230733318 (fromList [])) (Value 230733318 (fromList [(PolicyID {policyID = ScriptHash \"42c7a014a4cd5537f64e5ae8ec7349db3d8603e16765dc37f8fb6e67\"},fromList [(\"yellow1\",729252),(\"yellow2\",901652),(\"yellow4\",871114),(\"yellow5\",127109)])]))))]"})
```

The transaction is relatively small:
```
{
  "witnesses": {
    "scripts": {
      "42c7a014a4cd5537f64e5ae8ec7349db3d8603e16765dc37f8fb6e67": "820181820181820180",
      "a3e84983320841577ac20d77058e440d7fb7e17e98659e921b1274a3": "83030383820282820182820181820518208200581c733aea10df2a2bb1d3019a7337b240ad64a174c919fc034fb372fdc9820182820181820418208200581c733aea10df2a2bb1d3019a7337b240ad64a174c919fc034fb372fdc9820282820182820181820518598200581c571758200680b643781738e0436291811be83c1707fc66edd4982b0e820182820181820418598200581c571758200680b643781738e0436291811be83c1707fc66edd4982b0e8202828201828201818205183582$0581cb9acb4b5682ddb6980f2471bbd13a3765e54d79ebf46417c850a609c820182820181820418358200581cb9acb4b5682ddb6980f2471bbd13a3765e54d79ebf46417c850a609c"
    },
    "addresses": [
      "8200825820b16719405212fb811dafd32b7492a1cdae8af79a53f43e0d0c25c3558da6ea395840b8de36f9836332743d8068478fd5a1e93aeff12dfade0dedf86c74a252e23c1f7903b81d43a6a8b21e42b08fb531c2e9f6e78080aa71bf234e5117a7a1328a0f",
      "8200825820fc5d3dd4268b8af0b91bb91dba446ba41b60f949baa3e04b0d0fc04b54cca00e5840ff802a5358b84e2110f981a697b60141dce0925f251a954c3c04877ea061083b9ddbfd40ce96a72e3600950bd4b866a49965480d70f0f45e186f8bcc8f9d130d",
      "8200825820960c5bc06cb30b8825b625892002d7e57570e424569d3f469769ec900f3b658e5840cb9aa3267c3c7a05aabb7e3f57b62b238590922ff9e2b4d5965d4eab5a3fee92ccb1fd095c87ee7685f18a8704b04234ba56236adfb037ea157988aa8605e902",
      "82008258206f39ae85fb56fcf7d26abb14b2df40e1b6399407e522347bb95852d23cf59aff58402e639dd813c0a9879366f7c9491ea95d70134be90687b7687308551488a556811c4fc0aced07af841f2e5cc0248af747cf3dfd506d5158d71592878800bce709",
      "82008258204adbf72e3ccbeed8a21968597b1b6b23d69baace4ad21cce82d19e73ff34ff1758404c94c33d62fd704369c110cd010a4d6ea04eb002ae6c3fbdadb0d62a84b03c0e2be84696631d82e82eb3deec595c72e5b2d810f3a95909058bc2e82549a0a104",
      "82008258200430176fb70a8ab68fc023acb7f3f5d75370c9dc10291651a717fbda650384c45840135bcc2f58a21a9273e8e7ca481a744aefadf12b48e9e8b5b3e5e6820e04bf74113d696cd45f5b5d17ade8d23e38522902dd4463852d17c9ce4c818e61c2c107",
      "820082582068efd2735456667015322d8202fd6112d1cc6ef5bcd58a634788ba490df9ad8f5840fa9f0adb12e0ccea8ef31c656af30b473334c026228f223940e08f2ec344c6c9cc0d3a9b4ba0f597f79fb84bb885fd59089fc12890c3563b96a4121e68fb2701"
    ]
  },
  "body": {
    "outputs": [
      {
        "address": "addr_test1qqzfllufs42yh9tz3j5zeqeh8v789hvzvz57kd4n5xez0pnc0554t3aspn7xrc0ekfq7he5gwwx935kc8yzx00znxr3shu4jta",
        "value": {
          "lovelace": 46146663
        }
      },
      {
        "address": "addr_test1qryc674js99w50kjf30heds8eqqe0vre3d8487swgrmd7q5a8uwp3k06h9vg32z7lrnzjvpey9eymx7zq8atvz755sjqcguqss",
        "value": {
          "lovelace": 46146663
        }
      },
      {
        "address": "addr_test1qz2y2kkjyhz4d5957msrgtesv85aerhynpgp29fnrxq676zpgz2ae0fmt5rr6kzr97c4e0qg8jvvnx4ktjnlx7unu4wsaad457",
        "value": {
          "lovelace": 46146663
        }
      },
      {
        "address": "addr_test1xzd9pvulknjv8x5fq6d9pluz3kccxw3l8rzvjk4tzdndug2900ddnvzdkregx3scav6qjjc0vq0l9apfh9sd8983zcesws0shy",
        "value": {
          "lovelace": 46146663
        }
      },
      {
        "address": "addr_test1xqs6qrhy9hu77wms0xcryy9tcnv32340gy63ejdz7zxeqj8kf86jrtuhuy6recsnpsn9gfen2u6uueqdljnsqlvu5kpsaldxc9",
        "value": {
          "lovelace": 46146663
        }
      },
      {
        "address": "addr_test1qqh8gkdmj6d8exd4tq65hql93dclhkfamh7dgr6etf8l4k5akymz4y4zwhufvwrymmy08acmy2ujkllln7jcs43k87ys04zqf8",
        "value": {
          "lovelace": 3
        }
      }
    ],
    "inputs": [
      "03170a2e7597b7b7e3d84c05391d139a62b157e78786d8c082f29dcf4c111314#20",
      "03170a2e7597b7b7e3d84c05391d139a62b157e78786d8c082f29dcf4c111314#58",
      "03170a2e7597b7b7e3d84c05391d139a62b157e78786d8c082f29dcf4c111314#61",
      "03170a2e7597b7b7e3d84c05391d139a62b157e78786d8c082f29dcf4c111314#80"
    ]
  },
  "id": "f207b15e2b5691ce237d0b28e6e26cfc5f933281eb16c363458652d663b3dd29",
  "auxiliaryData": null
}
```

So it is missing outputs for non-ADA tokens obviously => We drop the `mint` field from the generated body and a lot of other fields, which is a remnant from previous attempt at dumbing down the Body. Just passing the body encoded as is should be fine hopefully, except we are probably dropping a lot of fields in the serialisation process => Test for applying transactions succeeds, now going to wire that in the benchmark

ETE test is now failing which is expected as the format has changed.
* Network is wrong, should unify to `TestNet` for all components. Funnily, the `Testnet` data constructor from cardano-api is different from the one in the Shelley ledger as it takes a `Magic` argument, but in the conversion process it is simply dropped.

As expected, when converting the benchmark to use CardanoTx, it fails to validate the transactions emitted because our serialisation is missing quite a lot of fields from the TxBody. We should either filter those, or complete the serialisation to handle more body fields => Covering JSON serialisation of missing fields in TX, in order to ensure we can properly encode/decode all kind of transactions, we'll deal with rejecting irrelevant transactions later on.

## 2021-08-23

#### AB Solo Programming

Continued working on generating transactions and checking roundtrip/goldeb serialisation.

Need to tweak the max transaction size parameter to find the right one:
* Default maximum tx size is set to 2048 (bytes?): https://github.com/input-output-hk/cardano-ledger-specs/blob/nil/shelley/chain-and-ledger/executable-spec/src/Shelley/Spec/Ledger/PParams.hs#L320
Settting it to 1MB for the moment

Got a different error this time:

```
ApplyTxError [UtxowFailure (UtxoFailure (UpdateFailure (NonGenesisUpdatePPUP (fromList [KeyHas
h \"099f27f2d9bc901017518ee78b9b12a52ce658142e255666e2ce0b9d\",KeyHash \"859e3a86e34626df256a84ee03d813819aa731e854b6e4034e7024e0\",KeyHash \"a
01f063c96ada95334fcdc7beb3a8fb2d0ff4ee8d206be17fa1becae\",KeyHash \"a94e6fffab278ffef8092918bc3ae6ac47d3cf8d9f4b923ecbfd8236\",KeyHash \"f90e54
1ed22c517263ab0885721c02f08a313b21de009efd3672afed\"]) (fromList []))))]"})
```

Trying to strip the generated transactions' body from updates stuff but turns out it's not as simple as this, of  course, simply stripping the body from the parts we are uninterested in leads to more errors:
```
[UtxowFailure (InvalidWitnessesUTXOW [VKey (VerKeyEd25519DSIGN (PublicKey \"J\\21
9\\247.<\\203\\238\\216\\162\\EMhY{\\ESCk#\\214\\155\\170\\206J\\210\\FS\\206\\130\\209\\158s\\255\\&4\\255\\ETB\")),VKey (VerKeyEd25519DSIGN (
PublicKey \"h\\239\\210sTVfp\\NAK2-\\130\\STX\\253a\\DC2\\209\\204n\\245\\188\\213\\138cG\\136\\186I\\r\\249\\173\\143\"))]),UtxowFailure (Miss
ingTxBodyMetadataHash (AuxiliaryDataHash {unsafeAuxiliaryDataHash = SafeHash \"8493f75f77f6f02b5342998e180be02fa132c26fba140bdb51026d9f1a2f6bce
\"}))]"})
```

As pointed out by Jared, we can tweak the generator by setting various parameters in the [Constants](https://github.com/input-output-hk/cardano-ledger-specs/blob/91e1c199c31ad3d93e4ac4715b3e7bb8526e97cd/shelley/chain-and-ledger/shelley-spec-ledger-test/src/Test/Shelley/Spec/Ledger/Generator/Constants.hs#L47-L48) argument

#### Pairing Session

Reviewing TUI code written by SN

Trying to fix `NodeSpec` test by adding a `Wait` to replace `error` -> of course, unit test pass but benchmark still fails, note we have to revert to using `SimpleTx` in node and mock-chain
* One problem is that we can emit 2 times the same snapshot

Writing a `NodeSpec` test to expose the problem of not emitting 2 `ReqSn` for the same snapshot twice
* We don't see any `ReqSn` after injecting a bunch of txs -> node is not the leader
* Also we do not handle effects so we want to create the node with a list of events to prepoluate the queue and then process events until completion or  _quiescence_ eg. when the queue is empty

Starting at ed8eeaba94efffca8596e2339e03b1852d3ce4aa `BehaviorSpec` tests hang:
* We spent some time troubleshooting an issue which ended up being caused by the following code:

  ```
  runHydraNode ::
    Tracer m (HydraNodeLog tx) ->
    HydraNode tx m ->
    m ()
  runHydraNode tracer node =
    forever . stepHydraNode
  ```

  It happens that `forever` has type `Applicative f => f a -> f b`, and `(a ->)` _is actually_ an `Applicative` so forever would endlesslly evaluate a thunk which reduce to a function which cannot be evaluated further, which locks the process.

Ended up having a finer grained description of the `SeenSnapshot` than a `Maybe` to distinguish the situation from the point of view of the leader and the followers so that we don't make too many snapshots.

> There is an interesting micro-pattern here that also is prominent in cardano API which is to not have [Maybe blindness](https://runtimeverification.com/blog/code-smell-boolean-blindness/): Use expressive and "domain relevant" ADTs to express the state.

Re-running the benchmark (replacing ledger type) still fails in the followers with an out-of-order `ReqSn` but it fails much later, like in snapshot number 39 which is some progress: We get `ReqSn` for 40 but we are still processing 39 in node 2. We don't have any `InvalidEvent` in the node 3 though.

## 2021-08-22

#### Work on the hydra-tui

* Added command line parameter to decide to which node to connect using `--connect`
  + Uses the `Host` type of `hyrda-node` module `Hydra.Network`
  + Needed to add more details to `ClientJSONDecodeError` to realize that the
    `hydra-node`s in docker containers were still previous API JSON instances
  + Rebuilt the docker images and re-started nodes using `docker-compose build` and `docker-compose up -d` in `demo/`

* Start adding commands to drive the Head lifecycle
  + Rendering `[i]nit` and handling the `KeyEvent` is quite easy with `brick`
  + Now the tricky part is implementing `Client{sendInput}` for a not necessarily connected websocket

* Switching to `CardanoTx` and adding `[a]bort` was a breeze

* I would like to test `handleEvent` as it gets quite complex, but I don't know how?

* At some point I realized that the `hydra-node` containers all full cpu
  utilization - are we busy looping?
  + Yes, in the recently introduced logging rewrite when flushing the queue: https://github.com/input-output-hk/hydra-poc/pull/63

## 2021-08-20

Small note on the `APISpec` which tests our types against `api.yaml`:

```
  test/Hydra/APISpec.hs:35:7:
  1) Hydra.API, Validate JSON representations with API specification, ServerOutput
       Assertion failed (after 1 test and 7 shrinks):
         [PeerDisconnected {peer = VerKeyMockDSIGN 0}]
         {'peer': 0, 'tag': 'PeerDisconnected'}: {'peer': 0, 'tag': 'PeerDisconnected'} is valid under each of {'required': ['tag', 'peer'], 'title': 'PeerDisconnected', 'properties': {'peer': {'$ref': '#/definitions/Peer'}, 'tag': {'enum': ['PeerDisconnected'], 'type': 'string'}}, 'type': 'object'}, {'required': ['tag', 'peer'], 'title': 'PeerConnected', 'properties': {'peer': {'$ref': '#/definitions/Peer'}, 'output': {'enum': ['PeerConnected'], 'type': 'string'}}, 'type': 'object'}
```

Does not mean necessarily that the `PeerDisconnected` is implemented wrong, but in this case it was indeed the specification in `api.yaml` of `PeerConnected`!

It's a bit confusing that no `PeerConnected` was in the failing list, althuogh this might come from the batch-wise invocation of `jsonschema` and shrinking?

#### Pair programming

Discussing strategies and options for roadmap of Hydra. Could it be interesting to frame this using [Real Options](https://en.wikipedia.org/wiki/Real_options_valuation)?

Merging PR about bech32 addresses, seems like TH is a bit overkill but OTOH it's safer and less ugly than handling a `Left` impossible. Also, handling of various `addr` types is cumbersome and could be removed if we used cardano-api's functions -> put a red bin to refactor that later

Got a failure in the mock0chain serialisation of UTxO: It's because the mock-chain is using `SimpleTx` and not `CardanoTx`. Could it be made more polymorphic and agnostic in the type of transactions it transports? => Not easily

We don't report the error to the `InvalidInput` which is annoying -> moving the `InvalidClientInput` wrapper to the `HeadLogic` module to have it available there, we realise this representation is actually too complex and does not roundtrip properly in JSON. We fixed the encoding of invalid input as just `Text` and display it to the end user (in `ServerOutput`).
* Looks like we did not do the right thing the first time, namely making sure we are reporting error to the user properly

We now have a proper error message with ETE test: The transaction fails to be deserialised properly, and it points to the witnesses not being properly encoded.
* Writing unit test with the faulty transaction as JSON
* Comparing ETE encoding with what we have in the node, seems like the ETE is encoding the witness set as a CBOR list and not a list of CBOR?
* We encode a list of `KeyWitness` on the client side, which seems ok, but the encoding of `KeyWitness` is weird, depending on the type of witness it encodes it as a 2-elements list with the first element being a discriminator: We should do something symmetric in the ToJSON/FromJSON in the Cardano ledger

Serialisation of TX is working fine, and it now it fails on applying the transaction to the ledger: We'll reuse existing functions from `MaryTest`
* Previous code for applying transactions directly used `Cardano.Tx` but we have wrapped it in our type
Need to convert a `CardanoTx` to a `Cardano.Tx`
* We hit the same problem AB had for tx generation about `TxBody`: The one available in the API is not the correct one -> Changing for the proper on in `ShelleyMA`

We see the transaction is sent and injected into the ledger but it is _invalid_: We need to improve the reporting of errors about invalidity of transactions
* Make `ValidationError` more verbose which showed us our addresses were incorrect, namely we sent `Mainnet` and receive `Testnet`
  ```
  {"transaction":{"witnesses":["8200825820db995fe25169d141cab9bbba92baa01f9f2e1ece7df4cb2ac05190f37fcc1f9d58400599ccd0028389216631446cf0f9a4b095bbed03c25537595aa5a2e107e3704a55050c4ee5198a0aa9fc88007791ef9f3847cd96f3cb9a430d1c2d81c817480c"],"body":{"outputs":[{"address":"addr1vx35vu6aqmdw6uuc34gkpdymrpsd3lsuh6ffq6d9vja0s6spkenss","value":{"lovelace":14}}],"inputs":["9fdc525c20bc00d9dfa9d14904b65e01910c0dfe3bb39865523c1e20eaeb0903#0"]},"id":"56b519a4ca907303c09b92e731ad487136cffaac3bb5bbc4af94ab4561de66cc"},"output":"transactionInvalid","validationError":{"reason":"ApplyTxError [UtxowFailure (UtxoFailure (WrongNetwork Testnet (fromList [Addr Mainnet (KeyHashObj (KeyHash \"a346735d06daed73988d5160b49b1860d8fe1cbe929069a564baf86a\")) StakeRefNull])))]"}}
  ```

Node now fails because of missing ToCBOR/FromCBOR instances for `CardanoTx` which prevents proper communication with other nodes.
* We realise our `CardanoTx` type is problematic as the `TxId` sshould always stays in sync with the `TxBody` -> remove it from the data structure and recompute it every time
* We got stuck in decoding the `Annotator TxBody` as there is no `FromCBOR TxBody` instance: The `FromCBOR` class provides a `Decoder` but the `runAnnotator` requires access to the underlying `ByteString` which is annoying and prevents us to use a `FromCBOR (Annotator a)` wihthin a `FromCBOR` instance needing a `FromCBOR a`.
* Getting dragged into the weeds of how transactions get serialised inside a node....
* Solution is to `decodeBytes` then use those bytes as input to the `decodeAnnotator` function. We write the `ToCBOR/FromCBOR` instances of `CardanoTx` using the underlying `FromCBOR(Annotator Tx )` instances and reconstruct the txId using the body

Finally got a green ETE test! :tada:

#### AB Solo Programming

Implemented a basic `Arbitrary` instance for `CardanoTx` to have a proper roundtrip and golden test.
I have made the instance use a `genCardanoTx` function that will come in handy once we want to generate sequences of valid transactions, for example in the benchmark or end-to-end tests.

Now adding a ToCBOR/FromCBOR roundtrip test for completeness' sake.

Got failures when trying to quickcheck application of transactions to the Cardano ledger as the generated transactions run on the `Testnet` and not the `Mainnet` which changes the addresses used. -> Settle on using `Testnet` everywhere

Then another failure: The problem is that generated transactions are more complex than what we cope with in the ledger apparently.
* BTW, it's really not obvious how to meaningfully shrink a transaction!
* The transaction generated are actually _using_ the auxiliary data so when we simply drop those in the generator, we make the transaction possibly invalid -> Add the auxiliary data as a field to the `CardanoTx`so that we have all the information for a real transaction.

## 2021-08-19

#### AB Solo

Looking at writing a genertor for our `CardanoTx`. There is a `genTx` function provided in `ledger-specs` : https://github.com/input-output-hk/cardano-ledger-specs/blob/master/shelley/chain-and-ledger/shelley-spec-ledger-test/src/Test/Shelley/Spec/Ledger/Generator/Utxo.hs#L103 which produces valid transactions. Trying to salvage [work I have done before on model based tester](https://github.com/input-output-hk/hydra-poc/blob/ef7bb1219f8a3a791475b5e3ab4233dcbcef7779/hydra-model/test/Hydra/ModelSpec.hs#L47)

#### Ensemble Session

Follow-up on update/abort in PAB: We can't both wait for updates and expose endpoints because the update resumption always is done from the tip of the chain apparently, which means that by the time the abort is done, the update will miss the abort transaction. => activate 2 different contracts in 2 different threads

We add more tickets to the backlog on Miro, filling in some gaps we perceive in what's need for the milestone. We also agree on making less tickets "ensemble-only" to allow team members to pick more stuff when working alone.

We end the session closing the loop with the "real" cardano ledger in the Head:
* AB had prepared To/FromJSON instances for most of our types, so we could start by wiring up the `Hydra.Ledger.Cardano`
* When simply using `cardanoLedger` in `hydra-node`, the new `Tx` and associated `Utxo` types were used
* We had still an error when deserializing a `Commit` client input and added the aeson error to the `APIInvalidInput` error trace
* Finally we realized that it was not parsing because the address format we used in our e2e fixture is using `bech32`, while we were still de-/serializing a raw hex serialization for the address

## 2021-08-18

#### Engineering Meeting

- Two solutions had been researched, but not audited yet
  + One is implemented now by Inigo
  + Both would be transparently supported by the node (when verifying)

- Some little addition required in libsodium to make it possible to construct a multisig signature so that, on the verifier side no change would be needed and classic Ed25519 verification can be used.

- Generating and not reusing nonces is a vital part (of engineering)

- While it works in practice at the moment, the theory behind the MuSig2 needs to be validated from a mathematical standpoint.

- Next steps
  + Have it theoretically defined -> will yield a formal definition
  + Implementation / changes to libsodium are checked against that

- Really the most complicated part is managing nonces
  + To produce a partial signature the signing party needs to have the nonce for it from all other signers
  + Signers need to produce those nonces and need to keep a state of already produced nonces because reusing a nonce means disclosing private key. This implies keeping state on nodes for generated nonces
  + Aggregation can be done by anyone, it does not handle any secret
  + Aggregation of public keys and conversion from prime order group can be done once, at startup time

- Other projects at IOHK will be using a non-interactive multi-signature scheme which requires changes on the verifier
  + They will require a hard-fork then?

- Code is located at https://github.com/input-output-hk/musig2, not production ready but something we can iterate on.

Then discussion about non-custodial head deployment model with some delegation, something like lightning with watchtowers. Conclusion is that it seems feasible as long as  lawyers agree this is indeed a non-custodial solution.

#### Ensemble Session

There's no generally agreed upon JSON representation of a cardano transaction, which is somewhat annoying: In the cardano-api there are `ToJSON` instances but no `FromJSON`, and only for some parts of the API.

Switch to representing the utxo as a map from `TxIn` to `TxOut` instead of an object with a ref field and an output field: This means will be encoding the `TxIn` as it's done in the cardano-api, namely as a string with transaction id plus index.

We should write roundtrip serialisation tests for `TxId`, using the `Gen TxId` available in cardano-api perhaps?
There are actually 2 interesting properties:
* conformity with cardano-api
* roundtrip ToJSON/FromJSON

Quick reflection on the session: We lost track this morning of our TDD principles, did not run our ETE test once and got lost in the weeds of implementing serialisation code for the full transasction whereas we would only need the UTXO to make some progress (eg. be able to sned `commit` commands).

Discussing demo:
* what kind of audience are we targeting? devs/enthusiasts/SPOs.. -> interested in technical stuff
* summit is also a wider audience so having something graphical to show?
* the message is about _scaling_ to global use cases
* is it the first time in Cardano we are "locking" fund?
* commits are mandatory, and an integral part of the head's capabilities

Do we really need a "lay people" demo? => Probably not, it might blur the message, letting people think this is all done and packages where it really is not => something to leave for marketing people to work on, to carve the right message

No need to have the 3 of us working on finishing serialisation, AB is going to wrap up the `Cardano` head ledger so that we can have ToJSON/FromJSON instances working and tested, then we pick up the ensemble session working on the validation and integration of actual ledger.

#### AB Solo Programming

Managed to get a reduced out-of-order snapshot test case, after extracting an immutable prefix from the events stream so that keys and committed UTXOs are right. Trying to plug this reduced test case in the shrinker does not lead to more shrinks so it seems in a sense to be minimal.

Struggling with getting the ToJSON/FromJSON instances right. Wrote a roundtrip test for UTxO and then the JSON instances would seem easy enough, but there's this `crypto` and `era` type parameters which are pretty annoying.
* Solution is: Make `Crypto crypto` a constraint for all typeclasses and a parameter for types and this will make testing easier

Got everything to compile and test to run, but roundtrip is failing. Going to troubleshoot.
* Trying to reproduce test failure in the REPL, but it does not work as easily: Several instance of FromJSON are in scope as the `cabal repl` command loads all the files from the component
* The issue is in the parsing of `TxIn` as key in maps
  ```
  Left "Error in $: parsing Natural failed, expected Number, but encountered String"
  ```
  As expected, working with encoded txIn is a PITA...


Making progress, can now properly serialise UTXO and witnesses:
```
Hydra.Ledger.Cardano
  Cardano Head Ledger
    JSON encoding of (UTxO (ShelleyMAEra 'Mary TestCrypto))
      allows to encode values with aeson and read them back
        +++ OK, passed 100 tests.
    JSON encoding of (UTxO (ShelleyMAEra 'Mary TestCrypto))
      produces the same JSON as is found in golden/UTxO (ShelleyMAEra 'Mary TestCrypto).json
    JSON encoding of (WitnessSetHKD Identity (ShelleyMAEra 'Mary TestCrypto))
      allows to encode values with aeson and read them back
        +++ OK, passed 100 tests.
    JSON encoding of (WitnessSetHKD Identity (ShelleyMAEra 'Mary TestCrypto))
      produces the same JSON as is found in golden/WitnessSetHKD Identity (ShelleyMAEra 'Mary TestCrypto).json
```

## 2021-08-17

#### Pairing Session

Working again on signing a transaction to submit to the head, relevant function is `signShelleyTransaction` from cardano-api, but unsure if this is the right way to go as it seems a bit hard to work with.

We start trying to salvage what we did for [MaryTest](https://github.com/input-output-hk/hydra-poc/blob/master/hydra-node/src/Hydra/Ledger/MaryTest.hs#L10) in order to build the `txBody` but give up after some efforts building the transaction: The ledger API used for `MaryTest` is too low level, we should really start from what we need in cardano-api, namely `signShelleyTransaction` and resolve issues from there.

Looking at how to build a transaction from the cardano-cli, what kind of data it provides. -> it uses `TxBodyContent` passing the different bits of information. Seems like a good strategy is to use exclusively stuff from `Cardano.Api` module which exposes the full node API.

For the moment, we use the `getTxBody` and `getTxWitnesses` to extract the data from the signed tx and just shove it as encoded strings into the JSON, but we want to have more details in the transactions.

We managed to build a complete transaction and print it in encoded form, now trying to format a transaction in JSON to send to the node. It's mildly annoying the cardano API does not provide default/empty values for a `TxBodyContent` so that we could just update the parts we are interested in, but it's nice it provides explicit types (note `Maybe x`) for all fields.

Also, we created a minimal JSON serialization of a Cardano `Tx` by "viewing" the `TxBodyContent` and using (partially) available `ToJSON` instances for `TxIn` and `TxOut`.
```
{
  "witnesses": [
    "8200825820db995fe25169d141cab9bbba92baa01f9f2e1ece7df4cb2ac05190f37fcc1f9d58400599ccd0028389216631446cf0f9a4b095bbed03c25537595aa5a2e107e3704a55050c4ee5198a0aa9fc88007791ef9f3847cd96f3cb9a430d1c2d81c817480c"
  ],
  "body": {
    "outputs": [
      {
        "address": "addr1vx35vu6aqmdw6uuc34gkpdymrpsd3lsuh6ffq6d9vja0s6spkenss",
        "value": {
          "lovelace": 14
        }
      }
    ],
    "inputs": [
      "9fdc525c20bc00d9dfa9d14904b65e01910c0dfe3bb39865523c1e20eaeb0903#0"
    ]
  },
  "id": "56b519a4ca907303c09b92e731ad487136cffaac3bb5bbc4af94ab4561de66cc"
}
```

Now need to make the test pass!

## 2021-08-16

#### Ensemble session

* Discussion on user interfaces and how or whether to split between a high-level
  "wallet" and more lower-level management UI
* Set off to "use the cardano ledger"
  + Revisited codebase and see what's in `MaryTest`, what would be missing and where we likely need to change things
* What's our goal? Start from the outside! We want to have our end-to-end test be using cardano transactions
* We use our "own" json format, but do intend to support the "serialized cbor" format for accepting transactions later on
  + Rationale being, that some `ServerOutput` is showing full transactions and clients likely are interested in comparing sent / seen transaction `outputs` etc.
* We stopped at signing the transaction, which in particular is not provided by
  the `cardano-ledger-core` based API we had been using for constructing addresses, so we think about switching to using `cardano-api` for constructing / signing a transaction
  + Also, it seems to be the most "blessed" and somewhat high-level API for dealing with Cardano transactions

* Few tools and documents mentioned that are quite useful when working with Cardano data:
  * [bech32](https://github.com/input-output-hk/bech32/): very simple yet powerful for converting strings to/from bech32)
  * [cardano-addresses](https://github.com/input-output-hk/cardano-addresses): handy command-line for creating, hashing and inspecting addresses and scripts. It has a nice(r than cardano-cli) interface.
  * [cbor.me](http://cbor.me/): simple tool for inspecting hex-encoded CBOR content
  * [Mary CDDL](https://github.com/input-output-hk/cardano-ledger-specs/blob/master/shelley-ma/shelley-ma-test/cddl-files/shelley-ma.cddl) & [Alonzo CDDL](https://github.com/input-output-hk/cardano-ledger-specs/blob/master/alonzo/test/cddl-files/alonzo.cddl): CBOR specifications for Cardano binary types.

#### SN Working on the TUI

* Creating a first draft for a terminal user interface using `brick` to "manage a hydra node"
  + This will be a Hydra client, which connects to a (local) hydra-node
  + Will focus on introspecting the hydra-node and the Head state, as well as opening and closing
* Start with static Brick UI which only shows `version` of the TUI and can be quit
* Attaching it to the `hydra-node` using a `Client` component (see ADRs) which opens a websocket connection to the `hydra-node`
  + For now hard-coded host and port
  + Deserialize `ServerOutput` and handle them as "application-specific events" using `customMain`
  + For example `PeerConnected` updates a list of `connectedPeers` in the State and `draw` paints them
* Making the `hydra-node` connection robust ist non-trivial though
  + Connectivity should ideally be known to the UI
  + Changing the State to `Disconnected | Connected {...}` to make "invalid states unrepresentable"
  + Extend event type to be something like `ClientConnected | ClientDisconnected | Update ServerOutput`
  + Retry connection upon `ConnectionException` of `websockets` is not enough, need to catch and retry also on `IOException` (initially)
* Next steps:
  + Testing, any interesting properties in handling events / drawing?
  + Command line parsing for picking `hydra-node` to connect to
  + Adding commands and conditional rendering on `HeadState` -> How to infer it and which command possible from `ServerOutput`?

## 2021-08-13

#### AB on Logging

Seems like the JSON logger we are using is actually unreliable, some messages appear truncated in the output, like:
```
{"thread":"41","loc":null,"data":{"network":{"data":{"trace":[["event","receive"],["agency","ClientAgency TokIdle"],["send",{"contents":{"tran\sactions":[{"outputs":[1797,1798,1799,1800,1801,1802,1803,1804,1805,1806],"id":329,"inputs":[1785,1795]},{"outputs":[1807,1808,1809],"id":330,\"inputs":[1801,1802,1803,1804,1806]},{"outputs":[1810,1811,1812,1813,1814,1815],"id":331,"inputs":[1798,1805,1807,1808]},{"outputs":[1816,1817\,1818],"id":332,"inputs":[1796,1800,1810,1813,1815]},{"outputs":[1819,1820,1821],"id":333,"inputs":[1797,1799,1809,1811,1812,1814,1816,1818]},\{"outputs":[1822,1823,1824,1825],"id":334,"inputs":[1819,1820,1821]},{"outputs":[1826,1827,1828,1829],"id":335,"inputs":[1817,1823,1824,1825]}\,{"outputs":[1830],"id":336,"inputs":[1826,1828]},{"outputs":[1831,1832,1833,1834,1835,1836,1837],"id":337,"inputs":[1822,1830]},{"outputs":[1\838,1839,1840,1841],"id":338,"inputs":[1829]},{"outputs":[1842,1843,1844,1845,1846,1847,1848],"id":339,"inputs":[1827,1831,1832,1834,1835,1836\,1837,1840]},{"outputs":[1849,1850,1851,1852,1853],"id":340,"inputs":[1833,1841,1843,1844,1847,1848]},{"outputs":[1854,1855],"id":341,"inputs"\:[1838,1839,1842,1846,1849,1850,1851,1852,1853]},{"outputs":[1856,1857,1858,1859,1860],"id":342,"inputs":[1845,1854,1855]},{"outputs":[1861,18\62,1863,1864,1865,1866,1867,1868,1869],"id":343,"inputs":[1858,1860]},{"outputs":[1870,1871,1872,1873,1874,1875,1876,1877,1878,1879],"id":344,\"inputs":[1856,1857,1862,1865,1866,1868]},{"outputs":[1880,1881],"id":345,"inputs":[1859,1870,1871,1874,1875,1876,1878,1879]},{"outputs":[1882\,1883,1884,1885,1886,1887],"id":346,"inputs":[1861,1864,1877]},{"outputs":[1888,1889,1890,1891,1892,1893,1894,1895,1896],"id":347,"inputs":[18\63,1873,1880,1883,1884,1885,1887]},{"outputs":[1897,1898,1899,1900,1901,1902],"id":348,"inputs":[1869,1872,1882,1886,1888,1890,1891,1894]},{"o\utputs":[1903],"id":349,"inputs":[1867,1889,1892,1893,1898,1899,1900,1901,1902]},{"outputs":[1904,1905],"id":350,"inputs":[1881,1895,1896]},{"\outputs":[1906,1907,1908,1909,1910,1911,1912],"id":351,"inp]},{"outp

```

Simplifying logs using a simple queue where log messages are written to and read from in another thread which is responsible for dumping them in JSON to stdout, adding timestamp and various metadata. Ended up not using Katip as it still adds some cruft on top of what we really need, jsut wrote a simple thread-based logger that pumps from a queue and write to stdout.

Added some simple test as I noticed this code is never tested directly.

Logging format is simpler, extracting events become:
```
$ cat /run/user/1001/bench-f531fd03b79aa8ca/1 | jq -c 'select((.message.tag == "Node") and (.message.node.tag|test("ProcessingEvent"))) | .message.node.event'
```

Rerunning the benchmark I still have an incorrectly formatted log entry for the first node, which seems to be the one generating the error, but it's unclear from the error message.

So the logs are truncated because of the error sent, which is ok but it's unclear why an entry in the middle of the file could be incorrect. Could be caused by the flushing of the logs I have added to `Logging` as we can still write more logs even when the inner action is interrupted by an exception that prevents proper evaluation of the JSON data?

Dumped events from node 3 whose last action is a `ReqSn` and which seems to crash to as it's output is incomplete, trying to reproduce the failure using those logs. But I am still unable to reproduce the `error` thrown from `update` in HeadLogic, even though `feedEvents` now just discards `LogicError`s, probably because the logs are truncated when the exception is thrown.

Trying to remove the `error` call and replace with a standard `LogicError` specialised for `InvalidSnapshot`. Still got a benchmark failure as some messages are not received.

I probably should give up for now... Cannot reproduce the failure using the logs which is really annoying, will try again later.

#### Ensemble Session

Back to work on the External PAB

What we are really interested in observing are the transactions that will be reflected to the Node as `ChainTx` values. Can we observe the "redeemer", or we don't need to, we just need to observe the inputs of the transactions (eg. the `AbortTx` Utxos come from the inputs)

We don't need much information from the tx comming back from the chain, because by definition they have been validated so they are correct. This implies we need to split the `OnChainTx` in 2, one for sending txs and one for receiving them. By separating the `OnChainTx` in 2 types, we add more logic to the head code but remove logic from the PAB/Contracts which is good.

For `OnCloseTx` we only need the snapshot number, and then we can verify the number against our latest confirmed snapshot:
* If it's same => OK
* If it's lower => post a contestTx
* If it's greater => We have a problem

Adapting `MockChain` to convert between on and posted transactions, so far it was only forwarding what it received.

In the PAB we now want to convert whatever we observe from the current state to an `OnChainTx` which we'll send to the client. We cannot use the same types in the PAB and the client (Node) because that introduces coupling, and the PAB share types with onchain contarct and we don't want to tie our haskell code with plutus code.

We are stuck on the `abort` test, the endpoint is called but server returns an error 500 saying it's not there, which might come from incorrect body (but not the case here) or more simply from the fact the `endpoint` promise is not called in the contract.

`select` in plutus says that:
```
-- | @select@ returns the contract that makes progress first, discarding the
--   other one
```

So if the first "progressing" contract is waiting on the chain for something, then you're stuck. We could use 2 different contracts activated, one for listening to transactions, another one for endpoints and interacting with the head, but plutus team is working on another solution: passing a `Promise` to the `waitForupdate` function that makes it possible to have endpoints active while waiting, leading to a `Timeout` in the waiter code.

We part ways for the week setting our goal for next week: Integrate real ledger into the head. We'll leave the PAB and Plutus stuff aside for the moment and focus a couple weeks on the Hydra node itself, possibly adding some frontend (wallet for end users, TUI for admins).

## 2021-08-11

#### Hydra Engineering Meeting

* Discussing issue with ν_initial validator:
  + We initially thought the PTs would be paid to public key of participants, but actually this does not work because we need to be able to post an abort transaction which implies any participant must be able to consume the multiple UTxO from the Init transaction.
  + We need to have the output containing the PTs to be actually paid to a script, which is the ν_initial script, and have the verification key be passed as datum so that the commit transactions are valid iff their signing key matches verification key.
  + Tricky thing about this - in order to "discover a Hydra head" the address to which the PT is paid is ideally known in advance
  + Having a "single" validator for all Hydra head instances should be fine (according to researchers)

* We currently rely on the fact that the datum of the statemachine validator ν_SM is included in the `init` transaction
  + Manuel: This is not always the case! Datums do not **need** to be included in the transaction producing [the outputs holding] them.

* How are we going to get the committed UTXO to pass to the collectCom endpoint to build the transaction? Right now in the test, they are known in advance but that won't be the case in real code, because the poster only has access to the chain? Or maybe not and just pass around the UTxO off-chain.

* We need to pass in the ν_initial datum the parameter to reconstruct the address of the ν_sm state machine validator.

#### Ensemble session

* Added and vetted new coding standards
* Started to consolidate `master` with `contract-sm` and `origin/KtorZ/experiment-move-lift-params-to-datums` work streams on our plutus contracts
  + Individual modules for each of our three contracts (head statemachine, initial and commit validators)
  + Offchain / PAB glue code into the `Hydra.Contract.PAB` module

* SN discovered that `doom` emacs has a feature for yanking (and browsing) github at point using `SPC g y`

## 2021-08-10

* Updating `plutus` and dependencies to continue investigation of weird behavior of smart contracts on semantically equivalent changes
  + New version of `plutus` changes how `endpoint` work, this function now takes a continuation
  + The default port and HTTP api paths have also changed
* After having it compile again, the changes which made it pass before do fail the test now whereas what was passing before does fail now!?
* Plutus team suspects it's ordering issues

## 2021-08-09

#### AB

Back to work after 2 weeks vacations, catching up.

Recreated yubikey after the first one got destroyed when I dropped the laptop on hte wrong side, need to reorder a new one as spare. Fortunaly, I had an encrypted volume containing the secret keys as backup so I was able to restore the keys on the new card relatively easily following Dr.Duh's guide https://github.com/drduh/YubiKey-Guide/#configure-smartcard.
The only snag I had was that gpg keeps the state of the key in its store, so reimporting it does not change the flag saying the key is on the card. I had to `--delete-secret-keys` manually to remove the key completely from the storethen reimport it then move it to smartcard.

Also recreating development VM. For some reason, the disks and FW rules still existed and were  not completely destroyed when I used `terraform destroy` so I had to remove them from the console directly. Also, need to `gcloud config configurations activate default` to use the correct account settings. It's annoying gcloud does not allow per-directory configurations... Took about 1h8m to recreate haskell dev VM from scratch.

Reading layer2 market survey document coordinated by Ahmad. Seems like _isomorphic transactions_ are really a distinguishing of Hydra from all other proposals, which either are limited to special transactions, eg. payments, or rely on specialised contracts.

Checking _Red bin_ to see if there's some useful employment of my time to do:
* Working on cleaning up working directory for tests
* Exposing a [test prelude](https://github.com/input-output-hk/hydra-poc/pull/53) in a new package.

## 2021-08-05

**Mb**

- Done some more testing and exploration with MPT, in particular, playing around with different alphabet's sizes.
- Refined a bit the test suite with a more precise formula w.r.t to the computation of the 'average' proof size.
- Read up on Verkle Trees and vector hashes
- More discussions and meeting on the Adrestia's side.

## 2021-08-06

**MB**

- Continued the work on getting static addresses for init and commit contracts. This also included reworking a bit the existing contractSM so that it'd distribute the participation tokens
  to static init contracts, which can be observed from the `watchInit` endpoint. Doing so, I've also refactored a bit the module structure to more clearly separate on-chain from off-chain code.

- Opened a PR on Plutus to add an extra `MustSatisfyAnyOf` primitive for the `TxConstraints`, necessary for expressing some of the conditions we have in our various Hydra contracts. (https://github.com/input-output-hk/plutus/pull/3706)

- Investigated Plutus' contract size, and why they are so large. Opened an issue with some findings, and discussions with MPJ: https://github.com/input-output-hk/plutus/issues/3702

## 2021-08-04

**MB**

- Mostly busy with Slack conversations and document reviews on various topics, but mainly, Adrestia, Plutus-core and the use of datum-parameterized contracts vs compilation-parameterized contracts.

## 2021-08-03

**MB**

- Stumbled upon https://vitalik.ca/general/2021/06/18/verkle.html, which I haven't read beside the intro which has enough to keep me captivated:

  > [Verkle Trees] serve the same function as Merkle trees. [...] The key property that Verkle trees provide, however, is that they are much more efficient in proof size.

- Also discussed with Matthias Fitzi some possible improvements of the MPTs proofs:

  - Each node could store their children hashes as Merkle Trees, this allow to reduce the overall proof size by a factor of 3.
  - We may want to try shorter alphabet, to create slightly longer proofs but with less neighbors on each levels.
  - We've seen in previous simulations that even with short concurrency factors (~20), head networks would still perform reasonably well. So there's a right limit to find which lead to satisfactory performances.

- I also had a go at inspecting the sizes' of our Hydra contracts. It's rather big. 11KB for the state-machine, 8KB for the close and initial. We may want to consider optimization to make scripts smaller.

## 2021-08-02

**MB**

- Worked on an implementation of Merkle-Patricia Tree, including already a few of the necessary optimization w.r.t to the storage of the prefixes.

- Writing a few QuickCheck properties revealed that we may have a proof size problem. While it is true that the size of proofs is in `log(|U|)` (for `U` the Utxo set), each
  element in the proof may embed up to 15 hashes, so for reasonably large UTxO set, we end up with proofs carrying 35/40 hashes! Since a proof is needed **per** input and **per**
  output for each transaction, we may rapidly consume all the available space.

# July 2021

## 2021-07-29

- We have been observing weird / blocking issues with Plutus: https://github.com/input-output-hk/plutus/issues/3648

#### Pairing

- Continued the work on the Hydra-Plutus-PAB integration to remove the hard-coded contestation period and have it part of the `init` transaction. Like a few other types (e.g. `HeadParameters`, `Party`) we have duplicating type-definitions for similar concepts between the Plutus on-chain code and the rest of the application.

- We discussed (and rejected) the idea of removing that duplication in favor of a single type definition at the root of the dependency tree; yet this is rather unsatisfactory because:
  1. Although data-types have the same names and represent similar concept on-chain and in the application, they aren't necessarily an exact overlap. Thus, we would end up with types that
    are more complex than they need to, because they need to satisfy more downstream consumers.
  2. More importantly, the Plutus machinery is more restrictive on what primitive types can be used. For example, there's no `Word` in Plutus, only `Integer`. No `DiffTime`, only `Integer`. These restrictions forces data types defined for Plutus to loose a lot in expressiveness and satefy compared to what we would normally do for a Haskell program.
  Thus, while some little duplications is unfortunate, it actually helps to get a nicer designs for the main, off-chain, parts of the application while providing a minimal API surface for the on-chain code.

- As a bridge between on-chain and off-chain types, we rely on JSON serialization (which fits nicely in the PAB design). Thus, PAB clients submits parameters as plain JSON, which gets deserialized into their on-chain compatible version using a more restricted set of primitives. Since this approach introduces some duplication in type-definitions, it now becomes utterly important to ensure it works as expected through tests for which property-based roundtrip tests are a good fit. Our first property actually even immediately caught what was a legitimate mistake of ours on its first execution.

## 2021-07-28

#### Hydra Engineering meeting

Somewhat ad-hoc agenda on the Close-OCV again:
* MPT helps only for fan out txs .. but not when we on the Close / Contest
* MPT would move the "space burden" into redeemers instead of datum, but still requires non-bound size for validating hanging transactions", right?
* Applicability of Hanging transactions should be encodable by MPT insert / remove operations
  + Sandro will check again
  + We can/will walk through that with him
* Coordinated protocol (= no hanging transactions) might not be affected by this
  + Signed snapshots would suffice to validate in close/contest
  + Only fanout needs to check presence of utxos in datum

#### Pairing

* Refactored `HeadState` and `HeadStatus` back into a single data type to make invalid states unrepresentable: `ReadyState` won't ever have a valid list of `parties` as no `InitTx`, which announces the list of participants, was observed before that state
* Reviewed status quo of `ExternalPAB` and discussed various aspects of it (like paying PTs to pubkeys or some quirks of the PAB)

#### SN Solo

* As https://github.com/input-output-hk/plutus/issues/3546 was resolved, I set off to update `plutus` dependencies
* This time a simple bump of `plutus` and `cardano-ledger-specs` was anough to satisfy `cabal`
* Two additional changes required in the code though:
  + `IsData` is now three type classes `ToData`, `FromData` and `UnsafeFromData`
  + Boilerplate/gluecode for PAB is now using the `HasDefinitions` type class
* The reproducer does now work!
* We cannot update our code statemachine to use `Just threadToken` though as we do (currently) rely on forging our own tokens (including the PTs sharing the same currency symbol) and recent changes made `Plutus.Contract.Statemachine` forge thread token *automagically*.. which is not what we want :crying_cat_face:

## 2021-07-27

* Talked about Tail simulation results, what would be a representative experiment for "general applicability" of the tail protocol, as well as future extensions / adapations and how they would compare to something like Ligthning network on Hydra Heads. Which also seems to be a good avenue to payment use cases for Hydra Heads.

## 2021-07-22

* Read about and look into the the [Raiden network](https://github.com/raiden-network/raiden)
  - This [onboarding](https://raiden-network.readthedocs.io/en/stable/onboarding.html) document seems to be a good "introduction" to their tech (stack)
  - The [spec](https://raiden-network-specification.readthedocs.io/en/latest/) is quite heavy-weight, but feels a bit "ad-hoc" or engineered rather than backed by research
  - The [raiden services](https://raiden-network.readthedocs.io/en/stable/raiden_services.html) seem to be "adding value" by short/cheap path finding and offline-capability (like LN watchtowers?) in exchange of some `RDN` token fee (their ROI?)

#### Ensemble Programming

Solving together the issue with snapshots not being emitted for transactions once we run out of transactions to submit
Wrote failing behavioural test, solutions proposed:
1. have a concurrent snapshot thread like in hydra-sim
2. making sure we can have more than one snapshot in flight

Trying 2. as having multiple threads is unappealing. Test is still failing after changes `seenSnapshot :: Maybe Snapshot` -> `seenSnapshots :: Map SnapshotNumber Snapshot`
We need to debug what's going on as the failure message is unhelpful => dump IOSim traces whene something goes wrong in BehaviorSpec

Taking a step back and thinking how we should solve the snapshot number problem.
We need to add a snapshot number in the state, storing the `nextSnapshotNumber` and updating it in 2 places: When one emits a `ReqSn` and when one  receives it, the former happening only when node is a leader
It's a monotonically increasing counter but it's redundant
Other solution is to store a `Maybe Snapshot` in the index, instead of a snapshot, so that the leader can use the index without constructing the snapshot

Test is failing because the snapshot 2 contains 2 confiremd txs instead of one  => we should probably update the `seenTxs` as soon as we emit a `ReqSn`?
* If we remove the snapshotted txs from the seenTxs as soon as we _emit_ a ReqSn => it does not work

Adding more edge cases for leader handling in snapshot emission, code seems more and more complicated
* We could also simply not handle `ReqTx` when there is a snapshot in flight in the leader?

Reverting back to where we had failing tests (And traces from IOSim logs), fiddling with merge/revert conflicts

Trying a mixed approach, not having a separate thread but having a separate event for requesting a new snapshot. The idea is that as we enqueue an event for each transaction anyway, we don't lose anyone of them, the new snapshot will be created with whatever exists at the time of its processing, and if there is another snapshot in flight, we will wait/discard it.

We managed to get "parallel" benchmark working by using a `NewSn` message that decorrelates the request for a new snapshot from the actual creation of snapshot.
The `NewSn` message is enqueued and waited for if there's already a snapshot in flight, and discarded if there aren't any transactions to snapshot (`seenTxs`) is empty.
This alleviates the need to have a separate thread runnning to trigger the snapshot, and it also works if we want a finer grained snapshot policy, like after N txs.

Then fixing HeadLogicSpec unit tests which are now failing because the snapshot logic has changed. Push to `master` was a bit too hasty...

## 2021-07-21

* Read and discussed recent Hydra research
* Extended the visual roadmap in discussions with researchers and product manager

#### AB Solo

An interesting minor suggestion for improving code reviews, and commit messages: https://ncjamieson.com/conventional-comments/ If we insist on doing reviews that is...

An interesting [scalability paper](https://www.researchgate.net/publication/292782219_On_Scaling_Decentralized_Blockchains_A_Position_Paper) co-authored by C.Decker, the guy behind eltoo.

Writing a unit test exposing the problem we are seeing with our parallel benchmark, namely that we get a signature for a snapshot we have not seen yet:

```
  (OpenState headState@CoordinatedHeadState{seenSnapshot, seenTxs}, NetworkEvent (AckSn otherParty snapshotSignature sn)) ->
    case seenSnapshot of
      Nothing -> error "TODO: wait until reqSn is seen (and seenSnapshot created)"
      Just (snapshot, sigs)
```

Reverting back to when we had parallel confirmations to try to load test the cluster leads to another failure -> Try providing a more helpful message when a `waitMatch` fails in ETE tests, as the current one is not very useful
* Wait function was missing `HasCallStack` => no stack trace, wrong information from the failing tests
* The wait timeouts and there aren't any message received, this is puzzling. I can the snapshot being confirmed in the node's log and the `ClientEffect` trace, so could it be an artefact of deserialisation?
* It seems we never get more than one snapshot when submitting txs in parallel, which looks like an issue in the way we are doing the protocol
* There aren't any `Wait` effect in the logs, so this means we never get into the situation where a tx or snapshot cannot be handled

I think I understand what's going on: We only request a snapshot when processing a transaction and there's no snapshot currently being processed, but given we have a single queue, we end up submitting all txs, then doing one snapshot, but other transactions do not trigger a snapshot request because there is still a snapshot unconfirmed in flight. Then the snapshot ends up being confirmed, but there's no more any transaction to trigger `ReqSn`.

## 2021-07-20

Managed to edit the API documentation file with some descriptions, now trying to generate human-readable documentation from it. I can transform the document to JSON using
```
$ yq . hydra-node/api.yaml
```

which is a thin wrapper over jq and takes the same kind of expressions. Added nix expressions to the shell.nix for jq and yq, I guess only the latter is necesseary as jq is a dependency of it. Trying to add a python3 package called [https://github.com/coveooss/json-schema-for-humans] but it does work in nix: The package is not part of nix database. Rodney and others has some pointers on how to add a python package to nix.
  * To install non-standard python packages, follow instructions here: https://nixos.wiki/wiki/Python. This basically mean writing a nix derivation that install the package and invoking it in the shell...
  * There's also [nix-mach](https://github.com/DavHau/mach-nix) which provides tooling to produce nix derivations from python requirements.

Don't know why but I got a _déja vu_ feeling with those JSON Schemas, like I was back in the days of XML processing where XML was everything and everything was described in XML, with complex tools to parse, analyze, validate, merge/split/transform XML documents. It's not as worse with JSON but still feels quite similar. I guess the question is, as always, what's the best format for specifying interfaces and APIs: A pivot format from which to generate or verify code, or code from which to generate doc?
* Having a quick look at the generic Schema generator for Swagger in Haskell: It does not extract fields comments from data types records which is annoying as this means we'll need to repeat the same information twice.

#### Pairing Session

Working on the ETE benchmark test, generating more transactions to input. We move the generator from test package to code package which introduce dependency to QC in hydra-node which is probably fine as we already depend on it in the Prelude => add more stuff from QC to the Prlude?

We probably want to separate submitting of transactions from confirmation in 2 different threads in order to make sure we observe confirmation as soons as possible, while loading the server with more trnasactions.

We are struggling to get a Set from a Vector of Value, until we realise the solution is simple: there is a `Foldable toList` method!

After parallelizing submission and confirmation of txs, we get an error in the `waitForPeersConnected` function when runnning the test. We spend some time troubleshooting it:
* This is weird as the error seems to be happening at the beginning of the test but we can see the nodes get transactions and messages so this means there is a thread that keeps running that timeout somewhere.
* Something's fishy in the `waitForAll` function, adding traces to udnerstand what's going on
* Adding more traces around the `timeout` call: Could it be triggered asynchronously somehow?
* Node 1 is starting to wait for peers connected again at some point after the initial head is open
* Adding more traces around various `waitXXX` functions
* It looks as if it was calling `waitForNodesConnected` a second time after the first round, like there was some thread running in parallel doing that only for node1
* Trying to reformat the code and use `concurrently` instead of `concurrently_` explicitly discarding the result
* Turns out the `action` is actually run twice (or more): When we are disconnected, it throws an `IOException` and this is handled by `tryConnect` always as a connection failure, which triggers re-running the action. We should only catch exceptions thrown by `runClient` and not the other ones, but this is not possible as failure to connect and disconnection seems to be represented as the same exception type.
* There is a race condition in using the `race_` function between detecting the process failed with exit code <> 0 and failing to connnect to it, which leads to non-deterministic test result

We workaround the issue by ensuring we don't retry to onnect when the action has started running which is clunky and uses a `Bool` flag but works well

Converting the `SimpleTx` generator to use `getSize` to be able to generate more transactions -> we see the process crashing and the error about `reqSn` not being properly implemented

#### AB Solo Programming

Switching to upgrading dependencies, making sure we can get the latest plutus stuff from SN's branch. Plutus tests are failing and unfortunately the error message is not very informative:
```
[WARNING] Slot 3: W1: Validation error: Phase2 3ffcc708303460d9cb6871495ae3391ad855745bcec9d5af02c662705eb29c74: ScriptFailure (Evaluatio
nError [])
```

The `Init` transaction is failing so the `commit` is also failing too as it does not have the participation token to spend. Following luigi's advice in [issues](https://github.com/input-output-hk/plutus/issues/3584) we raised, all the tests in the upgrade dependencies branch are now passing. The issue was a mismatch in the type of the monetary policy validator: A new parameter was added in a [PR](https://github.com/input-output-hk/plutus/pull/3400) recently, like 1 month ago.


## 2021-07-19

#### Ensemble Session

Trying to troubleshoot our `close` contract again. Removing the call to `close` endpoint still shows `collectCom` failure.
`master` branch is passing the test, so perhaps the issue comes from our types?
Trying to add small changes to the types to see if tests still pass here. Might be an issue with `INLINABLE` but this should break at compile time.

Test still fails with only a change to the types, trying to just add a simple no-arg constructor => still fails

Changing the order of ctors with a no-arg constructor pass the test, but not with `Closed Snapshot`.
There seems to be interaction between the order of constructors and the order of the case branches in the validator ??

Adding Close/Closed to state/transition at the end of datatypes make the test fail on `close`... which is weird

Adding `traceIfFalse` statements to check what exactly is failing (not obvious from Plutus' emulator messages) -> not very conclusive either

We should probably try with a more recent version of Plutus and check if we have same errors/better error reporting.
Plutus SC is on our critical path anyway so no point in side-stepping it, but the Plutus team is drowning under pressure and deadlines. Looks like we are hitting a wall, next step is:

1. upgrade dependencies and see if we can move forwared
2. circle back with Plutus team for some help

Moving to implementing benchmark

Goal is to have a simple benchmark, running a number of nodes and hitting those nodes with transactions through their clients.
Dimensions of the bench are: number of nodes, concurrency level, also structure of transaction.

Discussing the respective merits of monotonic time, clock time, `Data.Time` or `System.time` packages...
io-sim-classes uses a `DiffTime` to represent differences and also to represent monotonic time.
monotonic time starts at undefined moment in the past (start of system) but is a `Word64` in Haskell => No need to care about all this right now

Got JSON output of each transaction submission time and confirmation duration, in the form of a list
Now refactoring tx submission to actually confirm all txs that are returned by the snapshot confirmed message

Got benchmark compiling and outputting the confirmation time of a single transaction, extracting txs and txid from the JSON values we get from the server.
Next step is to send more transactions from a single node, then send transactions in parallel, and finally sned them to several nodes.

## 2021-07-16

#### Planning Session

See [Miro board](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457360830290453&cot=14)

#### AB Revisiting Smart contracts testing

Viewing [Testing smart contracts](https://www.youtube.com/watch?v=V9_14jjJiuQ) by John Hughes

Trying to start again implementing a proper model for the head smart contracts, based on https://alpha.marlowe.iohkdev.io/doc/plutus/tutorials/contract-testing.html and John Hughes video. I think this should be our very first next step because it will help us get a complete picture of the smart contracts we need to implement and guide the implementation whatever form it can take, invidual validators or state machine based.
I want to get back to the paper and formalise the SM specification there in code.

#### Meeting w/ Ahmad

* Defining value dimensions for a Layer 2 solution:
  * Speed
  * Transaction cost
  * Security model, custodial vs. non-custodial, level of trust required
  * Decentralisation
  * Ledger capability
  * Scale of participants
  * ...
* Map different solutions on a [spider web chart](https://en.wikipedia.org/wiki/Radar_chart) (aka. radar chart)
* Do the same thing for technical parts/components needed, defining how feasible they are:
  * The dimensions are the technical components of possible solution(s)
  * The scale of the dimension is the maturity level of that particular technical part
* Solutions are composed of components
  * We can then relate the "desirability"/value of a solution in front of its "feasibility"/maturity
  * This should be done collaboratively wiht various stakeholders in order to foster discussions on values, solutions, dimensions

*Idea*: Create a Hydra testnet with several Hydra nodes connected together, that expose an API that can be used by clients, eg. a dedicated wallet for experimenting.

## 2021-07-15

#### Team Retrospective

Detailed notes [here](./Retrospectives#2021-07-15) along with link to Miro board.

#### AB Learning about Lightning

* Added [notes on eltoo](./Lightning-Network#eltoo) to Lightning network page.
* Fun fact: The [LND](https://github.com/lightningnetwork/lnd) implementation of lightning network daemon as over 1000 files of Go source code

These [slides](https://github.com/OrfeasLitos/PaymentChannels/raw/6b41c60375b0f51df93328942bc88f0a844cbb1a/ln-slides/slides.pdf) from Orfeos are pretty much useless without accompanying talk

Following links from eltoo site, I found _Yet another_ micropayment [network](https://tik-old.ee.ethz.ch/file//a20a865ce40d40c8f942cf206a7cba96/Scalable_Funding_Of_Blockchain_Micropayment_Networks%20(1).pdf) proposal.

## 2021-07-14

#### Working on the Plutus reproducer

* Updating dependencies in `cabal.project` to build the minimal example from 2 days ago with most recent `plutus` version
* This is non-trivial! When simply bumping all the `source-repository-package` tags to the ones plutus is using, I get a conflict when resolving dependencies
* Disabling `hydra-node` (and `local-cluster`) helps, as the conflict is somehow because of our use of `cardano-node`/`ouroroboros-network` vs. it's usage via plutus in the `hydra-pab` exe?
* To get the nix-shell updated, this is also involving a lot of updating sha256 sums and taking some things from `cardano-node` and others from `plutus`, e.g.
  + if we use the same `haskell.nix` rev as `plutus`, but stick with `ghc8104`, this would have the compiler be built along with ALL the packages (plutus seems to be using a custom ghc)
  + using the `haskell.nix` rev from `cardano-node`, requires us to be using a slightly older hackage index-state and use `ghc8105` to get at least SOME of the dependencies and not need to compile ghc
* An alternative is to use an ad-hoc shell to get my hands on ghc and cabal, e.g. `nix-shell -p ghc -p cabal-install -p pkgconfig -p zlib`
  + the packages are not enough and we need the patched libsodium
  + so I updated `shell.nix` with a "cabal-only" / "non-haskell.nix" variant of a shell derivation accessible by `nix-shell -A cabalOnly`
* Seems like multiple things have changed in recent `plutus`
  + `MonetaryPolicy` is now named `MintingPolicy`, wrapping / compiling it is different, Several constraints have been renamed, `BlockChainActions` seems to have been removed etc.
  + Instead of fixing all this, I removed non-repro code from the cabal module list
* Finally, I needed to update the `SM.hs` code to use the new `Plutus.Contract.StateMachine.getThreadToken` function and could re-run the minimal reproducer example -> `runStep` still fails with `InsufficientFunds`
* Reported this as an [issue](https://github.com/input-output-hk/plutus/issues/3546)

#### Tail simulations

* Added analysis of how much of the confirmed transactions are within `1`, `10` and `0.1` slots and discussed that with researchers. Here are the previously recorded results for the `1000` slot compression (`25323` slots) results with `s=10800`, with pro-active snapshotting at `p=0.8`:
```
txs-1000clients-25323slots-10800s-0.8p.csv
Analyze
    { numberOfConfirmedTransactions = 17999
    , averageConfirmationTime = 625.6537533845784
    , percentConfirmedWithin1Slot = 0.9408300461136729
    , percentConfirmedWithin10Slots = 0.9408856047558197
    , percentConfirmedWithinTenthOfSlot = 0.9245513639646648
    }
```
and without pro-active snapshotting
```
txs-1000clients-25323slots-10800s.csv
Analyze
    { numberOfConfirmedTransactions = 19761
    , averageConfirmationTime = 747.7579325380825
    , percentConfirmedWithin1Slot = 0.9313293861646678
    , percentConfirmedWithin10Slots = 0.9313799908911492
    , percentConfirmedWithinTenthOfSlot = 0.9168058296644906
    }
```
* I also did perform simulation of the data with `100` slot compression (`253227` simulated slots) to see how a ~3h settlement delay `s=10800` would fair
```
txs-1000clients-253227slots-10800s-0.8p.csv
Analyze
    { numberOfConfirmedTransactions = 46952
    , averageConfirmationTime = 980.7909634163951
    , percentConfirmedWithin1Slot = 0.9134861134775941
    , percentConfirmedWithin10Slots = 0.9135500085193389
    , percentConfirmedWithinTenthOfSlot = 0.8959362753450332
    }
```
* Surprisingly, the performance is not as good as on the `1000` slot compression data. We would have expected that the settlement delay would fall "in between" transactions more often with a data set with less traffic. In discussions we speculated that the data might be biased due to the nature of the simulation, where all txs are "fast" until `s` and in the end all txs require snapshots (as no funds are incoming)
  + Proposed solution: Add an option to `--discard-edges` on analysis, i.e. keep it for measuring confirmation times (influence), but not calculate it into the results.
  + This required a breaking change in how the results are written to disk: Previously the txref was "node + slot + .." packed as string and lexical sorting was not honoring "when" a transaction happened. So I do record now the slot + this label as a `TxRef`, making the type effectively ordered by slot, but factually invalidating all previous results (they were not ordered), so I just added the slot as another column in the CSV to avoid confusion
* Given another simulation run on the `20000` slot compression (`1266` slots) set with `s=100`, we expect that the "edges" in the range of `s` with slots 0-100 and 1166-1266 (or even more) are biased in one way or the other (i.e. all txs until `s` are "fast"). The non-discarded results are:
```
λ cabal exec hydra-tail-simulation -- analyze --discard-edges 0 txs-1000clients-1266slots-100s.csv
Analyze
    { numberOfConfirmedTransactions = 37448
    , averageConfirmationTime = 10.018317012686664
    , percentConfirmedWithin1Slot = 0.9032258064516129
    , percentConfirmedWithin10Slots = 0.9038666951506088
    , percentConfirmedWithinTenthOfSlot = 0.879619739371929
    }
```
* Discarding edges for `100` and `200` confirm that it "settles" in the "center" of the simulation run, although only slightly in this example:
```
λ cabal exec hydra-tail-simulation -- analyze --discard-edges 100 txs-1000clients-1266slots-100s.csv
Analyze
    { numberOfConfirmedTransactions = 30787
    , averageConfirmationTime = 10.968831519346255
    , percentConfirmedWithin1Slot = 0.8934940072108357
    , percentConfirmedWithin10Slots = 0.8942735570208205
    , percentConfirmedWithinTenthOfSlot = 0.8709845064475266
    }
λ cabal exec hydra-tail-simulation -- analyze --discard-edges 200 txs-1000clients-1266slots-100s.csv
Analyze
    { numberOfConfirmedTransactions = 26721
    , averageConfirmationTime = 10.80831723318664
    , percentConfirmedWithin1Slot = 0.8944276037573444
    , percentConfirmedWithin10Slots = 0.8953257737360129
    , percentConfirmedWithinTenthOfSlot = 0.872609558025523
    }
```
## 2021-07-13

#### SN Reading up on lightning

* Two-party payment channels secured via hashes + time locks
* Networking effect comes from routing payments using layered hashes/secrets (similar to Tor / onion routing)
  + natural consequence: _Lighning only works with fungible tokens!_
  + great for privacy as each party only knows previous and next hop
* Liquidity is a big problem
  + "can't receive until sent", Wallets tackle this by providing channels on-demand, e.g. Phoenix's [pay-to-open](https://medium.com/@ACINQ/phoenix-part-2-pay-to-open-4a8a482dd4d)
  + by default, each payment channel needs to be liquid enough to forward the transactions value -> hard to pay $1M through lightning
  + spreading payments over multiple channels is getting researched (and implemented?) recently
* Lightning nodes need to be online to be safe .. right?
  + there is this game-theoretic way of punishing if peer broadcasts old commitment txs (LN-penalty)
  + [Watchtowers](https://wiki.ion.radar.tech/tech/research/watchtowers)
    - it seems like these are used to allow lightning nodes to be offline for a longer time without losing much safety
    - they detect and ensure that no old states are posted on chain and do even dispute with more recent states of the payment channel
    - typically implemented as a third party service to which lightning nodes send encrypted data with the tx id triggering the dispute being the encryption key
  + [eltoo](https://wiki.ion.radar.tech/tech/research/eltoo)
    - a not-yet-implemented way to enforce continuity of states without incorporating all of them (?)
    - drop-in replacement of the penalty mechanism
  + My thoughts on this: Are watchtowers this a way to make the Head protocol somewhat offline capable as well? i.e. backup multi-signed snapshots for potential contestation before you go offline .. obviously this is a trade-off for privacy (the watchtower sees all intermediate snapshots) unless we can also make this in an encrypted fashion?
* How are non-custodial lightning wallets possible?
  + They seem to have a lightning node integrated / running
  + But only use a "light" bitcoin node to interact with the main chain (primarily as the [storage required](https://wiki.ion.radar.tech/tutorials/nodes/lnd#chainwatcher-backends) is huge), e.g. [neutrino](https://github.com/lightninglabs/neutrino)

* (AB) took [some notes](./Lightning-Network.md) on [Lightning Network](https://lightning.network/lightning-network-paper.pdf) paper

## 2021-07-12

* Talked to a developer of Marlowe as I found out that they are looking into "Merkelization" of the interpreter AST, which seems to be quite similar to our (researchers) ideas of using MPTs for not needing to store the whole UTxO set in the Hydra mainchain tx.

#### SN Solo

* Besides multiple organisational things, I started to look into the issue of `Plutus.Contract.Statemachine`'s `runStep` erroring with `InsufficientFunds` when using `Just threadToken`
* I started by creating a minimal reproducer example which contains of a very simple plutus state machine with two states `data State = First | Second` and a single `data Input = Step` as well as this trivial `transition oldState _ = Just (mempty, oldState{stateData = Second})`
* The following code is then printing `SMCContractError (WalletError (InsufficientFunds \\\"Total: Value (Map [(,Map [(\\\\\\\"\\\\\\\",99985508)])]) expected: Value (Map [(858535eed6775064eed795dd9261d258dd97ad51983877cc3df52e3a10ed6108,Map [(\\\\\\\"thread token\\\\\\\",1)])])\\\"))`
```
contract :: Contract () BlockchainActions String ()
contract = do
  threadToken <- mapError show Currency.createThreadToken
  logInfo @String $ "Forged thread token: " <> show threadToken

  let client = stateMachineClient threadToken
  void $ mapSMError $ SM.runInitialise client First mempty
  logInfo @String $ "Initialized state machine"

  res <- mapSMError $ SM.runStep client Step
  case res of
    SM.TransitionFailure (SM.InvalidTransition os i) -> logInfo @String $ "Invalid transition: " <> show (os, i)
    SM.TransitionSuccess s -> logInfo @String $ "Transition success: " <> show s
 where
  mapSMError = mapError (show @String @SM.SMContractError)
```
* Next: updating `cabal.project` to a newer version of `plutus` and all our transitive dependencies

## 2021-07-08

#### Ensemble Programming

Working on PAB again, trimming down what we have done so far to the bare minimum.
The goal is to have  the `InitTx` transaciton with PTs posted and observed from the mainchain:
* `setup` contract creates the thread token and starts the SM
* We need to have  the cardano pubkeys available to post the init transaction, because we want to pay PTs to those pubkeys
* We see the transaction that creates a UTXO for token creation purpose, then the transaction that starts the state machine, with the thread token being added to the initiator's wallet.
* We got stuck with explicit `threadToken` threading, seems like it's not actually implemented right now so passing the thread token to the `mkStateMachine` function does not work and makes the transactions unbalanced.
    * https://github.com/input-output-hk/plutus/pull/3452 is the PR that introduces auto-forging of ST
    * We want to reuse the same `CurrencySymbol` for the ST and the PTs but this won't be possible after that PR is merged.
    * Using `Currency.forgeContract` to forge both ST and PTs but ignoring the former at the moment because it makes the transition fails.

Added wallet identifier to run `withEXternalPAB` and have a test with 2 parties so that we can actually be sure the party that checks the transaction has been posted is different from the one that actually initiate the head.

To observe the init transaction being posted, we listen to outputs paid to our pubkeyhash with some arbitrary currency symbol (the "unique id" of our head) and our pubkeyhash as a token name (and amount of 1),

The fact we have a `Party` in the node and another one in the contracts code is annoying => we have the same wire format so its fine for the moment, but a `PArty` should not be tied to specific types in `Crypto` module, it should jsut provide material to build keys which are just bytestrings

#### Working on tail simulations

* Produced plots for multiple scenarios with high settlement times (as started yesterday)
* Obviously we have either very fast or transactions just after the settlement delay, but there is also a noticable set of txs at `2s`
* Investigating why this could be:
* The tail server does decide when a client `NeedSnapshot`, based on the results of `matchBlocked`
* There are multiple `withTMVar` blocks -> suspecting a race condition
* Created a reproducer `events.csv`:
```
slot,clientId,event,size,amount,recipients
0,1,pull,,,
0,2,pull,,,
0,1,new-tx,297,53964900,2
1,1,pull,,,
1,1,new-tx,297,53964900,2
2,1,pull,,,
2,1,new-tx,297,53964900,2
```
results in these times with `s=3600`:
```
txId,confirmationTime
1053964900297[2],1.1441610433e-2
1153964900297[2],7200.044700244114
1253964900297[2],1.1418798826e-2
```
* After adding some `trace`s and above minimal `events.csv`, it can be found that the second tx is `reenqueue`d, but the third transaction actually gets handled before, thus delaying the second tx again -> double settlement delay on the confirmation time
* Refactoring the code to not re-enqueue, but handle the message directly on `SnapshotDone` improves this particular situation, but due to concurrency in the server there is still a chance of "new" `NewTx` being handled before the "re-handled" `NewTx` and even a confirmation of around `3s` was seen

##### Pro-active-snapshotting

* Implementing the `--pro-active-snapshot` was not trivial due to the lack of tests, but with a small / constructed set of events and some `trace` it could be done (.. should've really written test myself this time :/)
* Preliminary results of the 1000 compression data set (24320 compressed slots) with `s=3600` and pro-active-snapshot limit of `p=0.8` show a `242.50993413052075` slot average confirmation time, which is quite a bit better than the `313.5453135554798` slots average confirmation without the pro-active snapshotting.
* There is a different number of `confirmedTransactions` when running the same dataset just with `--pro-active-snpapshot` on and off, why?
* Likely caused by the way the simulation is structured:
  * Threads are forked for running the server and client loops, each client processing `[Event]` and reacting on messages fromt the server (e.g. blocking the loop while doing a snapshot)
  * Each client is having a local notion of `currentSlot` and gets delayed when blocking the event processing loop
  * The simulation is stopped after a pre-calculated time, currently `lastSlot of events + 2 * settlementDelay` converted to seconds

## 2021-07-07

#### Engineering meeting notes

Topic: Discuss Custodial Hydra Head or whatever we should rather aim for as our MVP
* Provide some context and back story to Duncan
* There is always "something custodial"
* It's not like "this" or "that"
* Custodial systems raise regulatory obligations to the operating parties
  + Hydra Pay (Tail) is also in this situation, the server is also a custodian
  + If you are processing other people's payments, you need to register (on many jurisdictions)
 + Are we facing these issues with all of our variants?
 + Lightning is not having this problem? It's on a smaller scale (really?)
* Besides "custodial issue" the tail has some more risks
  + It involves creation of a client as an additional component
  + Research is still in very early stages, contracts seem complex
  + Faces the same problem of "finding the right server" (vs. "finding the right head")

#### Updating tail simulations
* After having a `cardano-node` and `ogmios` server running on fully synched on the main chain, I could finally use a `npm run pipeline` in `hydra-sim/scripts/tail` to download blocks and construct a `events.csv`
* I opted for `npm run pipeline 1000 1000 24320` to try to re-produce the 1000 node with 1000 slot compression dataset as it is also checked in to the repo, which has events of slot `24320`
* Although I see (some of) the same events be produced, I realized that the current `cardano-node-ogmios` instance I am using is still (or again) having issues to synchronize fully:
```
[f30db018:cardano.node.DnsSubscription:Error:6539] [2021-07-07 07:41:28.21 UTC] Domain: "relays-new.cardano-mainnet.iohk.io" Application Exception: 18.158.202.103:3001 InvalidBlock (At (Block {blockPointSlot = SlotNo 28173266, blockPointHash = e42dacc3f7406a85b2e561fffc84118c63a5b71d05d3cb0272dbc2d11c235d2c})) (ValidationError (ExtValidationErrorLedger (HardForkLedgerErrorFromEra S (S (S (Z (WrapLedgerErr {unwrapLedgerErr = BBodyError (BlockTransitionError [LedgersFailure (LedgerFailure (DelegsFailure (WithdrawalsNotInRewardsDELEGS (fromList [(RewardAcnt {getRwdNetwork = Mainnet, getRwdCred = KeyHashObj (KeyHash "47edd4e27aa5ef468603ded3c3250b3fd53ac196d9009c3a189e3f2a")},Coin 14393994)])))),LedgersFailure (LedgerFailure (DelegsFailure (WithdrawalsNotInRewardsDELEGS (fromList [(RewardAcnt {getRwdNetwork = Mainnet, getRwdCred = KeyHashObj (KeyHash "aac051310c2760fae362766ab5e7dd27404da3f72732d68ea7ec0c2a")},Coin 1296084)])))),LedgersFailure (LedgerFailure (DelegsFailure (WithdrawalsNotInRewardsDELEGS (fromList [(RewardAcnt {getRwdNetwork = Mainnet, getRwdCred = KeyHashObj (KeyHash "e7a92b469d4af1e2b70efc3638f084757655e99a954d48aae232d488")},Coin 12093106)])))),LedgersFailure (LedgerFailure (DelegsFailure (WithdrawalsNotInRewardsDELEGS (fromList [(RewardAcnt {getRwdNetwork = Mainnet, getRwdCred = KeyHashObj (KeyHash "4ddc9a17c1e23a56f1e01718387f45e646b3bf9f83c0ba285b04e347")},Coin 1781746)])))),LedgersFailure (LedgerFailure (DelegsFailure (WithdrawalsNotInRewardsDELEGS (fromList [(RewardAcnt {getRwdNetwork = Mainnet, getRwdCred = KeyHashObj (KeyHash "ee9345b6e27716c48d68abd805aaca347ba2a65060c47f3e46904320")},Coin 1297137)]))))])})))))))
```
* Having another go with a `1.25.1` `cardano-node` and a separate `ogmios` instance to get it fully synchronized while I continue in running tail simulations on the part of the dataset what I have
* After confirming that I have somewhat similar data, I ran the simulation `cabal exec hydra-tail-simulation run -- --payment-window 100 --settlement-delay 120 datasets/events-clients:1000-compression:20000.csv` to see whether I get also somewhat similar results as in the paper
  + I got these results and the average confirmation time seems to somewhat correspond to the graph in the T2P2 paper for 1000 nodes (12.4 seconds)
```
RunOptions
    { slotLength = 1 s
    , paymentWindow = Just
        ( Ada 100 )
    , settlementDelay = SlotNo 120
    , verbosity = Verbose
    , serverOptions = ServerOptions
        { region = LondonAWS
        , concurrency = 16
        , readCapacity = 102400 KBits/s
        , writeCapacity = 102400 KBits/s
        }
    }
SimulationSummary
    { numberOfClients = 1000
    , numberOfEvents = 1035738
    , numberOfTransactions = NumberOfTransactions
        { total = 517869
        , belowPaymentWindow = 259512
        , belowHalfOfPaymentWindow = 207355
        , belowTenthOfPaymentWindow = 123539
        }
    , averageTransaction = Ada 24
    , lastSlot = SlotNo 1184
    }
[...]
Analyze
    { numberOfConfirmedTransactions = 28346
    , maxThroughput = 218.99746835443037
    , actualThroughput = 23.92067510548523
    , averageConfirmationTime = 10.123735995981168
    }
```
* Just realized that if I run the simulations with an events file I got from MB for 1000 nodes and 20000 compression, I get the same `12.4` seconds average confirmation time.
  + I wonder though why that `events-clients_1000-compression_20000.csv` only has `519` compressed slots, while my recreated `20000` compression of a *shorter* block chain has `1184` compressed slots?

* Possible next steps:
  + Store all confirmation times and plot them (likely will show that the average is strongly biased by a small number of slow txs which required a snapshot)
  + Increase settlement delay to 3h and re-run a simulation
  + Add pro-active snapshotting when reaching a certain window limit (without lookahead)
  + Only do pro-active snapshotting when sender knows not to have another tx anytime soon (> settlement delay)

* Using the same data as above, but with a 500 slot settlement delay, we get double on the average confirmation time and about half of `confirmedTransactions`:
```
Analyze
    { numberOfConfirmedTransactions = 14048
    , maxThroughput = 218.99746835443037
    , actualThroughput = 11.854852320675105
    , averageConfirmationTime = 22.912008787073507
    }
```
* Compression 1000 and settlement delay 3600 slots (~1h):
```
Analyze
    { numberOfConfirmedTransactions = 22672
    , maxThroughput = 11.628016940092923
    , actualThroughput = 0.9321985115743596
    , averageConfirmationTime = 278.11186776079404
    }
```
* Compression 1000 and settlement delay 10800 slots (~3h):
```
Analyze
    { numberOfConfirmedTransactions = 12842
    , maxThroughput = 11.628016940092923
    , actualThroughput = 0.5280210517659636
    , averageConfirmationTime = 484.0768607394298
    }
```

#### Complete PAB Interactions

Trying (again) to complete the first test of PAB, passing some parties' keys to the `Init` transaction and have it recorded and observed on the chain through smart contracts and PAB.

We are making too many shortcuts in the PAB/Main thing so things don't make sense to me...

There's confusion between the contract activation logic which basically instantiate a contract and returns a contract identifier that can later be used to invoke endpoints on it, and the actual endpoints handling. To watch transactions from the state machine one needs to run a contract that waits for state changes which requires the thread token (or a state machine client which is created through the thread token)

There is a logical problem: We cannot start the state machine until we have the `initTx` command, that's what got me confused. Also, how does the endpoint mapping works through the webserver? Seems like we are using `Builtin` and calling `init` endpoint but it does seem to be declared anywhere => This is the case in our presetn incarnation, as we have not declared any endpoint so this can't possibly work.

How can I observe the state of a SM if I don't know it's thread token? And then how do I know it's thread token if I did not create the SM in the first place?

As show in the `Auction` contract's test, the `buyer` needs an external way of getting the thread token to observe the SM progression:

```
auctionTrace1 :: Trace.EmulatorTrace ()
auctionTrace1 = do
    sellerHdl <- Trace.activateContractWallet w1 seller
    _ <- Trace.waitNSlots 3
    currency <- extractAssetClass sellerHdl
    hdl2 <- Trace.activateContractWallet w2 (buyer currency)
    _ <- Trace.waitNSlots 1
    Trace.callEndpoint @"bid" hdl2 trace1WinningBid
    void $ Trace.waitUntilTime $ apEndTime params
    void $ Trace.waitNSlots 2
```

In all instances of `StateMachine` I could find, this is done through forging a currency which can then be used as a unique identifier that's either used directly or as part of some larger initial state.

Here in the `TokenSale` example from `week08` of PPP, the token is part of the `TokenSale` initialiser.
```
tsStateMachine :: TokenSale -> StateMachine (Maybe Integer) TSRedeemer
tsStateMachine ts = mkStateMachine (Just $ tsNFT ts) (transition ts) isNothing
```

This implies that a node that's not initiating a head won't be able to know what's the head identifier is if there's no way to get it through another mean: Either out-of-band, through the Head members network, or by watching a specific contract's address which is only dependent of the `HeadParameters` and henceforth knowable by all parties. Could also be some other address where the participation tokens are forged, with the PTs being defined with a currency symbol which is _exactly_ the thread token.

_Init_ for SM should then:
* Create a unique thread token for the head -> this will be the head identifier
* Post a transaction with outputs containing PTs for each head participant sent to their HeadParameter's pub keys -> like what we do now

All parties observe this known address and retrieve the PT sent to them to know what is the SM thread token -> then they can start monitoring the SM and observe its state changes specifically.

We need to pass both `HydraKey` abd `CardanoKey` in the `InitTx` so that listeners can retrieve Participation tokens and then the state machine's token.
Listening should happen in 2 stages:
1. listen to the `InitTx` by listening to PTs being paid to one's pubkey
2. listen to the state machine's changes using the PT's currency symbol as key to the state machine's instance


## 2021-07-06

#### Research meetings

* Had multiple meetings with researchers today

* First it was about doing some additional Tail simulations:
  - Using shelley data
  - Focus on (optimistic) latency and ‘window recycling’
  - Do some kind of "pro-active" snapshotting when reaching a certain window watermark, e.g. 0.8[-w,w]
  - Ideally when the sender knows it is offline for at least `s` (settlement delay)
  - Increase `s` to a more realistic length of ~500 slots / ~3h
  - We are most interested in confirmation times (not really throughput) -> plot each tx individually as pointcloud? with time and value as axes?

* But originally, this is motivated by "prioritization" of Hydra Tail / Head, which was then discussed in the full Research Meeting
  - Pointed out that the Hydra Head is more realistic to be implemented any time soon
  - Maybe "prioritization" issue is about just the wrong appearance of Tail being the only solution to (micro-)payments?
  - Eventually pitched our MVP idea for a delegated hydra head
  - Was somewhat well received and also incremental approach on creating this made sense to most

* After Aggelos talked to Charles though, the "delegated hydra head" seemed to
  be a non-solution because of regulatory obligations being implied by it being
  actually a "custodial hydra head"

#### Re-doing some tail simulations

* In order to be able to redo some of the simulations, I started by following these [instructions](https://github.com/input-output-hk/hydra-sim/blob/c14eed0462fb47dc81455b96d12759abbf788240/scripts/tail/README.md)
* First I was using the combined Docker image for `cardano-node-ogmios` against a somewhat old `db` of a `cardano-node` and invoking `npm run pipeline` against the ogmios server running with that state
  + For this I had to add `nodejs-14_x` to the `shell.nix` of `hydra-sim`
  + Also the download first fails because of `TypeError: reader.end is not a function`, but restarting the pipeline picks up the downloaded `blocks.json`
  + Contrary to the `README`, there is a third parameter which seems to be limiting the `maxSlot` (after compression?)
* When seeing that the data is not complete (slot no is way too low), I realized my `cardano-node` had problems extending the chain
* After trying several different tags and also re-synching completely from scratch, I found that there seems to be an issue with recent `cardano-node` versions and the allegra hard fork (in retrospect) - This was also observed by others [on slack](https://input-output-rnd.slack.com/archives/CCZSDE005/p1624871157006400)
* Synching with the `1.25.1` node (using a docker image) seems to work now

## 2021-07-05

#### Pairing

While fixing PR review's issues, I noticed one problem with the use of JUnit formatter: It does not output anything anymore, the output is sent to the XML file but not to the console which is annoying. Trying to find a way to [configure format](https://hackage.haskell.org/package/hspec-core-2.8.2/docs/Test-Hspec-Core-Runner.html#v:configFormat) and get _both_ outputs. Managed to combine the 2 formatters, JUnit XML file generator and console reporter. Seems like there could be a generic function to define there, something like:

```
both :: (a -> m ()) -> (a -> m ()) -> (a -> m ())
both one two a = one a >> two a
```

This is aptly defined as [tee](https://hackage.haskell.org/package/status-notifier-item-0.3.0.5/docs/StatusNotifier-Util.html#v:tee).

Trying to understand why our `close` contract fails to validate properly, and at which points validation fails.
We get an error about some signature not being done but it seems we add the constraints and lookups that are needed. Trying to dump the generated transcations using `logInfo` to see how it looks like.
* Trying to use `ownPubKey` to sign the transaction instead of the pub key we pass in the contract but to no avail, it's still failing.
* Trying to add `traceIfFalse` in the `OnChain` code => now fails in the `collectCom` transaction.
* Trying to trim down the `close` validator to bare minimum.
* Turnaround time is long: > 1 minute per compilation cycle which is horribly slow
* Why is `collectCom` somtimes failing while we are changing seemingly unrelated code?

Going through Plutus code that constructs a transaction, trying to understand where it's validated and what each part is doing.

Trying to trace the transactions that are posted. It's not possible to get the ones that are not validated by the wallet, seems like only the failing on ledger ones are dumped.

Plan for afternoon:
- Remove mock-chain -> complete PAB with lightweight contract logic so that we get a complete `OnChain` client talking to PAB
- Good to have a look at the plutus pioneer program again

#### AB Solo Programming

Keep troubleshooting `cloes` contract failure: Seems pretty clear the failure is in the amounts but what's unclear is why adding traces can have side effects that make the `collectCom` transaction validation to fail. going to try to validate the transaction and then investigate the effects of traces.

Just adding the single validation `mustBeSignedByOneOf` makes the test fails _at the collectcom_ call which does not really make sense.

Trying to remove `and` and the list of constraints makes the test pass!
* Adding check on amounts with `&&` operator (which is supposed to fail) makes the test fail and the error message is cryptic
* Trying to add `&& True` makes the test pass -> Seems like it's not the operator the problem, but the operand?

It's hard to troubleshoot errors when one cannot print/trace values: `traceIfFalse` takes a `String` but one cannot pass `show` from vlaues on chain apparently?

* Trying to remove check on equality of committed values/closed values which seems to break thigns a lot, focusing on the correct transitioning to `Closed` state
* Trying to replace the amount computed from the inputs with constant lovelace value of 1 and pass that off-chain

  With a constant `adaLovelaceValue 1` the transactions successfully completes but the test now fails with the wallet's balance not being the one expected. Alice's wallet should have changed by -1000 but it actually changed by 999 which probably comes from the fact it submitted the close transaction that only output 1 lovelace and the rest of the inputs went to Alice's wallet. Changing the test to have the transaction posted by Bob gives the same result, plus the state is not changed!!
* The `payToTheScript` constraint in off-chain correctly generates a value that contains the committed ADAs and the participation tokens. Need to add that constraint in the on-chain validator which seems to be what we doing before but maybe not?

  Putting an incorrect value in validator's verification raises an error in the `close` contract as expected.

* Ended up submitting a [Plutus Bug](https://github.com/input-output-hk/plutus/issues/3488) to try to have a better understanding of what's going on with our failures in the `close` contract's invocation.

Going to beef up Dev VM with [C2](https://cloud.google.com/compute/docs/compute-optimized-machines) instance to have a faster CPU => does not significantly change turnaround time.

Changing the way the amount is computed in the validator changes the outcome of the test: Now I can see the transaction validation failing _on-chain_ and the transaction is dumped to the console, which does not help that much troubleshooting it as it's huge progress nevertheless.

It seems the transaction has no input with value, I can see only a single input which is the script address with datum and redeemer.

The inputs and outputs of the `CollectCom` transaction are:

```
                   {inputs:
                                  - 268bf918b954642de3e4a1b2d108dee48f2ed4a0f9c974b35c6291b60070ab54!1
                                    Redeemer: <>
                                  - 3832e5b62e1bf8df95054f42d522ec24388b407652dd8564281a30367dcac0ad!1
                                    Redeemer: <>
                                  - 63fcd1840fb27fa8eef570f6f8ea42f1309518c17d4e252f3ee2ddc4c4492848!1
                                    Redeemer: <>
                               collateral inputs:
                               outputs:
                                 - Value (Map [(,Map [("",2000)]),(1dd1049cbd0ff6c47602ac8ce76d9d0558edec1c8f417ad6fd4a2111d8b10f10,Map [(0x21fe31dfa154a261626bf854046fd2271b7bed
4b6abe45aa58877ef47f9721b9,1),(0x39f713d0a644253f04529421b9f51b9b08979d08295959c4f3990ee617f5139f,1)])]) addressed to
                                   addressed to ScriptCredential: 43071a376b64c7e305c2fedff9125e3d498f2d00ab0f486fdcaad81baa99dbe1 (no staking credential)
```

The I/Os for the close transaction are:


```
                              {inputs:
                                  - 4fb4fd36491388958f3299ea539b574fdca790e8b5668599e99cac6ba5a39fac!1
                                    Redeemer: <<1,
                                    [<<<"2\130\148\246\255\SUB;X\235\236\191j\224\fZj\137\221\SOs i\EM\235\137\FS\199H(\192\178\178">,
                                    <>>,
                                    [<"", [<"", 1480>]>],
                                    <>>,
                                    <<<"\FS|\224\211\DC3\244\DEL\141R\144\229^i\171B\170E\DC2+E\180\186k\171\154>]T\252\171ub">,
 ....
                         outputs:
                                 - Value (Map [(,Map [("",2000)]),(1dd1049cbd0ff6c47602ac8ce76d9d0558edec1c8f417ad6fd4a2111d8b10f10,Map [(0x21fe31dfa154a261626bf854046fd2271b7bed
4b6abe45aa58877ef47f9721b9,1),(0x39f713d0a644253f04529421b9f51b9b08979d08295959c4f3990ee617f5139f,1)])]) addressed to
                                   addressed to ScriptCredential: 43071a376b64c7e305c2fedff9125e3d498f2d00ab0f486fdcaad81baa99dbe1 (no staking credential)

```

Logging the `utxoAt` result in the `close` endpoint  that gives the `TxOutTx` attached to the script's address:

```
    Contract log: String "State machine UTxO: fromList [
    (TxOutRef {txOutRefId = 4fb4fd36491388958f3299ea539b574fdca790e8b5668599e99cac6ba5a39fac, txOutRefIdx =  1}
    ,TxOutTx {txOutTxTx = Tx {
    txInputs = fromList [ TxIn {txInRef = TxOutRef {txOutRefId = 268bf918b954642de3e4a1b2d108dee48f2ed4a0f9c974b35c6291b60070ab54, txOutRefIdx = 1}
                               , txInType = Just (ConsumeScriptAddress Validator { <script> } (Redeemer {getRedeemer = Constr 0 []}) (Datum {getDatum = Constr 0 [Constr 0 [Constr 0 [B \"9\\247\\DC3\\208\\166D%?\\EOTR\\148!\\185\\245\\ESC\\155\\b\\151\\157\\b)YY\\196\\243\\153\\SO\\230\\ETB\\245\\DC3\\159\"],Constr 1 []],List [Constr 0 [B \"\",List [Constr 0 [B \"\",I 1000]]]],Constr 1 []]}))}
                          ,TxIn {txInRef = TxOutRef {txOutRefId = 3832e5b62e1bf8df95054f42d522ec24388b407652dd8564281a30367dcac0ad, txOutRefIdx = 1}
                               , txInType = Just (ConsumeScriptAddress Validator { <script> } (Redeemer {getRedeemer = Constr 0 []}) (Datum {getDatum = Constr 0 []}))}
                          ,TxIn {txInRef = TxOutRef {txOutRefId = 63fcd1840fb27fa8eef570f6f8ea42f1309518c17d4e252f3ee2ddc4c4492848, txOutRefIdx = 0}
                               , txInType = Just ConsumePublicKeyAddress}
                          ,TxIn {txInRef = TxOutRef {txOutRefId = 63fcd1840fb27fa8eef570f6f8ea42f1309518c17d4e252f3ee2ddc4c4492848, txOutRefIdx = 1}
                                , txInType = Just (ConsumeScriptAddress Validator { <script> } (Redeemer {getRedeemer = Constr 0 []}) (Datum {getDatum = Constr 0 [Constr 0 [Constr 0 [B \"!\\254\\&1\\223\\161T\\162abk\\248T\\EOTo\\210'\\ESC{\\237Kj\\190E\\170X\\135~\\244\\DEL\\151!\\185\"],Constr 1 []],List [Constr 0 [B \"\",List [Constr 0 [B \"\",I 1000]]]],Constr 1 []]}))}]
, txCollateral = fromList [TxIn {txInRef = TxOutRef {txOutRefId = 63fcd1840fb27fa8eef570f6f8ea42f1309518c17d4e252f3ee2ddc4c4492848, txOutRefIdx = 0}, txInType = Just ConsumePublicKeyAddress}]
, txOutputs = [
    TxOut {txOutAddress = Address {addressCredential = PubKeyCredential 21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9
                  , addressStakingCredential = Nothing}
         , txOutValue = Value (Map [(,Map [(\"\",99915670)])])
         , txOutDatumHash = Nothing}
    , TxOut {txOutAddress = Address {addressCredential = ScriptCredential 43071a376b64c7e305c2fedff9125e3d498f2d00ab0f486fdcaad81baa99dbe1, addressStakingCredential = Nothing}
       , txOutValue = Value (Map [(,Map [(\"\",2000)]),(1dd1049cbd0ff6c47602ac8ce76d9d0558edec1c8f417ad6fd4a2111d8b10f10,Map [(0x21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9,1),(0x39f713d0a644253f04529421b9f51b9b08979d08295959c4f3990ee617f5139f,1)])])
       , txOutDatumHash = Just 2b0b15c43ac83cb6d7a68f7ed516e3017964b30f44d2d828408dd9559c8df82d
       }]
, txForge = Value (Map [])
, txFee = Value (Map [(,Map [(\"\",52304)])])
, txValidRange = Interval {ivFrom = LowerBound NegInf True, ivTo = UpperBound PosInf True}
, txForgeScripts = fromList []
, txSignatures = fromList [(d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a,2dba3d2cc78c83aef5e080be8dbf85645f90a44edf596913abe466b8cd0634a4250239a127792629702cd8cc4178360999699590e05b38ad2cee9eed12d9bb01)]
, txData = fromList [(2b0b15c43ac83cb6d7a68f7ed516e3017964b30f44d2d828408dd9559c8df82d,Datum {getDatum = Constr 1 ...[]]]]})
                     ,(2cdb268baecefad822e5712f9e690e1787f186f5c84c343ffdc060b21f0241e0,Datum {getDatum = Constr 0 []}),(d38a1142ade90b55793912774ec6b633b03b810ce2f7513b9776d628a5387aa5,Datum {getDatum = Constr 0 [....]]})
                    ,(f37dfa2dac3e68fad98162f5fe2db3ea5e253dccad695ba540b16cbcdc486ece,Datum {getDatum = Constr 0...]})]}
, txOutTxOut = TxOut {txOutAddress = Address {addressCredential = ScriptCredential 43071a376b64c7e305c2fedff9125e3d498f2d00ab0f486fdcaad81baa99dbe1
                                             , addressStakingCredential = Nothing}
                     , txOutValue = Value (Map [(,Map [(\"\",2000)]),(1dd1049cbd0ff6c47602ac8ce76d9d0558edec1c8f417ad6fd4a2111d8b10f10,Map [(0x21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9,1),(0x39f713d0a644253f04529421b9f51b9b08979d08295959c4f3990ee617f5139f,1)])])
                     , txOutDatumHash = Just 2b0b15c43ac83cb6d7a68f7ed516e3017964b30f44d2d828408dd9559c8df82d}})]"
```

Submitted TX in the close:

```
Tx {
  txInputs = fromList [ TxIn  {txInRef = TxOutRef {txOutRefId = 4fb4fd36491388958f3299ea539b574fdca790e8b5668599e99cac6ba5a39fac, txOutRefIdx = 0}
                             , txInType = Just ConsumePublicKeyAddress}
                      , TxIn { txInRef = TxOutRef {txOutRefId = 4fb4fd36491388958f3299ea539b574fdca790e8b5668599e99cac6ba5a39fac, txOutRefIdx = 1}
                             , txInType = Just (ConsumeScriptAddress Validator { <script> } (Redeemer {getRedeemer = Constr 1 [Constr...}))}]
 , txCollateral = fromList [ TxIn {txInRef = TxOutRef {txOutRefId = 4fb4fd36491388958f3299ea539b574fdca790e8b5668599e99cac6ba5a39fac, txOutRefIdx = 0}
                                 , txInType = Just ConsumePublicKeyAddress}]
 , txOutputs = [ TxOut {txOutAddress = Address {addressCredential = PubKeyCredential 21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9, addressStakingCredential = Nothing}
                      , txOutValue = Value (Map [(,Map [(\"\",99894975)])])
                      , txOutDatumHash = Nothing}
                ,TxOut {txOutAddress = Address {addressCredential = ScriptCredential 43071a376b64c7e305c2fedff9125e3d498f2d00ab0f486fdcaad81baa99dbe1, addressStakingCredential = Nothing}
                , txOutValue = Value (Map [(,Map [(\"\",2000)]),(1dd1049cbd0ff6c47602ac8ce76d9d0558edec1c8f417ad6fd4a2111d8b10f10,Map [(0x21fe31dfa154a261626bf854046fd2271b7bed4b6abe45aa58877ef47f9721b9,1),(0x39f713d0a644253f04529421b9f51b9b08979d08295959c4f3990ee617f5139f,1)])])
                , txOutDatumHash = Just 98f5b7eed56b55ca67fb14a2f90708dc7e4939bdc424af280ad934d8343388fb}]
 , txForge = Value (Map [])
 , txFee = Value (Map [(,Map [(\"\",20695)])])
 , txValidRange = Interval {ivFrom = LowerBound NegInf True, ivTo = UpperBound PosInf True}
 , txForgeScripts = fromList []
 , txSignatures = fromList [(d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a,bd8f627fef117528a32c8a48c0fa7992e2bbd03fee8b219c72b3a1f95ea8ec97140875009f4bfd7f1e9da7f263c619ff556a202a1d0d2cc9173b10a2445b8b01)]
 , txData = fromList [(2b0b15c43ac83cb6d7a68f7ed516e3017964b30f44d2d828408dd9559c8df82d
                      ,Datum {getDatum = Constr 1 [...]]})
                    ,(98f5b7eed56b55ca67fb14a2f90708dc7e4939bdc424af280ad934d8343388fb
                     ,Datum {getDatum = Constr 2 [Constr 0 [...]})]}"
```

Transaction seems correct, though!


## 2021-07-02

#### Ensemble Programming

Deciding what to do next in the aftermath of first milestone meeting and update:
* Protocol is still not complete: There are a bunch of TODOs and Contest is not at all implemented . This is rather straightforward so better do it in solo mode
* PAB integration: we'll wait for SN to do this together
* Continuing smart contracts: We are not handling all transitions in the Head SCs and there's still a failing test (commented out)

Fixing commented test in `ContractTest`: Adding a `tryCallEndpoint` that returns something if an error thrown within the contract endpoint, then we can assert the return value. However there is a `assertContractError` functino that assert predicate over a  `ContractError`  supposedly thrown by a contract's instances.

Implemented basic endpoints logic for `close`

* Add a `Snapshot` type containing a list of UTxO and a snapshot number. We should add the multisig later.
* Add `OnChain` validator: It's pretty straightforward as there's not much to check.
* Add `OffChain` code to submit transaction for the close -> test fails with a mysterious

  ```
        [WARNING] Slot 7: 00000000-0000-4000-8000-000000000000 {Contract instance for wallet 1}:
                          Contract instance stopped with error: WalletError (ValidationError (ScriptFailure (EvaluationError ["Missing signature","checkScriptContext failed"])))
  ```

**Note**: In the OCV algorithms, there's no mention of checking equality between the amount(s) initially committed and the amount of each transition in the SM, nor with the UTxO decommitted. This is implicit in the fact the snapshot committed is valid and signed hence has been produced by a valid ledger, yet it would probalby be better to check it in the OCV?



## 2021-07-01

#### Some Coordinated protocol simulation results

Bandwidth is fixed to 2000MB/s, all nodes are colocated in same DC, transactions are assumed to be always non-conflicting.

| Nr. nodes | concurrency | tps (snapshot) | snap size |
|-----------|-------------|----------------|-----------|
| 20        | 10          | 685            | 100       |
| 20        | 1           | 259            | 10        |
| 50        | 10          | 709            | 250       |
| 50        | 1           | 296            | 25        |
| 100       | 10          | 717            | 500       |
| 100       | 1           | 314            | 50        |

To compare with [Simple Protocol](./Logbook#ab-4)'s results.

#### Ensemble Programming Session

We should make an ADR for hiding technical layers behind modules, eg. `Hydra.Network` encapsulates and re-exports everything network-related.

##### Implementing Abort

What happens when CollectComTx and AbortTx happen concurrently?
* We should not observe both coming back from the chain, but this assumes the chain is safe
* We have this property stating we can receive messages in any state, but it's probably wrong
* We should guard the `OnChainEvent` handlers too with the state

We should take care of mainchain rollbacks at some point:
* Chain can be rolled back up to 36 hours in the past
* This means our whole state could disappear, with the rug pulled under our feet while we run the head
* => we need to wait for opening the head until we get sufficient confidence it cannot be rolled back?
* Also relevant for contestation => if you have enough stake you could succeed in forcing a rollback which means you could cheat...
* => delays full finalization even further
* Heads us in the direction of long-running heads, with incremental commits/decommits (with same problem of rollbacks)
* Ouroboros Genesis should solve part of the issue

There's a tradeoff between acceptable risk and head duration -> TINSTAAFL

There is an error in our code: We transition `Abort` to `ClosedState` which is wrong, but we cannot really observe that.
* The only way is to make sure there are some actions we can or cannot do. Also, states naming is not consistent with the paper -> renaming `InitState` to `ReadyState`
* Also, there is no need for a `FinalState` as there's only one head. When we `Abort` or finalize the head, we move back to `ReadyState` which means we can test the correctness of the abort by sneding `Init` again.
* Test fails because we had some uniqueness requirement on the txs in mocked chain in `BehaviorSpec` so sending `InitTx [1,2]` twice fails -> remove the uniqueness requirements

Removing our property stating we should handle on-chain transactions in all states -> it's not true anymore. Then adding some unit tests in HeadLogicSpec to assert `CollectComtX` and `AbortTx` are exclusive of each other.

# June 2021

## 2021-06-30

#### AB Solo Programming

Fixing issues with my Prometheus PR: The transaction map used to record confirmation time keeps growing and keys are never deleted so should fix that.

Trying to refactor code to use `\case` instead of pattern-matching on arguments, not sure if it's really better though. It spares couple lines of declaration for the function itself and removes the need for wildcards on unused arguments which is better, but might obscure some inner patterns potentially leading to more refactoring? -> Lead to proposed [Coding standard](./Coding-Standards).

#### Ensemble Programming

While running through the demo we noticed that the nodes stop abruptly because there is a `ReqTx` coming in while in `Closed` state.
It's possible that some txs are in flight while closing the head so deifnitely a case we should handle gracefully. Yet there's the question of why we see a tx being in `Wait` state for a while.
* Writing a unit test to assert we don't crash in this case -> really, we should just simply not crash when we get an `InvalidEvent` => write a property test throwing events at a node and making sure it does not throw

Got annoyed by `mock-chain` [not being configurable](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457360827330926&cot=14): Running the demo interacts with the tests.

We observe that when peers are not connected, messages are "lost" but the client behaviour is weird and does not say much about it.
We might want to:
* Pass the list of known parties to the `Heartbeat` so it knows which parties should be up from the get go
* Get past outputs from the server so we can see the Connected/Disconnected
* Discussion about the `Wait`s: We should really not reenqueue all the time, but wait till the state change and reprocess the event.

How do we distinguish between transactions that are invalid _now_ and ones that _could be_ valid at some later point => This drags us into the weed of interpreting ledger's errors or crawling past txs/utxos to check which ones have been consumed.
* Providing some non-authoritative feeback when `NewTx` is sent is better: Check tx is valid and provide a `ClientEffect` reporting that

Adding `TxValid` / `TxInvalid` `ServerOutput` to provide feedback to the client when it submits a new transaction.

## 2021-06-29

#### Updating materialization

Noticed that the `nix-build` and with that also the `docker build` is not succeeding with this error:
```
error: builder for '/nix/store/5qzggg7ljjhmxr1jfvbfm48333vs76mm-hydra-prelude-lib-hydra-prelude-1.0.0.drv' failed with exit code 1;
       last 10 log lines:
       > Setup: Encountered missing or private dependencies:
       > QuickCheck -any,
       > aeson -any,
       > cardano-binary -any,
       > generic-random -any,
       > network -any,
       > quickcheck-instances -any,
       > random-shuffle -any,
       > warp -any
       >
       For full logs, run 'nix log /nix/store/5qzggg7ljjhmxr1jfvbfm48333vs76mm-hydra-prelude-lib-hydra-prelude-1.0.0.drv'.
```
This indicates that cabal's build plan is missing those dependencies. As we are somewhat "pinning" the whole build plan using nix to avoid long `Resolving dependencies...`, `cabal` does not automatically create a new build plan here. So errors like these can be resoled by updating the `materialized` dependencies:

Temporarily remove `plan-sha256` (and `materialized`?) from `default.nix` and run
```
$ nix-build -A hydra-node.project.plan-nix.passthru.calculateMaterializedSha | bash
trace: To make project.plan-nix for hydra-poc a fixed-output derivation but not materialized, set `plan-sha256` to the output of the 'calculateMaterializedSha' script in 'passthru'.
trace: To materialize project.plan-nix for hydra-poc entirely, pass a writable path as the `materialized` argument and run the 'updateMaterialized' script in 'passthru'.
1ph1yazxqrrbh0q46mdyzzdpdgsvv9rrzl6zl2nmmrmd903a0805
```
The provided `1ph1yazxqrrbh0q46mdyzzdpdgsvv9rrzl6zl2nmmrmd903a0805` can be set as new `plan-sha256` and then
```
$ nix-build -A hydra-node.project.plan-nix.passthru.updateMaterialized | bash
these 3 derivations will be built:
  /nix/store/zfm0h0lfm4j025lsgrvhqwf2lirpqnp1-hydra-poc-plan-to-nix-pkgs.drv
  /nix/store/90dk71nv40sppysrq35sqxsxhyx6wy9x-generateMaterialized.drv
  /nix/store/dg34q3d7v2djmlrgwigybmj93z8rw330-updateMaterialized.drv
building '/nix/store/zfm0h0lfm4j025lsgrvhqwf2lirpqnp1-hydra-poc-plan-to-nix-pkgs.drv'...
Using index-state 2021-06-02T00:00:00Z
Warning: The package list for 'hackage.haskell.org-at-2021-06-02T000000Z' is
18807 days old.
Run 'cabal update' to get the latest list of available packages.
Warning: Requested index-state 2021-06-02T00:00:00Z is newer than
'hackage.haskell.org-at-2021-06-02T000000Z'! Falling back to older state
(2021-06-01T22:42:25Z).
Resolving dependencies...
Wrote freeze file: /build/tmp.E719eYkdj0/cabal.project.freeze
building '/nix/store/90dk71nv40sppysrq35sqxsxhyx6wy9x-generateMaterialized.drv'...
building '/nix/store/dg34q3d7v2djmlrgwigybmj93z8rw330-updateMaterialized.drv'...
```
Should have updated the materialized files, ready to be checked in.

#### Pairing session

Merging [JSON PR](https://github.com/input-output-hk/hydra-poc/pull/29) with some changes in EndToEndSpec to make things more readable
* We noticed that instances of ClientInput / ServerOutput for JSON are handwritten, which is annoying to maintain.
Trying to find a way to have those generated automatically. It's annoying right now because `ServerOutput` constructors have no field names so we would get something like `{"tag": "ReadyToCommit", "content": [ ...]}` which is annoying.
* Tried to use `genericShrink` for defining shrinker for `ServerOutput` but it does not work because of overlapping instances.
* Need to move types to own module and only export the type and the constructors, not accessors, so that the latter get used by generic JSON deriving but not usable for partial fields access. -> Some legwork, do it later.

Working on improving notifications to end users:
* Renaming `sendResponse` -> `sendOutput` for consistency with the changes in types for API stuff.
* Writing a test for API Server to check we get some error message when input cannot be serialised
* Implementing `Committed` output message for clients to be notified of all commits
* Got an unexpected test failure in the init -> commit test because we were not waiting for `ReadyToCommit`. Now fixing more failures on BehaviorSpec because we are adding more messages in the mix -> Tests are very strict in the ordering of messgaes read and checked, unlike `HeadLogicSpec` or `EndToEndSpec`.
  `BehaviorSpec` is somehow becoming a liability as tests are somewhat hard to change and very brittle to changes in ordering of messages and adding new messages => it this unavoidable?

#### AB Solo programming

Working on querying current ledger's state: Client send a `GetUTxO` input message and receives in return an output listing all consumed UTxOs, and possibly the list of transactions.
* Writing a predicate to wait until some message is seen, with intermediate messages being simply discarded. This seems not to work out of the box though, as there is a timeout thrown. The problem was that no node was doing snapshotting, so there was no way I could observe `SnapshotConfirmed`!
* Adding the capability to query Committed Utxo before head is open

Having a stab at integrating prometheus stats collector in our demo stack and possibly adding more metrics collection:
* Distribution of confirmation time for each tx?
* Number of confirmed tx

Noticed that running `MonitoringSpec` tests which use a warp server to run monitoring service ends with:
```
Hydra.Logging.Monitoring
  Prometheus Metrics
tests: Thread killed by timeout manager
    provides count of confirmed transactions from traces
tests: Thread killed by timeout manager
    provides histogram of txs confirmation time from traces
```

This is apparently a [recent issue](https://github.com/yesodweb/wai/issues/850)

## 2021-06-28

- Review [Heartbeat PR](https://github.com/input-output-hk/hydra-poc/pull/33)
  - Discussion about Peers vs. Parties -> It makes sense to use `Party` because we interested in having
- Review [JSON PR](https://github.com/input-output-hk/hydra-poc/pull/29) Have "generic" in all sense of the term instance of `Arbitrary` possibly using [generic-random](https://hackage.haskell.org/package/generic-random-1.4.0.0/docs/Generic-Random.html) -> Write a _coding convention_ about it:
  - It makes sense to have one `Arbitrary` instance for all "API" types
  - We can use that in tests when we don't care about the actual value and get more coverage
  - We can refine it through `newtype` wrappers when needed
  - Does not preclude the use of specialised generators when testing properties

- Missing from demo:
  - remove snapshotted txs from the seen txs
  - query current ledger state
  - provide feedback upon commit
  - provide feedback upon invalid tx
  - latch client effects to allow clients to "catch up"

- Discussed demo story:
  + Three parties because this is not lightning
  + Websocket clients connected to each node
  + Init, no parameters because it's a "single head per node" right now
  + Commit some UTxO (only numbers for simple ledger) taking turns, last node will also CollectCom
    - use numbers indicating "ownership" of party (11, 12 for party 1), but Simple ledger has no notion of ownership or allowed to spend
  + Submit a couple of transactions and occasionally query utxo setin between
    - a valid tx
    - an invalid tx -> because already spent (using the same utxo)
    - a "not yet valid" tx -> because utxo not yet existing (gets put on hold)
    - a tx "filling the gap" and making the one before also valid -> both are snapshotted
  + Close the head, all hydra nodes should `NotContest`, contestation period should be around 10 seconds
  + Fanout get's posted and is seen in by all nodes

## 2021-06-25

#### Ensemble Programming

We want to send a `ReqSn` after each (or window) `ReqTx` for the coordinated protocol
* Renamed and simplified `confirmedTxs` -> `seenTxs` as a list of TXs
* Renamed `confirmedUTxO` -> `seenUTxO`
* Changing `TxConfirmed` notification to `TxSeen` => There are not `confirmedTxs` in the `Closed` output anymore, only UTxO => There are no _hanging transactions_ anymore because transactions become really valid only after a snapshot is issued
* Rip out `AckTx` from the protocol
* Check non leader does not send `ReqSn`

There is a problem with leader "election" in the `ReqTx`: By default, we use number 1 but really we want to use the index of a party in a list of parties.
This list should not contain duplicate and the ordering should be the same for all nodes. And independent of the actual implementation of the ordering, like an `Ord` instance in Haskell. => this should be specified somewhere in our API? or the contracts actually...

* Replace `allParties` with `otherParties` so that we make the `Environment` more fail proof
* Slightly struggling to make the `isLeader` function right, sticking to hardcoded first element of the list of parties in the current head
* `initEnvironment` had snapshot strategy hardcoded to `NoSnapshot` => predicate for leader fails. Also had an off-by-one error in determining the leader, using index 1 instead of 0

What happens when the leader concurrently emits 2 different snapshots with different content? This can happen if the leader receives 2 different `ReqTx` in "a row"?

In hydra-sim this is handled by having a `NewSn` message coming from a [daemon](https://github.com/input-output-hk/hydra-sim/blob/c14eed0462fb47dc81455b96d12759abbf788240/src/HydraSim/HeadNode.hs#L213) that triggers the snapshotting: This message just takes all "confirmed" transactions accrued in the leader's state and create a new snapshot out of it, hence `ReqTx` can be processed concurrently as long as they cleanly apply to the current pending UTxO. We don't have such a mechanism in our current hydra-node implementation so the `ReqSn` emission is triggered by the `ReqTx` handling which leads to potentially conflicting situation. Possible solutions are:
* When leader emitted a `ReqSn`, change the state and `Wait` if there are more `ReqTx` coming in until the snapshot has been processed by all nodes?
* Implement _snapshotting thread_ that wraps the `HeadLogic` inside the node and injects `NewSn` messages at the right time?

#### SN on overlapping snapshots

* From the ensemble session we identified, that we would be fine to just accrue `seenTxs` while the current snapshot is getting signed and a later snapshot would include them.
* We also identified where changes are necessary in the protocol, but exercising this in the `HeadLogicSpec` is unconfortable as this is ideally expressed in assertions on the whole node's behavior on processing multiple events
* So I set off to revive the `Hydra.NodeSpec`, which ought to be the right level of detail to express such scenarios
* For example:
  + Test that the node processes as the snapshot leader `[ReqTx, ReqTx, ReqTx]` into `[ReqSn, ReqSn, ReqSn]` with a single tx each, and
  + (keeping the state) processes then `[ReqSn, ReqTx, ReqTx]` into `[AckSn]` plus some internal book keeping on `seenTxs`

#### SN on materialization

* Trying to reduce `Resolving dependencies...` time. This is slowing us down as it can take *ages* recently.
* Likely this is coming from `cabal` as it needs to solve all the dependencies and constraints. As we have added some more dependencies recently this time got longer (> 10mins for some of us)
* Idea: side-step dependency solving by keeping the `plan.json`; this is what `.freeze` files are doing? Using `haskell.nix`, this is what [materialization](https://input-output-hk.github.io/haskell.nix/tutorials/materialization/) is doing
* Followed the steps in the `haskell.nix` manual and it seems to be faster now for me.. but also on `master`, so maybe the fact, that a plan is cached is _also_ cached in my `/nix/store` now?

## 2021-06-24

#### AB Solo

Troubleshooting NetworkSpec with Marcin, it appears the problem comes from the `ipRetryDelay` which is hardcoded to 10s in the `Worker.hs` code in Ouroboros. Increasing the test's timeout to 30s makes it pass as the worker thread now has the time to retry connecting. Here is the relevant part of the code:

```
 -- We always wait at least 'ipRetryDelay' seconds between calls to
 -- 'getTargets', and before trying to restart the subscriptions we also
 -- wait 1 second so that if multiple subscription targets fail around the
 -- same time we will try to restart with a valency
 -- higher than 1.
```

Note that `Subscriptions` will be replaced by https://input-output-hk.github.io/ouroboros-network/ouroboros-network/Ouroboros-Network-PeerSelection-Governor.html so it does not make sense to try to make this delay configurable.

#### Ensemble Programming

Working together on signing and validating messages. We now correctly pass the keys to the nodes at startup and when we initialise the head.
We won't care about `AckTx` because in the coordinated protocol, we don't sign individual transactions, only the snapshots.

Writing a unit test in the head to ensure we don't validate a snapshot if we get a wrong signature:
* Modify `AckSn` to pass a `Signed Snapshot` which will contain the signature for the given data
* Do we put the data in the signature? probably not usually

Why is there not a `Generic` instance for `FromCBOR/ToCBOR`?

There is a `Typeable a` constraint on `FromCBOR` for the sake of providing better error reporting. `Typeable` is special: https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/deriving_extra.html#deriving-typeable-instances

Discussion around how to define "objects" we need for our test, esp. if we sould explicitly have a valid signature for the test which checks leadershipr -> this begs for having [test builder](https://ardalis.com/improve-tests-with-the-builder-pattern-for-test-data/) to help us define "interesting" values

We need different tests for the verification of signature of snapshot:
 * snapshot signed is not the right one but is signed by right party
 * snapshot is the right one but signed by wrong party (unknown one or invalid key)
 * check that when we received a valid signature from an unknown party, we don't use it as AckSn

Going to continue pairing beginning of afternoon to get to a green state, then working on our own:
* JSON interface
* Saner Heartbeat
* Merging NetworkSpec stuff

## 2021-06-23

* Walk-through of recent `ExternalPAB` work, made it finally pass tests and merge it to `master` as an "experiment covered by tests"
* Discussed issues with `ouroboros-networking`, re-/connection and `errorPolicies`
* Reflected on current work backlog, prototype scope (on the miro board), as
  well as what we think would be a meaningful scope for the next and following
  quarter (in Confluence)

#### SN

* Started to write down instructions on how to use the `hydra-node` in a demo scenario here: https://github.com/input-output-hk/hydra-poc/tree/demo
* Heartbeating is somewhat in the way right now
* The `--node-id` is only used for the logs right now, maybe use change the command line options to just use 4000 + `node-id` when `--api-port` not set explicitly etc?

## 2021-06-22

#### SN Solo

Continued work on the "external" PAB chain client
- All kinds of dependency errors led me to copying the `cabal.project` from the latest `plutus-starter` verbatim (below our own `packages`)
- This then also required an `allow-newer` because of `attoparsec` as dependency of `snap-server` as dependency of `ekg` as dependency of `iohk-monitoring`
- Hit a wall as everything from the branch compiled but `master` was still broken -> paired with AB to fix master
- After merging `master` back in, ledger tests were still failing
- Weirdly the (more recent?) `cardano-ledger-specs` version via `plutus` is now having `applyTxsTransition` again as exported function. So I went on to change (back) the `Hydra.Ledger.MaryTest` implementation
- One of `hydra-plutus` tests was failing
  + Investigated closer with AB and we identified that `assertFailedTransaction` was not providing our predicate with any failed transactions (but we expect one)
  + Asked in the #plutus channel, and the reason is, that the wallet now does validate txs before submitting them and they would not be part of `failedTransactions` anymore
  + However there is no alternative to assert this (right now - they are working on it), so I marked the tests as `expectFail`

#### AB Solo

Still having troubles with master not building and tests failing:  0MQ based tests for mock chain are hanging
* Found "faulty" commit to be the one replacing the `Natural` in `Party` with an actual Verification key which is not unexpected.
* Replacing `arbitraryNatural` by a `genParty` which contains an `undefined` value so that I can track what happens and where this is evalauted
* Looks like it's hanging in the `reads` function
  ```
  instance Read Party where
     readsPrec = error "TODO: use json or cbor instead"
  ```
  is what we have, going to replace with a dummy value just for the sake of checking it's the issue

  We are using `concurrently_` which runs until all threads are finished, replacing with `race_` to run until one of the threads finishes so that we catch exceptions earlier. I suspect one of the thread crashes due to the faulty read and the other ones are hanging.

Pairing with SN, we managed to get ZeroMQ test to stop hanging by implementing proper `Read` instance for `Party` and orphan for `MockDSIGN`
Still having test failures in options and serialisation

Working on PR https://github.com/input-output-hk/hydra-poc/pull/25
  * Network tests are still flaky, esp. the Ouroboros ones which fail every so often in an odd way: the timeout that expires is the inner one waiting for the MVar and not the outer one
  * Depending on hydra-node in local-cluster seems kinda wrong so trying to sever that link

## 2021-06-21

#### AB Solo

Trying to remove some warnings in cabal build about incorrect versions, aparently coming from https://github.com/haskell/cabal/issues/5119 which is not fixed (last comment is from 11 days ago and is about looking for a good soul to make a PR...). Going to leave as it is now, unfortunately.

Trying to fix flackiness of network tests, possibly using traces as a synchronisation mechanism rather than waiting:
* Running the tests repeatedly does not reproduce the errors seen. The traces dumped are not very informative on what's going wrong unfortunately...
* Running the tests with `parallel` breaks, probably because the Ouroboros tests reuse the same ports?
* Using local Unix sockets with unique names would make the tests more reliable but then it would not test the same thing.

Refactoring local-cluster code to remove `Logging` --> shaving yak moving `Ports` module which could also be useful in hydra-node. This lead to [this PR](https://github.com/input-output-hk/hydra-poc/pull/25) to unify/simplify/clarify code in local-cluster project.
* Use random ports allocator in `NetworkSpec` tests to ensure tests use own ports
* Ouroboros tests are now consistently failing when allocating random ports, seems like tests are either very fast, or timeout, which means there is a race condition somewhere.
* Oddly enough, test in CI fails on the inner wait for taking recevied value from MVar

#### Ensemble Programming

* Worked together on adding keys for identifying _parties_

## 2021-06-18

#### Ensemble "Programming"

Quick discussion about https://github.com/input-output-hk/hydra-poc/pull/23 on how to make tests better, solution to test's synchronization problem is to do the same thing as in `EndToEnd` test:
  * If client's connection fails, retry until some timeout fires
  * Sync the sending of message with client's being connected


Then we did not actually program but went through MPT principles to understand what their use entails, and get some intuitions on how they work

Going through construction of MPT: https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457360345521692&cot=14, with some references articles in mind:
* https://medium.com/@chiqing/merkle-patricia-trie-explained-ae3ac6a7e123
* https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/
* https://easythereentropy.wordpress.com/2014/06/04/understanding-the-ethereum-trie/
* https://eth.wiki/en/fundamentals/patricia-tree

Some conclusions:
* We need to bound the size of UTxO in the snapshot and the number of hanging transactions to make it sure honest nodes can post a `Close` or `Contest` as a single transaction
* The Fanout is not bounded in size because it can be made into several transactions, but the close is because it needs to be atomic otherwise adversaries could stall the head and prevent closing or contestation by exhausting the contestation period (something like slowloris?)
* Nodes should track the size of snapshots and hanging txs in the head state and refuse to sign more txs when reaching a limit
* MPTs are useful for 2 aspects: having a O(log(n)) bound on the siez of proof for each txout to add/remove, enabling splitting of fanout
* We need to bound the number of UTxO "in flight", which is what the _concurrency level_ is about, but we need not to track the TX themselves as what counts in size is number of txout add/removed
* what about size of contracts? if adding MPT handling to contracts increase the size too much, this will be annoying
  * size of types, even when church-encoded

Syncing for solo work:
  * AB: Coordinated protocol, tying loose ends on PRs
  * MB: docker
  * SN: Key material configuration

#### AB Solo Programming

Considering adding `graphmod` generated diagram of modules in the architecture documents.
Graph can be generated with:

```
find . -name \*.hs | grep -v dist-newstyle | graphmod -isrc/ -itest | tred | dot -Tpdf -o deps.pdf
```

Which could be run as part of the build and added to the `docs/` directory

Removes `MockTx` everywhere in favor of `SimpleTx`, including in "documentation". This highlights once again that `Read/Show` are not ideal serialisation formats.

Improving WS ServerSpec tests, it's annoying that [runServer](https://hackage.haskell.org/package/websockets-0.12.7.2/docs/Network-WebSockets.html#g:10) cannot be given a `Socket` but always requires a `Port`.
* [Warp](https://hackage.haskell.org/package/warp-3.3.16/docs/Network-Wai-Handler-Warp.html) provides `openFreePort` function to allocate a random `Socket` and a `Port`, and it happens we have warp package in scope so let's use that.
* Using a "Semaphore" to synchronize clients and responses sending but still having a race condition as the clients can start before the server so are unable to connect.
* [runClient](https://hackage.haskell.org/package/websockets-0.12.7.2/docs/src/Network.WebSockets.Client.html#runClient) rethrows an exception thrown by `connect` to the socket, and [concurrently_](https://hackage.haskell.org/package/async-2.2.3/docs/Control-Concurrent-Async.html#v:concurrently) rethrows it too, but [withAsync](https://hackage.haskell.org/package/async-2.2.3/docs/Control-Concurrent-Async.html#g:3) provides an `Async` which "holds" the return value, or exception, thrown by inner thread.
* When running the test client, I need to catch exceptions and retry with a timeout limit

#### SN Solo

* Had a quick look into the "Configure nodes with key pairs" topic and it is actually quite undefined:
* Do we really want to parameterize the node with other parties pubkeys or rather pass them with the other `HeadParameters` from the client using the `Init` command?
* Where would the key material come from? i.e. would we use the `cardano-cli`, another cardano tool or something we create?
* I'm a bit overwhelmed by the wealth of "crypto modules" providing key handling in the already existing cardano ecosystem, here some notes:
  - `cardano-base/cardano-crypto-class/src/Cardano/Crypto/DSIGN/Class.hs` along with it's `Ed25519` seems to be the very basic de-/serialization of ed25519 keys and signing/verifying them
  - The cardano-cli seems to use `cardano-node/cardano-cli/src/Cardano/CLI/Shelley/Key.hs` for deserializing keys
  - `readVerificationKeyOrFile` indicates that verification keys are stored in an "TextEnvelope" as Bech32 encoded values, also that there are multiple `keyrole`s
  - `cardano-node/cardano-api/src/Cardano/Api/KeysShelley.hs` contains several key types (roles) - how different are they really?
  - Normal and extended keys are seemingly distinguished:
    + normal are basically tagged `Shelley.VKey` from `cardano-ledger-specs`
    + extended keys are newtype wrapped `Crypto.HD.XPub` from `cardano-crypto`
  - The `Shelley.VKey` from above is defined in `cardano-ledger-specs/shelley/chain-and-ledger/executable-spec/src/Shelley/Spec/Ledger/Keys.hs` and is a newtype-wrapped `VerKeyDSIGN` from `cardano-crypto-class`, parameterized with `StandardCrypto` defined in `ouroboros-network/ouroboros-consensus-shelley/src/Ouroboros/Consensus/Shelley/Protocol/Crypto.hs` .. which is selecting `Ed25519` via `type DSIGN StandardCrypto = Ed25519DSIGN`
* How deep into this stack :point_up_2: do we want dive / how coupled to these packages do we want to be?


## 2021-06-17

#### Merkle Patricia Tree Exploration

- Merkle Patricia Trees (MPT) are supposed to come as a potential solution to the problem w.r.t to the size and feasibility of close / contest / fanout transactions.
- Verifying the membership of an element to the tree requires the MPT root hash, the element itself, and all the nodes on the path from the element to the root. Note that the path is typically rather short, especially on "small" (e.g. < 1000) UTxO sets where the chances of finding common prefixes longer than 3 digits is already quite small.
- An MPT are _bigger_ than a simple key:value map since they include hashes of each nodes. Although on the plus side, since they are trees, MPT can be split into subtrees.
- One thing is still a little bit unclear to me w.r.t the "security proof" coming with the verification of a tree. Unlike Merkle trees, which requires all the OTHER nodes' hashes to perform a verification, (that is, requires the missing information needed to re-hash the structure and compare it with the root), MPT require the nodes on the path and prove membership by simply walking the path from the root down to the element. How does one prove that the given hashes do indeed correspond to what they claim? In the case of Ethereum (which also uses MPT for storing various piece of information, like the balances of all accounts), a node maintain the entire MPT, so arguably, if someone provides a node with a path and ask for verification, then necessarily if the node finds a path down to the element then the proof was valid (provided that the node itself only maintain a valid MPT, but that's a given). In the case of Hydra and on-chain validator however, the MPT is meant to be provided by the user in the Close / Contest or Fanout transactions. There's therefore no guarantee that the tree will actually be valid and it must be verified, which requires the entire tree to re-compute the chain of hashes (or more exactly, like Merkle trees, it requires all the _other_ nodes, but since each layer can have 16 branches... all the _other_ nodes is almost all the tree...).

#### Roadmapping session

- Quick introduction to [impact mapping technique](https://www.impactmapping.org/) by Arnaud
- We exercise a quick example on the miro board
- Starting discussion about our goal - start with "why"
- It should be SMART (the acronym)?
- Our vision is "Hydra is supporting growth and adoption of the cardano ecosystem"
- But that is not a goal, per se; it is not measurable
- There is also OKRs (in how to specify goals)
- Is our goal to reach X number of transactions done through hydra, or rather X percent of all Cardano transactions being done on hydra? i.e. should it be relative?
- We can imagine many ways to contribute to many different goals, but which one is most valuable to us, to the business, to the world?
- Is value locked or number of transactions a useful metric for adoption?
- What are people using Cardano right now?
  + NFT sales since mary
  + Oracle providers
  + Metadata for tracking and recording things
- Are fees a problem right now for Cardano? i.e. is it a good goal to reduce them using Hydra (in some applications)
- We are building a solution for the community; in the spirit of open-source development
- We are not building a turn-key-solution for individual customers
- However, we could build one showcase-product using a more general platform
- Creating a reference implementation is all good & fine, also the theoretical
  possibility of other implementations interacting with our solution; but we
  should not rely on it for our success (seeing Cardano)
- We part by thinking about "the goal" and meet again next week

#### Ensemble Programming

Implementing `Wait` for `ReqTx`
  * We don't need to add more information to `Wait` as we know the event it carries from the event processor
  * But we would need it for tracing/infomration/tracking purpose higher up in the stack?

Writing a `BehaviorSpec` to check we are indeed processing the `Wait`:
  * Although there is a `panic` in the event processing logic, it's not forced so we don't see it fails there
  * ⇒ `waitForResponse` transaction confirmed
  * We see test failing on a timeout, still not panicking through -> Why?
  * The test fails before reaching `Wait` failure -> removing verification in `NewTx` for the moment in  order to ensure we actually `panic`
  * Do we need `Wait` or can we just return a `Delay` effect? Seems like even though they are equivalent, they are actually 2 different concepts, we want the `outcome` to express the fact the state in unchanged, and unchangeable, while waiting

What's next?
  * there's a `panic` in ackTx
  * there's another one in `ackSn` -> need to check all transactions apply
  * There's no way we can currently express the paper's constraints for `AckSn` because messages are always ordered and all nodes are supposedly honest
  * in the paper we receive a list of hashes for transactions instead of transactions again -> optimisation for later

Back to `reqSn`:
  *  we can only right now write unit tests and not higher-level ones, because we don't have a way to construct a ahead-of-time snapshot. possible solutions:
    * write an adversarial node
    * increase concurrency level of event processing to produce out-of-order (or lagging code)
    * remove the limitation on network messages ordering so that we can simulate reordering of messages?
  * lifting the condition on snapshot number to a guard at the case level expressed as `require` in the paper
  * adding more unit tests with ill-constructed snapshots, distinguishing `Wait` results from return `Error`

Implementing leader check in `ReqSn`, got surprised by the behaviour of `REqSn` and `isLeader`:
  * having declarations far from their use in tests is annoying
  * snapshot leader is still hard-coded to one

Renaming `SnapshotAfter` to `SnapshotAfterEachTx`

Signing and verifying is the next interesting to do as this will lead us to replace the fake `Party` type with some actually interesting data for peers in the network, eg. pub/private keys, signing, multisigning, hashes...

## 2021-06-16

#### Hydra Engineering meeting

Status update on Multi-Signature work by @Inigo and how to proceed with "verification over a non prime order group"
- MuSig2 is non defined about non-prime curves
- Ristretto: encode non-prime group specially to "protect security?"
- Goal is still that the verifier does not need to know about this
- Where to go frome here?
  + Sandro, Peter and Matthias would be able to work through current findings, but need to find time for it
  + How urgent? Not needed right now.. but in the next weeks/months (quarter) would be good
- There is a rust implementation of Ristretto-Ed25519 used by Jormungandr?
  + https://github.com/input-output-hk/chain-libs/blob/efe489d1bafa34ab763a4bfdddb6057d0080033a/chain-vote/src/gang/ristretto255.rs
  + Uses ristretto for all cryptographic operations, maybe not fully transparent for verifier.
  + Inigo will have a look whether this is similar.
- In general we think this should be possible (without changing the verifier), but we noted that we would need to know if this plan does not work out rather earlier than later

We want to speak about the On-Chain-Verification (OCV) algorithms:
  - Q: OCV close is confusing, does "apply a transaction to snapshot" needs to be really done on-chain? it is theoretically possible, but practically too expensive in terms of space and time
  - Q: Leaving (hanging) transactions aside, would closing / contesting a head mean that the whole UTxO set need to be posted on chain?

  + Verifying signatures is possibly expensive, can't be offloaded to the ledger as "parts" of the tx
  + When closing a head, you do not need to provide the full tx on close -> Merkle trees allow to post only hashed information
    - yet? maybe avenue of improvement
  + For distributing outputs (fanout), splitting it in multiple txs ought to be used
  + MPT are pretty essential to implement the protocol
  + We would only provide proofs of transactions being applicable to a UTXO set
  + What happens if all participants lose the pre-images (not enough info on chain)?
    - The security requires that at least one participant behaves well
    - Losing memory of everything is not well-behaved
    - Blockchains are not databases!
  + Simulations showed that snapshotting is not affecting performance, so number of hanging transactions could be bounded
    - Snapshotting after every transaction would limit number of txs per snapshot naturally
    - Does not require much data being submitted or time expensive things (e.g. tx validation)
  + Whats the point of signing transactions in the first place?
    - Helps in performance because of concurrency
    - Especially when txs do not depend on each other
  + How expensive is signature validation in plutus?
    - Discussions around, not sure, rough guesses at first, but then:
    - 42 microseconds on Duncan's desktop
  + How would be find out whether something fits in space/time with plutus
    - Ballpark: micro or milliseconds is ok, more is not
    - In the plutus repository there is a benchmark/tests and we could compare it with that (also with marlowe scripts)
  + Re-assure: When broadcasting Acks we don't need Confs, right? Yes

#### AB Solo Programming

* Pushed some minor "Quality-of-life" changes to `master`:
  * Use a `TQueue` instead of `TMVar` as a channel to send responses to clients in test, _because_ the latter makes the communication synchronous which blocks the node if a client does not read sent responses
  * Add Node's id to logs _because_ logs in `BehaviorSpec` can come from different nodes
  * Remove one `panic` from `update`, return a `LogicError` and throw returned exception at the level of `eventHandler` _because_ otherwise we fail to properly capture the log and don't know what sequence of action lead to the error
* Implemented a `SimpleTx` transaction type that mimics UTxOs and pushed a PR

## 2021-06-15

#### AB Solo Programming

Going to modify HeadLogic to actually commit and collect UTxOs.
- Changed Commit and CommitTx to take UTxOs. To minimize change I tried to make `MockTx` a `Num` but this was really silly so I just bit the bullet and changed all occurences with a list of numbers to a `UTxO MockTx` which is jsut a `[MockTx]`
- Tests are now inconsistent because we return empty snapshots and do not take into account the committed UTxOs. I modified `BehaviorSpec` to reflect how close and finalise txs should look like and now they all fail of course, so I will need to fix the actual code.
- Now facing the  issue that UTxO tx is not a Monoid, which is the case only because UTxOs in Mary is not a monoid: https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1623748685431600 Looking at UTxO and TxIn definition, it seems defining a Monoid instance would be straightforward... I define an orphan one just for the sake of moving forward.
- We can now commit and collect properly UTxOs and all unit tests are passing, fixing ete test
- ETE test is failing after modification with a cryptic error: Seems like it fails to detect the `HeadIsOpen` message with correct values, now digging into traces
  - Found the issue: The `Commit` command requires a UTxO whihc in our case is a list of txs. This reveals the limits of using Read/Show instance for communicating with the client, as it makes the messages dependent on spaces and textual representation which is hard to parse https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457360210681480&cot=14
- submitted PR #20

Started work on a more thorough property test that will hopefully exercise more logic, using `SimpleTx`:
- Property test is hanging mysteriously, probably because the run keeps failing, trying to make sense of it by writing a single test with a single generated list of txs and initial UTxO
- The list was geneated in reverse order and reversed when applied, now generating in the correct order which implies modifying the shrinker. I changed the generator for sequences to take a UTxO but did not change the maximum index. This works fine when starting with `mempty` but of course not when starting with something...
- Implemented waiting for `HeadIsFinalised` message but I still get no Utxo, so most probably I am not waiting enough when injecting new transactions. Tried to add a wait for `SnapshotConfirmed` but was not conclusive either ⇒ Going to capture the traces of each node and dump them in case of errors, captured through the `IOSim` tracing capabilities.
- Capturing traces in IOSim, but now some other tests are failing, namely the ones about capturing logs which totally makes sense.
- Wrote a tracer for `IOSim` but I fail to see the logs using `traceM` which uses `Dynamic` based tracing. Well, the problem is "obvious": I am trying to get dynamic `HydraLog` logs but I only have `Node` logs...
- Still having failing tests when trying to apply several transactions, but I now have a failure:
  ```
         FailureException (HUnitFailure (Just (SrcLoc {srcLocPackage = "main", srcLocModule = "Hydra.BehaviorSpec", srcLocFile = "hydra-node/test/Hydra/BehaviorSpec.hs", srcLocStartLine = 229, srcLocStartCol = 31, srcLocEndLine = 229, srcLocEndCol = 110})) (ExpectedButGot Nothing "SnapshotConfirmed 7" "TxInvalid (SimpleTx {txId = 2, txInputs = fromList [5,6,9], txOutputs = fromList [10,11]})"))
  ```

  What happens is that I try to apply transactions to quickly when we get the `NewTx` command, whereas it should actually `Wait` for it to be applicable.
  I guess this points to the need of handling `Wait` outcome...
- Handling `Wait` is easy enough as we already have a `Delay` effect. The test now fails beacuse the `waitForResponse` checks the next response whereas we want to wait for some response.
- The test fails with a `HUnitFailure` being thrown which is annoying because normally I would expect the failure to be caught by the `runSimTrace` so I can react on it later on. The problem is that the `selectTraceEvents` function actually throws a `FailureException` when it encounters an exception in the event trace, which is annoying, so I need a custom selector.
- Wrote another function to actually retrieve the logs from the `EventLog` but it's choking on the amount of data and representing the logs. Trimming the number of transactions finally gives me the logs, which are somewhat huge:
  ```
         No Utxo computed, trace: [ProcessingEvent (ClientEvent (Init [1,2]))
  , ProcessingEffect (OnChainEffect (InitTx (fromList [ParticipationToken {totalTokens = 2, thisToken = 1},ParticipationToken {totalTokens = 2, thisToken = 2}])))
  , ProcessingEvent (OnChainEvent (InitTx (fromList [ParticipationToken {totalTokens = 2, thisToken = 1},ParticipationToken {totalTokens = 2, thisToken = 2}])))
  , ProcessedEffect (OnChainEffect (InitTx (fromList [ParticipationToken {totalTokens = 2, thisToken = 1},ParticipationToken {totalTokens = 2, thisToken = 2}])))
  , ProcessedEvent (ClientEvent (Init [1,2]))
  ....
  , ProcessingEvent (NetworkEvent (ReqTx (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))
  , ProcessingEffect (NetworkEffect (AckTx 1 (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))
  , ProcessedEffect (NetworkEffect (AckTx 1 (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))
  , ProcessedEvent (NetworkEvent (ReqTx (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))
  , ProcessingEvent (NetworkEvent (AckTx 1 (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))
  , ProcessedEvent (NetworkEvent (AckTx 1 (SimpleTx {txId = 2, txInputs = fromList [3,6,7,8,11,12], txOutputs = fromList [13,14,15,16,17,18]})))]
  ```
- While running a longer test to apply transactions, I got the following error:
  ```
   FatalError {fatalErrorMessage = "UNHANDLED EVENT: on 1 of event NetworkEvent (AckSn (Snapshot {number = 1, utxo = fromList [1,3,4,5,6,7,8,9], confirmed = [SimpleTx {txId = 1, txInputs = fromList [2], txOutputs = fromList [3,4,5,6,7,8,9]}]})) in state ClosedState (fromList [1,3,4,5,6,7,8,9])"}
   ```

   Which is quite unexpected, indeed.

## 2021-06-14

#### Ensemble Session

Reviewing what needs to be done on `HeadLogic`
- InitTx parameters should probably be PubKeyHash, participation tokens are not really used in the protocol itself, they are part of the OCV
- Is the result of observing init tx different than posting it -> not at this stage
- commits are not ok -> we should replace that with UTxOs
  - collectCom is faked -> empty UTxO and does not care with committed values -> should be a parameter of CollectComTx that's observed
- do the chainclient knows about tx? -> it needs to in order to create/consumes UTxOs at least in the `collectCom` `fanout` transactions

discussion about how to use the mainchain as an event sourced DB?
- Is the chain the ultimate source of truth? Is our property (that all chain events should be valid in all states) about chain events true?
  - committx are not only layer 2, they are observable on chain and not only in the head
  - the committx event does not change the state, but for the last Commit which triggers the `CollectComTx`
  - a node could bootstrap its state from the chain by observing the events there

- Pb: How to fit a list of tx inside a tx?
  - you might not care because you are not going to post a tx which contains those, because nodes contain some state that allow them to check
  - we really want to check that with the research team: How does the closetx/contest really should work on-chain?
  - if the closetx is not posting the full data, there is no way observing it from the chain one can reconstruct it
- What would we be seeing on the chain? it should be ok to post only proofs
  - **verify the OCV code for Head**

- what's the safety guarantees after all?

Problems w/ current head protocol implementation:
  - size of txs, putting list of txs and snapshots as part of Close and Context will probably overcome the limits of Tx size in cardano
  - OCV requires validation transactions and this seems very hard to do in the blockchain, or at least computationally intensive
  - size of UTxOs in the FanOut tranasction might be very large

A lot of complexity comes from the fact txs can be confirmed outside of snapshots and we need to account for those supernumerary txs on top of snapshots, what if we only cared about snapshots?


#### SN Solo

- Continue work on getting a `hydra-pab` running
  + The fact that all our `Contract`s are parameterized by `HeadParameters` is a bit annoying, going to hardcode it like in the `ContractTest` for now
  + Using it in a PAB seems to require `ToSchema` instances, `TxOut` has no such instances -> orphan instances
  + Compiles now and available endpoints can be queried using HTTP: `curl localhost:8080/api/new/contract/definitions | jq '.[].csrSchemas[].endpointDescription.getEndpointDescription'`
  + Added code which activates all (currently 2) wallets and writes `Wxxx.cid` files similar as Lars has done it in the plutus pioneers examples
  + The de-/serialization seems to silently fail
    - e.g. `init` endpoint does have a `()` param
    - `curl -X POST http://localhost:8080/api/new/contract/instance/$(cat W1.cid)/endpoint/init -H 'content-type: application/json' --data '{}'` does not work, but returns `200 OK` and `[]` as body
    - `curl -X POST http://localhost:8080/api/new/contract/instance/$(cat W1.cid)/endpoint/init -H 'content-type: application/json' --data '[]'` does work and simulate submitting the init tx
    - Also, after failing like above, the next invocation will block!?
    - Multiple correct invocations of `init` do work
- Messed around with getting ouroboros-network and the ledger things work again (..because of bumped dependencies..because of plutus)
- Created a first `ExternalPAB` which just uses `req` to invoke the "init" endpoint

## 2021-06-13

#### SN Solo

Read the artcile about [Life and death of plasma](https://medium.com/dragonfly-research/the-life-and-death-of-plasma-b72c6a59c5ad)
- gives a good overview of Ethereum scalability solutions
- starts explaining former Plasma ideas and more recent zk- and optimistic rollups
- more details about [rollups](https://ethereum.org/en/developers/docs/scaling/layer-2-rollups/#rollups)
- the zero-knowledge (zk) stuff is still a bit strange, but is maybe just more fancy crypto in place to do the same as Hydra's multi-signatures incl. plutus validation?
- optimistic rollups remind me of collateralization / punishment mechanisms as they are discussed for the something like the Hydra tail

Looking into how to interact with / embed the PAB as `ChainClient`:
- Starting with "using" the PAB the normal way, i.e. launch it + the playground from the plutus repository?
  + This [PAB Architecture](https://github.com/input-output-hk/plutus/blob/master/plutus-pab/ARCHITECTURE.adoc)
    document mentions that "Additional configurations can be created in Haskell
    using the plutus-pab library."
- The [plutus-starter repository](https://github.com/input-output-hk/plutus-starter) seems to be a good starting point to running the PAB
  + Using vscode with it's devcontainer support (for now)
  + `pab/Main.hs` seems to a stand-alone PAB with the `GameContract` "pre-loaded"
  + contract instances can be "activated" and endpoints can be invoked using HTTP, while websockets are available for observing state changes
  + The stand-alone PAB runs a simulation by `Simulator.runSimulationWith` with `mkSimulatorHandlers`, which essentially does simulate multiple wallets / contract instances like the `EmulatorTrace`
  + Using this we should be able to define a chain client, which talks to such a stand-alone (simulated) PAB instance
- Is there also a way to run `PABAction` in a non-simulated way against a mocked wallet / cardano-node?
  + Besides the Simulator, there is only `PAB.App.runApp` which calls `runPAB`, this time with `appEffectHandlers`
  + This seems to be the "proper" handle for interfacing with a wallet and cardano-node, notably:
    - Starts `Client.runTxSender`, `Client.runChainSync'` and `BlockchainEnv.startNodeClient`, seemingly connecting to a cardano-node given a `MockServerConfig`
    - Keeps contract state optionally in an `SqliteBackend`
    - Calls a "contract exe" using `handleContractEffectContractExe` -> this is not what we want, right?
    - Interacts with a real wallet using `handleWalletClient`
  + The `App.Cli` seems to be used for various things (refer to `ConfigCommand` type)
  + This definitely hints towards the possibility of using PAB as-a-library for realizing a chain client interface, but seems to be quite involved now and not ready yet.
- Set off to draft a `Hydra.Chain.ExternalPAB` which uses HTTP requests to talk to a PAB running our contract offchain code
  + The scenario is very similar to lectures 6 and 10 of the [plutus pioneer program](https://github.com/input-output-hk/plutus-pioneer-program)
  + Created a `hydra-pab` executable in `hydra-plutus` repository
  + Required to change many `source-repository-package` and `index-state` ... this was a PITA

## 2021-06-11

#### Ensemble session

- Change fanout logic to use the `FanoutTx` instead of the `ClosedState`
- Discussion that `FanoutTx` should be always able to be handled
- Define a more general property that `OnChainTx` can be handled in all states
  + Uncovered another short cut we took at the `CloseTx`
  + Note to ourselves: We should revisit the "contestation phase"...
  + What would we do when we see a `CommitTx` when we are not in `CollectingState`?

#### AB Solo Programming

* Fiddling w/ CI:
  Looking at way to run github actions locally, using https://github.com/nektos/act

  Seems like https://github.com/cachix/install-nix-action does not work properly because it is running in a docker image and requires systemd to provide multi-user nix access. Adding `install_options: '--no-daemon'` does not help, the option gets superseded by other options from the installer.
  Following suggestions from the README, trying to use a different ubuntu image but that's a desparate move anyhow, because a docker image will probably never provide systemd -> 💣
* Fixing cache problem in GitHub actions: https://github.com/input-output-hk/hydra-poc/runs/2795848475?check_suite_focus=true#step:6:1377 shows that we are rebuilding all dependencies, all the time. however, when I run locally a build within `nix-shell` those packages are properly cached in `~/.cabal/store so they should be cached in the CI build too

  Seems like the cache is actually not created: https://github.com/input-output-hk/hydra-poc/runs/2795848475?check_suite_focus=true#step:10:2
  The cache key is computed thus:
  ```
         key: ${{ runner.os }}-${{ hashFiles('cabal.project.freeze') }}
  ```
  but the `cabal.project.freeze` file was removed in a previous commit. Adding it back should give us back better caching behavior.

  _However_: cabal.project.freeze is generated _with flags_ which then conflicts with potential `cabal.project.local` flags, and it's not really needed as long as the `index-state` is pinned down -> use `cabal.project` as the key to the caching index
* Red Bin:

  Setup a [Red bin](https://medium.com/meilleursagents-engineering/continuous-improvement-practices-part-1-red-bin-9ba0cb5eea83) for defects in the software development process: https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457360036232067&cot=14, and added it as part of [coding Standards](Coding-Standards)

* Looking at how to improve tests results report in the CI:

  - There is a [junit-report-action](https://github.com/marketplace/actions/junit-report-action) which provides checks fro PR reporting
  - another one is [test-reporter](https://github.com/marketplace/actions/test-reporter)
  - and yet another [publish-unit-test-results](https://github.com/marketplace/actions/publish-unit-test-results)

  This means we need to publish the tests execution result in JUnit XML format:
  - [hspec-junit-formatter](https://github.com/freckle/hspec-junit-formatter#readme) provides a way to do that but it requires some configuration in the Main file which kind of breaks hspec-discover mechanism in a way? I think it's possible to use hspec-discover with a non empty file though...

* Wrapping up work on publishing Haddock documentation in CI.

  Instead of having multiple steps with inline bash stuff in the CI job, I would rather have a `build-ci.sh` script that's invoked from the step and contains everything

  We now have a website published at URL https://input-output-hk.github.io/hydra-poc 🍾

## 2021-06-10

#### Pairing session

- Some discussions about UTxO vs Ledger state in the context of the Head. The entire paper
  really only considers UTxO and only makes it possible to snapshot and fanout UTxOs. This means
  that other typical information in the ledger state (e.g. stake keys, pools, protocol params) are
  not representable inside the head; Should the head refuse to validate transactions which carry such
  additional information / certificates?

- Discussion about closing / fanout and inception problem. Asking ledger team
  about possibilities of how to validate such transactions without actually
  providing the transactions. We need some clarity on this and will bring this
  up in the next Hydra engineering meeting.

Ensembling on snapshotting code:
* We need a snapshot number and can assume strategy is always `SnapshotAfter 1`, ie. we don't yet handle the number of txs to snapshot
* We can handle leadership by having a single node with a `SnapshotAfter` strategy
* Failing test is easy: invert the UTxo set and list of Txs in the Closing message
* We should use tags instead of `Text` for CBOR serialisation

*Meta*: Can we really TDDrive development of a protocol such as the
Hydra Head? Working on the snapshot part makes it clear that there are
a lot of details to get right, and a small step inside-out TDD
approach might not fit so well: We lose the "big picture" of the
protocol

Representation of UTXO in Mock TX is a bit cumbersome because it's the same as a list of TXs
  * TODO: Use a `newtype` wrapper to disambiguate?

#### AB Solo Programming

Improving network heartbeat
[PR])https://github.com/input-output-hk/hydra-poc/pull/15)  following
code review.

Reviewing test refactoring [PR](https://github.com/input-output-hk/hydra-poc/pull/14) together
  * need to introduce io-sim-classes lifted versions for various hspec combinators
  * first step towards a `Test.Prelude`
  * still not strict shutdown, there are dangling threads which are not properlu closed/bracketed
  * we could have a more polymorphic describe/it combinators to allow running in somehitng else than IO
  * for tracing, we could create a tracer that piggybacks on dynamic tracing in IOSim


Reviewing network heartbeat [PR](https://github.com/input-output-hk/hydra-poc/pull/13) together:
  * Current heartbeat is not very useful, a more useful one would be a
    heartbeat that only sends a ping if last message was sent more
    than `ping_interval` before
  * [X] rename `HydraNetwork` -> `Network`

#### 14:38

At least 2 shortcomings in current snapshotting:
* Leader never changes and is hardcoded to 1
* Actually tally Acks before confirming the snapshot
* Have a better representation for MockTx
* Replace single tx `applyTransaction` with applying a list of txs

Implementing `BroadcastToSelf` network transformer that will ensure all sent messages are also sent back to the node

Interestingly, when I wire in `withBroadcastToSelf` into `Main` at the outer layer, the test for prometheus events in ETE test fails with one less event: This is so because we now only send back network events that are actually sent by the logic, and so we are missing the `Ping 1` which the node sends initially for heartbeat.

Inverting the order of `withHeartbeat` and `withBroadcastToSelf` fixes the issue and we get back the same number of events than before

Created [PR](https://github.com/input-output-hk/hydra-poc/pull/16)  for `BroadcastToSelf`

Want to publish haddock to github pages

Generating documentation for all our packages amounts to
```
$ cabal haddock -fdefer-plugin-errors all
```

@mpj put together some nix hack to combine the haddocks for a bunch of modules: https://github.com/input-output-hk/plutus/pull/484

The problem is that all docs are generated individually into packages' build directory which makes it somewhat painful to publish. I could hack something with hardcoded links to a root index.html for each project in a single page?

There is an updated nix expression at https://github.com/input-output-hk/plutus/blob/master/nix/lib/haddock-combine.nix

## 2021-06-09

#### Pairing session

- Review PR #13 and made a lot improvements to wordings. Some
  follow-up actions we might want to undertake to better align code
  and architecture description:
  * Rename `ClientRequest` and `ClientResponse` to `Input` and `Output` respectively
  * Add some juicy bits from [Nygard's article](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) to ADR 0001
  * Rename `OnChain` -> `ChainClient` and check consistency for this component
  * Check links in Github docs/ directory, could be done in an
    [action](https://geoffhudik.com/tech/2020/10/05/automate-checking-markdown-links-with-github-actions/)
  * publish haddock as github pages
  * publish `docs/` content alongside Haddock documentation
- Left
  [ADR0007](https://github.com/input-output-hk/hydra-poc/blob/master/docs/adr/0007-with-pattern-component-interfaces.md)
  as `Proposed` pending some concrete example with the network layer

#### AB Solo Programming

- Kept working and mostly done with working on [Network Heartbeat](https://github.com/input-output-hk/hydra-poc/tree/abailly-iohk/network-heartbeat)
  as a kind of show case for ADR0007, PR should follow soon
- In the spirit of [Living Documentation]() I have also started
  exploring the using [GHC
  Annotations](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/extending_ghc.html)
  to identify architecturally significant TLDs. Currently only scaffolding things and annotating elements with `Component` to
  identify the things which are components in our architecture.

I managed to have a [working
plugin](https://github.com/input-output-hk/hydra-poc/tree/abailly-iohk/annotations-for-architecture)
that list all annotated elements
along with their annotation into a file. The idea would be to generate
a markdown-formatted file containing entries for each annotated
element, possibly with comments and linking to the source code. This
file would be generated during build and published to the
documentation's site thus ensuring up-to-date and accurate information
about each architecturally significant element in the source code.

Some more references on this :
* There is even a
  [study](https://easychair.org/publications/download/pcP5) on the
  impact of architectural annotations on software archiecture
  comprehension and understanding.
* [Structurizr](https://structurizr.com/)
  leverages annotations for documenting C4 architecture
* [Nick
  Tune](https://medium.com/nick-tune-tech-strategy-blog/self-documenting-architecture-80c8c2429cb8)
  discusses the issues with living documentation and self-documenting architecture

#### Little Inception Problem

When closing a head, a head member must provide:

- A set of transactions not yet in a previous snapshot
- A set of transaction signatures
- A snapshot number
- A snapshot signature

The on-chain code must then check that:

- All the signatures for transactions are valid
- The signature of the snapshot is valid
- All transactions can be applied to the current snapshot's UTxO

The Ledger has a mechanism for verifying additional signatures of the
transaction body, but not for verifying signatures of any arbitrary piece
of metadata in the transaction. Which pushes the signature verification
onto the contract itself which is likely not realistic given (a) the
complexity of such primitive and (b) the execution budget necessary to
verify not one, but many signatures.

Besides, each transaction must figure in the close transaction, with their signature.
Running some _rapid_ calculation and considering a typical 250 bytes transaction on the
mainchain, it would mean that around 60 transactions can fit in a close,
not even considering the snapshot itself and other constituents such as, the contract.

Likely, transaction inside the head shall be more limited in size than mainnets,
transactions, or, we must find a way to produce commits or snapshots which does
not involve passing full transactions (ideally, passing only the resulting UTxO
and providing a signature for each UTxO consumption could save a lot of space).

#### Refactoring BehaviorSpec

We managed to make the BehaviorSpec use `io-sim` and I continued a bit on refactoring, notably the startHydraNode is now a withHydraNode. https://github.com/input-output-hk/hydra-poc/pull/14

Multiple things though:
- I could not get rid of HydraProcess completely, as the test still needs a way to capture ClientResponse and waitForResponse, so I renamed it to TestHydraNode at least
- The `capturedLog` could be delegated to `IOSim` / `Trace` instead of the custom handle / `withHydraNode`
- This `withHydraNode` looks a hell like the more general [with-pattern](https://github.com/input-output-hk/hydra-poc/blob/master/docs/adr/0007-with-pattern-component-interfaces.md) and we probably should refactor the `hydra-node/exe/Main.hs` to use such a `withHydraNode` as well (with the API server attached), while the test requires the simple `sendResponse = atomically . putTMVar response` *decoration*

## 2021-06-08

Discussed ADRs and the [Architecture PR](https://github.com/input-output-hk/hydra-poc/pull/13)
- Add a README.md into `docs/adrs` could help navigate it and serve as an index of important (non-superseeded) ADRs
- Move component description to Haddocks of modules as they are very detailed and source code centric
- The component diagram could serve as an overview and serve as an index of important modules linking to the `.hs` file or ideally the rendered module documentation (later)
- This way we have a minimal overhead and as-close-to-code architecture documentation
- We might not keep the Haddocks (when we also throw away code), but the ADRs definitely qualify as a deliverable and will serve us well for developing the "real" product

Paired on making the ETE tests green
- Initialize the `parties` in `HeadParameters` from `InitTx` instead of the `Init` client request
- Re-use `Set ParticipationToken` for this, although we might not be able to do this anymore in a later, more realistic setting

Fixed the `NetworkSpec` property tests as they were failing with `ArithUnderflow`, by ensuring we generate `Positive Int`

Worked on refactoring the `UTxO` and `LedgerState` type families into a single `class Tx`
- This class also collects all `Eq` and `Show` constraints as super classes
- Makes the standalone `deriving instance` a bit simpler as they only require a `Tx tx` constraint
- Possible next step: Get rid of the `tx` type variable using existential types, eg. `data HydraMessage = forall tx. Tx tx => ReqTx tx`

Started work on driving protocol logic to snapshotting
- We changed `HeadIsClosed` to report on snapshotted `UTxO`, a `SnapshotNumber` and a list of confirmed (hanging) transactions
- We introduced `data SnapshotStrategy = NoSnapshots | SnapshotAfter Natural`
- Updated `BehaviorSpec` to have this new format for `HeadIsClosed` and a `SnapshotStrategy`, but no actual assertion of the txs being in the snapshotted `UTxO` set or a non-zero snapshot number
- Interesting question: What happens if nodes have different snapshot strategies?

## 2021-06-07

#### Ensemble programming

- Continued in fleshing out the actual protocol by extending the `EndToEndSpec`, following  the [user journey](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457359362827304&cot=14)
- Added a `NewTx` client request and assert that the submitted `tx` (only an integer in `MockTx`) is in the closed and finalized `UTxO` set (only a list of txs for `MockTx`)
- We could make that test green by simply taking the first `AckTx` and treat it as enough to update the `confirmedLedger` + `nub` when applying transactions to the mock ledger
- This is obviously faking the real logic, so we wrote a `HeadLogicSpec` unit test, which asserts that only after seeign an `AckTx` from each `party`, the tx is added to the `HeadState` as confirmed transaction
- We keep a `Map tx (Set Party)` as a data structure for all seen `signatures` and made this test pass
  + This hinted that we likely want to have a `TxId tx` type family and forced us to add some more `Eq tx` and `Show tx` constraints
  + We all think that refactoring all the type families into a type class is long overdue!
- When trying the full end-to-end test again, we realize that our `Hydra.Network.Ouroboros` is not broadcasting messages to itself, but the logic relies on this fact
  + We add this semantics and a `pending` test, which should assert this properly

Today's TDD pattern was interesting and we should reflect on how to improve it:
* We started with a (failing) ETE test that injects a new transaction and expect it to be seen confirmed eventually at all nodes
* We made the test pass naively by confirming it on the first `AckTx` message received
* We then wrote a unit test at the level of the `HeadLogic`'s `update` function to assert a more stringent condition, namely that a node confirms a transaction iff. it has received `AckTx` from _all the parties_ in the Head, including itself
* To make this unit test pass we had to modify the state of the Head by:
  * adding the list of parties in the `HeadParameters`, which lead to a discussion on whether or not this was the right thing to do as the `HeadParameters` being part of `HeadState` implies the head's logic can change them which does not make sense for the list of parties
  * adding a map from transactions (ideally TxIDs) to a Set of signatures in the `SimpleHeadState`, which is the `transactionObjects` part of the state in the paper
  * Then we tally the "signatures" from the `AckTx` we receive, until we get all of them and then we confirm the tx
* The EndToEnd test was still failing though. Analysing the trace we noticed that nodes were not receiving their own `ReqTx` and `AckTx` messages which means the tx could never be confirmed
  * => This is an _assumption_ we made but never concretised through a test
  * This should be a property of the network layer and tested there
* Fixing that (without a test) was easy enough but the EndToEnd test still fails
* Going through the logs again, everything seemed fine, all messages were there but we simply did not see the expected `TxConfirmed` message
  * Increasing timeouts did not help
  * Only node 1 ever confirmed a transaction
  * the issue was that the list of known parties is only initialised as a consequence of the `Init` command, which contains this list, so the other nodes never receive it
* On the plus side:
  * Our high-level EndToEnd test caught _two_ errors
  * The traces are relatively straighforward to analyse and provide accurate information about a node's behaviour (not so much for the network traces which are somewhat too noisy)
* On the minus side:
  * Troubleshooting protocol errors from the traces is hard
  * Our HeadLogic unit test somehow relied on the assumption the network would relay the node's own messages, an assumption which is true in the mock network in `BehaviorSpec` but not tested and hence false in concrete `Ouroboros` and `ZeroMQ` implementations.

#### Solo Work  (AB)

* More work on [Technical Architecture](technical-architecture) document, adding sections on networking and on-chain messaging
* Started extraction of _principles_ section into [Architecture Decision Records](https://adr.github.io/), which are currently available in a [branch](https://github.com/input-output-hk/hydra-poc/tree/abailly-iohk/introduce-adrs/docs/adr)
* Also started work on generifying the `HydraNetwork` layer in order to be able to implement network related features without relying on specific technological implementation. This is also in a [branch](https://github.com/input-output-hk/hydra-poc/tree/abailly-iohk/network-heartbeat)

## 2021-06-04

We discussed again what we learned from the engineering meeting:
- We don't need the buffer, a simple outbound queue suffices
- Mixing of business logic and network part we feel uneasy, although we get the point of the benefits
- The tx submission protocol is still different
  + The 2-state part of it at least
  + The size of our messages are not always big
- Separation of "events to handle" and "buffer"
- We got the point of robustness and are sold to it
  + Resilience in presence of (network) crashes and less often need to close the head
- Main difference to tx submission:
  + We maybe not have a problem with ordering
  + As long as we relay all messages in order
  + And do not drop some messages in the application
- Snapshots provide the same natural pruning
- Do we need Relaying?
  + It complicates things, but eventually is required
  + So we leave it out for now and refined the drawing for a fully connected network without relaying

#### Weekly digest

What did the team achieve this week?
- Discussed the pull-based approach to networking using ouroboros-network, internally and in the Hydra engineering meeting
- Took our preliminary user journey, extended our end-to-end tests based on this and drove implementation of the "closing" of a Head using that
- Build Hydra-the-project using Hydra-the-CI, primarily to cache derivations used for our nix-shell
- Provide first metrics from the hydra-node using prometheus
- Provided feedback about data and tail simulation results to researchers, adapted the simulations with updates to the protocol and ran more simulations

What are the main goals to achieve next week?
- Welcome Ahmad as Product manager to the team and onboard him
- Fill in the gaps in our Head logic and implement the coordinated Head protocol in a test-driven way
- Finalize tail simulations for the paper

## 2021-06-03

#### Pair Programming

Worked on completing the [user journey](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457359362827304&cot=14) as an End-to-End test:
- Add closing logic of the head
- Add a `UTxO` type family in Ledge. This propagates constraints everywhere, we really need a proper typeclass as an interface to ledger and transaction related types and functions, while keeping a _handle_ for validation and confirmation of transactions
- We need to post fanout transaction after some contestation period, which requires a way to `Delay` this effect
  - Trying to model this as a special case of `postTx` highlights the fact this is putting too much responsibility on the `OnChainClient` interface
  - Option 1 would be to handle the delay in the event loop: provide a `Delay` effect which enqueues an event, and do not process the event before it times out
  - Option 2 is to `Delay` an effect and spawn an `async` to do the effect later
  - In the particular case at hand, we just handle a single effect which is posting a FanoutTx
- Got a passing test with hardcoded contestation period and delay effect (option 2)
- Trying the other option (delay event) and keeping it as it seems "better":
  - applying an effect unconditionally after some time is probably wrong in general
  - when delaying an event, we make this delayed action dependent on the state _at the time_ of its handling and not at the time of its initiation which makes more sense: Some planned for effects might have become irrelevant because of concurrent changes
  - We also move `Wait` out of `Effect` and into `Outcome` although it's not used yet

#### Solo Programming

- Implement `--version` flag for `hydra-node`, see [PR](https://github.com/input-output-hk/hydra-poc/pull/11)
  - this reuses what is done in the [cardano-wallet](https://github.com/input-output-hk/cardano-wallet/blob/master/lib/core/src/Cardano/Wallet/Version.hs) with a minor tweak to use the SHA1 as a _label_ in the sense of [semver](https://semver.org/). The version number is extracted from `hydra-node.cabal` file via `Paths_hydra_node` module and the git SHA1 is injected using TH from command `git rev-parse HEAD`
  - We could also use `git describe HEAD` as a way to get both tag and commit info from git but then this information would be redundant with what cabal provides
  - When running this command in `ouroboros-network` for example, I get the following result:
    ```
    $ git describe --tags HEAD
    node/1.18.0-1169-gba062897f
    ```
    This is so because a git repo can contain several packages, each with an executable or library at a different version so version tags alone might not give enough information and one needs to namespace tags.

- Working on [Technical Architecture Document](./Technical-Architecture)

## 2021-06-02

#### Pull-based networking

The following diagram was drawn to provide some more concrete grounds for the _Engineering meeting_ (see below for minutes).

![](Pull-based-Hydra-Network-Messaging.jpg)

#### Engineering Meeting

Agenda
- We showcase our current understanding of how Hydra head messaging could be done using a pull-based ouroboros-network layer (after we had a quick look on the cardano-node tx submission in-/outbound parts)
- Discussion on things we misunderstood or have not considered, as well as where to look in the cardano codebase for stealing code

Minutes
- Intro & Arnaud walks through the pull-based message flow image
- Did we understand it properly? Duncan starts to highlight differences to the cardano-node
    + Why a ring-buffer?
    + Tx validation does side-step deduplication, invalid txs can just be dropped
    + Keep positive information instead of negative, i.e. keep track of expectations / whitelist instead of a blacklist9
    + Use application knowledge to now what to keep -> is this possible?
    + Maybe we can decide in the "application" level better "how long to keep" some messages
- 2-step protocol is to flood the network only with ids, not the actual transactions
    + We might have big messages as well
    + Adds latency, but not too much (because of pipelining)
- Mempool holds transactions and is flushed when there is a new block
    + Implicitly because txs become invalid when they are incorporated in the ledger state
    + Provides a natural point when to collect garbage by clearing the mempool
    + Mempool code is using finger trees
    + Mempool provides back-pressure because it has a bounded size
    + similar idea as depicted ring buffer
- What is our positive tracking state? It is expecting AckTx upon seeing a ReqTx?
    + Discuss "Events to handle"
    + How long would the protocol wait for a ReqTx after seeing an AckTx -> application level decision
    + Can we get stuck to this?
    + How would relaying work? A relay node would not pick the ReqTx and keep it in a buffer, but still relay it
    + Seeing a snapshot confirmed would flush the buffer in a relay as well
- Caveat in ouroboros-network right now:
    + Possibility of multiple equal messages received at the same time
    + Sharing some state between servers (inbound) could work around that
- We could use simulations to also simulate multiple hop broadcast
- What is bandwidth saturation property?
    + Aligning the window of in-flight transaction + pipelining to saturate
- Why? What is the benefit of this kind of network architecture?
    + very robust and very flexible
    + everything is bounded
    + deals with back-pressure cleanly
    + deals with coming and going of (relaying) nodes
    + it's efficient (maybe only using 2-step broadcast)

## 2021-06-01

#### Pair Programming

Our connection check for ZMQ-based networking was naive and the test is failing in CI. We need a proper protocol-level test that's based on actual messages sent and received between the nodes, but this is more involved as it requires some modifications to the logic itself: NetworkEffect should not be handled until the network is actually connected so there is a handshake phase before that.

Goal for pair session:
- move network check from HydraNode to the Network layer
- note that the `NetworkMutableState` layer in Ouroboros network contains already information about the peers so we could use that, but this mean we need some monitoring thread to check changes in this state and send some notification

Discussing pull-based protocol:
- ask each peer what is "new"? => we need a global counter on messages, but how do you get one?
- Request for new messages
- -> How to provide new messages -> snapshot based synchronization point? => there is an intertwining of network and application layer
- locally incrementing counter -> vector of numbers?
- we would like to avoid having having a link between network layer which exchange messages and application layer which takes care of confirmation/snapshotting
- msgids are unique => "give me all msgids you have" then merge with what you have
- having multiple heads over a single network? -> we need prefix-based namespacing

Potential solution inspired by `Ouroboros.Network.TxSubmission.Outbound`/`Inbound` protocols:
- each message has a unique id (hash of message?)
- node maintains one outbound messages buffer (ring buffer?) which is fed by `NetworkEffect`
  - => guarantees proper ordering of messages from the Head's logic
  - server maintains an index for each peer about messages the peer has requested (similar to _acknowledged_ txs)
  - this index is advanced when peer requests "new" messages => we just send X messages from its index and advance it
  - buffer can be flushed (write index advanced) to index Y when all peers are passed Y
- node has one inbound messages buffer
  - it maintains an index of seen messages for each peer it knows
  - it periodically polls the peers for new messages and retrieves those not seen, advancing its index
  - messages received are sent to an inbound buffer
-  head pull from inbound buffer and tries to apply message to its state
   - if OK => message is put in the outbound queue, eg. it's a `NetworkEffect`
   - if `Wait` => message is put back in inbound buffer to be reprocessed later
- Problem: how do we prevent messages from looping?
  - with unique message ids => only put in inbound buffer message with unknown ids => we need to keep an index of all seen message ids so far
  - we could also _link_ messages from a single peer in the same way a git commit is linked to its predecessor => we only have to keep "branches" per peer and prune branches as soon as we have received messages with IDs => instead of an index of all messages, we have an ordered index by peer

See also [Miro board](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457359563694801&cot=14)

#### Hydra CI integration

- We got our `hydra-poc` repository enabled as a jobset on the `Cardano` project: https://hydra.iohk.io/jobset/Cardano/hydra-poc#tabs-configuration
- Goal: Have our shell derivation be built by Hydra (CI) so we can use the cached outputs from `hyrda.iohk.io`
- Try to get the canonical simple `pkgs.hello` built using `<nixpkgs>` fails, also pinning the nixpkgs using `builtins.fetchTarball` seems not to work
- Seems like only `master` is built (although there is some mention of "githubpulls" [here](https://github.com/input-output-hk/ci-ops/blob/01fea23e823308fd43a204af414ba8a9136dd9de/jobsets/spec.json#L34))
- Pinning using `bultings.fetchTarball` resulted in
```
"access to URI 'https://github.com/nixos/nixpkgs/archive/1232484e2bbd1c84f968010ea5043a73111f7549.tar.gz' is forbidden in restricted mode"
```
- Adding a `sha256` to the `fetchTarball` does not seem to help either
- Using `nix-build -I release.nix ./release.nix -A hello --restrict-eval` the same error can be reproduced locally
- This begs the question now, how upstream sources are fetched? niv?
- Setting off to re-creating the sources.nix/.json structure of similar projects using `niv`
- Seems like fetching `iohk-nix` and using that `nixpkgs` did the trick and `pkgs.hello` could be built now!
- Verifying by changing the `hello` job (no rebuild if evaluation resulted in same derivation)
- Adding a job to build the shell derivation of `shell.nix`; this will definitely fail because `mkShell` prevents build, but doing it to check whether fetching dependencies is allowed this time within restricted eval -> nice, got the expected error
```
nobuildPhase

This derivation is not meant to be built, aborting

builder for '/nix/store/7a2xd6y966i24jyir6722fp5dga44m0q-hydra-node-env.drv' failed with exit code 1
```
- Quick hack to have it building on hyrda is to replace `mkShell` with `stdenv.mkDerivation`
  + This might not be a perfect drop-in replacement because `mkShell` merges buildInputs, nativeBuildInputs, ...
  + This makes it pass, but the closure is 0.0MB .. so likely not going to work for caching build tools

- Instead, I continue with replacing `mkShell` with `haskell.nix`'s `shellFor` as the latter seems not to prevent building
  + Requires us to use `haskell-nix.project` which makes the whole thing built by nix (well, why not)
  + This in turn requires `--sha256` comments in the `cabal.project`
  + Those sha256sums can be determined like this `nix-prefetch-git https://github.com/shmish111/purescript-bridge.git 6a92d7853ea514be8b70bab5e72077bf5a510596`
  + (Do we really need all those purescript dependencies?)
  + Moved things around so there is now a `default.nix` which holds our packages and for example the `hydra-node` exe can be built using: `nix-build -A hydra-node.components.exes.hydra-node`
- Created this `release.nix` now and have the CI build it, ideally a local build of the shell would download stuff from `hydra.iohk.io`:
```
{ ... }:
let
  hsPkgs = import ./default.nix { };
in
{
  # Build shell derivation to cache it
  shell = import ./shell.nix { };

  # Build executables only (for now)
  hydra-node = hsPkgs.hydra-node.components.exes.hydra-node;
  mock-chain = hsPkgs.hydra-node.components.exes.mock-chain;
}
```


# May 2021

## 2021-05-31

#### AB Solo Programming

- Reading https://blog.statechannels.org/virtual-channels/
  They provide a demo for paid torrenting: https://blog.statechannels.org/introducing-web3torrent/ which enables seeders to get paid for maintaining torrents and leechers to make micropayments for each downloaded block.
- Reading more about prometheus metrics, because that's what we need to expose at the end as Prometheus is the defacto standard in software monitoring
  The EKG adapter needs some kind of wrapping of EKG store in Prometheus' `ResourceT`: https://hackage.haskell.org/package/ekg-prometheus-adapter

#### Mob Session

- Reviewing PR on monitoring -> The burden of updating metrics should lay on the consumer, the producer of a trace should not be aware about it
- Working on brodcasting for Ouroboros network implementation:
  - As we are not relaying messages in any way, we need a way to duplicate messages for each client connection when sending
    We don't have `TChan` in MonadSTM or io-sim-classes, but they are handy as they provide broadcasting and duplicating messages capabilities. Asking for more information from the network team: It was simply never needed, so we could provide a PR!
    However, this is not the way ouroboros is meant to work, as it's really a duplex network where any part can initiate a connection.
- Struggle to get the configuration right when all nodes are connecting to each other nodes: In the ouroboros `Worker` code, the `Snocket` is bound to the local address, passing 0 as port binds it to a random system-assigned address which is what we want for a client. So we need to distinguish the client and the server's addresses when initialising the network stack
- Replacing 0MQ with Ouroboros network in the main and ETE tests. Establishing connection is slower so we need a mechanism to know whether or not the node is connected to its network.
  - We push  an event in the internal queue when the `NetworkConnected` and send a `NodeConnectedToNetwork` response effect
- This is currently done in the `runHydraNode` function but it really should happen only in the network layer and be just like any other event.

## 2021-05-27

#### Mob Session

- Reviewing [PR](https://github.com/input-output-hk/hydra-poc/pull/4)
  - better to use more generic or more specialised functions (eg. `traverse` vs. `mapRight`?) => better use more generic when it's a "standard" function, like from Functor/applicative/monad universe
  - What's the right process for reviewing PRs assuming we would like to avoid asycnhronous discussions? writer presenting it to the others vs. readers going through it and asking questions?

- Trying to design a user journey based on an "Exchange" scenario
  - having real crypto exchanges example is difficult as we don't know how they work, we would set unwanted expectations, and we don't know if exchanges really have a use case for Hydra Head
  - expressing it as something more abstract trading/marketplace?
- How about NFT market?
  - who owns the NFTs ? is the marketmaker the one who owns them?
  - smart contracts could be used to guarantee you can trade the NFTs?
  - using multisig script to validate sell, trusting some intermediary?
- Ask for help from an expert in exchanges?
- Discussion about internal vs. external commits and transactions:
  - We settled on having commits being done from the PAB's wallet because this is _simpler_ as the commmit transaction needs access to the spent UTxOs and be funded
  - Actually the commits could also be done as _external_ transactions, with only the Hydra node observing them. Transactions driving the Head SM would still be done _internally_, using PAB/Wallet
  - Another scenario is where _all_ the transactions will be crafted and posted externally, with the Hydra node only observing the chain and providing a view on the current state and parameters needed to create a transaction


#### MB Article Write-up

- Continued the Hydra / Plutus walkthrough article. Reviewed some of the earlier part and completed the Init / Abort and commit phases. Now remains the collect com, and likely some polishing: https://hackmd.io/c1hpXLmcRT-gHXRDVHkvDA?view

- I've reached out to Romain about the whether this is indeed in the lights of what he had in mind. It's quite technical and really targetted towards developers starting with Plutus but I think it could make a nice blogpost / walkthrough.

#### AB Solo Programming

- Remove hardcoding of host and port for hydra node executables:
  - Add `--host` argument to define the interface to listen on
  - Add `--port` argument to define the port to listen on
  - Add `--peers` argument to define which hosts to connect to
  - Add `--api-host` and `--api-port` to define host/port for API connections
- Seems like using the [iproute](https://hackage.haskell.org/package/iproute) package for managing IP addresses would be a good idea, this is what's done already inside ouroboros networking layer.
- Trying to apply the _Parse, don't validate_ principle on the `Option` type and associated value, making sure things are properly parsed at the input side of the side and produce valid values with the proper types.
- working on adding metrics to the hydra-node server so that we can get some metrics and monitoring tools.
  - There is https://github.com/fimad/prometheus-haskell client library for [Prometheus](http://prometheus.io)
  - The "standard" way of exposing metrics is to provide a HTTP server on some port with a `/metrics` endpoint, the Prometheus format is defined here: https://prometheus.io/docs/instrumenting/exposition_formats/
- Wrote an ETE test to query metrics on a running node using HTTP, assuming EKG format: https://hackage.haskell.org/package/ekg-0.4.0.15/docs/System-Remote-Monitoring.html -> test fails
  * Added EKG server to the [Switchboard](https://github.com/input-output-hk/iohk-monitoring-framework/blob/master/iohk-monitoring/src/Cardano/BM/Backend/Switchboard.lhs), hopefully it should be closed when the tracer is shutdown
  * The test runs too fast and the server is not up when the client requests the metrics so it fails without being able to connect to it => need to retry with some delay, which is fine as the tests are wrapped in a timeout anyways
  * It's not clear how to send metrics to the tracer, see [traceCounter](https://github.com/input-output-hk/cardano-node/blob/ad76ebe63e138f5bdaa91117f7583b145b687b85/cardano-node/src/Cardano/Node/Configuration/Logging.hs#L291) function in the node for an example? Seems relatively straightforward.
    * Ideally, I would like the same trace to be used both as tracing and sometimes as a metric, in order not to clutter the code with tracing statements

## 2021-05-26

* Ad-hoc discussion on the tail simulation and collected
  [notes](https://docs.google.com/document/d/1Pr-B43n0zID-tJ5LHQQjxS5J8oPcLeHW5F_ltj0qy1s/edit?ts=60a5813d#)
  which we would like to discuss / have as feedback to researchers
* Add `Amount` to `Commit` and `NewTx` API commands and account for it in the
  `MockLedgerState`. We deliberately simplified the commited UTxO state to just
  a map of `Amount` and added a new end-to-end test (which should likely become
  a more lower-level test) which should not accept a `NewTx` which exceeds the
  current amount in the ledger state.
* Made the `hydra-poc` repository public and relayouted the README page a bit.

## 2021-05-25


#### Hydra Tail Simulation

- I've continued working on the Hydra tail simulation, now including the concept of payment window and settlement delays. Also reworked a bit the on-chain data to discard some of the less relevant data points. PR opened here: https://github.com/input-output-hk/hydra-sim/pull/17

- Stored results of some simulations in https://hackmd.io/xpiQkHB7Q6SHXRjjxnXC9g?view, we've raised a couple of questions / ideas to the research team as a result.

#### Prototype backlog

- We prepared a new frame on our [miro
  board](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355615834879&cot=14)
  and collected work items still to be done for the prototype
- After filtering, grouping and discussing those items, we also identified which of them should be tackled definitely in an ensemble session
- The alternative being doing those tasks individually on the side on a branch and only integrate them together
- Although informal, this low-tech way of structuring the next month seemed sufficient to us

#### Pair programming

- Use `websockets` instead of a UNIX domain socket in `hydra-node` and E2E tests
- This forced us to not cheat like we did with the domain socket and set up a
  broadcast channel before starting the server, then responses to need to be
  fanned-out to all connected clients
- Started to use `iohk-monitoring` framework in the `hydra-node` similarly as we
  already did in the `local-cluster` tests also using a `Logging` module as
  adapter (also anticipating, that the logging framework might change at some
  point -> anti-corruption layer):  From: Serge Kosyrev

  > What to use if iohk-monitoring is deprecated?
  > @Arnaud Bailly, contra-tracer as basis for the client code, and trace-dispatcher (which is currently being developed in the cardano-node repository) in place of the rest of the iohk-monitoring stack.
- Simplified usage away from `Severity`-levels to only have `data Verbosity =
  Quiet | Verbose` and a single `--quiet` command line flag

#### AB - Solo Programming

- Merging MB's branch with plutus contracts work, trying to understand why one plutus test is failing. Coming back to this after a few week make it somewhat hard to grok again. It's actually expected the test fails, it is a negative test that  asserts the given transaction should fail
- Tried to make tests' description more explicit for our future selves.
- Regarding transactions synchronisation issues when nodes come up and down, this is the pattern that's of interest for us: https://zguide.zeromq.org/docs/chapter5/#Getting-an-Out-of-Band-Snapshot
  - This requires an ordering of messages, which is somewhat easily done for on-chain transactions
  - We start syncing first but don't process the messages until we get state catched-up with
  - We then release the queue for processing and discard received transactions that are logically part of the new state
- Migrating our crude text-based traces to contra-tracer:
  - [x] migrate all logs to use Tracer framework in hydra-node
  - [x] configure logs to be quiet/verbose so that tests can be silent
  - [x] move APIServer code to own module
  - [ ] make it possible to capture logs when tests fail -> use wallet's utility  as in https://github.com/input-output-hk/cardano-wallet/blob/e3f9854a2c968e1b51de5f47579b0b8e60c8a118/lib/test-utils/src/Test/Utils/Trace.hs#L66
  - [x] check exit code of started processes in tests to not wait when the process fails (exits with non-zero code)

## 2021-05-21

#### Mob Programming

- Goal: Extend the existing ETE test to post a `NewTx` and then expect `TxReceived` event on other nodes
- Extending the test is pretty straightforward, we also improve how it waits and reports errors
- We spend time troubleshooting ETE test which does not behave as expected. This is caused by some odd behaviour in the API parsing input messages which blocks and does not fail as expected -> We need to switch to something better than Unix sockets and `Read/Show` serialisation
- ETE tests are flacky because if a node is slow to start it can lose messages from the chain: The chain sync `Sub`scription connection happens in the background and can lose messages that are `Pub`lished before it's connected => We need to make sure the node _is connected_ to the chain in order to be sure it's started, then notify the client in some ways
  - use `ClientResponse` message once the connection is established
  - also can send regular status messages at some predefined interval, like a heartbeat
  - use ZMQ's monitor function for the mock chain but to be connected to
  - We should also _catch-up_ with previous messages from the chain
- API is an interesting problem because it needs to run as a server and communicate with client and sending responses only when connected
- Our logging is really crude, we need really to move to iohk-monitoring based `Control.Tracer`s

Updated plan:
1. Write an "end-to-end" test describing some basic interaction between 3 nodes run as processes
   1. ~~With a simple Init [1,2,3] command~~
   2. ~~With complete sequence, including transactions~~
2. ~~Make it pass using:~~
   1. ~~A basic pub/sub 0MQ-based network layer~~
   2. ~~A mock chain transporting mock transactions~~
   3. ~~A mock ledger~~
   4. ~~Exposing the node's API through a socket~~
3. Implement a REPL talking to a node through its socket API
4. Implement proper logging to get some more structured feedback from running nodes
4. Implement actual Mary chain (!) ledger inside node
5. Replace mock chain with realish chain based on Plutus SC and simulated cardano node
6. Replace 0MQ-based network with Ouroboros-based network
7. Implement Head protocol using hydra-sim as a library (eg. using the same code for simulation and implementation of the heart of the protocol, as long as we can)

We close the day and week with a short recap and next week's goals. Also we
decided that we want to further discuss and detail the steps mentioned above
into a prioritized backlog on our virtual whiteboard early next week.

#### AB

- Rewrite ETE test to use text messages instead of redundant data type
- Working on limiting ETE tests flackiness and minor:
  - added a function in the mock chain and the client to « catchup »: the client first connects to the chain, pulls transactions log and then subscribe to  chain sync. This seemed to me more in line with what we would do for real.
  - It s not completely fool proof of course, we would need to actually start syncing before catching up and deduping to ensure we don’t lose any txs but that’s a reasonable approximation for now and it seems to stabilise the tests
  - This is actually an problem which manifests itself with our mock ZMQ chain but a one we'll have with a real chain client: How to ensure completeness and total ordering of the transactions log relevant to a head? See [Miro board](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457359136231264&cot=14) for some exposition of the problem, to be discussed.

## 2021-05-20

#### Mob/Pair Programming

**Goal**: Shape the prototype driven by outside-in tests

Short-term plan:
1. Write an "end-to-end" test describing some basic interaction between 3 nodes run as processes
   1. ~~With a simple Init [1,2,3] command~~
   2. With complete sequence, including transactions
2. Make it pass using:
   1. A basic pub/sub 0MQ-based network layer
   2. ~~A mock chain transporting mock transactions~~
   3. A mock ledger
   4. ~~Exposing the node's API through a socket~~
3. Implement a REPL talking to a node through its socket API
4. Implement proper logging to get some more structured feedback from running nodes
4. Implement actual Mary chain (!) ledger inside node
5. Replace mock chain with realish chain based on Plutus SC and simulated cardano node
6. Replace 0MQ-based network with Ouroboros-based network
7. Implement Head protocol using hydra-sim as a library (eg. using the same code for simulation and implementation of the heart of the protocol, as long as we can)

- Spent time troubleshooting threads locking while writing a simple test for MockZMQChain, turns out the `ipc://` and `inproc://` transports are somehow blocking in a way I did not try to investigate, so changed to using `tcp://` and it works
  - SN confirm it's a bad idea to use those in Haskell code -> let's stick to `tcp://` transport
- we finally have a working 3-nodes cluster
  - we start a mock chain on default ports (56789 and 56790)
  - we start 3 nodes that connect to the mock chain

- Working with Unix sockets was somewhat of a PITA, but exposing an interface which is full duplex forces the client into a specific direction, not encouraging users towards a request/response as HTTP would do, plus we can always rebuild HTTP on top of it
  - Hydra node clients should expect fully asynchronous behaviour
  - Websockets would be a drop-in replacement for what we have now (UNIX sockets)

## 2021-05-19

#### Hydra Engineering Meeting

##### Q&A

- What kind of information will Hydra node exchanges between each others
    - Messages with envelope, mostly transactions and signatures.
- In the case of Cardano, the protocol is purposely defensive to prevent overflow from peers. This prevents another peer from overflowing you with message. Instead, you request for messages from peers (pull-based approach).
- Marcin: you need to know what is going to be the environment in order to design / choose the networking model. For example, if connections are authenticated, then it means there's a notion of identity which brings its own set of problems in. For example: how easy is it to get a new id?  Can you trust a peer behind an id?
- For Hydra, channels between peers are authenticated. And, heads are mostly private, between a small set of participants who _knows_ each other upfront. Keys / identities and network addresses aren't published on any public media, but rather shared via some off band mechanism. A typical use-case: two exchanges setting up a head to speed up their traffic.
- Marcin: Pull-based protocol works best in network protocols because the party which needs the information actually drives the demand. It does not create additional traffic.
- Another need for Hydra is the need for running multiple heads with (possibly) different peers. Such that, a Hydra peer may multicast to only _some_ peers but not all of them.
    - Marcin: A similar use-case may be the "block-fetch" protocol which download blocks from a single peer, and not from the entire network.
- In the case where we could pick ouroboros-network, is there a way to streamline our development requirements to the team? How?
    - To be discussed with project managers.
- Marcin: Since you have a fixed set of participants, there's no need for peer discovery. This is very much like the Cardano network _currently_ works where the topology is fixed and known from the start.

##### Walkthrough

- Did we use the right functions / integration approach?
    - Marcin: Yes. Although, you're using the old interface for the multiplexer. The downside being that if you run multiple protocols and one of them finishes, the connection is torn down. There's a new interface changing this.
- ouroboros-network mostly gives us point-to-point connections, so the network (as in a logical group of peers) only lives in the application logic which has to manage all the connection itself, correct?
    - Marcin: Indeed. If you want a broadcast, then your application needs to send a message through each of the connections.
    - In your opinion, Is this something which should be handled by the network protocol itself (using something like diffusion), or in the application logic?
        - Marcin: We do something similar with the transaction submission in Cardano. What is done here is to first announce what transaction ids that we know, and then let peers choose which one they want to download.
- Another interesting topic w.r.t to the network layer is the lifespan of a message. How long does it take for a message to expire?
    - In the case of Hydra, this is mitigated to some extend by snapshots and, by possibly having explicit re-submission by the application logic.
- If possible, sticking to direct point-to-point connection may be simpler but relaying using ouroboros-network is possible (like it's done for transactions). Use cases will be the main decision driver here.


#### MB

- Wrapped up an [initial PR](https://github.com/input-output-hk/hydra-sim/pull/16) for the Hydra Tail simulation, and reviewed it with Philipp in a call, walking him through the approach and the datasets. I also introduced some "last minute" requests changes shared by the researchers during the research meeting (namely: look at the transaction volume in USD instead of Ada and do not include transactions made to Byron addresses in the dataset).

## 2021-05-18

#### Morning Pair Programming

- Picking up where we left on implementing Ouroboros-based networking solution, looking at cardano-node code to understand how to do connections with retries
  - chasing Node's call stack but getting in the weeds of packages, looking at `Subscription` which seemed promising
  - Had to go low-level Looking for ways to resolve strings into `SockAddr`, ouroboros uses iproute package but is it really useful? Probably for better error handling but the examples use `read`...
  - got a failing test after 1.5 hours adding low-level networking code, now trying to listen to server
  - got a passing test at last, we need to wait once both servers are running in order to make sure the message reaches its destination

#### AB working on 0MQ

Implementing `HydraNetwork` over 0MQ sockets, plan is to use `Pub/Sub` sockets: Each node will open a single `Pub` socket to broadcast messages and multiple `Sub` sockets to each peer. This is gross and does not provide any kind of reliability but will suffice for the moment.
    - It would be nice to handle node crashes by providing an out-of-band messages catchup mechanism, eg. using some form of `Req/Rep` socket or possibly a `Dealer/Router` to load balance across nodes? When a node recovers from crash, it can ask any of its peers for the previous messages.
- using `lsof -p <pid>` I can see the sockets are connected to each other:
  ```
  ghc     53011 curry   62u     IPv4 143439      0t0      TCP localhost:59420->localhost:55677 (ESTABLISHED)
  ghc     53011 curry   63u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   64u  a_inode   0,14        0    11421 [eventpoll]
  ghc     53011 curry   65u     IPv4 140876      0t0      TCP localhost:55677->localhost:59420 (ESTABLISHED)
  ghc     53011 curry   66u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   67u     IPv4 141503      0t0      TCP localhost:55679 (LISTEN)
  ghc     53011 curry   68u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   69u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   70u  a_inode   0,14        0    11421 [eventpoll]
  ghc     53011 curry   71u     IPv4 143440      0t0      TCP localhost:44422->localhost:55679 (ESTABLISHED)
  ghc     53011 curry   72u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   73u  a_inode   0,14        0    11421 [eventpoll]
  ghc     53011 curry   74u     IPv4 144626      0t0      TCP localhost:55679->localhost:44422 (ESTABLISHED)
  ghc     53011 curry   75u  a_inode   0,14        0    11421 [eventfd]
  ghc     53011 curry   76u     IPv4 140877      0t0      TCP localhost:36162->localhost:55678 (ESTABLISHED)
  ghc     53011 curry   77u     IPv4 140878      0t0      TCP localhost:59426->localhost:55677 (ESTABLISHED)
  ghc     53011 curry   78u     IPv4 138975      0t0      TCP localhost:55678->localhost:36162 (ESTABLISHED)
  ghc     53011 curry   79u     IPv4 144627      0t0      TCP localhost:55677->localhost:59426 (ESTABLISHED)
  ghc     53011 curry   80u     IPv4 138976      0t0      TCP localhost:44428->localhost:55679 (ESTABLISHED)
  ghc     53011 curry   81u     IPv4 144628      0t0      TCP localhost:55679->localhost:44428 (ESTABLISHED)
  ghc     53011 curry   82u     IPv4 138977      0t0      TCP localhost:36168->localhost:55678 (ESTABLISHED)
  ghc     53011 curry   83u     IPv4 141504      0t0      TCP localhost:55678->localhost:36168 (ESTABLISHED)
  ```

Some interesting takeaways from fiddling with 0MQ:

- From https://zguide.zeromq.org/docs/chapter1/#Getting-the-Message-Out

  > Note that when you use a SUB socket you must set a subscription using `zmq_setsockopt()` and `SUBSCRIBE`, as in this code. If you don’t set any subscription, you won’t get any messages. It’s a _common mistake for beginners_.

- From https://zguide.zeromq.org/docs/chapter2/#Missing-Message-Problem-Solver

  > Even if you synchronize a SUB and PUB socket, you may still lose messages. It’s due to the fact that internal queues aren’t created until a connection is actually created. If you can switch the bind/connect direction so the SUB socket binds, and the PUB socket connects, you may find it works more as you’d expect.

  I tried inverting the `bind`s and `connect`s between `Sub` and `Pub` and it still works but I nevertheless have to wait before broadcasting, which makes sense because there are 3 "nodes" involved and the various threads can still start out of order.
- The 0MQ guide proposes various ways to synchronize publish/subscribe patterns. In practice, we can live with it in a prototype because the nodes will still synchronise through the mainchain but we'll need a proper solution in the medium term otherwise it won't be practical. Nodes need to have a guarantee messages are delivered and fetchable, even in case of crashes and restarts.Probably the "right" way to do that would be to REQ/REP sockets and check proper delivery of messages. 0MQ provides a `poll` mechanism which allows one to receive/send over multiple sockets in an asynchronous way.
  Also, https://zguide.zeromq.org/docs/chapter2/#Node-Coordination suggest to use REQ/REP for synchronising nodes first, before using pub/sub.

#### SN Walk through the call stack of cardano-node connecting to it's peers

Not complete, only the most important functions regarding connecting the network are mentioned

  -   `handleSipleNode`: sets up `diffusionArguments` from configuration etc.
      -   `Node.run`: sets up `llrnRunDataDiffusion` with `stdLowLevelRunNodeArgsIO` and calls `runWith`
          -   `Node.runWith`: runs `DiffusionApplications` using `llrnRunDataDiffusion`
          -   `stdLowLevelRunNodeArgsIO`: defines `llrnRunDataDiffusion` in terms of `stdRunDataDiffusion`
              -   `stdRunDataDiffusion`: `runDataDiffusion`
                  -   `runDataDiffusion`: forks all the threads, notably &ldquo;subscription workers&rdquo; for peers
                      -   `runIpSubscriptionWorker`: primes `ipSubscriptionWorker` with `DiffusionApplications` / `DiffusionArguments`
                          -   `NodeToNode.ipSubscriptionWorker`: a `Subscription.ipSubscriptionWorker` with `connectToNode'` as continuation
                              -   `Subscription.ipSubscriptionWorker`
                                  -   `subscriptionWorker`: a `worker` with `socketStateChangeTx` and `completeApplicationTx` callbacks
                                      -   `worker`: tries to connect and invokes continuation on succesful connections?
                                          -   `subscriptionLoop`: loops over subscription targets and tries to connect (via `innerLoop` and `innerStep`)
                                              -   `safeConnect`: bracket around Snocket open / close + extra actions (for updating some connection status)
                                                  -   `connAction`: updates subscription worker state and calls continuation
                                          -   `mainLoop`
                              -   `connectToNode'`: start a handshake and given ourobouros application (here `DiffusionApplications`) using existing socket

## 2021-05-17

- AB Moved changes made in `master` to `abailly-iohk/network-experiments`
- SN Tried to verbalize & illustrate the testing strategy as a [pyramid](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457358868081926&cot=14)

#### Proposed Levels of testing for Hydra Head protocol

see [Testing Strategy](./Testing-strategy)

## 2021-05-14

#### AB Solo Coding

Plan for today:
- make 2 nodes communicate with each other by implementing mock `NewTx` command and `ReqTx` message
- implement `HydraNetwork`
  - a central MQ, eg. [Google Pub/Sub](https://cloud.google.com/pubsub): only need 1 address for configuration, namely the topic?
  - 0MQ -> https://gitlab.com/twittner/zeromq-haskell/-/tree/develop/examples
  - Ouroboros (see FireForget example)
  - Considering testing https://hackage.haskell.org/package/amqp which is a RabbitMQ client
    - GCP provides pre-canned images of a RabbitMQ server: https://console.cloud.google.com/marketplace/product/click-to-deploy-images/rabbitmq?project=iog-hydra&folder=&organizationId=
    - Better to use a simple docker image: https://registry.hub.docker.com/_/rabbitmq/

- Got a passing "integration test" whereby 2 nodes apply transactions upon receiving a `ReqTx` message and update their ledger, using a MockTx. Fleshed out more of the internal logic, with shortcutting the whole confirmation dance in order to get to the point (have nodes exchangin transactions) faster
- Hit a minor problem is that there's actually 2 networks involved in the Hydra nodes cluster:
    - One between nodes, using `HydraNetwork`
  - One to the chain, using `OnChainTx`
  - So I need some sort of mock chain to be able to interconnect nodes one to each other
- Went on implemeting a 0MQ based `mock-chain` program that can route transactions posted by several nodes. This was relatively straightforward except for the time I wasted because I forgot a call to `subscribe` and of course there's nothing to tell me I wasn't able to receive anything.
  In the end, it's now possible to have 1 or more nodes talk to a `mock-chain` instance running somewhere (can be tcp, or unix sockets or even in memory queues) and run the Init -> commit -> close logic
- Note there exists [Curve0MQ](http://curvezmq.org/) which is a protocol for encrypting communications between 0MQ sockets.

## 2021-05-12

#### Engineering Meeting

- *Does work in a decentralized manner?*
    - Sounds more like a philosophical question. Charles would probably say that it must be.
    - From a technical standpoint, maybe not. Especially for the MVP. But from the security standpoint, not relying on a central external service for the good functioning of the protocol is essential.
    - The Head protocol is not live under adversarial conditions anyhow, so there is no extra security gained from running over a decentralised network
    - From a product/MVP standpoint, not much is lost with having a centralised solution at first
- *Allow for connections of hydra-nodes running next to cardano-node?*
    - Seems to be a confusing question... need rephrasing / additional context
    - This question is more about deployment / infrastructure than about networking
    - It depends on the use cases envisioned => Hydra nodes should be flexible to support different kind of network connectivity?
- *Allow for private messaging within the Head?*
    - Sort of orthogonal to the networking layer, can be added on top if needed.
- *Allow multiple heads communicate over the same network*
    - What's multiple? 10? 100.000?
    - The paper assumes point-to-point connection, but is it a requirement for the _physical_ network?
    - May depend on the use-case and what head members do want? Both use-cases where members want to share a network or to have a private one can are imaginable. We perhaps want to keep that somewhat flexible and allow users to chose what type of network they want to join / establish head on.
- *Should all failures force the head to be closed?*
    - Hard to answer as it depends on how much we still want to trust other peer
    - The _closing policy_ was intentionally left implicit in the paper, it could be configurable.
    - We maybe need a more elaborate heuristic and allow some flexibility to cope with possible network failures. However, behaviors which impact the liveness too much should likely force closing of the head.
- *Know connectivity of head members*
    - Harder to do in a decentralized setup than centralized one.
    - Right thing to do usually: rely on replies as part of the protocol and don't bother with low-level networking stuff for that.

## 2021-05-11

#### SN

- Taking a stab on a prototype user journey using an [activity diagram](http://www.plantuml.com/plantuml/svg/TP11JiGm34NtEOMNiE02dGLp5TDufXQkKoKEfQY79qqY5HYnpCz_zlU_9iDeUHQthoX2jhkgk26HUhXbzGaimBJvYD0i5xVNvyieJ5g8OOo4HjtqJbkw52seqcWdl135uuELZL7ugm24lbhdcUrSrkHrOY5uqc208j1CHlxrsG4CAnv4Y5qlWqbzHOvv8iVg_WMe7i92sWVlgDkPlTvfdmbiYY7VfsPwF552el-IgL5wJDRqtz5kh3zEFqiV8gKindhlDU07ik1ROLZ_j9yiBEvAwlCitm00), as well as some [wireframes](./prototype-ui-wireframe.pdf)
- Random Discussion / brain storm between SN/AB
  + Is a single-node hydra head meaningful? It basically would be an aggregating / sub-ledger. Maybe simplifies "using application"? "Cardano-ledger-as-a-service"
  + Poker game as a narrative
    - could be simple payment txs -> good enough
    - but also plutus running in Hydra is thinkable -> would require PAB "in front of" Hydra
  + About network requirements:
    - There are no real requirements onto networking as far as the Hyrda protocol goes
    - Different to Cardano-node, where the consensus requires things

#### Preparing Engineering meeting

- New networking requirements draft for tomorrow's engineering meeting:

  + Reliable message delivery to *all* other Hydra Head members (at least once)
    - must-have
    - i.e. multicast to Head

  + Does work in a decentralized manner
    - must or should?
    - i.e. no central message broker required
    - if centralized is a no-go, is a centralized relay / discover service ok?

  + Allow for connections of hydra-nodes running next to cardano-nodes
    - should
    - even if they are behind NAT / Firewalls
    - "Similar topology as cardano-node" is not really required though

  + Allow multiple heads communicate over the same network
    - should
    - ideally in a non-wasteful manner

  + Allow for private messaging within a Hydra Head
    - should
    - e.g. using encryption and/or dedicated connections

  + Network topology can be independent of Head topology
    - should
    - a single peer / connection may not represent a single Head member directly

  + Know connectivity to other Head members
    - nice-to-have
    - however, this needs to be dealt with simple timeouts anyways (same as if
      someone deliberately stalls)

  + Connection failures do not force the head to be closed
    - nice-to-have
    - How long being offline is allowed?
    - Resilience / persistence -> re-deliver messages when node re-connects
    - Which component does re-deliver messages?
    - This is why there will be a Tail protocol -> NOT A REQUIREMENT?

#### Pairing session

- We had to pending/failing tests to fix after we introduced several commit transactions
- We need to collect and "tally" the commits until we've seen all parties committing, then post the `CollectCom` transaction, and only then move to the `Open` state
  - Introduced some types and structure to represent the logic of init/commit/collectcom
    - The `Init` command takes a list of `Party`. This is simply a number right now but should actually be the list of keys of the involved parties
    - These keys yield a `Set` of `ParticipationToken` that are created as part of the `InitTx` transaction
    - Each `Commit` consumes its own `ParticipationToken` which is removed by all participants when they see the `CommitTx` transaction
    - The last committed posts the `CollectComTx` which actually opens the state (with the UTxOs posted)
  - tests failed  before we added the last step so we also changed the simluated `OnChain` client to simply drop "duplicate" transactions, where duplicate transactions are simply identical `OnChainTx` values. This is an approximation of the blockchain behaviour which won't let you post 2 transactions that consume the same inputs, which is modelled here by having 2 identical values.

#### AB - Message bus

Looking into existing messaging middleware/platforms we could use for Hydra. The idea is that rather than building in some messaging tranport system we could simply leverage existing software providing the kind of network primitives we are interested in:

* decentralised solutions are better
* for the head, it boils down to: Secure transport, P2P and Multicast messaging, reliable delivery (at least once?) to all nodes
* for the tail, we might need: Pub/sub, persistence

* https://matrix.org/, a distributed/decentralised system for Messaging and VoIP. main server is https://github.com/matrix-org/synapse/ a python implementation.
* https://nats.io/ geared towards messaging for software/IOT, eg. more like MQTT than Jabber. There is a Haskell client: https://github.com/ondrap/nats-queue Mostly pub/sub but can also do req/response. Server is built in Go: https://github.com/nats-io/nats-server
* MQTT has quite a few servers/clients available: https://mqtt.org/software/ (including Haskell client: http://hackage.haskell.org/package/net-mqtt)
  Reference server is [Mosquitto](https://mosquitto.org/). MQTT brokers are mostly centralised in nature, so one has to setup a [MQTT Bridge](https://medium.com/jungletronics/mosquitto-bridge-5b44e9687fb3) to provide relaying capabilities, which seems like an additional layer of complexity.
* [Grav](https://github.com/suborbital/grav) is only available embedded in Go programs, but provides broker-less message routing
* [Kafka](http://kafka.apache.org/) is one of the most deployed message broker, but it's very centralised, relying on zookeeper cluster to keep kafka cluster information. Not suitable for our use case probably...
* [RabbitMQ](https://rabbitmq.com/distributed.html) also provides way to make the message broker distributed, usign either a clustering mode which replicates everything across a cluster of nodes, but it's still very centralised.
* [NSQ](https://nsq.io/) is another "real-time" distributed messaging platform, in go. Seems pretty similar to nats but much less mature. There is an embyronic Haskell client https://github.com/pharaun/hsnsq

We should probably make core Hydra node ignorant of the underlying network topology and allow for various deployment and configuration options, possibly with different "plugins" for different messaging infrastructure.

#### Research Meeting

- Presented the work done on the simulation and researchers raised a few points:
  - The client "deactivation" behavior should be more immediate. That is, we expect client to go offline pretty much immediately after having submitted a transaction. We may also consider the case where clients may simply go online to pull latest data from the server without submitting anything. The simulation needs to be adjusted accordingly.

  - They expressed interest into hooking real data into the system as an alternative approach to using baselines. The idea would be to run the simulation in a fast-forward mode but using real data from the main chain. Using stake keys as identifiers, we currently have more than 680.000 wallets / clients which is deemed unrealistic for a single tail so we want to group some wallets together to reduce the number of clients down to ~1000 and have an increased traffic per client. Then, use such a dataset to feed the simulation with various parameters and show that the tail would have been able to run such a traffic at a higher throughput (maybe?)

## 2021-05-10

##### SN

- Thinking about and drafting requirements for our networking layer:
  + Connect hydra-nodes to form a Hydra head
    - static configuration
    - setup based on Init (command or tx metadata?)
  + Allow for similar topology as Cardano network
    - essentially NAT & firewall traversal
    - [Syncthing relays](https://docs.syncthing.net/specs/relay-v1.html) TCP/TLS connections, which might be similar
  + Deliver messages to other Hydra head members
    - No individual messages required though
  + Capable of routing/addressing?
    - Share connections between multiple Hydra Heads and target individual groups of paricipants (multicast)
    - Head-Head communication
    - Routing in bitcoin lightning:
      [FLARE](https://bitfury.com/content/downloads/whitepaper_flare_an_approach_to_routing_in_lightning_network_7_7_2016.pdf)
    - what does this mean?
- Had meetings about getting to know people and potential use cases for Hydra
- Thought about what the Hydra Prototype user interface features / user stories could be
  + Assumptions for the prototype:
    - Only one Head per process
    - Connected wallet with funds (behind Chain client)
    - ~Focus on explaining not efficiency~ Interactive user interface (whereas later iterations are likely driven by an API)
  + Features:
    - Display current Head state and possible actions (commands)
    - Visualize committed / current UTXO set
    - Visualize network & chain events
    - Display peers / connections
    - Connect to peers (add/remove)
    - Initialize a Head by providing parameters
    - Display commit prompt
    - Commit value to a Head
    - Display that all committed / prompt to collect
    - Close a Head
    - Display contestation period / prompt (when something to contest)
    - Pick & load transaction from file to send into Head
    - Display errors
    - Display node metrics

## 2021-05-07

##### Pairing Session

- Only AB and SN today, MB focus on hydra simulations
- We worked in a fully TDD mode today
- Added a couple of tests to cover the full lifecycle of a hydra head
- We got rid of the `init`, `newTx` and `close` functions as we were putting
  `ClientEvent`s into the event queue of the hydra node instead
- Interesting forth and back on the interface between test suite and
  `runHydraNode`, notably the `sendCommand` and `waitForResponse` abstractions
  for the `HydraProcess`
- Fully embrace that asynchronous interaction pattern for the time being
- Fleshing out the `Hydra.Logic.update` function felt very natural
- Having tests with two nodes required to be explicit individual `HeadState`s
  and alternating between `ClientEffect` and `ChainEffect`, i.e. the test
  suite + architecture didn't allow for short-cuts, which is a *great property*
  (in SN's opinion)
- Furthermore, the actual business logic is contained in `Hydra.Logic` as pure
  function and with some syntactic sugar / helper functions will be likely be
  easy to digest and review -> hopes are high that this is also a good interface
  to researchers

Research papers on Pub/Sub perf/reliability modelling :

- https://hal.inria.fr/hal-01893926/document
- http://www.dvs.tu-darmstadt.de/publications/pdf/jms2009PS.pdf
- https://arxiv.org/pdf/1709.00333.pdf
- http://www.scalagent.com/IMG/pdf/Benchmark_MQTT_servers-v1-1.pdf
- http://wiki.zeromq.org/whitepapers:measuring-performance


#### Hydra Tail Simulation

- Created some scripts to (a) download the mainchain data, (b) process and transform the data to group it by "wallet / stake keys".
  https://gist.github.com/KtorZ/7d9994b7ee3215957628370386866802

- Started working on a [simplified Tail simulation](https://github.com/input-output-hk/hydra-sim/blob/Ktorz/hydra-tail-simulation/src/Hydra/Tail/Simulation.hs) from the hydra-sim code.
  - I've re-used the same approach as for the Head, that is, running a simulation in the IOSim monad, and then analyzing it. Except that for now, I am not yet analyzing the data :grimacing: ... simply printing out the trace to stdout.
  - So far, it's modelling a very simple message broker with simple pre-configured subscriptions.
  - Each client has the same behavior, but has random activation and deactivation patterns as discussed with the researchers.

## 2021-05-06

##### Mob Session

- Continued on the `hydra-node:test:integration` test, although we seem not to agree on what an integration test is
- Connect the pre-existing logic of `init` with the test suite
- Added a test case about hydra node behavior for `init` and `commit` for a single hydra node
- Interleaved discussion about level of detail and what this test suite should be covering
- Bit the bullet and started formulating a test case involving two hydra nodes
  where one would `init` and `commit`, but the other only `commit` and then
  wanting to `newTx`
- This led us to implementing a mocked "chain" and corresponding `OnChain` interfaces to connect the two nodes -> made the test pass!
- When implementing this, we realized that having the business logic in two
  separate places (concretely: `Node.init` and `Logic.update` functions) felt
  weird and that an approach of having client commands (`ClientRequest`) next to
  other events and a single function for `State -> Event -> Outcome` is the
  natural way forward

#### AB - Continuous Test

- Wrote an `autotest.sh` script that (ab)uses cabal's [GHC_ENVIRONMENT](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/packages.html#envvar-GHC_ENVIRONMENT) and [ghci](https://github.com/ndmitchell/ghcid) to load all source files and run all Hspec tests. This is pretty fast thanks to the use of ghci.
- Things got a bit trickier trying to also compile and run hydra-plutus tests: The tests use [tasty](https://hackage.haskell.org/package/tasty) so no luck running them without some more additional fiddling, and the PLC plugin requires additional flags and slows down the compilation process

## 2021-05-05

#### MB

- While working on the [Hydra Walkthrough](https://hackmd.io/c1hpXLmcRT-gHXRDVHkvDA?view), I thought about attempting to simplify a bit the on-chain validation logic to avoid re-using the same validation functions in multiple validators as Sebastien raised this as a confusing part on several occasions. I had thought for a few days about this so it was good timing to try it out and it seems to work pretty nicely (test code and off-chain code is untouched (except some cosmethic changes) and everything still seem to work. The main idea is to delegate most of the validation logic from the commit and initial validators to the main Hydra validator; the trick for achieving this is to require that one of the input is actually a UTxO held by the Hydra contract (for which we know the address that is unique per Head instance) with an expected redeemer as transition. This highly simplifies the commit and initial validator which then only need to check for what is specific to them, and leave the rest of the validations to the Hydra validators. It materializes as such:

   ```hs
   initialValidator HeadParameters{policyId} hydraScript commitScript vk ref ctx =
     consumedByCommit || consumedByAbort
    where
     consumedByCommit =
       mustCommitUtxo commitScript (vk, ref) ctx
     consumedByAbort =
       mustRunContract hydraScript Abort ctx


   commitValidator hydraScript committedOut () ctx =
     consumedByCollectCom || consumedByAbort
    where
     consumedByCollectCom =
       mustRunContract hydraScript CollectCom ctx
     consumedByAbort =
       and
         [ mustRunContract hydraScript Abort ctx
         , mustReimburse committedOut ctx
         ]
   ```

   It is then the responsibility of the Hydra validator to check for instance that all members have committed, or that an abort does indeed burn all participation tokens. Much nicer :+1:


#### Tail Protocol Simulation Brainstorm

- What to keep/throwaway from existing hydra-sim code?
  - We could keep networking stuff (Multiplexer and friends) but communication patterns are very different in the tail??
  - We don't want to break the head
  - There's connection/disconnection involved in tails
- Trying to reuse might be more complicated than writing something specific (esp. without tests...)
- What needs to be done for the tail protocol simulation?
  - we need only baselines _right now_ but we not only need that
  - *let's check with Researchers*
  - what format do we want? CSV format == columns definining the parameters of the simulation, then some measure
- Baseline = time to send/rcv a transaction for connected tail clients through a node
  - a tx with some UTXO is visible by all clients interested?
- Tail = 1 server to which multiple clients are connected
  - pure tail = message brokerage (persistence)
  - clients can come/go but when they send a tx to the tail server, the tx is "recorded" and "guaranteed" to reach the recipient, assuming the latter is connected to the tail
- how does a server identifies a client? -> some specific address/public key, ~ _topic_
  - TX are isomorphic -> "standard" addresses
  - no way to know how the pub keys are derived -> it's not trivial to derive addresses from pub keys
  - client needs to subscribe to _addresses_ it is interested in => a client wishing to receive something through the tail must publish pub keys he is interested in
  - "unknown" addresses would be put on-chain immediately
- addresses of interest == topics which are kept
  - MQTT provides some QoS
- reusing real data from Cardano ?
  - does not make sense to reuse as is because of data complexity
  - but reuse the pattern, the graph structure
  - make results depending on the number of clients (10 --> 10000 ..), extract communication pattern from existing transactions
  - _replay_ a transactions exchanges scenario, where clients come online, post a tx, go offline, at the timestamp of the tx
  - but clients make few transactions (like 1/day for _very active_ wallets) -> derive configuration parameters, like the distribution of clients in tx frequencies buckets
  - find _hyper-parameters_ to resample a scenario
  - would be interesting to know how fast a real sequence of transactions _could have been done_ on a tail
- why Hydra?
  - if no one cheats it's faster and cheaper
  - if someone cheats, it's always possible to go back to the mainchain
  - this is true of monetary txs (cannot lose money) but what about smart contracts? -> A tail server could withhold a tx containing a smart contract "invocation" with adversarial effects
  - NFTs also could be problematic
  - not a problem for us :) -> that's _research_
- first step: wireframing of the simulation setup (actors, messages, networking patterns...)
  - persistence? -> incur some added delay?
- // simulating MQTT

## 2021-05-04

* Started collecting information about all the Hydra protocols (besides Head) [here](https://github.com/input-output-hk/hydra-poc/wiki/Hydra-Protocols-Overview)
* Discussed Alonzo fee inputs ([spec](https://hydra.iohk.io/build/6236329/download/1/alonzo-changes.pdf#figure.3)) and what we think of it being in the Plutus `TxInfo` [API](https://github.com/input-output-hk/plutus/blob/b30fe5d500f46d3b49907c2f4daca568303eec9b/plutus-ledger-api/src/Plutus/V1/Ledger/Contexts.hs#L101)
  1. In hydra this would likely be always `[]`, any script relying on it would not work obviously
  2. Why have `txInfoInputsFees` when there are no "Redeemer budgets", which seem to be on the same "level"
  3. Our personal plutus experience: It would be just another way to shoot yourself into the foot -> [KISS](https://en.wikipedia.org/wiki/KISS_principle)

#### AB Fixing Coordinated Protocol

Messing up with [ghcid](https://github.com/ndmitchell/ghcid/)  in order to try to speedup tests execution time turnaround.
- It does not work out-of-the-box, so investigating how to run `cabal repl` to prepare the proper command for `ghcid`, but giving up on this for the moment

- Found the code responsible for the `divide by zero` observed by Sebastian: We are computing averages of an empty list
- Trying to setup a crude [watch](https://linux.die.net/man/1/inotifywait) based loop in hydra-sim to get better tests feedback
- Got a basic `watch.py` script working that run `cabal test` on each change, based on a previous [tcr](https://github.com/abailly/xxi-century-typed/blob/master/minilang/tcr) script, now looking for a way to speed compilation time. Give up after a while as I cannot seem to be able to load stuff in GHCi  correctly
- Now making some progress in ensuring average computations are safer: Want to return 0 when averaging an empty list
- Retrying to run simulations with coordinated protocol and checking why I got no difference with Simple vanilla proto. Actually the Coordinated protocol code is pretty naive and does not work as is, need to modify and update both signed and confirmed transactions set as the snapshot daemon only reap out _confirmed_ transactions for snapshotting purpose
  The problem in `Analyse` is that we look for the _confirmation_ message to check the number of confirmed transactions processed by the cluster, which does not work in the case of `Coordinated` protocol because there aren't any. What we want is to get an estimate of the tps for transactions which are part of a snapshot, or an estimate of  the number of tx/second derived from the number of snapshots per second
- Got some more sensible results running simulation with Vanilla and Coordinated protocol for a small test case side-by-side, but there is a discrepancy in `Processed 500 transactions`, which comes from the `concurrency` level set in the simulation which arbitrarily limits the number of "in-flight" transactions, so that when this limit is reached, no more transactions can be submitted. The `hsTxsInflight` field of the node's state needs to be updated when the transactions are confirmed by a snapshot.
- Finally get consistent results, eg. the same number of transactions is processed in all runs, and the throughput is better in the coordinated case:
  *Simple:*

  ```
  Processed 2000 transactions.
  Made 4 snapshots.
  Transaction throughput (tx per second): 635.8583367237499
  Snapshot throughput (tx in snaps per second): 567.6559905357556
  Average tx confirmation time: 0.75892149875s
  Average snapshot size: 500.0
  ```

  *Coordinated:*
  ```
  There were 2000 unconfirmed transactions.
  Processed 2000 transactions.
  Made 8 snapshots.
  Transaction throughput (tx per second): 0.0
  Snapshot throughput (tx in snaps per second): 965.1536551009842
  Average tx confirmation time: 0s
  Average snapshot size: 250.0
  ```

## 2021-05-03

#### AB - Code Coverage Rabbit Hole

- I want to generate a code coverage report for hydra-poc, and possibly publish it, but coverage generation fails:
```
% cabal new-test --enable-coverage all
Error:
    Internal libraries only supported with per-component builds.
    Per-component builds were disabled because program coverage is enabled
    In the package 'typerep-map-0.3.3.0'
```
- Looking into cabal source code for the error message: https://github.com/haskell/cabal/blob/00a2351789a460700a2567eb5ecc42cca0af913f/Cabal/ChangeLog.md
  There is a test case which looks similar to waht I am seeing: https://github.com/haskell/cabal/blob/00a2351789a460700a2567eb5ecc42cca0af913f/cabal-testsuite/PackageTests/InternalLibraries/cabal-per-package.out and `typerep-map` has an internal library defined: https://github.com/kowainik/typerep-map/blob/main/typerep-map.cabal#L80
- Found the place where the error message is created: https://github.com/haskell/cabal/blob/00a2351789a460700a2567eb5ecc42cca0af913f/cabal-install/src/Distribution/Client/ProjectPlanning.hs#L1378
- So there is a concept of "per-package" and "per-component" build in cabal and the latter cannot be enabled if various conditions are set: we are in `configure` phase, cabal version is less than 1.8, the `--disable-per-component` flag is set   or coverage is set..
- However, _per-component_ is needed for builds with so-called "internal libraries", eg. packagse containing several named libraries, which is the case of typerep-map:
  ```
  library typerep-extra-impls
    import:              common-options
    hs-source-dirs:      typerep-extra-impls
    exposed-modules:     Data.TypeRep.CMap
                         Data.TypeRep.OptimalVector
                         Data.TypeRep.Vector

    build-depends:       containers >= 0.5.10.2 && < 0.7
                       , vector ^>= 0.12.0.1
                       , deepseq ^>= 1.4
  ```
- Tt's working if I narrow `coverage: True` statement to the relevant packages. There was an interaction with  `cabal.project.local` file which had the `coverage: True` flag thus enabled for _all_ packages!! **Note to self**: Do not use `cabal.project.local`
- Now running into another problem:
  ```
  Test suite logged to:
  /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/test/hydra-model-0.1.0.0-hydra-model-test.log
  hpc: can not find hydra-node-0.1.0-inplace/Hydra.Logic.SimpleHead in ./.hpc, /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/hpc/vanilla/mix/hydra-model-0.1.0.0, /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/hpc/vanilla/mix/hydra-model-test
  CallStack (from HasCallStack):
    error, called at libraries/hpc/Trace/Hpc/Mix.hs:122:15 in hpc-0.6.1.0:Trace.Hpc.Mix
  cabal: Tests failed for test:hydra-model-test from hydra-model-0.1.0.0.
  ```
- So it seems there is `.tix` file and several `.mix` files whic are generated, but running hpc does not seem to find them! Found the cabal issue and fix for this problem: https://github.com/haskell/cabal/pull/7250 but it's been merged only a few weeks ago. Is there a workaround? Looking at this previous issue to find one: https://github.com/haskell/cabal/issues/5433
- I found the right invocation to get a coverage report:

  ```
  $ /nix/store/s07x6jlslgvxwrh6fa4zwyrlvyfgp9as-ghc-8.10.4/bin/hpc markup \
    /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/tix/tests/tests.tix \
    '--destdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/html/tests' \
    '--hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/mix/tests' \
    '--hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/hpc/dyn/mix/hydra-node-0.1.0/' \
    --srcdir hydra-node/
  ```

  The actual invocation has `hpcdir` wrong and no `srcdir` which prevents finding the files:

  ```
  $ /nix/store/s07x6jlslgvxwrh6fa4zwyrlvyfgp9as-ghc-8.10.4/bin/hpc markup \
    /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/tix/tests/tests.tix \
    '--destdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/html/tests' \
    '--hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/mix/tests' \
    '--hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/t/tests/hpc/vanilla/mix/hydra-node-0.1.0' \
    '--exclude=Hydra.Node.RunSpec' '--exclude=Hydra.NodeSpec' '--exclude=Hydra.LedgerSpec' '--exclude=Main'
  ```

  The second `hpcdir` argument _does not exist_!
- Correct invocation for `cabal test hydra-model` is:

  ```
  /nix/store/s07x6jlslgvxwrh6fa4zwyrlvyfgp9as-ghc-8.10.4/bin/hpc markup \
    /home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/hpc/vanilla/tix/hydra-model-test/hydra-model-test.tix  \
    '--destdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/hpc/vanilla/html/hydra-model-test' \
    --hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/t/hydra-model-test/hpc/vanilla/mix/hydra-model-test \
    --hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-node-0.1.0/hpc/vanilla/mix/hydra-node-0.1.0/ \
    --hpcdir=/home/curry/hydra-poc/dist-newstyle/build/x86_64-linux/ghc-8.10.4/hydra-model-0.1.0.0/hpc/vanilla/mix/hydra-model-0.1.0.0 \
    --srcdir hydra-node --srcdir hydra-model
  ```

#### Mob Session

- Frustrating mob session this afternoon, trying to write "integration" or "acceptance" tests to _drive_ the development and design of the "Hydra Node", eg. the main component of Hydra which clients interact with.
- Shared  with the team [Thomas Pierrain](http://tpierrain.blogspot.com/2021/03/outside-in-diamond-tdd-1-style-made.html)'s blog post on the Outside-In Diamond TDD approach he is using.
- To summarize:
  - Focusing on  _unit tests_ does not leverage the value proposition of TDD
  - Tests should be written _under-the-skin_ so to speak, eg. without having to deal with a specific external representation as an interface, whether it be a RESTish API, a command-line interface, a gRPC server... This also means there is little value in bringing in some specialised test language à la [gherkin](https://cucumber.io/docs/gherkin/)
  - They express how a typical client would use a Hydra Node: What they can observe from the node's internal state, what kind of commands or queries they can send or ask to it, along with responses they get, _from the point of view_ of the client. For example, they should express what happens from the point of view of the client when it wants to start a new Head? It should probably send an `Init` command, possibly with some parameters and configuration, this command might or might not make sense for the node depending on its current state, the command might be handled synchronously or asynchronously and thus the client might need to have some feedback, perhaps some indication about progress of the command, etc.
  - While not depending on a particular _client-facing_ interface, they should cover as much as possible of the system, but not too much!
    - Yet those tests should be fast, hence they should not rely on complicated IO/side-effecting setup, as there might be a lot of them
    - So we might want to take emulate some IO-heavy parts like networking (perhaps not all of networking, maybe we can get away with local sockets and have a full protocol stack, or if it's cumbersome we can have a queue-based networking layer....)
    - We might also want to not depend on running an actual cardano-node, or even completely abstract the `OnChain` side
    - But having a "real" ledger makes sense and would allow us to express more user-centric use cases
  - "fuzzers" (eg. `Arbitrary` values) are very useful in increasing the "coverage" and diversity of data used when running the tests

In the case of a `HydraNode`, here is what we could have for a starter:

```
spec :: Spec
spec = around startStopHydraNode $
  describe "Hydra node integration" $ do
    it "does accept Init command" $ \hydraNode -> do
      sendCommand hydraNode Init `shouldReturn` CommandAccepted

-- | This is a test-only adapter to handle actually running a single fulll
-- `HydraNode` within the context of "high-level" tests
startStopHydraNode :: (HydraNode MockTx IO -> IO ()) -> IO ()
startStopHydraNode act = do
  node <- createHydraNode mockLedger
  withAsync (runHydraNode node) $ \thread -> do
    act node
    cancel thread
```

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

# March 2021

## 2021-03-31

#### Hydra engineering meeting notes

* Quickly going over the protocol flow examples, mainly discussion the [coordinated](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457356554938961&cot=14) flavor
* Does the snapshot leader / coordinator rotate? -> yes
* Coordinated protocol is less performant, but still much faster than main chain
* The leader sends hashes of picked transactions to all other parties
  - They then do apply them to a local state
  - And only keep valid transactions (but check whether things are really conflicting if not included in Sn)
* How do (honest) conflicts result? Two common classes
  1. Put funds in an output where the pre-image is guessed (Game example)
  2. State machine with multiple drivers / possible transitions
* Is conflict resolution just to avoid closing heads?
  - Yes, but it's not a rare event (see above)
  - Manuel: conflict resolution is more important than speed
  - Matthias: it better fulfills the claim of "what you can run on the mainchain, you can run in hydra"
* The "easter" protocol is likely also a required for conflict resolution
* All of the specified protocols are _safe_, it's only a matter of _liveness_!
* Matthias: Will there be a specification?
  - We are making ad-hoc changes
  - How will be able to re-prove the properties by researchers?
  - Implementing it as clear as possible, and also in the hydra sim can provide a basis for the researchers' formalism.

#### AB

Did some refactoring on [hydra-sim](https://github.com/abailly-iohk/hydra-sim) in order to prepare implementation of more protocols:
- The trace records all "events" happening on all nodes, would be interesting to visualise what's happening in the nodes and threads using something like [splot](http://jkff.info/software/timeplotters/). It's unfortunate the library is not maintained anymore but there are probably useful replacements
- Separated library code and executable, exposing a `runSimulation` function that runs list of nodes according to some `Options`
- Wrote a first "integtration" test checking all transactions are actually confirmed, which is just a scaffolding for more interesting tests
  and potentially generating various inputs in order to assert useful properties

## 2021-03-30

#### AB

Having a quick look at Marlowe DSL for financial contracts. I am a bit disappointed as it seems the language is less powerful than the one from [Composing Contracts](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/contracts.pdf).

#### Discussion

- Discussing versions of the Head protocol as pictured on [Miro](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457356554938847&cot=14)
- Some questions for next engineering meeting:
  - What are the variations and what are the security implications?
  - What version to include in our first prototype?
  - Details about the protocols: Rotating leader? Sensitivity to time between snaps/txs?
- Names of (versions of) Head protocol are confusing, how about:
  - Vanilla
  - Vanilla with Conflict Resolution
  - Coordinated
- It could be a good idea to use the existing hydra-sim codebase to implement various versions of the protocol in the simulation, and check which ones are "bettter" for various use cases, varying parameters like TX size, UTXO size...

#### Mob Session

- Continuing yesterday's work on implementing our (simple) contracts using Plutus' StateMachine framework
- When extracting common types and functions to own module, we got hit with Plutus compilation error:
  ```
  GHC Core to PLC plugin: E042:Error: Unsupported feature: Kind: *
                    -> *
                    -> TYPE
                         ('GHC.Types.TupleRep
                            '[ 'GHC.Types.LiftedRep, 'GHC.Types.LiftedRep])
  ```
- Trying to add more pragmas as per [Troubleshooting](https://github.com/input-output-hk/plutus/tree/master/plutus-tx#building-projects-with-plutus-tx) section did not help
- We ended copying the types inside both contract modules
- We had the same tests passing for both the plain and the SM version, and it also worked in the playground with some adjustments. We spent some time trying to log the transactions "run" by the framework's emulator in our unit tests, trying to use `tx` predicate but it did not work: The predicate failed even though our filtering function always returned `True`.

Wrapping-up:
- We implemented the state machine for a simple transition and it's better than the default implementation of contracts, in the sense that it maps nicely to our model
- Current SM model in Plutus does not work for "parallel" execution, so won't work for our `commit` transactions
  We could do it round-robin for now
- We can try implementing the `Collectcom` transaction and the commmit sequence
- We also could check how to actually implement the _fanout_

## 2021-03-29

- SN: Written the monthly report and put on confluence [here](https://input-output.atlassian.net/wiki/spaces/HYDRA/pages/2405171225/Monthly+report+-+March+2021)

- Looked up some information about Merkle trees, Patricia tries and Merkle-Patricia trees
  - References
      - https://en.wikipedia.org/wiki/Merkle_tree
      - http://kronosapiens.github.io/blog/2018/07/04/patricia-trees.html
      - http://users.monash.edu/~lloyd/tildeAlgDS/Tree/PATRICIA/
  - Merkle Trees
      - A data-structure for efficiently storing a tree-like hierarchy of hashes. Each node contains a hash of its children (consequently, changing one bit of data in a children changes also all parent hashes). In essence, a key-value store with an integrity check.
      - Allows for efficiently storing values where keys are hashes (with a potentially large / infinite domain). The tree-like approach allows for only allocating space for values that need to be stored in a quite efficient manner (the more keys are added, the more efficient the structure becomes)
      - Hashes represent paths in the tree. Typically, each digit (base16) corresponds to a branch in the node, thus the number of steps to find a value associated with a key is constant and fully deterministic. Such paths are called __radix__.
  - Patricia Tries
      - Patricia comes from: Practical Algorithm to Retrieve Information Coded in Alphanumeric
      - Comes to solve mainly two issues with Merkle trees:
          - a) Hashes are often quite large (e.g. 256 bits) which make Merkle trees' radix quite inefficient
          - b) Hashes are __sparse__ (by construction / essence of a hashing function). Which makes tree-like structure like Merkle trees often inefficient as most nodes tend to have only one descendant.
      - Patricia tries leverage common parts in hashes to group keys together that wouldn't normally be grouped together. That is, a trie typically uses every part of a key whereas patricia tries instead store the position of the first bit which differentiate two sub-trees.
      - One interesting properties of Patricia Tries: inserting a new key only require the creation of one node (unlike standard binary tries which require a node for every new bits below a common prefix) -- which makes them very compact.


#### Proposed agenda for next Engineering Meeting

- Interactions between Hydra, Plutus and mainchain: @michaelpj being off this week, this is postponed
- Protocols clarification: Clarifying our understanding of versions of Head protocol, and checking what would be feasible and reasonably secure to implement:
  - Coordinated protocol
  - Optimistic head closure
  - Conflict resolution
  - Incremental de-/commit
- React to (mainchain) protocol parameter changes: How will Hydra handle changes in the underlying mainchain that could affect running heads? This verges on the broader topic of Hydra nodes and protocol updates
- Fees/rewards handling

#### AB

- Don't know which `Prelude` to use, as there's the `Cardano.Prelude`, the `PlutusTx.Prelude`, the base `Prelude`...
  For things like basic typeclasses and derivations I need standard Prelude or Cardano's one
- Wrote predicate `datumAtAddress` that checks some address contains some `DatumHash` which is an indirect way of checking the resulting state of a sequence of transactions. I had to crawl through the complex data structures exposed by plutus library but this was relatively straightforward thanks to HLS enabling quick navigation to definition of types!
  I could not check the actual state, because the UTXO does not contain it, only the hash (or rather `DatumHash`). It is the responsibility of the consumer of UTXO to post a transaction that contains a _witness_ for this hash,
eg. the actual `IsData` to provide to the script for validation of the transaction.
- We don't want to invent a "diffferent" protocol to cope with the limitations of existing nodes and Cardano tech, but we could use the existing multisig implemented in Shelley, doing ephemeral key exchanges, it might still be viable for Hydra head protocol and product
- Exploring the Plutus StateMachine abstraction. We'll try to wrap the validator we have into the StateMachine abstraction, writing the `transition` function.
  Now just making sure we can compile a minimal SM definitino, detached from existing code. -> leads to a 730KB large IR contract
- Why do we need to "loop" on the definition of a contract? like:
  ```
  contract = (lock `select` guess) >> contract
  ```

## 2021-03-26

#### Mob session

We did some "coloring" of the storymap, going through the comments and resolving them
- networking: Orange is fine
- commit/de-commit: We'll have experience form previous transactions and contracts
- E2E tests: automating tests is easy, but E2E tests are notoriously flaky and it's hard to figure out why they fail
  It's hard to have reliable E2E tests
- Updates/Upgrades: Need to be dealt with early, and could be done in conjunction with E2E tests and naive at first
- Submit txs: It's not as clear as before, how HN will interact with the mainchain We could use Plutus backend instaed of directly interacting with the chain, or use Plutus to craft transactions and post them directly.
- Coordinated protocol: Is it really simpler to build? We should flesh it out to understand whether it's valuable or not to start with
Goals for the morning:
- Have a single step of Hydra SM working in playground, namely closing a Head
- Investigate Plutus State Machine library
After some fiddling around and staring at example applications (Game), we managed to play a Sequence of `collectCom`/`close` transaction in the playground:
- Trying to have `validate` returns `False` showed the function was never invoked
- We added some traces to have insights from the simulator
- It turned out the `endpoint` function was not evaluated because it did not have an argument. Adding `()` as argument to the `close` endpoint did the trick.
- Note there was an error in the `close` script's boolean logic! This was written without any test...
- `TxConstraints` is a monoid so we accumulate both a `collectFromScript` and `payToScript` in the `Close` in order to enact the SM transition
- In the simulator, Green denotes wallets and Orange denotes scripts

What's next?
- looking at the `TODOs` in the plutus contract, ie. everything we need to have a concrete validator working
  The primitives need to be known early in order to be embedded earlier in the nodes and Plutus evaluator
  Also we need to check we have access to the datatypes to manipulate `Tx` and `UTXO` as this is needed by OCV scripts
- Plutus State Machine: implement `transition` function as per `GameStateMachine`
- Local machinery to run contracts and tests
- Connecting to the mainchain

Next stuff:
- (AB) make local dev environment works, and have a first test case
- (SN) prepare monthly report
- (MB) investigate SM, perhaps having a look at MPT

#### Plutus Contract packaging

- Project compiles and (dummy) test is run, going to write a "real" test
- Switching to use [tasty](https://hackage.haskell.org/package/tasty) instead of [hspec](https://hspec.github.io/) as it's what's supported by Plutus' `Test` framework: It provides predicates and utility functions to define _Emulator_ based tests
- Defined 3 tests following what's done in `Crowdfunding` project:
  - A simple test checking the endpoints are correctly defined
  - A golden test to check the compiled plutus contract did not change, which is pretty useful to have in order to catch any kind of change that would break the script's definition hence its hashed value and address in the ledger
  - An emulator based test checking all transactions validate (note I witnessed the test being red when validator returns `False`!)
- Hitting a plutus compiler error while trying to compile the tests containing a call to `plutusCompile`:
  ```
  GHC Core to PLC plugin: E043:Error: Reference to a name which is not a local, a builtin, or an external INLINABLE function: Variable Hydra.Contract.$s$fFoldable[]_$cfoldMap
              No unfolding
  Context: Compiling expr: Hydra.Contract.$s$fFoldable[]_$cfoldMap
  Context: Compiling expr: Hydra.Contract.$s$fFoldable[]_$cfoldMap
                             @ Hydra.Contract.TransactionObject
  Context: Compiling expr: Hydra.Contract.$s$fFoldable[]_$cfoldMap
                             @ Hydra.Contract.TransactionObject
  ```
  Looking at https://github.com/input-output-hk/plutus/blob/master/doc/tutorials/troubleshooting.rst for potential solutions
- It would now be interesting to check the _outputs_ or the state of the ledger at the end of the tests execution.

## 2021-03-25

(AB) How are Plutus scripts actually "published" for use by cardano nodes to validate transactions?
- The [Alonzo](https://github.com/input-output-hk/cardano-ledger-specs/tree/master/alonzo/formal-spec) specifications says the scripts are part of the `TxWitness` structure which is part of the whole transaction. The transaction creator provides them in the form of a map from `ScriptHash` to `Script` which implies every transaction includes every script needed to validate inputs. This seems pretty inefficient in the long run but not a concern for us.

SN: Read the EUTXO paper (finally), my notes
- being more expressive, by supporting state machines seems to be a concrete goal of the extension
- two things are needed:
  + something to maintain state -> datum
  + enforcing the same contract code is used -> validator ensures tx output is again the same contract (or final) -> this is called _contract continuitiy_
- "validator implements the state transition diagram [..] by using the redeemer of the spending input to determine the transition that needs to be taken"
- every (non-function) type in the scripting language needs to be serializable
- the validity interval bounds time and allows full simulation -> to get an upper bound on script costs?
- outputs only contain hashes of validator and data to allow for _constant size outputs_ -> nodes keep the whole UTXO in memory
  + actual data and validator script is part of the spending transaction
- `TxInfo` derives some more info for convenience, like equality checks and identifying "own inputs"
- constraint emitting machines (CEM)
  + no initial state -> contract "should first establish some initial trust"
  + final state will not appear in the UTXO set
  + validator is derived from constraints the CEM transition "emits", which need to be satisfied and the goal state needs to be in the tx output
- weak bisimulation
  + models equivalencey of CEM semantic model and transactions on the chain
  + _weak_ means that unrelated transactions are admitted
  + was also done in Agda [here](https://github.com/omelkonian/formal-utxo/blob/a1574e685d5eef7bfa46ec14c877a20e00b0b8e5/Bisimulation.agda)
  + can we use something like this for the Hydra protocol (a concrete CEM state machine)?

#### Mob session

- Started using the [Plutus Playground](https://playground.plutus.iohkdev.io/) to experiment writing part of the OCV code, namely the `Close` function
- We made good progress fleshing out its on-chain contract, basically paraphrasing in code what's in the code
- Using plutus playground is still rough on the edges:
  - copy/pasting code to/from editor is painful (vim bindings didn't work)
  - Trying to reuse "native" `Tx` or `UTXO` from Plutus does not seem to work. although we would like to: It requires instances of `IsData` and `Lift` and trying to define those leads us into rabbit hole to define instances for everything inside the structure
  - Interpreter errors are somewhat daunting
  - Some functions (beyond complexity threshold?) require explicit `INLINABLE` annotation
- We identified some more primitives we need from Plutus library:
  - Serialise/hash any type for signatures verifications
  - Applying transaction to a set of UTXO and get a new UTXO or nothing back, eg. checking validity of transaction against some UTXO
  - Multisignature crypto primitives of course
- We attempted to write endpoints for _CollectCom_ and _Close_ in order to simulate a first transition of the state machine but did not succeed
  It seems like in the way endpoints are defined using `select` then the first one does not get invoked and does not generate a transaction, perhaps some form of optimisation?
- Follow-up before continuing tomorrow morning:
  - investigate local development and automated testing?
  - understand what's underneath the Plutus playground

_Meta-Remark_:
- SN noticed that leaving the mob session and coming back is tough, it's easy to lose track of what's going on
- (AB) It's fine to go slower when you rescind with the rest of the mob, and it usually helps clarifying things that were unclear, or ill defined, or hastily written, by challenging them.

## 2021-03-24

#### Hydra engineering meeting notes

- Walk through the example and checking our understanding of UTxO set being locked and transactions in the head are the same
- U_n is always describing the whole state
- Where is U_n stored?
  + Needs to go into a tx, without merkle trees this is likely big, but would be viable -> require decommit before it grows too big
  + **Security**: Not being able to fit is a security concern and MPT's are likely required for an MVP
  + Redeemer refers to the hash of UTxO set
  + UTxO is the "pre-image"?
  + Plutus is also doing this "under the hood", i.e. only keeping hashes in the UTxO
- Datums and validators are just hashes
- Why are PT threaded through and not burned in collectCom?
  + State thread token ST is basically all the PT together
  + Theoretically identical to burning PT in collectCom and minting a ST there
  + **However**: PT are also used in concurrent paths of more complicated protocol variants!
- Concurrent txs like the commits are likely not yet provided by Plutus library (it's StateMachine abstraction)
- Also: A round-robin commit protocol variant is possible, which does not require PTs.
- Has somebody ever tried to model things as validators and redeemers yet? -> No, this would be responsible by the "statemachine library"
- Additional resources
  + Two papers + [Agda source code](https://github.com/omelkonian/formal-utxo/tree/2d32)
  + [Statemachine module / library in Plutus](https://playground.plutus.iohkdev.io/tutorial/haddock/plutus-contract/html/Language-Plutus-Contract-StateMachine.html)

## 2021-03-23

#### AB understanding protocol versions

- Trying to draw the evolution of Hydra node state as transactions and snapshots are sent/received/processed
- There's a dissymetry in the protocol between TX and SN:
  - `reqTx` and `ackTx` can all be broadcasted with confirmation happending locally at each node when it receives all `ackTx` from other nodes
  - in the SN case, while `ackSn` can be broadcasted, it's only processable by the slot leader which implies the `confSn` is still needed
  - It Looks like it should not be the case, but what if an `ackSn` is received before the corresponding `reqSn`?
    This is possible if all nodes broadcast there ackSn to all other nodes upon receiving reqSn
    It's not a problem for transactions because when we receive an `ackTx` for a transaction we did not receive `reqTx` for, we can still proceed with signing as it's only the hash of the transaction we sign and we have it in the `ackTx` message
    It's unclear yet whether we can proceed in the same way for snapshots but it's probably the case
- Trying to understand the Head protocol with conflicts (section B.1 from [Hydra paper](https://eprint.iacr.org/2020/299.pdf))
  - The conditions are slightly different in the `reqTx` case: What if a node gets `ackTx` before `reqTx` for a given conflicting transaction, which is possible if the `ackTx` are broadcasted from all nodes?
  - the conflict resolution process in the paper is slightly obfuscated by the notations used, but the basic process is relatively straightforward: The snapshot leader discards all transactions he has
seen that conflicted with transactions he has _signed_ (and seen) and include the latter in the new snapshot. This implies followers might change their views of with transactions are seen/conflicting, replacing the ones they locally have with the leader's
- Couple of visual notes taken can be found here: https://miro.com/app/board/o9J_lP7xko0=/?moveToWidget=3074457356199967027&cot=14

#### Mob session

- Today we explored the problem domain using a "denotational design" inspired
  approach
- We went through diagrams and our current mind model of the problem domain by
  naming entities and giving / denoting a meaning to them using Haskell types
  and functions (signatures only)
- This worked great for the "pure logic" parts of the system, namely the hydra
  head protocol and it's input / output messages, as well as the ledger parts
- However, we may have dived to deep when we added drafts for monadic interfaces
  and how the protocol would be "driven" from the hydra network side etc.
- The result can be found in this
  [module](https://github.com/input-output-hk/hydra-node/blob/3b33752157bcce52d4eb6fab57458a8b20e7c460/hydra-node/src/Hydra/Model.hs)

## 2021-03-22

#### Mob Session

- We set off to share two pieces of information that were not already shared across the team
- First part of the session was to confirm we all understood what on-chain and off-chain transactions contained, going through a concrete example:
  - https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355789464390&cot=14 details the on-chain transactions
  - https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355793582624&cot=14 details the off-chain (eg. within Hydra head) transactions
- The question of fees (or rewards) surfaced again. It seems there are several possible ways of paying fees to ensure Hydra head makes on-chain progress
  - Fees could be applied to the initial set of UTXOs committed
  - Fees could be payed using some other sources (eg. preexisting addresses) by each node as they submit on-chain transactions
  - The [Hydra paper's](https://eprint.iacr.org/2020/299.pdf) appendix, section D.1, suggest incentivising Head parties by defining an amount of _reward_ as a parameter of the Head to be provided as part of initial commits
- MB noted that transactions must preserve monetary mass, eg. `inputs = outpus + fees` so the total amount of the _commit_ transactions must be carried over across all subsequent on-chain transactions
- The [Merkle-Patricia Tree](https://eth.wiki/fundamentals/patricia-tree) provides a compact way of carrying over the _state machine state_ until the final fanout transactions, which is needed for Hydra Head protocol to scale beyond a few dozen UTXOs
- Second part of the session was going over a draft [Storymap](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355623936585&cot=14)

#### SN Exploring transaction creation, signing and submitting

There are multiple ways to go about this in varying abstraction levels:
  - cardano-node / cardano-cli level using this [guide](https://docs.cardano.org/projects/cardano-node/en/latest/stake-pool-operations/simple_transaction.html)
  - using cardano-wallet / adrestia and the [HTTP api](https://input-output-hk.github.io/adrestia/docs/common-use-cases/how-to-make-a-transaction/)
  - using cardano-address, cardanox-tx and cardano-wallet [CLI tools]( https://github.com/input-output-hk/cardano-transactions/wiki/How-to-submit-transaction-via-cardano-tx-CLI)

I opted for the first one as a start, also because I had the cardano-cli already
built and a `cardano-node` running (but no `cardano-wallet`) server.
First, I created two key pairs for Alice and Bob, derived the payment address and checked utxo balances with:
```
mkdir alice
cd alice
cardano-cli address key-gen --verification-key-file payment.vkey --signing-key-file payment.skey
cardano-cli address build --testnet-magic 1097911063 --payment-verification-key-file payment.vkey > payment.addr
cardano-cli query utxo --testnet-magic 1097911063 --address $(cat alice/payment.addr)
```

After requesting funds from the testnet
[faucet](https://developers.cardano.org/en/testnets/cardano/tools/faucet/) with
an API key (shared via slack), assets showed up on the ledger:
```
                           TxHash                                 TxIx        Amount
--------------------------------------------------------------------------------------
84723d3033d03e4a0088dcc96d3db308bfe67b12a46bd351caa0958196917c2c     0        1407406 lovelace + 2 6b8d07d69639e9413dd637a1a815a7323c69c86abbafb66dbfdb1aa7
f8f2eeaa0a90c43eb55882d39ea770a49c028e2ee99e05b86a5945728464ab9c     0        1407406 lovelace + 2 6b8d07d69639e9413dd637a1a815a7323c69c86abbafb66dbfdb1aa7

```

Following the guide, I then set off to create a transaction to transfer `1 ADA =
1000000 Lovelace` from Alice to Bob. This was a bit tricky because the faucet
only distributes `~1.4 ADA` in one tx, thus requiring two tx inputs, and the
native tokens need to be preserved as well. So after some trial and error I came up with this transaction draft:
```
cardano-cli transaction build-raw \
  --tx-in f8f2eeaa0a90c43eb55882d39ea770a49c028e2ee99e05b86a5945728464ab9c#0 \
  --tx-in 84723d3033d03e4a0088dcc96d3db308bfe67b12a46bd351caa0958196917c2c#0 \
  --tx-out $(cat bob/payment.addr)+1000000 \
  --tx-out "$(cat alice/payment.addr) $((1407406+1407406-1000000-179845)) lovelace + 4 6b8d07d69639e9413dd637a1a815a7323c69c86abbafb66dbfdb1aa7" \
  --invalid-hereafter $((22040320+200)) \
  --fee 179845 \
  --out-file tx.raw

cardano-cli transaction sign \
  --testnet-magic $(cat db-testnet/protocolMagicId) \
  --tx-body-file tx.raw \
  --signing-key-file alice/payment.skey \
  --out-file tx.signed

cardano-cli transaction submit --testnet-magic $(cat db-testnet/protocolMagicId) --tx-file tx.signed
```

## 2021-03-19

- [Simple Head and Tail](./Simple-Head-and-Tail)

#### Mob Session

* Initial goal was to integrate our `ourobouros-network-framework` explorations into `hydra-node`, to explore how messages would flow between nodes, or at least between nodes
* I (AB) started trying to write a high-level (acceptance) test in `hydra-node` to express the behavior we wanted to implement, namely that:
  * Given two Hydra nodes HN1 and HN2 are connected
  * When a client post a "new transaction" (for now a simple string message) to HN1
  * Then the new "transaction" can be observed on HN2
* By writing such an acceptance test, the intent was to start exploring the system in an outside-in approach, discovering or inventing the needed interfaces while the system become more and more complex and we add features
* While discussing the approach it became clear we were not aligned on the overall structure of the system hence we backed out from coding and went back to the drawing board sketching how such a simple "transaction" would flow through the system
* This lead us to this architecture diagram: https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457356049646378&cot=14
  * It's focused on the components' interaction when a head is in `open` state. This highlights the fact the protocol handler evolves when the head's state changes according to the overall (on-chain) State Machine
  * While designing the head with a central _event queue_ from which _protocol handler_ threads pull events, it occured to us it might be more robust to let the _server_ components (both at the HN-to-HN and client interface) handle the complexity of managing thread pools and queues, and have the Head expose event handler as a "callback" with some synchronization mechanism (STM?) to update Head state
  * While obviously servers handle multiple concurrent connections, it's not clear how we can have our HN-to-HN server (or is it responder?) handle messages concurrently. Perhaps we can start single threaded and increasing messages handling concurrency later on?

## 2021-03-18

#### Mob session

* We explored the `ourobouros-network-framework` and `typed-protocols` by
  adapting the ping-pong example with our very own `FireForget` protocol.
* A client would just send messages at will in this setting and the server
  always receive anything what is sent to him (without producing an answer).
* We also made the example use duplex communication, i.e. both parties are
  initiators and responders (client and server)
* Next step: Define an interface as used by the "higher-level" logic (the "head
  protocol" itself) and which does not really care how things are broadcast.

## 2021-03-17

#### Hydra engineering meeting notes

* We started by going through communication examples, clarifications:
  - Ack is not a broadcast? Yes, it's rather a response to the request
  - NewTx is initiated by a client
* "Central coordinator" (protocol mode?):
  - a central coordinator does collect txs and gets them signed in batches
  - Aims to simplify protocol concurrency
* Duncan's intuition:
  - Broadcast everything is likely simplest
  - TxSubmission broadcast is resembling this the closest
  - Why not local tx submission:
    + resource use
    + better throughput with high latency -> sliding window-based -> pipelining
  - Keep track of pending Acks in the application logic
  - Point-to-Point is not suiting relayed network topology (because of the signing key)
* **If we broadcast everything we could skip the confTx / each node does it on their own**
  - Paper just assumed that we have point-to-point connections
  - Doing it this way is also mentioned in paper ([ePrint version, footnote 4 (page 21)](https://eprint.iacr.org/2020/299.pdf))
* What if we have two / multiple heads?
  - Multi-tenancy / re-using connections
  - Multicast vs. broadcast
* Manuel: more complicated logic on "Hydra head protocol" level incoming, and maybe not representable in a type-level modelling
* Duncan: Nothing in cardano right now is using addressing -> that could get complicated
* Tail protocol maybe gives rise to a different networking anyways (because it's highly asymmetric)
* Snapshotting can be seen as a (storage) optimization and an early prototype could work without it?
* Matthias Fitzi: Will put together a draft on the coordinated variant and also what we know of the tail protocol.


#### AB

- Some notes on formalising Hydra node's behaviour using [process calculi](./ProcessCalculus) ie. π-calculus.

## 2021-03-16

#### AB

- Some notes on [Constraint Emitting Machines](./EUTxO#constraint-emitting-machines)
- reading through Shelley presentation forwarded by RP :https://docs.google.com/presentation/d/1B3oMvI_fsp91W4zDo8lQKhAI48z0MkM4-ual89IjMUM/edit#slide=id.g720136a3f9_0_136
- reading  about EVM-as-a-Service on Cardano blockchain, RP identified it as potential use case for Hydra
  Also linked to https://eprint.iacr.org/2018/1239.pdf (Sidechains PoS)
  I don't get all the details esp, when it comes to ETH and ERC20 stuff, but I think I got the gist of it as it relates to Hydra:
  - The side-chain control committee could be made of Hydra nodes
  - The Hydra protocol would be used to pin-down some ADA/assets on one side, and transfer them on the other side
  - This must be done in both directions
  - The whole init/collectCom/close/fanOut protocol dance can be run on either chain if they both use (E)UTxO model
  - this implies the core Hydra protocol handler should be abstracted away from the details of the chain the transactions are built for
    - this means decoupling dependency to cardano-node libs for ledger representation and validation -> expose it through an API? have dedicated node running only for validation purpose on a single node network?
    - we need an abstract notion of UTxO and Tx, and Addresses., and....

#### SN

TIL how to determine closure size of a store path and how to get the store path for a `mkShell` derivation
```
λ nix-build --no-out-link shell.nix -A inputDerivation | xargs nix path-info -Sh
[...]
/nix/store/8mhi8q39mcv2sv5aqq3irki3r96864bl-hydra-node-env	   2.9G
```

#### Mob session

* We went through the ping-pong.hs example as copied into this repo. Discussed
  `connectTo`, codecs, the `Mux` and eventually went off talking about
  suitability of this network (protocol) stack and how "our" typed-protocol would look
  like.
* We came up with two more examples of messaging sequences on our Miro board
  [here](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355875476944&cot=14)
* We continued discussion about whether and how the
  `ourobouros-network-framework` and more specifically `typed-protocols` could
  help in facilitating this kind of communications.
* Verdict: We are not entirely sure, but the "full" communication flow can not
  be realized on the "protocol-level" as the `confTx` message shall only be sent
  when all `ackTx` have been seen (from multiple peers) -> this is likely in the
  "upper logic" layer. However we can imagine an "arbitrary message" protocol
  (on board) to side-step on the statefulness of typed-protocols, or use the
  Request-Response protocol for `reqTx`/`ackTx` and a Fire-Forget protocol for
  the single `confTx` message.

## 2021-03-15

(AB) Sketching happy path for the lifecycle of a Hydra node: https://miro.com/app/board/o9J_lP7xko0=/, to be discussed with the team later on once we have a better understanding of some foundational issues like networking or crypto?
Today's stuff:
- Living documentation reading group
- Short intro to some personal assistant tool
- More [reading/fiddling with network stack](./Networking)

Just discovered the Haskell way of encoding `impossible` cases:

```
  exclusionLemma_ClientAndServerHaveAgency :: State -> a -> Void
  exclusionLemma_ClientAndServerHaveAgency TokIdle tok = case tok of {}

```

SN: Had a look on nix flakes because it was mentioned as maybe relevant for our CI setup [on slack](https://input-output-rnd.slack.com/archives/CAP8NM7N0/p1615463305135500?thread_ts=1615390771.130300&cid=CAP8NM7N0)
* This [blog series](https://www.tweag.io/blog/2020-05-25-flakes/) and [the Nix wiki](https://nixos.wiki/wiki/Flakes) are good starting points
* In a nutshell: Flakes allows nix projects to refer to each other while keeping version pinning and bumping simple (using a lock file). Also it provides a (more) pure representation of what the project provides, which can be cached (no dependency on the current system etc.) aggressively. For example, this allows for a faster nix shell (which is called `nix develop` in the flakes capable `nix` pre-release).
* Also added a `flake.nix` to the hydra project to test things out. Partly following the haskell.nix [getting started for flakes](https://input-output-hk.github.io/haskell.nix/tutorials/getting-started-flakes/). Building and a basic development shell work, but failed to re-use cardano-node expressions (the irony.. but they also don't have a `flake.nix` so..)

We had a fruitful discussion and drawing session that lead us to clarify our understanding of how transactions and UTxOs from the mainchain and Hydra head where related (see [frame 1](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355789464390&cot=14) and [frame 2](https://miro.com/app/board/o9J_lRyWcSY=/?moveToWidget=3074457355793582624&cot=14))

Also, sketching out what to talk about on Wednesday?
- networking stuff
- out of the 3 head messages, one is "addressed", there's not hurt in broadcasting it too
- same requirements than cardano nodes? signing, transmission, diffusion
- privacy is conflicting with relaying, implies no TLS is possible if relaying through another node
  - privacy then means encryption of messages themselves, using some shared secret
- what if we need to address another specific party in the Hydra protocol?
  - scheme for addressing other peers
  - a given Head defines a specific set of parties which is a subset of hydra nodes running
  - not the same "diffusion" scheme as a blockchain
- Wednesday goal: What ourobouros-network can do for Hydra nodes?

## 2021-03-12

(AB): goals for today:
- [x] reading in progress on [Living Documentation](https://www.amazon.com/Living-Documentation-Cyrille-Martraire/dp/0134689321)
- [x] more reading on typed-protocols and ourobouros network stack. also looking at Duncan's videos
  - Notes from [watching Duncan's talk](./typed-protocols)
  - having a look at https://hydra.iohk.io/build/5657770/download/2/network-spec.pdf which is a semi formal presentation of the network layer details
  - having a look also at https://github.com/input-output-hk/ouroboros-high-assurance while the VM is building :)
    The syntax in Haskell seem pretty straightforward but most of the work happen in Isabelle with executable code to be generated to Haskell
- [x] scaffolding of hydra-node if time permits
- Also want to write an _Astonishment report_ about my first 2 weeks at IOG
- trying to speedup VM deployment by using cachix for nix-shell boot
  - added suggestions from  https://github.com/cachix/cachix/issues/52#issuecomment-409515133 to update cache after nix-shell but the effect is minimal
- still fiddling with yubikey/gpg-agent
- not a very productive day, lots of interruptions from environment

## 2021-03-11

Mob session on building our initial backlog:
- 5 minutes writing stickies on things we want/need/expect
- Round-robin explanations of stickies, grouping them together, possibly refining them
- group stickies
- add missing points?
- trying to identify actionable items

We create a storymap with "features" on one dimension and MoSCoW on the other:
- first putting features with dependencies on other teams/components, to identify potential needs, with a level of "scariness"
  - eg: multisignature is confusing, can be different things, Plutus contracts seems a big beast to tame, what about Alonzo transaction format, how much reuse can we have on Ourobouros Node-to-Node network machinery...
- then more features to flesh out the HN itself
- we'll maintain the map overtime, refining it as we learn more

wrapping up: selecting a ticket to do in next mobbing sessions:
- experiment with ourobouros
- write Plutus contracts
- write Alonzo transactions
- scaffold HN executable

Next:
- MB off Friday and Monday
- SN partly off on Friday, will do some reading and coding
- AB: reading on ourobouros and scaffolding HN executable

- Some [notes](./dep-typed-haskell) on [Dependently Typed Haskell in Industry](https://dl.acm.org/doi/10.1145/3341704)

## 2021-03-10

- Discussing the need of authenticated communication channels between Hydra peers.
    - From *Hydra: Head Protocol*, page 10:
      > _Each party [...] establishes pairwise authenticated channels to all other parties [...]. The parties then exchange, via the pairwise authenticated channels, some public-key material. This public-key material is used both for the authentication of head-related on-chain transactions that are restricted to head members [...] and for multisignature-based event confirmation in the head. The initiator then establishes the head by submitting an initial transaction to the mainchain [...]._
    - To which extend to members have to "know" each others beforehand?
    - Could the chain be used to establish the authenticated channels?
    - Does it matter to ensure with whom we're communicating? TLS could ensure that channels are end-to-end  encrypted, but can't enforce the other end of a TLS channel is one of the "expected" participant without central authority and TLS only.
    - Some similarities with multi-party wallets and multisig coordination servers, except that in the context of the wallet, sessions are very short-lived, and the coordination server is used as a middle-man.
    - Seems like many scenarios are possible, but understanding the use-cases is crucial here to conclude on _what_ needs to be done.

#### Technical Kick-Off Meeting

##### How much of Plutus do we need to run Hydra? What cryptographic primitives are needed, and are they available on Plutus?

:warning: Plutus is on the Critical Path
* Aggregate Multi-Signatures need to be validatable on the main chain (e.g. in the decommit phase). Is this possible in "non-native scripts"?
* Align release plans! Whatever is needed from Plutus would have to be stated and planned early in case any hard-fork is needed to bring new primitives.
*Next step*: list requirements / crypto we need
* There's a new cryptographer starting soon and dedicated to Cardano which we may bother to get some of the multisig implementation done. Duncan and Philipp are good points of contact.

##### Is Alonzo a strong requirement for Hydra?

* We definitely need Alonzo for realising the onchain part of Hydra. The full power of EUTxO with redeemers and validators is needed. In particular, we need Plutus contracts to be able to validate aggregated multi-signatures (which implies crypto primitives available in Plutus).
* The idea of a special-purpose on-chain language (e.g. monetary scripts) was mentioned, but getting such a special purpose language ready would actually take more time than getting Plutus out. Using a special purpose language may be a good, or not so good idea. We may start with Plutus to identify requirements for special purpose language.

##### Hydra node-to-node communication

* The question of privacy is quite important here because, the node-to-node protocols do not need privacy and do not need identity. So if needed, a lot of the networking stack would need to be re-implemented.
* Generic over "bearer" (could be encrypted e.g. over TLS)
* Confidentiality is a nice-to-have (not vital / minimum viable?)
* Privacy also suggests that there's no adversarial node in the group. Plus, the Hydra protocol wasn't thought with privacy in mind initially, so it may be risky to start introducing it now only to discover holes later.
* Ouroboros-network does already solve many problems w.r.t to broadcasting with non trivial broadcast strategy (i.e. not fully connected point-to-point broadcast). Leveraging this for Hydra could be beneficial. (edited)
* Connecting everybody with everybody is fragile but we could start with that? i.e. it can't hurt to overly connect to all peers, but think about have store/relay capabilities (as already solved in cardano node)
* Also: relaying

##### Use-cases?

* Head protocol = small group of parties
* Inter-bank communication / clearing
* Frequent B2B transactions
* We need a technical product manager.

##### How are the initial communication channels established?

* Using the chain for this is _plausible_ but slow-ish / expensive.
* The protocol itself is "fool proof" w.r.t to the channel establishment (every party must check the initial transaction). So there's a lot of freedom in how the initial phase is done and how the initial key material is exchanged.

##### Next meeting topics
* Detail discussion on re-use networking layer of Cardano Node
* Testing strategy as used on consensus layer

## 2021-03-09

SN: Review ledger-spec documents in search for tx validation
- started with the [shelley
  spec](https://hydra.iohk.io/build/5737203/download/1/ledger-spec.pdf)
- uses small-step structured operational semantics (SOS) rules in (labelled?)
  transition systems
- multi-signature scripts -> early (shelley) validation logic: single key, all,
  any, m of; recursive
- key evolving signatures (KES) -> static public key, but private key changes;
  is indexed by a number
- tx body: delegation certificates somhow related to Hydra cert `ξ`?
- **property:** preservation of value; needs to hold for ledger and actually
  "any part of cardano"
- thought: possible to re-use (multi-) signed tx-body / signature from Hydra on
  the main chain => isomorphism? (i.e. does the fully signed snapshot apply on
  main chain?)
  + What is the secret behind that `ξ` cert? maybe a shared key?
  + Who can finalize the head / fanout the funds on main chain?
  + is the fan-out tx already prepared (and signed by all parties) before
    starting head interaction?

AB:
- started writing some [notes on networking](./Networking) design document. TIL about _pipelining_ in the networking layer as an optimisation for a client to send several requests without waiting for each one's answer if the answer is implied by the protocol
- spent time fixing my gpg key configuration fiddling with publication on servers, subkeys revocation, gpg-agent forwardinv to remote host, yubikey, signing commits and emails. Might be worth a short blog post to summarize things
- MB shared some insights on tx validation:
  - looking at Alonzo code for validation script, not much different from MAry, Plutus support is not there yet and not feature addition to validation scripts.
  - we cannot define redeemer and validator in Mary. We could use Alonzo body in Hydra but there are irrelevant parts,. However the binary format leaves room for optional key/value pairs (see https://tools.ietf.org/html/rfc8610 for the CDDL specification)
- mob session:
  - got test passing by fixing the path to socket node when querying cli
  - improved the test to check the network is making progress which means getting the tip at different point in time (between slots)
  - ended up in a rabbit hole chasing dependencies when trying to use existing `ChainTip` type from cardano-api
  - we simply defined our own `Tip` type deserialised from JSON representation cardano-cli gives us back
  - tests were not working for SN and AB because we were using different cardano-cli, ie. the one from nix-shell while MB was using his local one: One point towards using nix-shell to provide uniform and consistent tooling across environments
  - it happense there was a change in the tip output format recently which explains the failure
changing our representation working. **Q: Is the cardano-api not versioned?**
- ended the day discussing coding standard for records and datatypes codecs

##### Hydra research meeting

- Discussion about research / engineering, splitting meetings, technical
  kick-off tomorrow creates precedent for an additional meeting
- Use #rnd-hydra slack channel to share things even though we might have two
  (weekly) meetings
- What is the tail protocol?
  + While in the head protocol every participant needs to be online and
    responsive, within the tail protocol there is an asymmetry where some
    parties are online (servers) and others may be partly offline (clients).
  + More dynamic, parties can join and leave
  + Might use threshold crypto (for what?)
- Various discussions points about research topics, formalizing things, possible
  increments and milestones for the implementation, how to approach it, MVP and
  "minimal viable protocol"
- Is multi-sig crypto available? "Has been done" .. but they seemed not so sure.

## 2021-03-08

(AB):
managed to get my mu4e for IOHK working, the issue with SMTP was:
- the communication was done in plain and then switcehd to STartTLS on port 587
- but the server only supports direct SSL communication on port 465
- Sebastian showed me the `smtpmail-stream-type` variable that must be set to `ssl` for proper channel to be setup
- need to set up/clean up PGP keys and configuring email signature: https://input-output.atlassian.net/wiki/spaces/HR/pages/824639571/Review+Setting+Up+Your+Work+Environment

#### Whiteboard session

We used the same Miro board as before, focusing on detailing the content of the hydra-node: https://miro.com/app/board/o9J_lRyWcSY=/

cardano-node is assumed to provide valid tx for HN to observe: => use node to client protocol

multisignatures:
- no implementation in cardano-node?
- we know it's doable even though we don't know pratically how to do it
- describe an interface for multisig and provide concrete implementation later on

isomorphism property:
- posting txs to the mainchain or posting txs inside a hydra head should be identical
- result (utxo, snapshots) should be identical

stating it somewhat more formally would be:
- **given** a set of parties A,B,C...
- a set of UTxOs pertaining to UA, UB, UC,...
- **when** parties produce a set of txs consuming those UTxOs U resulting in UTxOs U'
- **and** doing those txs through a Hydra head with commit U leads to U''
- **then** U' = U''

what are the requirements from mainchain to have hydra working?
- `init` => needs multiasset (to create non-fungible tokens and multiasset transactions)
- `collectCom` => creates new UTxOs attached to a particular script
- needs to check 6.3.1 section of the paper:
  - need to write Plutus SC for Close/Contest/Final
  - can we do that in Plutus?
- current validation scripts in cardano are very primitve: look for keys, time constraints wrt to slots
- can we do early validations without Plutus? e.g Shelley only
  - we can put the mainchain tx validation logic in the client
  - could even be possible using existing validation scripts?

#### 15:40

wrapping up:
- SN: we should focus on what's most risky, get an architecture spike. Get some feedback from Wednesday meeting with Manuel/Philipp
  target mob session in that direction
- MB: getting something running as quickly possible
  we have 1-2 months of leeway to experiment and explore
  later on more people will have a look, and want to see outcome
- AB: same
- SN: but we have the ability to define what our goals would be -> drive rather than be driven

2 main discoveries today:
- stating isomorphism property to drive our tests and development
- questions about mainchain readiness to handle verification requirements from Hydra txs

#### Research Seminar

getting from evidence based to High-assurance engineering
- important question for the whole indutry
- goals:
  - 1.000.000.000 users
  - 1.000.000 daps
  - 1000 businesses
  - 1 country using ADA as finance backend
general purpose platform for DeFi
- DSLs -> Marlowe
- playgrounds -> full SDKs
- sound cost model (tx fees, lots of debate in community)
- need Dist DB, dist storage, networking (with privacy preserving)
  - AI models integrated w/in ecosystem
Goal: The SOcial FInancial operating system of the world
- Catalyst effort, extending Cardano community
- Ouroboros Omega => unified PoS protocol (winning the PoS battle)
- Tokenomicon
  - decentralization economics design space
  - reward sharing schemes ---> full economics for custom projects
  - stablecoins
- Global Identity : One stop shop for identity services
- Democracy 4.0 => using Cardano as a service for affiliated systems using the tools Cardano provides
- Hydra: expand suite of protocols around Hydra
  - C/S applications can run on Internet --> can run over Cardano
  - Hydra head, tail around the corner
  - mantra: if it runs on the internet, it runs on cardano
  - provide the right dev env
- Inter-chain: trustless integration, side chains, transfer of value across chains
- Post-quantum readiness
  - extend crypto primitives


## 2021-03-05

SN shows us 2 proposals:
- commit message proposal
- blank line -> use formatter's rule
SN presenting what he did on Nix to fetch HLS from haskell.nix
- provide a way to maximize caching use from IOHK nix tool
- https://input-output.atlassian.net/wiki/spaces/EN/pages/718962750/IOHK+Research+Engineering+Seminar is where we should look at to get more information about nix
MB: we should configure hlint to define default qualified abbrvs

Coding session:
- fleshing out the test writing an action that `assertClusterIsUp`
  needs to talk to one node through its socket file, which means we need to have it available in `RunningNode` configuration
- closing in on having a cluster up and running, and checking one of the nodes is up
  we already wrote/stole a lot of code just to get that simple test running but it's certainly valuable as we are scaffolding the whole machinery to be able to run ETE tests
- test is running and we can see the nodes are up but it is failing!
  - we have an issue with configuration of log scribes from iohk monitoring fwk. Note that configuration is JSON which is easy to have wrong at runtime

### 11:42

wrapping up this morning's session:
- agreeing on using code formatting tool to stop discussions and bikeshedding on formatting
- reviewing the day
  - AB: more reading this afternoon, session was good
  - MB: questions about time allocation b/w the project and wallet
  - SN: good to have mobbing at the beginning esp. to lay the ground for teamwork
    - building something tangible
    - focus on whitboarding early next week to have something to show on Wednesday
- Friday is also a not-disturb day so good opportunity to write/think/experiment
- seems like everyone has good feeling about the team, the what/where/how

(AB): spent some time Friday afternoon tagging along in the weekly seminar about Þ-calculus where Wolfgang Jeltsch gave me a quick intro on the calculus: It's a process-calculus inspired by π-calculus but without replication and embedded using HOAS into a host language (eg. Haskell). Work is being done on formalising it in Isabelle/HOL, see https://github.com/input-output-hk/ouroboros-high-assurance/tree/thorn-calculus-preliminary for more details.
- Process calculi in general are interesting as a way to formalise distributed systems, and could be used in practice to define processes that would be used to generate traces for QuickCheck and then later on for formal proof.




## 2021-03-04

* We had another mob programming session where we added a test suite and started to reproduce the cardano cluster orchestration
* We also discussed the mob session itself and came up with something that could resemble our first development process in the current, exploratory stage / discovery phase of the project:
  1. We want to have a 3hour block every day where we are at least in the same room, or even program in this rotating driver pattern as a mob
  2. Any substantial progress or decisions we want to keep in the 3h block for now
  3. The remaining day (before and after) is about individual tasks, exploration and knowledge gathering
  4. We also discuss what each of us does in the individual time until the next session, i.e. we start and close the session with a daily stand-up

* (AB) some notes on today's and possibly other mob sessions' rule:
  1. use http://cuckoo.team/hydra-team as timekeeper, using 25' driving slots and rotating the keyboard
  2. code should compile before end of slot so that we can push for the other driver to pull
  3. code that's written but does not compile is simply reverted or stashed, waiting for next round
  4. when next driver starts, he/she pulls changes, possibly stashing/rebasing local changes from previous round

* interaction between `cabal.project` and `haskell.nix` infrastructure is confusing, we ended up ditching the latter atm for a direct `shell.nix` but this means we can no longer `nix-build -A local-cluster`
* we had some discussions about logging, there is a [iohk-monitoring-framework](https://github.com/input-output-hk/iohk-monitoring-framework) which is highly configurable and useful, if somewhat a bit complicated to use. wallet team wrote some wrapper code that simplifies things.
* setting some default-extensions and more ghc configs to simplify file
  * it's annoying cabal does not let you have a toplevel configuration for these things as `hpack` does
  * have a look at [cabal-fmt](https://github.com/phadej/cabal-fmt) project for possible solutions to this issue?
* stealing also ports allocation code from wallet too, but it would be useful to factor that out for reuse across projects
  * note: let's discuss with Prelude people to see if we can add standard stuff for assigning ports
* now needing to implement withBFT which is the interesting part: we need a genesis file and a bunch of configuration stuff about keys, consensus partameters and the like. going to generate a static file first and then later on implement that generation in Haskell code -> another thing that could be useful for reuse in other projects
  * we will fork cardano-node using basic [process](https://hackage.haskell.org/package/process-1.6.1.0/docs/System-Process.html). [typed-process](https://hackage.haskell.org/package/typed-process) looks cool but let's keep things simple_
  * Matthias tells us there's an "interesting" issue with process handling on Windows: The thread wrapping the process needs to be diffrerent from the main thread for interruption/terminiation to work. At the moment this fine as we will only run the cluster on linux even though we need to make hydra-node runnable on "any" OS
* Minor task to explore: how do we get the cardano-node executable for tests execution available in nix shell?

## 2021-03-03

* We discovered and quickly discussed existing [Coding Standards](https://github.com/input-output-hk/adrestia/wiki/Coding-Standards) and [Development Process](https://github.com/input-output-hk/adrestia/wiki/Development-Process) documents of the cardano-wallet/adrestia team; We will also create something like that (SN: but the process document rather in Confluence to have it visible to PM/PO?)
* SN proposed to have the logbook as a single page and use a table of contents to quickly jump to months instead of multiple pages -> accepted
* SN: I am reading up on extreme programming methods and practices as a potential lightweight agile process for our team
* Matthias gave us a tour of running local cluster as it's done in the wallet, going through various interesting configuration aspects
* started hacking on https://github.com/input-output-hk/hydra-node repository
* bootstrapped project from existing skeleton but it's way too complicated, esp. when it comes to nix

## 2021-03-02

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


(AB) went through the hydra paper again to refresh my memories (read it 2 months ago): The outline is relatively straightforward:
- a node initiate a head with some other parties by posting a tx with private tokens
- each participant commit some UTxO
- each participant post a tx "committing" some UTxO to be part of the head protocol's transactions
- leader node post a "collecting" transaction to consume the output of commit transactions and thus freeze the committed UTxOs for use in hydra
- nodes exchange txs using head protocol, acking and confirming them
- one node decides to close the head, posting a tx to the main chain with current (confirmed) state
- for some time, other nodes can post contest tx that incrementally add more (confirmed) state
- when timeout expires, initiator posts a fanout transaction consuming the committed UTxOs


start reading about cardano networking stuff, Duncan pointed me at what could be interesting for us:
Network docs:
https://github.com/input-output-hk/ouroboros-network/#ouroboros-network-documentation
Consensus docs:
https://github.com/input-output-hk/ouroboros-network/#ouroboros-consensus-documentation

miro board for today's whiteboarding session: https://miro.com/app/board/o9J_lRyWcSY=/
- defining I/O state machine from the point of view of various components of the system
- what about the OCV code? How is it implemented? **It's already there in the mainchain**
- snapshotting compresses the graph of UTxO, allows some form of privacy
- we don't validate TX in Hydra, we should make sure we keep isomorphic relationship between Hydra/Cardano processes; NOTE(SN): we do validate txs, but we should not re-implement the logic, but re-use; via library or IPC was quickly discussed
- what would be the kind of relationship between nodes and hydra

discussion about documentation. we all agree a lot of documentation explaining the _hows_ of a code is a smell.
 - how about using annotation plugins?
 - linking haddock test modules to source modules

plan for tomorrow afternoon:
- see what the wallet is doing
- introduction to how everything is connected
- write a scenario that would be relevant to hydra
- "import" some code into our repo to start with
- bonus point: understand how to run that in CI?
- https://github.com/input-output-hk/cardano-wallet/blob/master/lib/shelley/exe/local-cluster.hs#L87 is the executable used to start a local cardano cluster
- need to test that, it's part of the cardano-wallet repository.
- going to spin up a dev vm for testing this stuff

silly issue when trying to clone hydra-node repository: ssh picked up the key loaded in the agent which is my private key, even though I explicitly set a key to use for iohk repos
needed to run `ssh -v git@iohk.github.com` and see the following transcript to understand what was going on:
```
OpenSSH_8.1p1, LibreSSL 2.7.3
debug1: Reading configuration data /Users/arnaud/.ssh/config
debug1: /Users/arnaud/.ssh/config line 12: Applying options for iohk.github.com
...
debug1: Will attempt key: /Users/arnaud/.ssh/id_rsa RSA SHA256:XE1CloHF1Nn3DXAgu7lyS/e9VK/sLF8icp+GrwLCYD4 agent


debug1: Will attempt key: /Users/arnaud/.ssh/id_rsa RSA agent
debug1: Will attempt key: /Users/arnaud/.ssh/id_rsa_iohk ED25519 explicit
...
debug1: Offering public key: /Users/arnaud/.ssh/id_rsa RSA SHA256:XE1CloHF1Nn3DXAgu7lyS/e9VK/sLF8icp+GrwLCYD4 agent
debug1: Server accepts key: /Users/arnaud/.ssh/id_rsa RSA SHA256:XE1CloHF1Nn3DXAgu7lyS/e9VK/sLF8icp+GrwLCYD4 agent
...
```

IOHK is using buildkite for CI: https://buildkite.com/input-output-hk

## 2021-03-01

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
