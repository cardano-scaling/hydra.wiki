- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# January 2025

## 2025-01-21

### SB on stake certificate registration

- I created a relevant issue to track this new feature request to enable stake
certificates on L2 ledger. 
- Didn't plan on working on this right away but wanted to explore a problem
with `PPViewHashesDontMatch` when trying to submit a new tx on L2.
- This happens both when obtaining the protocol-parameters from the hydra-node
or if I query them from cardano-node (the latter is expected to fail on L2
since we reduce the fees to zero)
- I added the line to print the protocol-parameters in our tx printer and it
seems like `changePParams` is not setting the protocol-parameters correctly for
whatever reason:
  
```
changePParams :: PParams (ShelleyLedgerEra Era) -> TxBodyContent BuildTx -> TxBodyContent BuildTx
changePParams pparams tx =
  tx{txProtocolParams = BuildTxWith $ Just $ LedgerProtocolParameters pparams}
 
```

-  There is `setTxProtocolParams` I should probably use instead.
- No luck, how come this didn't work? I don't see why setting the
protocol-parameters like this doesn't work.... 
- I even compared the protocol-parameters loaded into the hydra-node and the
ones I get back from hitting the hydra-node api and they are the same as
expected
- Running out of ideas

## 2025-01-20

### SB on looking at withdraw zero problem

- I want to know why I get mismatch between pparams on L2? 
- It is because we start the hydra-node in a separate temp directory from the
test driver so I got rid of the problem by querying hydra-node to obtain L2
protocol-parameters 
- The weird issue I get is that the budget is overspent and it seems bumping
the `ExecutionUnits` doesn't help at all. 
- When pretty-printing the L2 tx I noticed that cpu and memory for cert
redeemer are both zero so that must be the source of culprit
- Adding separately cert redeemer fixed the issue but I am now back to
`PPViewHashesDontMatch`.
- Not sure why this happens since I am doing a query to obtain hydra-node
protocol parameters and using those to construct the transaction.
- Note that even if I don't change protocol-parameters the error is the same
- This whole chunk of work is to register a script address as a stake
certificate and I still need to try to withdraw zero after this is working.
- One thing I wanted to do is to use the dummy script as the provided Data in
the Cert Redeemers - is this even possible?

## 2025-01-08

### SN on aiken pinning & cleanup

- When trying to align `aiken` version in our repository with what is generated into `plutus.json`, I encountered errors in `hydra-tx` tests even with the same aiken version as claimed.

- Error: `Expected the B constructor but got a different one`

- Seems to originate from `plutus-core` when it tries to run the builtin `unBData` on data that is not a B (bytestring)

- The full error in `hydra-tx` tests actually includes what it tried to `unBData`: ``` Caused by: unBData (Constr 0 [ Constr 0 [ List [ Constr 0 [ Constr 0 [ B #7db6c8edf4227f62e1233880981eb1d4d89c14c3c92b63b2e130ede21c128c61 , I 21 ] , Constr 0 [ Constr 0 [ Constr 0 [ B #b0e9c25d9abdfc5867b9c0879b66aa60abbc7722ed56f833a3e2ad94 ] , Constr 1 [] ] , Map [(B #, Map [(B #, I 231)])] , Constr 0 [] , Constr 1 [] ] ] , Constr 0 .... ``` This looks a lot like a script context. Maybe something off with validator arguments?

- How can I inspect the uplc of an aiken script?

- It must be the "compile-time" parameter of the initial script, which expects the commit script hash. If we use that unapplied on the transaction, the script context trips the validator code.

- How was the `initialValidatorScript` used on master such that these tests / usages pass?

- Ahh .. someone applied the commit script parameter and stored the resulting script in the `plutus.json`! Most likely using `aiken blueprint apply -v initial` and then passing the `aiken blueprint hash -v commit` into that.

- Realized that the `plutus.json` blueprint would have said that a script has `parameters`.
