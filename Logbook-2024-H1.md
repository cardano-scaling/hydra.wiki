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
Possible solutions

- Make sure that tx created follow CIP-21
- After creating hydra tx, pass it through cardano-hw-cli transaction transform to reconstruct body to follow CIP-21. Must be done before any witnesses are added.
- Change Eternl to put tx back together using the original body cbor and not CSL parsed body.

```

- `cardano-hw-cli` tool is not really acceptable to us since we should be able
  to figure out how to produce appropriate tx using cardano-api. Seems like
  what we produce is just not compatible with CIP-21.
