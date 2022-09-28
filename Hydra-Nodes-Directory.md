This page contains public information about Hydra nodes run by the dev team:

## Arnaud

* Peer: 35.233.17.169:5001
* Cardano VK: 
  ```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "",
    "cborHex": "5820ea295cfdd2914067994eeae8a7a32e9862180596bb88db85d9ee8f3b241f32d6"
  }
  ```
* Hydra VK (base64 encoded, must be stored as raw bytes):
  `9hbFrOewdExHWUEAGD6ZQrK2qW0UhbD4ZPWqs0/YZTQ=`

## Sebastian
* Peer: fk.ncoding.at:5001
* Cardano VK:
  ```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820b35c9fb66fe460e137e511282c8a3dbb4ed301f7132abefb0fe59966ceb72023"
  }
  ```
* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```
  echo 42roigR0bp3fnmqoPlDdHo3Ctv9oGIeJM33Kn9QbyM8= | base64 -d > sebastian.hydra.vk
  ```

## Franco

* IP/port: 52.47.155.199:5001

* Cardano VK: 
  ```bash
  cat << EOF >franco.cardano.vk
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "582030c94b77d5f11a06ba350051103ec2976b673eb94c3d2bfaee8f32613dae442b"
  }
  EOF
  ```

* Cardano Address:
  ```bash
  cat << EOF >franco.cardano.addr
  addr_test1vqj7amhgc9sj9acrk5qe33lnl9f0g9ngnxkarndr9gxaefcvnd3rp
  EOF
  ```

* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```bash
  echo 'i8m3CR0W7qyUpQwtrznNLdyu8MUhq5RcxdTMzkJSs4g=' | base64 -d > franco.hydra.vk
  ```

## Pascal

IP/port: 13.39.80.222:5001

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
echo 'd9QPt7PgxQoWkJtlcWXI77J9gDdF7Fv/HlGzaasyMlk=' | base64 -d > pascal.hydra.vk
```

## Sasha
* Peer:  13.38.49.252:5001
* Cardano VK:

```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820f4e4d4d2c478420c70b57d38c02514d73537bb58ec651885df45f95c1ea429fe"
  }
```

* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```
  echo GKX9qKQlg9I/++se/S1Lk42Qj5no1kBJlgTw03VnHlI= | base64 -d > sasha.hydra.vk
  ```