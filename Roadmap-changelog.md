This is the changelog of our [roadmap](https://github.com/orgs/input-output-hk/projects/21). Due to limited space in the included README, we track notable updates here. We usually update it in our (bi-)weekly planning sessions. If you want to join such a session, reach out on Discord!

## 2022-05-10

- Prioritized the [Spike about Babbage and serialiseData](https://github.com/input-output-hk/hydra-poc/issues/280) higher as we started work on it
- In exchange, moved [Collect & report metrics](https://github.com/input-output-hk/hydra-poc/issues/183) and [Resubmit network messages](https://github.com/input-output-hk/hydra-poc/issues/188) to post 0.6.0
- Made [Contest logic & OCV](https://github.com/input-output-hk/hydra-poc/issues/192) :green_circle: as we groomed it and understand it well
- Changed [Audit coordinated Head protocol](https://github.com/input-output-hk/hydra-poc/issues/194) :yellow_circle: because scope is still vague, we started work on it though and hope to detail it further or split it into two well-understood issues.
- Similarly, converted [Verify implementation against security proofs](https://github.com/input-output-hk/hydra-poc/issues/197) to an :thought_balloon: idea, as it's neither clear whether this is even possible nor required.

## 2022-04-26

- Moved released 0.4.0 features
- Extracted "side-line" topics in the [versions view](https://github.com/orgs/input-output-hk/projects/21/views/7) to have "No version". These are not explicitly planned into a release, but are currently being worked.
- Converted [Change Client API](https://github.com/input-output-hk/hydra-poc/issues/324) to a discussion: https://github.com/input-output-hk/hydra-poc/discussions/327 to collect more feedback
- Merged > 0.6.0 and 1.0.0 columns to contain everything needed for 1.0.0, but not scoped into a milestone yet
- Prioritized [Contest logic & OCV](https://github.com/input-output-hk/hydra-poc/issues/192) higher as it is an important missing piece in the protocol and should be present before starting [auditing](https://github.com/input-output-hk/hydra-poc/issues/194)

## 2022-04-20
- Added and implemented [connect to chain from point feature](https://github.com/input-output-hk/hydra-poc/issues/300), which was a free lunch from rollbacks and something we discovered useful in our hackathon
- Postponed [Handle rollbacks II](https://github.com/input-output-hk/hydra-poc/issues/185) as we achieved a good solution already with [Handle rollbacks I](https://github.com/input-output-hk/hydra-poc/issues/184)
- Postponed [Aggregated multi-signatures (using musig2)](https://github.com/input-output-hk/hydra-poc/issues/193) as we are not limited by it right now and we might be able to simplify musig2 implementation after Vasil HF, see [these](https://github.com/input-output-hk/hydra-poc/wiki/Logbook#2022-04-13) engineering meeting notes 
- Started scoping a 0.6.0 release
- Renamed “re-establish network connections” to [Resubmit network messages](https://github.com/input-output-hk/hydra-poc/issues/188) as this is what we lack in this regards right now
- Added a [spike](https://github.com/input-output-hk/hydra-poc/issues/280) for switching era and evaluating serializeData builtin

## 2022-03-08

- Remove 0.3.0 version column because released (see closed milestones for reference)
- Split 0.4.0 into two releases, where 0.4.0 will already provide access to the public testnet, but only 0.5.0 will be recommended to use (more polish and less footguns)
- Added feature https://github.com/input-output-hk/hydra-poc/issues/240
  + From own experience trying to set up distributed load tests, configuring network with knowing all hostnames/IP addresses up front is a pain
  + Confirming with users in how they would expect such an API to look like
- Prioritize https://github.com/input-output-hk/hydra-poc/issues/199 higher
  + Definitely more important than optimistic head closure
  + Maybe even more important. Most use cases seem to require this, so we might even be extending the scope of 1.0.0 if it is unrealistic to attract real-world use without it!?
- Added >> 1.0.0 version column with mostly draft features from now unused miro board
- Added https://github.com/input-output-hk/hydra-poc/issues/214 as some of our potential users are using it

## 2022-02-08
* Added drafts for post 1.0.0 feature ideas

## 2022-02-01
* Added https://github.com/input-output-hk/hydra-poc/issues/203 to focus on current network limitations a bit earlier than planned