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

* Peer: XX.XXX.XX.XXX:5001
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
* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```bash
  echo 'i8m3CR0W7qyUpQwtrznNLdyu8MUhq5RcxdTMzkJSs4g=' | base64 -d > pascal.hydra.vk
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
* Peer: 35.180.10.126:5001
* Cardano VK:
  ```
  {
    "type": "PaymentVerificationKeyShelley_ed25519",
    "description": "Payment Verification Key",
    "cborHex": "5820411d89a3cbb4c1abb7e5108dacb15d96a1138318a3f7a7e9e689bac3b668c806"
  }

  ```
* Hydra VK (base64 encoded, must be stored as raw bytes):
  ```
  echo wxsLzieAqsmtTexP9Cush5ywvqergYIOzOsK9/5UsGQ= | base64 -d > sasha.hydra.vk
  ```