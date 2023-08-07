This page contains public information about Hydra nodes run by the dev team:

## Arnaud

* Peer: cardano.hydra.bzh:5001
* Cardano VK: 
  ```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "",
    "cborHex": "5820ea295cfdd2914067994eeae8a7a32e9862180596bb88db85d9ee8f3b241f32d6"
  }
  ```
* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```
  {
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "5820286b3cbf98f62a4f9f3368dc7ddbc02001b2580ee5e3720cb7619e2492d1bb77"
  }
  ```

## Sebastian
Updated at: 2022-10-19
* Peer: fk.ncoding.at:5001
* Cardano VK:
  ```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820b35c9fb66fe460e137e511282c8a3dbb4ed301f7132abefb0fe59966ceb72023"
  }
  ```
* Hydra VK:
  ```
  {
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "582043d8ac3fb8e39b355005ed546c8fc9cd80e4909cb254835513a542b1c9a2e3ad"
  }
  ```

## Franco

* IP/port: 13.38.189.209:5001

* Cardano VK: 
  ```bash
  cat << EOF >franco.cardano.vk
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "",
    "cborHex": "58200eab16b5198cb5d9556112749f7e7fdb3c6129b32a792989a25a04283b7bfb62"
  }
  EOF
  ```

* Cardano Address:
  ```bash
  cat << EOF >franco.cardano.addr
  addr1v8dqa7exewdsn3j2xujhq3sf60k7d4edexzazrssm34pn3c9z7ult
  EOF
  ```

* Hydra VK: 
  ```bash
  cat << EOF >franco.hydra.vk
  {
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "5820935df47d312772df391cc7a934702e13e9f4263c611cc275b93f76ec6d31d02c"
  }
  EOF
  ```

## Pascal

IP/port: 13.37.15.211:5001

```bash
cat << EOF >pascal.cardano.vk
{
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "582082300ea5e0ad5d9318999c3b8814347453648101aceef9fef8c09d8aeeca60ff"
}
EOF
```

```bash
cat << EOF >pascal.cardano.addr
addr_test1vrku3qc3jnm8c9cdjpr55pnng7ck0qtuup8gk6lfj85z3dg2n57j8
EOF
```

```bash
cat << EOF > pascal.hydra.vk
{
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "5820737b232d388e9666af437440f4962eda30e42bfff826906145c1816249a91340"
}
```

## Sasha
* Peer: 13.37.150.125:5001
* Cardano VK:

```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820f4e4d4d2c478420c70b57d38c02514d73537bb58ec651885df45f95c1ea429fe"
  }
```

* Hydra VK:
```
  {
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "5820a65dd1af5d938e394b05198b97870a33343d3dd2ec8feb8906a2cbbd2cc0ac96"
  }
```

## Pascal on DEMETER

IP/port: faithful-internet-z245au-testing-hydra-88c5a5.us1.demeter.run:5001

```bash
cat << EOF >pascal_demeter.cardano.vk
{
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820d5beecd2fd891dd7c23e6584a71f9741dd917a41df4329f5a836a9b6e4c519a7"
}
EOF
```

```bash
cat << EOF >pascal_demeter.cardano.addr
addr_test1vz6dgsz6j5mthhf5kzp825qf5cq44mdt9wef0s8e4tt789su9qm7j
EOF
```

```bash
cat << EOF > pascal_demeter.hydra.vk
{
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "58206cb7d28b2b85c694455ea9a70dc867476bce581ae423eb90ed127ecf9007d582"
}
EOF
```

## Dan

193.16.42.19:5005

```
{
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820cc1fe2f572d0a73e5f0abbcbc11474534e411c637b18800037b55376a6700920"
}
```

```
{
    "type": "HydraVerificationKey_ed25519",
    "description": "",
    "cborHex": "58200f23a3124d401d89e8f6cfb724eb00ac073c74edc93a4db9b0889c999f2415fe"
}
```