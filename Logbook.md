This page records a log of the team’s work, thinking, discussions, pains, joys,
events, and experiences that happen on a daily basis. It’s supposed to be a kind
of [Stream of
consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can
later be searched, analyzed, reviewed in more formal retrospectives.

Rules:
- Log days in reverse chronological order, recent first
- When month is over, extract entries to a `Month-Year.md` page and add link to it on this page to make it easier to navigate
- Move (and link) recurring sections to relevant dedicated pages, currently:
  - [Graveyard](./Graveyard) for archiving part of Miro board, or actually anything else
  - [Retrospectives](./Retrospectives) for retrospective meetings' minutes

- [August 2021](#august-2021)
- [July 2021](./July-2021)
- [June 2021](./June-2021)
- [May 2021](./May-2021)
- [April 2021](./April-2021)
- [March 2021](./March-2021)

# September 2021

## 2021-09-15

#### Engineering Meeting

* Presentation of early benchmark results
  - Evolution of plots and performance over time
  - Effect of various dimension (number of nodes, generator type)
  - We have 2 generators currently, a "standard" one which uses ledger's genTx producing "large" transacions and growing UTXO set, and a "constant" one that produces micro-payments like transcations (one input, one output) and keeps UTXO set constant
* Discussion:
  - Suggestion: Do a heap profile of each nodes, does not require recompilation with profiling enabled
  - "Fractal benchmark":: SN can't reproduce behaviour of simple txs over ouroboros network, so perhaps an artifact of a single run ona specific machine?
  - Could be good to run on bare metal to get some real benchmarking, but virtualised environments are somewhat consistent with probable deployment model
  - We should take some time with Marcin to check we are not doing something stupid in the protocol layer
  - Question: Why does the performance seems to degrade over time? => we don't know (yet), requires more investigation
  - Extract some info from RTS from the nodes and use embedded Prometheus server to get data at regular interval
* Discussion about PAB vs. direct interaction with the chain:
  - Review with Marcin how to integrate with NodeClient protocol for the purpose of testing direct submission of txs to the chain
  - Also have a look at how Plutus implements [Mock chain server](https://github.com/input-output-hk/plutus/blob/master/plutus-pab/src/Cardano/Protocol/Socket/Mock/Server.hs#L1)
  - We want to get something running sooner, it's tactical decision for short-term unblock us
  - PAB has taken a while to build because it's actaully complex, and deals with a lot of intrisic complexities of the chain (and node was also a moving target...)
  - Once PAB is ready we will have an easier time because dev will be user-driven
  - Even if we get it running now with the "direct" approach, it does not mean we won't be using the PAB (as-a-library) for production later

## 2021-09-14

#### AB Solo

* Finish reading [ACE Paper](./ACE)

## 2021-09-13

#### AB - Benchmarks

I would like to count the UTXO set size after each transaction, then correlate that with the transaction confirmation time (or ReqTx time?) to check if this shows any correlation with the latency increase.

I now have a list of txId/utxo size pairs, now need to correlate that with the time the transaction was confirmed.
Need to have a table of list of tx ids with confirmation time from the `SnapshotConfirmed` message

Struggled a bit with jq syntax to extract timestamp for each transction in the `confirmedTransactions` field of a snapshot confirmed message but turns out it's pretty simple:
```
$ cat log.1 | grep ProcessedEffect | grep SnapshotConfirmed | jq -cr '{ts:.timestamp, txs: .message.effect.serverOutput.snapshot.confirmedTransactions[]}' | jq -cr '[.txs, .ts] | @csv'
```

The `confirmedTransactions` array is actually "flattened" and one record is generated per element.

Trying to map UTXO over time, I messed up with the logic: I need to apply the list of transaction in the order of their confirmation to keep track of the growth of UTXO se over time ; instead I simply concatenated the list of transactions in the dataset which does not make sense. The confirmation time for each tx is good however, need to sort the file on this.

Wrote a small haskell program to extract the information I need from the `dataset.json` file and the `confirmed-txs.json`, namely the size of UTXO per transaction confirmed ordered by time.
* Then I can produce a time series for the size of UTXO set with:
  ```
  cat utxo-size.json | jq -cr '.[] | @csv' > utxo-size.csv
  join -t ',' utxo-size.csv confirmed-txs.csv  | cut -d ',' -f 2- | tr -d \" | awk -F ',' '{ print $2, $1 }' | sort > utxo-time
  ```

Now trying to run a benchmark with a _different_ transaction set, namely one where the UTXO set does not grow over time.
* Struggling to get the API rights to generate a sequence of transcations that cycle among aUTXO set.
* In the `Cardano` module we use `Crypto.Ledger.Keys` but this is not in the `cardano-api` which has different types, ended up exposing a function to extract verification key from keypair as I need the former to generate UTXO, and the latter to generate addresses in transactions.
* Trying to leverage what @KtorZ did for the TUI, generating keys, addresses and specific UTXO set, but working with the API to eg. select a random UTXO from a list of UTXOs is very annoying
* Trying another approach: Start with a single UTXO, a single key pair, and then consume the UTXO producing the same UTXOs, sending to a new key pair. It seems to work but I still have errors when running the property test, seems like the values are not correctly conserved...
* Turns out the error was I was trying to apply the transactions in the wrong order using `foldr` instead of `foldl'`
* Now I get another error with some UTXO being too large, trying to trim that down to some manageable size.

Finally managed to run a benchmark with a constant UTXO set size:
```
Writing results to: test-bench-constant/results.csv
Confirmed txs: 18000
Average confirmation time: 6.724038065066666e-2
Confirmed below 1 sec: 100.0%
```

#### Catchup w/ Team

What's missing for demo?
* Sending native assets
* Showing the 3 clients opened in the head
* Explaining use of test faucet + use of addresses representing each party
* 2 lists of things in the Head: Connected nodes + hydra keys in hydra heads
  * use address instead of peer to send UTXO to? + alias
* We send only a part of the UTXO
  * Pb: There are 4 addresses instead of 3
* Show list of head participants using Hydra public keys w/ colors
* Showing the final UTXO set after closing
* Identifying parties, passsing key pair to the exec for the head
* Initial addressses for the head are generated from the port only (which are all the same which is weird...)

#### SN - Working on TUI

* Picked up on the "aliased Party" branch and implemented an optionally aliased `Party` type
  + `Ord` instance problems + tests
  + `Show` instance which prefixes `alias@` and uses hex encoding on the verification key
  + `ToSON` dropping `alias` when `Nothing`

* Have the node alias `me` and `otherParties` when loading keys from file
  + Heuristic to only alias when files start with a letter
  + Leaves `Party` in end-to-end tests unaliased (otherwise we would need to carry around the names in our instrumentation)

* Show the list of `Party` using the new format in the TUI now

* Noticed that the TUI was refactored into `data State = State { ..., clientState :: ClientState}` with `data ClientState = Connected | Disconnected`, which is exactly what I avoided initially -> need to discuss this

* How to get the `me :: Party` on the client side?
  + Thought about different ways to do this:
    - Simply add a `me :: Party` to `ReadyToCommit {parties :: Set Party, me :: Party}` -> this provides us with enough info at the right point in time, which we can keep around while the head is open
    - Add a new ServerOutput `NodeInfo { me :: Party }` .. maybe also including a `version :: Version` etc.
      + This could be sent as some kind of "greeting" to each connected client as the first output in history
      + A corresponding `GetNodeInfo` input which fetches this information
  + Intially thought of option one being easiest, but changing `ReadyToCommit` to be node-specific is a PITA for tests
  + Option 2 with the latched greeting was easy to achieve and has a taste of old-school protocols
  + API server tests are obviously failing, could fix most.. but one was puzzling me and no time to fix now (sorry)

* Finally, the client-side can now store the public key of the connected node and we can generate Utxos and addresses from that, instead of a port or other info
  + This essentially means we would want to `Party -> CardanoKeyPair` and `Party -> Utxo`
  + Moved the "fauceting" and "credential conversion" into `Hydra.Ledger.Cardano` as it requires now to deconstruct the `Party`'s `VerKeyMockDSIGN` to get our hands on a suitable seed for crafting cardano credentials -> `hydra-node` seemed to be a better place for this than the TUI

* Handling the `Greeting` was trivial, but the fact that `me :: Mabye Party` is messing up quite a lot of the code

* Some final more polishing / experiments in highlighting "us" and "own addresses"

## 2021-09-12

#### AB - More analysis of benchmark run

Extracting siez of UTXO set from [reduced log](https://github.com/input-output-hk/hydra-poc/blob/abailly-iohk/log-simplifier/local-cluster/exe/log-filter.hs):
```
$ cat log.1 | grep HeadIsFinalized | jq '.message.effect.serverOutput.utxo | keys' | wc -l
```

Extracting length of processed snapshots:
```
cat log.1 | grep ReqSn | grep NetworkEvent | grep ProcessedEvent | jq -r '[.timestamp, (.message.event.message.transactions| length)] | @csv' | tr -d \" > snapshot-length.csv
```

Extracting timings for `ReqSn` start and stop:
```
$ cat log.1 | grep ReqSn | grep NetworkEvent | grep 'ProcessingEvent' | jq -r '[.message.event.message.snapshotNumber, .timestamp] | @csv' | tr -d \" > snapshot-processing.csv
$ cat log.1 | grep ReqSn | grep NetworkEvent | grep 'ProcessedEvent' | jq -r '[.message.event.message.snapshotNumber, .timestamp] | @csv' | tr -d \" > snapshot-processed.csv
$ join -t ',' snapshot-processing.csv snapshot-processed.csv > snapshot-time.csv
```

##### Extracting times for `AckSn`.

The idea is to compute the time span between the first processing event for an ack and the last processed:
```
$ for i in {1..6}; do cat log.1 | grep AckSn | grep NetworkEvent | grep ProcessingEvent | jq -r "select (.message.event.message.party == $i) | [.message.event.message.snapshotNumber, .timestamp] | @csv" | tr -d \" > processing-ack-$i.csv ; done
$ for i in {1..6}; do cat log.1 | grep AckSn | grep NetworkEvent | grep ProcessedEvent | jq -r "select (.message.event.message.party == $i) | [.message.event.message.snapshotNumber, .timestamp] | @csv" | tr -d \" > processed-ack-$i.csv ; done
join -t ',' processing-ack-1.csv processing-ack-2.csv | join -t ',' - processing-ack-3.csv
```

What I want is the `ack-sn.csv` file that looks like:

```
2021-09-10T16:33:28.664Z,118
2021-09-10T16:33:28.912Z,194
2021-09-10T16:33:29.141Z,136
2021-09-10T16:33:29.347Z,108
2021-09-10T16:33:29.598Z,149
2021-09-10T16:33:29.816Z,59
2021-09-10T16:33:30.066Z,145
2021-09-10T16:33:30.424Z,349
2021-09-10T16:33:30.629Z,186
2021-09-10T16:33:30.867Z,130
```

To produce it from the logs was somewhat painful though:
1. Aggregate timings for `AckSn` events processed for each node, grouped by `ProcessingEvent` and `ProcessedEvent`, in a JSON array,
2. Load the array (in my case using  `nodejs`) and extract the _minimum_ of start time and the _maximum_ of stop time,
3. Compute the different between the two and produce a file with x value being the end time, and y value being the total latency for Acking a snapshot.

Joining all AckSn timings:

```
join -t ',' processed-ack-1.csv processed-ack-2.csv | join -t ',' - processed-ack-3.csv | join -t ',' - processed-ack-4.csv | join -t ',' - processed-ack-5.csv| join -t ',' - processed-ack-6.csv > processed-ack-all.csv
join -t ',' processing-ack-1.csv processing-ack-2.csv | join -t ',' - processing-ack-3.csv | join -t ',' - processing-ack-4.csv | join -t ',' - processing-ack-5.csv| join -t ',' - processing-ack-6.csv > processing-ack-all.csv
join -t ',' processing-ack-all.csv processed-ack-all.csv > ack-all.csv
```

Then I manually transformed this file back to JSON in Emacs :( before processing its content in node.
Here is the JS script to produce a JSON that contains the above data:

```.js
const fs = require('fs');
const ack = fs.readFileSync('ack-sn.json');
const d = JSON.parse(ack);
const ts = d.map(arr => [arr[0]].concat(arr.slice(1).map(d => new Date(d).getTime())));
const minmax = ts.map(arr => [arr[0],Math.min(...arr.slice(1,6)), Math.max(...arr.slice(7))]);
const sntime = minmax.map(arr => [new Date(arr[2]),arr[2] - arr[1]]);
fs.writeFileSync('ack-sn.json',JSON.stringify(sntime));
```

Then producing a CSV for plotting with gnuplot amounts to:

```
cat ack-sn.json | jq -rc '.[] | @csv' | tr -d \" > ack-sn.csv
```

gnuplot is a bit quirky to work with if the data is not in the right format, doing computation and transformations on data is awkward, eg. like computing the moving average for receiving all `AckSn` in the following transcript:

```
set xdata time
set format x "%H:%M:%S"
set xtics out rotate
set title 'Snapshot acknowledgement time (ms) - 1389 snapshots'
samples(x) = $0 > 9 ? 10 : ($0+1)
avg10(x) = (shift10(x), (back1+back2+back3+back4+back5+back6+back7+back8+back9+back10)/samples($0))
shift10(x) = (back10 = back9, back9 = back8, back8 = back7, back7 = back6, back6 = back5, back5 = back4, back4 = back3, back3 = back2, back2 = back1, back1 = x)
init(x) = (back1 = back2 = back3 = back4 = back5 = back6 = back7 = back8 = back9 = back10 = sum = 0)
plot sum =init(0),\
 'ack-sn.csv' u (timecolumn(1,"%Y-%m-%dT%H:%M:%SZ")):($2)  w l t 'AckSn Processing time (ms)', \
 'ack-sn.csv' u (timecolumn(1,"%Y-%m-%dT%H:%M:%SZ")):(avg10($2)) w l t 'Moving average (10 points)', \
 'ack-sn.csv' u (timecolumn(1,"%Y-%m-%dT%H:%M:%SZ")):(sum = sum + $2, sum/($0+1)) w l t 'Cumulative mean'
```

Plotting moving average with gnuplot is clunky: http://skuld.bmsc.washington.edu/~merritt/gnuplot/canvas_demos/running_avg.html

What I would like to do tomorrow is to map the UTXO set over time, checking if there's a correlation between the UTXO set and the time it takes to produce snapshots after a while. This does not seem to be the case as we can see the `ReqSn` processing time does not significantly change over time. Note this could also be tested experimentally by running a benchmark with a synthetic transaction sequence that does not increase the UTXO size, something like ping-pong style transactions which keep sending the same amount back and forth.

## 2021-09-10

Plan for today:
* MB: Got simulation work to do for researchers, fixing "bug" in UTXO display and polishing TUI
* AB: Add more concurrency and parallelism to benchmark (run n clients per node, run more than 3 nodes)

#### AB Solo

Going to work on having multiple clients per node first, so that we can see the effect of submitting parallel non conflicting transactions to same node
* Also need to find a way to make the `contestationPeriod` dynamic becuase otherwise the test can fail as it timeouts waiting for finalisation
* There is a single registry for confirmation time of all transactions on all sequences but this does really make sense and increases contention as each thread compete for the same piece of data -> split registry among all threads and combine them at end of run

Adding the ability to increase concurrency above number of nodes, eg. have more than one client per node
* Solution is rather simple: Just extract the `startConnect` function to the toplevel, it's the one responsible for opening the connection to the hydra node.

Introduce `withCluster` function that "folds" `withHydraNode` over an arbitrary non-zero expected number of nodes
* Got an error at startup so it seems there's some 3 hardcoded somewhere...
* I can see the 4 hydra nodes starting up but the test fails on an expectation:
  ```
        waitFor... timeout!
           nodeId:           4
           expected:         {"parties":[1,2,3,4],"tag":"ReadyToCommit"}

           seen messages:    {"parties":[4,1,2,3],"tag":"ReadyToCommit"}
  ```
* Turning the list of parties into a `Set` does the trick -> ordering is guaranteed as `Set` needs `Ord` instances and maintain deterministic ordering of nodes

Running a benchmark with 6 clients, 4 nodes gives me:
```
Confirmed txs: 481
Average confirmation time: 0.4695817474137214
Confirmed below 1 sec: 100.0%
```
With 3 nodes:
```
Confirmed txs: 571
Average confirmation time: 0.4129197640157618
Confirmed below 1 sec: 100.0%
```
with 2 nodes:
```
Confirmed txs: 533
Average confirmation time: 0.3144588079249531
Confirmed below 1 sec: 100.0%
```

Spent some time fixing a mistake I pushed to master: Changed the type of parties committing from `[Party]` to `Set Party` and this had ripples I did not notice

Trying to run a 10 nodes simulation => `waitFor` startup timeouts, need to increase it

Trying with smaller number of nodes, say 6
* Got a 6-nodes benchmark running, I guess startup timeout should be increased to something like 20 seconds per node
* Benchmark still running after 1.5 hours, it's really hard to say how much has been done -> need better reporting than dumping transaction ideas and snapshots

Trying to run a benchmark with more "reasonable" values: 10 concurrent clients, 6 nodes, scaling factor of 50, and added some progress report:
```
Client 5 (node 2): 17/249 (6.83)
Client 1 (node 6): 13/1366 (0.95)
Client 3 (node 4): 15/1112 (1.35)
Client 4 (node 3): 14/642 (2.18)
Client 2 (node 5): 14/901 (1.55)
Client 6 (node 1): 17/1081 (1.57)
Client 7 (node 6): 13/361 (3.60)
Client 8 (node 5): 14/154 (9.09)
Client 9 (node 4): 15/571 (2.63)
Client 10 (node 3): 14/1452 (0.96)
```

Also set the number of transactions to be the same for all clients, otherwise we might get artifacts in the numbers we extract from the run if some clients stop sending transactions before others.

## 2021-09-09

#### Team Sync

Benchmark TODOs:
* [x] Run the benchmark over some period of time to get steady state behaviour => trim down the logs?
* [x] Add validation time and throughput
* [ ] Add metrics internal to nodes (event queue size, confirmation time)
* [ ] Increase the number of nodes
* [x] Spread the load on different clients
* [x] We have the worst case => increase the parallelism of transactions generated

TUI TODOs:
* [x] commit from faucet
* [ ] new transaction
* [ ] UTXO set visualisation

Note: We can easily DoS nodes spamming them with invalid transactions, as demonstrated by performance drop when submitting a lot of invalid transactions. We need some rate limiting and/or caching of validation to reduce the load on the nodes

#### AB Solo

Enhancing plot:
* Looking at https://torbiak.com/post/histogram_gnuplot_vs_matplotlib/#gnuplot to plot throughput of txs in benchmark
* Trying to plot a histogram of transactions throughput, this link is actually simpler and works: http://www.gnuplotting.org/calculating-histograms/
* Managed to plot confirmation time and throughput on the same graph. Obviously confirmation time follows an inverse trend with throughput which follows from Little's Law

Now adding more parallelism in the data set so that we can observe how the nodes behave with non conflicting transactions ste
* First step is generating `n` non-conflicting transaction sequences that will be each handle by one client thread sending to one node
* Got caught in a rabbit hole transforming the way we store and pass data to `EndToEnd` in order to introduce potential concurrency
  Added a parameter to the benchmark and created a `Dataset` type to map a `Uxto` set and the sequence of transactions generated for it, so that we can have multiple sequences and distribute them among many clients
* Implemented parallel submission and confirmation of transactions, with one thread per generated dataset and the threads distributed over the various clients available
  The run deadlocks pretty quickly and `TxInvalid` messages show up which shouldn't be the case: It seems the first transaction submitted in the second thread is not the first transaction from dataset?
  * Of course: There is a single submission queue for all the threads -> removing it from the registry and creating it in each thread should work better, Each pair of submitter/confirmer now has its own queue but I am still running into a deadlock with concurrency > 2
* Trying to unblock the submitter when the transaction is invalid, so this works in the sense that the process does not deadlock but transactions stay invalid "forever"
* I have got the explanation: All the UTXO sets generated have the same TxId as reference, so the transaction consumes the wrong txout and everything goes awry => Need to make sure the UTXO sets are completely different...
  * Updated `genUtxo` function to use an arbitrary genesis TxId which hopefully should be fine?
* When trying to increase concurrency level over 3, eg. one client per node, I am running into troubles of course because all clients for same node share a connection to the node which does not work! => Need to make sure each submitter has its own connnection, which might be slightly annoying given the way we structured HydraNode

All nodes are now busy, each with its own dedicated client:
```
  28553 curry     20   0 1024.8g  95716  23184 S 101.0   0.6   0:56.91 hydra-node
  28585 curry     20   0 1024.8g  85788  23120 S  98.7   0.5   0:55.95 hydra-node
  28574 curry     20   0 1024.8g  92324  23104 S  95.0   0.6   0:57.10 hydra-node

```


Tip: Counting the number of transcations in a dataset:
```
cat bench-parallel-test-2/dataset.json | jq -c .[].transactionsSequence[].id | wc -l
```

Just realised it's not possible to run 2 benchmarks in parallel: I killed a long running one because I was oblivious to this :(
Now adding validation time to the plot so that we can check how this evolves over time. I suspect validation time amounts for a significant fraction of the time spent processing a transaction as the size of UTXO set grows

It's slightly annoying but due to the way the reader is coded for `DiffTime`  one has to add an `s` suffix to the numnber of secondes for timeout:
```
$ cabal bench local-cluster --benchmark-options '--scaling-factor 20 --concurrency 3 --output-directory bench-test --timeout 1000s'
```

Trying to run the benchmark with `nullTracer` just to make sure the output of the logs is not impacting the performance of the nodes significantly: I suspect JSON (de)serialisation might contribute significantly to bad performance of nodes

Final plot of the day, with a null tracer:

![](./2021-09-09-bench-results.png)

## 2021-09-08

Goal for today:
* Write the snapshot decider "by the book", eg. independently from the rest of the protocol and as described by the paper
* Remove the current `ReqSn` production and wire the `newSn`

Removing SnapshotStrategy which is really not used

Tried to wire the new snapshot decision logic into the Node, simply enhancing the `effects` with a `ReqSn` when we decide we should snapshot:
* Lot of tests are failing/hanging now -> Trying to debug the tests one by one as we have a lot of them around
* Also removed `RequestedSnapshot` from the ADT
* Removed all snapshot emission tests from `HeadLogicSpec` -> Those are now covered by `SnapshotStrategySpec`

NodeSpec tests are failing with rather obvious reasons => We don't want to emit a `ReqSn` if `seenTxs` is empty while we `ShouldSnapshot`

Problem now is that we emit a `ReqSn` upon every `ReqTx` so one NodeSpec test fails because we add more `ReqSn` than expected
* `emitSnaapshot` now change the state so that we don't emit multiple snapshots while processing a batch of events
* We also make `newSn` work on `CoordinatedState` directly instead of `HeadState` to remove some cases

Got all tests to pass but benchmarks are still livelocking so something's still wrong in the snapshotting/confirmation logic:
* AB going to finish log-filter program to be abel to analyse more easily logs
* MB to troubleshoot issues with bench

#### AB Solo

Back working on log-filter process, got a an issue with transforming the list of `confirmedTransactions`, what I get is not a list of ids but a single ids so I assume my traversal is not working

Interesting question is: How to test this log filter and ensure it stays in sync with the structure of the log entries?
* MB suggests to generate random logs, and check compression achieved by `log-filter` against some expected threshold
* Wrote unit tests to assert LogFilter properly transforms an Array of transactions into an Array of TxIds. Wasted 10 minutes troubleshooting the test which failed for the wrong reason because a keyword used was invalid => test is useful!

Impact of log-filter, before:
```
-rw-rw-r-- 1 curry curry 184567326 Sep  8 10:12 /run/user/1001/bench-67fb0dac6531c6bf/1
```
after:
```
-rw-rw-r--  1 curry curry 5595672 Sep  8 13:40 filtered
```

## 2021-09-07

#### AB Solo

Trying to extract a test case from the failed benchmark run of yesterday

Started writing a "log-filter" program whose purpose is to filter and trim down the logs, removing unessential details at this  stage in order to better understand the flow of transactions and messages
It currently replaces full tx with txid and removes long map of UTXO from a few messages, still some work to do to have it usable and remove most of the noise of the logs
Note that it also removes all log entries which are not from the NOde (eg. ouroboros network messages)
I have used lens-aeson but unsure if I am really harvesting the full power of the library and lenses in general, but it seems to work fine so far

#### 16:31

Discussing issues about snapshots with MB
* Our current approach seems to be flawed: Its the 3rd time we are having issues with snapshots while we are trying to produce them synchronously with other events
* In the original formulation of the paper, the decision to create a new snapshot is _independent_ from processing of txs and snapshots, and has been translated in hydra-sim as a `SnapshotStrategy` that drives a snapshot thread which injects the `ReqSn`

Plans for tomorrow:
* Write a better tester for our protocol, possibly using some kind of events generator. One approach would be to consider individual transactions "validation journey" and then compose the needed events/messages to produce an arbitrary interleaving and test that
* Another solution would be to just generate randomly possible messages coming from the network, eg. consider the network abstractly without taking into account the other nodes and just observe messages coming and act on them. Then we could generate sequence of messages from the point of view of the network to try to trigger unexpected behaviour and interleaving (if it's sound unclear it's because it is...)
* emove the snapshotting logic from the `HeadLogic`'s function `update` and write a `Snapshotter` independently, with proper tests and specified behaviour, then plug it in the node

## 2021-09-06

#### AB Solo

Recreating Dev VM, trying to see if I could get something faster to improve turnaround time for compilation, but seems like C2 machines are the fastest available CPU wise

I have managed to get `autotest.sh` script work again, thus will see over the next weeks/month whether this has an impact on the cabal time.
I expect it should because I should be able to run the tests using `autotest.sh` rather than cabal. Ideally I would need a small wrapper program to tally timings between compilation cycles _withing_ ghcid, which means I shuold probably look into ghcid's source code

When compiling master, I am having problems with missing git reference from dependencies, which are addressed by SN's [PR](https://github.com/input-output-hk/hydra-poc/pull/77):
```
$ cabal build all & cabal test all
[1] 5621
fatal: reference is not a tree: 09433fe537a4ab57df19e70be309c48d832f6576
fatal: reference is not a tree: 09433fe537a4ab57df19e70be309c48d832f6576
```

Working on merging this PR, then trying to fix compiler errors stemming from upgrade in dependencies.

ContractTest is failing with
```
                          Contract instance stopped with error: ConstraintResolutionError (DatumNotFound ca54c8836c475a77c6914b4fd598080acadb0f0067778773484d2c12ae7dc756)
        src/Plutus/Contract/Test.hs:241:
        Init > Commit > CollectCom: CollectCom is not allowed when not all parties have committed
```
The `collectCom` test is expected to fail but it seems this error is not expected? Actually it fails in the  `commit` call.

Rebasing update deps PR on master before pushing, contract tests are now pending but we should revisit Plutus anyway so :shrug:

#### Ensemble Session

Deciding to work on bench as MB has not touched it a lot and it's broken.
Writing a function to submit transactions in parallel with confirmation
* When we get a `TxInvalid` we want to wait for the next snapshot confirmed to resubmit the tarnsaction

Turning the `Registry` into a record that contains a queue of txs to resubmit

Slight problem for pairing: AB has not the missing reference from master anymore so cannot work on it, but MB has not built the update-deps branch so has no dependencies and the build is not finished yet so we don't have a cache available -> we don't rotate for the moment and wait for PR to finish building

MB got troubles compiling after merge of update deps PR: Problems with `happy` dependency from plutus-core -> program could not be found ??!!
  * There were 2 different installations of happy and alex, removing one of them fixed the issue

We now put transactions in aqueue and then repush them when they are invalid, then we resubmit a transction only if the sanpshot number has changed
* Our transaction submitter gets stuck reenqueueing transactions and never stops, which hogs the process at 100% CPU
* Trying to simplify code by extracting a "decision function" running in STM that returns an `Outcome` which says what to do  with the function
* Got a successful run with 5 snapshots and 10 txs so I suspect there is a race condition

I think the snapshot process "loses" transactions:
1. A tx received through a ReqTx should be snapshotted by node 2 which will be the leader, but there is still a snapshot in progress so no new snapshot is started
2. The snapshot is emitted, but then no new tx can be submitted because of the "blocked tx" which is not confirmed -> All subsequent txs that depend on it will fail to submit
3. As no new tx can be submitted, no new `ReqTx` is produced which prevents the production of a new snapshot

This is exactly the problem for which we introduced `DoSnapshot` initially: We cannot link the production of a new snapshot to `ReqTx` because if we don't produce it immediately, and there is no more `ReqTx` to trigger the check, the transaction gets "lost" and never confirmed.

## 2021-09-03

#### Updating project dependencies (SN)

Originally not planned to do this today, but I realized that our `master` cannot be built from scratch in a fresh working copy because we seem to be referring a now gone `cardano-ledger-specs` commit (we took that one from the plutus we tracked so far).

So I set out to update the `source-repository-package` in `cabal.project` to match the most recent `plutus` `master`.

Using a `nix-shell -A cabalOnly` this was quite rapid to set up and then later materialize into a "proper" haskell.nix shell.

Three API changes seem to have happened:
- [x] `utxoAt -> utxosAt` renamed and does return a `ChainIndexTxOut` now
      instead of a `type UtxoMap = Map TxOutRef TxOutTx`. Was not much of a
      problem to us, but I changed the code slightly to use more often `TxOut`
      instead of the `Tx`-referencing `TxOutTx`.
- [x] `ScriptLookups` is now taking `ChainIndexTxOut` for `slTxOutputs` which
      can be created from `txOut` using `fromTxOut :: ChainIndexTxOut -> Maybe
      TxOut` and `slOtherScripts` is now taking `ValidatorHash` instead of
      addresses, this was also easy to change.
- [ ] `nextTransactionsAt` seem to have been deleted! This is more of a problem
      and was not yet solved. Was it replaced? None of the functions in
      [Request.hs](https://github.com/input-output-hk/plutus/tree/36dcbb9140af0c9b5b741b6f7704497d901c9c65/plutus-contract/src/Plutus/Contract/Request.hs)
      seem to be doing this.

Until the last API change has been fixed, these things can be found on this branch: https://github.com/input-output-hk/hydra-poc/tree/ch1bo/update-deps

#### AB Solo

Having a look at [glean](https://glean.software/) from FB, a tool to explore code bases as advertised on the web site

Looks like there are only _indexers_ (eg. parsers that generate predicates and facts from source code) for JS/Flow and Hack, the 2 "proprietary" languages owned by FB
Shouldn't be too hard to make some for Haskell code based on HLS provided tooling?

#### Ensemble Session

Discussing in details the Hydra demo and improvements to TUI we want to make
* Use UTxO and TX, do not try to abstract away the details of the ledger (eg. use values only)
* Show the TxRef + the address the values are sent to by the UTxO
  * Detail: How do you know which output is owned by whom? Can we derive the pubkey of owner from the address used?
  * when using Ledger generation machinery, keys are set as part of `Constants`, we could use the same key for everyone
* How do you create a transaction?
  * Select from your unspent outputs
  * Accumulate available values from selected outputs
  * One dialog screen per step: Select inputs, create outputs, confirm

Planning and aligning on work to do in the next couple of weeks:
  * Flesh out the TUI
  * Adding metrics to the benchmark and making it more useful (run with more nodes and different configurations)
    Also gather scrape internal metrics from each nodes and output them as part of the benchmark's results

Using the innovation/learning budget to see how to use Plutus w/o PAB =>  Run a spike to craft txs by hand and use compiled validators
>>>>>>> Updated Logbook

## 2021-09-02

#### Ensemble Session

Worked on 2 PRs still in flight: Log API documentation and schema testing, and round-robin leader "election" in the protocol.

##### Log API Docs

Design discussion about the `prop_specIsComplete` property is defined and how to use it:
  * It currently takes a `SpecificationSelector` which is really a lens selecting some part of the provided schema
  * This lens should point to a schema fragment which is an array of `object`s having a `title` field, which we use to compare to the list of constructors extracted from arbitrary data and find discrepancies
  * Unfortunately, the lens or some other kind of expression is needed, and not only the name of the field we are interested in because of differences in structures in the schemas
  * We should document this test and property a bit more as they are not really obvious, and also help users by letting the common parts out of the provided lens (the part extracting a list of `title`s from a `Value`)

There was also a meta-discussion about whether or not it's ok for someone to add commits to someone else's PR to "fix" it. Seems like we agree this is all fine and good as long as the changes are motivated, but then one could ask: Why not simply add more commits on `master` directly, either pairing or ensembling, or discussing them at start of ensemble session?

##### Round-robin Leader

Worked together on the PR to "complete" it as we agreed the test written in the `HeadLogicSpec` was not satisfying as it is: It would better fit as a `NodeSpec` test which is better suited to express the expected output of a `Node` given a sequence of events, without having to care about the details of the state.

Writing the NodeSpec test was not straightforward but led us to uncover an issue:
  * If a node receives a ReqTx while a snapshot is being acknowledged, but before it's confirmed, and this node would be the next leader, then we should trigger a snapshot emission otherwise we run the risk of losing the transaction if no other tx is submitted => no snapshot is triggered until _another_ transaction appears.
  * We added a unit test in `HeadLogic` to ensure a leader emits a `ReqSn` when its turn comes


## 2021-09-01

#### Ensemble Session

Discussing PRs in flight:
* https://github.com/input-output-hk/hydra-poc/pull/69:
  * Need to move `Enveloppe` type to Logging module as it's use in tests makes api doc and code inconsistent
  * There's something fishy going on with the tests as they should not passs because we don't have the files in the data-files, plus there's a `namespace`  which should be used
* Implement ADTArbitrary as orphan instances in tests to make sure we cover constructors in aeson's roundrtip testse
* https://github.com/input-output-hk/hydra-poc/pull/70 => merging, using gnuplot is fine and simple enough
  * SN made some changes to make the script more portable => use `/usr/bin/env` to find `bash` executable
* https://github.com/input-output-hk/hydra-poc/pull/72
  * Discussion about the use of `contestationDeadline` in the `OnCloseTx`
  * Seems like we need the deadline anyway in various places, not only in the client
  * We store the "on-chain" transactions in the mock chain because we want to calculate time at posting time and not at consumption time

Trying to display the IP address of connected hosts in the TUI
* The `Heartbeat` answers a `PArty` but we really need a `Host`. We can simply encode the `Host` in the `Data` constructor of the `Heartbeat`.
* Got into troubles with the APISpec saying `Committed` is wrong -> we had a comment saying it should be a `Party` but it was really a `Peer`

#### Engineering Meeting

Demoing the TUI:
* _Mock chain_ is confusing name as it's already used by Plutus -> _Stub chain_ or _Proxy chain_
* Make it clear what the limits of the demo are, what's available or not (crypto primitives, main chain, contracts...)
* Would be great to have PAB with (actual) mock-chain as its release is due mid-Sep but seems unrealistic

Demoing the benchmark:
* Does not work out-of-the-box as we made some breaking changes

#### AB Solo Programming

Puzzled by the behaviour of the `APISpec` and `LoggingSpec`, esp. how the `namespace`  is used to check some properties
The `classify` function only works on a specific structure, namely one where we have the following tree from the root:
```
properties:
  <namespace>:
    type: array
    items:
      oneOf:
      - title: <property>
      ...
```
but the `utxo` and `txs` are defined as:
```
properties:
  utxo:
    type: array
    items:
      $ref: "#/definitions/Utxo"

  txs:
    type: array
    items:
      $ref: "#/definitions/Transaction"
```
and of course `logs` is not defined anywhere.

The intent of the property is pretty clear, namely to check the completeness of the specification against generated values but it is very inflexible, tied to the precise structure of the `api.yaml` file and not suited for anything but having top-level properties with a specific sturcture

Rewriting the property to accept some arbitrary selector which makes it possible to adapt to specific structure of schema and tested data type.

# August 2021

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
