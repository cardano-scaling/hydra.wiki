- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

# February 2026 

## 2026-02-04

## 2026-02-04

### SB on DeltaDeFi reported bugs

- Ok after some hurdles I finally got some useful logs.
- Seems the problem timeline is something like this: Deposit gets expired, in
the code we do not remove it from pendingDeposits, deposit was recovered, then
SideLoadSnapshot occurs in order to unstuck the head but , Node waits forever
in order to see expected deposit since there is a ReqSn with depositTxId which
we already recovered.
- After some time the node stops waiting on deposit and user does a new tx
which leads to ReqTx but no ReqSn.
- And the old ReqSn is still in flight with the recovered depositTxId.
- I found one line in code which is problematic - we insert into pending
deposits on DepositExpired. We should keep track of recoverable deposits
separately I think to avoid this problem.
- Off chain code/head logic is so convoluted and hard to follow when user
problems like this occur. I wish we could keep it more simple.
- I think one thing could be not to keep pending deposits so that we can
recover. If the user hits the api to recover some deposit we should not keep it
in pending deposits but try to recover using provieded txid. If the deposit was
already spend than they get an error and that is it - pending deposits are
reserved only for ones that are still pending so not expired.
- Right now I need to write a test that exposes this problem (needs to be on
top of 1.2.0 since that's what DeltaDeFi are using).
- Did this in BehaviorSpec where I issued a NewTx after a DepositExpired and
saw the problem where multiple ReqSn messages are sent with populated
depositTxId.
- Applied fix that Delta-DeFi came up with to remove depositTx from the
coordinated head state after seeing a deposit expired - still no green because
we have a snapshot in flight that should be discarded now when the deposit is
expired.
- How to actually discard a snapshot that was already signed by participants? I
think something similar to SnapshotSideLoad should work out.
- Since it is tricky to capture all of the logs in BehaviorSpec I committed
just the failing test and want to reproduce the same error in e2e tests as
well. There I should be able to see more logging that is relevant.
- It might be tricky to write a test for DepositExpired - I see there are none
so far :sad-face
- We need to make sure we can run our e2e tests on different networks in order
to make sure all is working in the real world as well.
- It is hard to reproduce this bug on e2e. I need to have
`SnapshotRequestDecided` but on chain Tick (I think) since we also emit the
same message on AckSn handling. All of this is triggered on DepositActivated it
seems so very hard to come to the same setup (need to think about it).
- So there is ReqSn and AckSn in the logs for snapshot number 21 which contains
depositTxId. Then CommitApproved (for another deposit) so it seems there are
multiple deposits flying around.
- This will be very hard to reproduce since I need to have a snapshot in flight
when DepositExpired message is seen.
- Perhaps I could add some code for the node to ignore certain snapshot in
order to reproduce this?
- Seems like it is not that easy...
- Jackal mention they do IC -> ID -> IC -> ID -> IC fails so prehaps tomorrow I
try that order (and try to run it on preprod since devnet is soo fast)
- Oh another idea, slow devnet up by fiddling with the configuration?

##  2026-02-03

## SB on Time on L2

- We have two users reporting bugs with time validity on L2 transactions.
- One user might be just affected by this because of the offline Hydra node
while another one is claiming the slots on L2 are not correct therefore his
contract fails while doing L2 tx.
- I wanted to include aiken vesting contract (since thats what one of the users
used) into our testing toolchain but running into problems when trying to
commit the script UTxO into a Head:
```
ScriptFailedInWallet {redeemerPtr = \"ConwaySpending (AsIx {unAsIx = 1})\", failureReason = \"ValidationFailure (WrapExUnits {unWrapExUnits = ExUnits' {exUnitsMem' = 0, exUnitsSteps' = 0}}) (CekError An error has occurred:\
The machine terminated because of an error, either from a built-in function or from an explicit use of 'error'.\
Caused by: unBData\
             (Constr 0\
                [ Constr 0\
                    [ List\
  [ Constr 0\
                            [ Constr 0\
                                [ B #44d2f08229825ba3a3e260ecd2dcc9ac0af4da6462bcf5f435d0b0ccca90dbce\
                         , I 1 ]\
                            , Constr 0\
                                [ Constr 0\
                                    [ Constr 1\
                                        [ B #c8a101a5c8ac4816b0dceb59ce31fc2258e387de828f02961d2f2045 ]\
                                    , Constr 1 [] ]\
                            , Map\
                                    [ (B "))

```
- This is how the commit tx looks like before going into the wallet:
```
"0ac5466e63ef9527dfff23f485c3d1a10cc10d04f3e3f38275a2676602b9e18b"

== INPUTS (2)
- 44d2f08229825ba3a3e260ecd2dcc9ac0af4da6462bcf5f435d0b0ccca90dbce#1
      ShelleyAddress Testnet (ScriptHashObj (ScriptHash \"c8a101a5c8ac4816b0dceb59ce31fc2258e387de828f02961d2f2045\")) StakeRefNull
      1293000 lovelace
      1 d0786d92892d904ae16c775e85648c6cb669bd053bfed39c746c06ab.f8a68cd18e59a6ace848155a0e967af64f4d00cf8acee8adc95a6b0d
      TxOutDatumInline \"0xd0786d92892d904ae16c775e85648c6cb669bd053bfed39c746c06ab\"
      ReferenceScriptNone
- 60d7f7796929f70379696147009478a6df0f1439d39b8bd2a8f5ea4df84a0101#0
      ShelleyAddress Testnet (ScriptHashObj (ScriptHash \"e8b53932e4a43630bed3893f186fe9e8a8391f45d951af082a726e4b\")) StakeRefNull
      7000000 lovelace
      TxOutDatumInline [0,[100,\"0x69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8\",\"0x69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8\"]]
      ReferenceScriptNone

== COLLATERAL INPUTS (0)

== REFERENCE INPUTS (1)
- df4967ec1d8358b1a4372d73880e85ed0cfa5d10428849fe93c276fa629ea781#0
      ShelleyAddress Testnet (ScriptHashObj (ScriptHash \"6a09cb22defaf4a96a6be1ef6c07467ac9923d1750a79214a06c503a\")) StakeRefNull
      12352460 lovelace
      TxOutDatumNone
      ReferenceScript PlutusScriptLanguage PlutusScriptV3 \"c8a101a5c8ac4816b0dceb59ce31fc2258e387de828f02961d2f2045\"

== OUTPUTS (1)
Total number of assets: 2
- ShelleyAddress Testnet (ScriptHashObj (ScriptHash \"61458bc2f297fff3cc5df6ac7ab57cefd87763b0b7bd722146a1035c\")) StakeRefNull
      8293000 lovelace
      1 d0786d92892d904ae16c775e85648c6cb669bd053bfed39c746c06ab.f8a68cd18e59a6ace848155a0e967af64f4d00cf8acee8adc95a6b0d
      TxOutDatumInline [0,[\"0xd5bf4a3fcce717b0388bcc2749ebc148ad9969b23f45ee1b605fd58778576ac4\",[[0,[[0,[\"0x60d7f7796929f70379696147009478a6df0f1439d39b8bd2a8f5ea4df84a0101\",0]],\"0xd8799fd8799fd87a9f581ce8b53932e4a43630bed3893f186fe9e8a8391f45d951af082a726e4bffd87a80ffa140a1401a006acfc0d87b9fd8799f1864581c69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8581c69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8ffffd87a80ff\"]]],\"0xd0786d92892d904ae16c775e85648c6cb669bd053bfed39c746c06ab\"]]

== TOTAL COLLATERAL
TxTotalCollateralNone

== RETURN COLLATERAL
TxReturnCollateralNone

== FEE
TxFeeExplicit ShelleyBasedEraConway (Coin 0)

== VALIDITY
TxValidityNoLowerBound
TxValidityUpperBound ShelleyBasedEraConway Nothing

== MINT/BURN
0 lovelace

== SCRIPTS (1)
Total size (bytes):  2622
- Script (ScriptHash \"e8b53932e4a43630bed3893f186fe9e8a8391f45d951af082a726e4b\")

== DATUMS (1)
- \"d1120c6cb2453a0cc4b6fc6dd19f6bea76b779a3399450560aff181fe5f658bd\"
  [0,[100,\"0x69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8\",\"0x69830961c6af9095b0f2648dff31fa9545d8f0b6623db865eb78fde8\"]]

== REDEEMERS (2)
- ConwaySpending (AsIx {unAsIx = 0}) ( cpu = 0, mem = 0 ) 
  [1,[[[0,[\"0x60d7f7796929f70379696147009478a6df0f1439d39b8bd2a8f5ea4df84a0101\",0]]]]]
- ConwaySpending (AsIx {unAsIx = 1}) ( cpu = 0, mem = 0 ) 
  [0,[]]

== REQUIRED SIGNERS
- \"f8a68cd18e59a6ace848155a0e967af64f4d00cf8acee8adc95a6b0d\"

== METADATA
TxMetadataInEra ShelleyBasedEraConway (TxMetadata {unTxMetadata = fromList [(55555,TxMetaText \"HydraV1/CommitTx\")]})


```
- So it looks like commit tx was assembled and then when we want to balance it
there is an error with deconstructing the Data for redeemer pointer 1, this
one:
```
  - ConwaySpending (AsIx {unAsIx = 1}) ( cpu = 0, mem = 0 ) 
  [0,[]]

```
- I made sure the vesting validator returns true always but perhaps there is
some bug in constructing the commit and mangling the redeemers which is what we
do there.
- What is weird I get unBData errors by using datum hashes and also inline
datums.
- I'll try quickly to replace the aiken datum with something simple and see if
that solves the issue. I don't think it should since I am already able to
create a vesting output and now when I want to commit it to Hydra all of this
happens. Nope.
- Leaving this for now since I don't want to waste time doing this when we
don't know for sure time reporting has a bug. Revisit later if need be.


# January 2026 

## 2026-01-27

### SB on tx validity ranges on L2

- We have a user that fails to submit L2 tx because of errors in the tx validity (they are spending the script utxo on L2 and the script checks the validity range of a tx)
- We also have TinyCat report similar issue which was resolved by providing an endpoint which returns the head initialization time. Than he uses this info in order to calculate 
the tx validity which indicates some sort of bug in Hydra.
- I'll try to follow the code path and see what happens when we receive a `NewTx` client input:
  
```

on NewTx calls onOpenClientNewTx 
onOpenClientNewTx is called from handleClientInput 
handleClientInput is called from updateSyncedHead
updateSyncedHead is called from update where the current slot we get from NodeInSync message

``` 
So it seems like when we emit NodeInSync message the reported slot is somehow depending on the head initialization.
- I can't tell just from looking at the code where the bug is. It is probably better to try and write a test that exercises script utxo spending and observe the 
slot behavior.


### SB on unstable incremental commit processing 

- I should look at this one as the most urgent thing https://github.com/cardano-scaling/hydra/issues/2446 
- This happens on some stress tests when there are many `NewTx's` sent out while doing a incremental commit in between. Then version mismatch prevents new snapshots from being created and the Head is stuck.
- We bump the version upon observing increment tx and if there is a `ReqTx` before this version bump and a `ReqSn` right after then the snapshot version is not in line and the head is waiting forever to create a new snapshot.
- We can of course fix this but the real question is what would be the most elegant and secure fix?
- I think I should reproduce this first locally with the instructions NS provided which are:
```
nix run .#demo
commit on alice, nothing on bob, carol
run hydra-txn-respender for alice
increment on bob
waitobserve picked up commit
head stalled; 
mismatch around requestedSnapshot 
```
- I thought I could write a test in the BehaviourSpec but we don't get to control network messages there. It would be useful to have a test suite capable of saying _when you see ReqTx do this_.
- Instead I wrote a e2e test that spamms the L2 with txs and when doing incremental commit my hope is to see a stuck snapshot.
- Indeed we don't see any confirmed snapshot after `CommitFinalized`. I'll check the logs to see if spamming of txs continues after the deposit so that the next snapshot should be produced.
- Seems like spamming doesn't work, I see only one NewTx. I would need to chain txs for this to work out.
- There is a function `respendUTxO` I could use.
- I see...the function waits for `SnapshotConfirmed` which is not what I want.
- I am able to spam hydra-node with `NewTx` messages but what I also want it to see some of them after the deposit.
- Perhaps I need to do a incremental commit concurrently?
- Trying this I still don't see a valid tx after the increment, probably need to find a way to update the utxo I am trying to spend. What happens if I use different keys for new tx and deposit? Surely I can spend part of the head UTxO? Hmm...I think when applying the txs 
we take into account the complete UTxO so the next tx after deposit is invalid if I am spending just part of it?
- I will try to catch the exception that comes from waiting on `TxValid` and retry to see if I get the updated snapshot utxo info to spend it.
- I still can't get to what I want which is to keep sending bunch of txs and in the middle do just one deposit and assert we get to a snapshot with version 1.
- Using `forkIO` to run two actions in a backgroung threads produces better results. Test fails while waiting to see a snapshot with version 1 now but I see `TxValid` messages after the deposit was made.
- In the logs I see `SnapshotConfirmed` just fine but in the test the assertion fails...
- Switched things around since I noticed after the deposit `getSnapshotUTxO` returns the correct utxo but I can't get to `TxValid`.
- My problem seems to be that after a deposit I can't get to see `TxValid` again even if I try to re-spend the Head UTxO (so not confirmed snapshot utxo).
- I think I have spent enough time trying to reliably setup a test case to reproduce this issue but it seems I am not able to do it.
- This happens (I think) because of async exception happening when waiting on TxValid after a new deposit.
