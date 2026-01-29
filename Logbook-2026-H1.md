- [What ### is this about?](./Logbook)
- [Older entries](./Logbook#monthly-index)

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
