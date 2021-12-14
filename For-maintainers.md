### Building & Testing

#### With nix

We provide a `shell.nix` to set up a development environment. So a simple call
to `nix-shell` should put everything in place for building, testing and
general development.

Make sure the following caches are listed in your `nix.conf` for a speedy setup:

```
substituters = https://cache.nixos.org https://iohk.cachix.org https://hydra.iohk.io
trusted-public-keys = cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY= iohk.cachix.org-1:DpRUyj7h7V830dp/i6Nti+NEO2/nhblbov/8MW7Rqoo= hydra.iohk.io:f/Ea+s+dFdN+3Y/G+FDgSq+a5NEWhJGzdjvKNGv0/EQ=
```

Also, some of us use [direnv](https://direnv.net/) and
[nix-direnv](https://github.com/nix-community/nix-direnv) to automatically
import the nix-shell environment into our favorite shell or editor.

Within the `nix-shell`, `cabal build` and `cabal test` should work as expected.

You can also use `nix-build` to build the project and all its executables. You
will find them in `result/bin/` after the build.

#### Without nix

1. Install basic Haskell development environment, for example using [ghcup](https://www.haskell.org/ghcup/install/). Hydra requires GHC 8.10.7 and a recent cabal (> 3.0).
2. Install various system dependencies
   On Debian-like:
   ```
   $ sudo apt install -y  build-essential curl libffi-dev libffi7 libgmp-dev libgmp10 libncurses-dev libncurses5 libtinfo5
   $ sudo apt install -y  libz-dev liblzma-dev libzmq3-dev pkg-config libtool
   ```
   Do not confuse `lzma` with `liblzma-dev`, those are 2 existing package
3. Install [forked libsodium](https://github.com/input-output-hk/libsodium)
   ```
   git clone https://github.com/input-output-hk/libsodium
   cd libsodium/
   git checkout 66f017f16633f2060db25e17c170c2afa0f2a8a1
   ./autogen.sh
   ./configure
   make && sudo make install
   ```
4. Build and test everything:
   ```
   cabal build all && cabal test all
   ```

### Releasing

* During development
  + Make sure `CHANGELOG.md` is kept up-to-date with high-level, technical, but user-focused list of changes according to [keepachangelog](https://keepachangelog.com/en/1.0.0/)
  + Bump `UNRELEASED` version in `CHANGELOG.md` according to [semver](https://semver.org/)
* To release
  + Check version to be released is also correct in software components, e.g. `.cabal` files 
  + Replace `UNRELEASED` with a date in [ISO8601](https://en.wikipedia.org/wiki/ISO_8601)
  + Create a signed, annotated git tag of the version: `git tag -as <version>`
  + (ideally) Use the released changes as annotation

### Updating nix materialization

We rely on haskell.nix's "materialization" to not needing to create cabal build
plans on every invocation of a nix-build (as this would take > 15mins for our
huge dependency tree).

Thus, the build plan is persisted into the repository at
`nix/hydra-poc.materialized/` and needs to be bumped whenever _anything_ in the
`cabal.project` or any of the `.cabal` files changes.

If the `cabal build` succeeds, but the `nix-build` fails, it's usually a good
idea to do the following:

* Uncomment `checkMaterialization = true;` in `default.nix`
* Execute `nix-build -A hydra-node.components.exes.hydra-node`. This command should fail because of an incorrect sha256 value.
* Update `plan-sha256` in `default.nix` to the expected hash value
* Execute `nix-build -A hydra-node.project.plan-nix.passthru.updateMaterialized | bash`
* Follow the instructions in the output by running the `/nix/store/<somehash>-updateMaterialized` script.
* Comment out `checkMaterialization = true;` again and commit the changes
