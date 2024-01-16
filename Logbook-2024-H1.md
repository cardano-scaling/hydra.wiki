- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# January 2024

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

- Searching for some function to build the valid tx I noticed `buildRaw`.

- Now we get a little bit further but experience:

```
            "ApplyTxError [UtxowFailure (UtxoFailure (AlonzoInBabbageUtxoPredFailure (ValueNotConservedUTxO (MaryValue 3000000 (MultiAsset (fromList []))) (MaryValue 5000000 (MultiAsset (fromList []))))))]"
```

- After adding a change address and trying to make proper tx ins and outs this is the next error:

```
              "ApplyTxError [UtxowFailure (UtxoFailure (BabbageOutputTooSmallUTxO [((Addr Testnet (KeyHashObj (KeyHash \"6a5b0e318440410e891882a2f5b620f8df61a4d3574ea4a587a5aaab\")) StakeRefNull,MaryValue 0 (MultiAsset (fromList [])),NoDatum,SNothing),Coin 831830)])),UtxowFailure (UtxoFailure (AlonzoInBabbageUtxoPredFailure (ValueNotConservedUTxO (MaryValue 5000000 (MultiAsset (fromList []))) (MaryValue 6000000 (MultiAsset (fromList []))))))]"
```

- Increasing the amount of seeded lovelace for hydra internal walled fixes this
  issue and now the only thing that fails is the last check in the test where
  we want to assert that the UTxO we just created is adopted and can be queried
  from cardano-node. 
