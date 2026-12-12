# fryorcraken's Logos Modules

A personal catalog of [Logos](https://github.com/logos-co) modules for
[Basecamp](https://github.com/logos-co/logos-basecamp).

## Install this catalog

Add this URL as a module repository in Basecamp's package manager:

```
https://raw.githubusercontent.com/fryorcraken/logos-modules/main/logos-repo.json
```

Basecamp will then be able to discover and install every module listed
below.

## Modules

| Module | What it does |
|---|---|
| [Radicle](https://github.com/fryorcraken/logos-radicle-module) | Browse [Radicle](https://radicle.xyz) repositories — issues, patches, commits and file browsing over a public seed node, no local node required |
| [Blockchain node, portable x86-64](https://github.com/marclawclaw/logos-blockchain-module-x86-64-v2) | **Unofficial** rebuild of the Logos `blockchain_module` 0.3.4 for x86-64 CPUs **without ADX/BMI2** (Intel before Broadwell, Atom-class Celeron/Pentium, AMD before Zen), where the official module dies with "signal 4" ([logos-blockchain#3743](https://github.com/logos-blockchain/logos-blockchain/issues/3743)). Same name and version as the official module; proving is ~2.6× slower. **Experimental; only use it if the official module crashes.** Benchmarks from other CPUs welcome ([how](https://github.com/marclawclaw/logos-blockchain-module-x86-64-v2#share-your-benchmarks)). See below |
| [Monero wallet core, zXMR fork](https://github.com/marclawclaw/logos-monero-wallet-core-module) | **Unofficial** fork of `monero_wallet_core_module` for the [zXMR bridge](https://github.com/marclawclaw/zxmr). Adds four calls the bridge needs ([logos-monero-wallet-core-module#25](https://github.com/logos-co/logos-monero-wallet-core-module/issues/25)): `revealTxKey`, `exportSignedKeyImages`, `receivedOutputs` and `signMessage`. Same name as the official module. See below |
| [LEZ core 0.8.1](https://github.com/logos-blockchain/logos-execution-zone-module) | The official `lez_core` module at [0.8.1](https://github.com/logos-blockchain/logos-execution-zone-module/commit/5abb440364b73549b4c1787f6a3affd9f654f629), built here until the official catalog publishes it. 0.8.0 never marks an account as authorizing, so a transaction it sends has no signer to pay its fees. Install it from this catalog as for the modules above (`--version 0.8.1`) |

### Installing the portable `blockchain_module`

This build uses the same name and version as the official module, and logosctl (up to 0.3.2) ignores `--catalog` on
`install`. So download it from this catalogue explicitly, then install the file:

```sh
logosctl catalog add https://raw.githubusercontent.com/fryorcraken/logos-modules/main/logos-repo.json
logosctl catalog refresh
logosctl package download blockchain_module --catalog fryorcraken-modules --version 0.3.4 -o ./dl
logosctl install ./dl/blockchain_module*.lgx -y
logosctl module load blockchain_module
```

Do not run `logosctl package upgrade blockchain_module` afterwards: it can switch you back to the official build.
Drawbacks, benchmarks and the way forward are in the
[module's README](https://github.com/marclawclaw/logos-blockchain-module-x86-64-v2#readme).

### Installing the zXMR fork of `monero_wallet_core_module`

This fork keeps the official module's name, so `logosctl install` would pick the
official build. Download it from this catalogue explicitly, then install the file:

```sh
logosctl catalog add https://raw.githubusercontent.com/fryorcraken/logos-modules/main/logos-repo.json
logosctl catalog refresh
logosctl package download monero_wallet_core_module --catalog fryorcraken-modules --version 0.0.1 -o ./dl
logosctl install ./dl/monero_wallet_core_module*.lgx -y
logosctl module load monero_wallet_core_module
```

The signed key images need a change below monero_c, so the fork builds its
wallet library from [marclawclaw/logos-monero-nix](https://github.com/marclawclaw/logos-monero-nix).
The calls and how they are tested against `monero-wallet-rpc` are described in
[logos-monero-wallet-core-module#25](https://github.com/logos-co/logos-monero-wallet-core-module/issues/25#issuecomment-7613735593).
