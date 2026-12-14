<p align="center"><img src=".github/preview.png" alt="bitcoin-quantum-tools" width="100%"></p>

Watch-only Bitcoin tools that find coins sitting behind an already-revealed public key and draft an unsigned PSBT to
move them to fresh addresses.

[qloak-ai.xyz](https://qloak-ai.xyz) · [X](https://x.com/qloakai) · [All repos](https://github.com/Qloak-ai)

> **Not audited.** This is new software. Read every PSBT in your own wallet before signing it, and check the inputs,
> the destination and the fee. The tool cannot see your wallet, so it cannot know which addresses are really yours.

## What it does

- **`explain`** says, in plain words and fully offline, what each address type reveals of its public key and when.
- **`audit`** takes addresses, an xpub/ypub/zpub or a descriptor and lists the coins behind a revealed key, reading
  public Esplora APIs (mempool.space and blockstream.info by default) at a polite request rate.
- **`plan-move`** builds an **unsigned** PSBT (BIP-174) that moves those coins to fresh, never-used addresses taken
  from your own wallet, with fee-rate options and a dry-run summary.
- `explain --proposals` tracks the Bitcoin quantum proposals with dates, status and sources.

It never asks for a private key, seed or recovery phrase, never signs and never broadcasts. Paste a private key by
mistake and it refuses the input without echoing it back.

Node 20.19 or later. Four runtime dependencies, pinned to exact versions: `@scure/btc-signer`, `@scure/bip32`,
`@scure/base` and `@noble/hashes`. All are widely used open-source libraries with their own independent security
audits (see each project's security notes; an audit covers the versions it names).

## Quick start

```sh
npm install
npm run build
node dist/cli/bin.js --help      # or: npm link, then bitcoin-quantum-tools --help

bitcoin-quantum-tools explain p2wpkh
bitcoin-quantum-tools audit zpub6r...
bitcoin-quantum-tools plan-move zpub6r... --to bc1q<fresh address from your wallet> --fee-rate hour --dry-run
```

## Why public keys matter

A large, error-corrected quantum computer running Shor's algorithm could in principle derive a private key from its
public key. No such machine exists today, and nobody knows when or whether one will. Hash functions are not broken
this way, so the question today is **which public keys are already on the chain**:

| Type | Looks like | Public key visible |
| --- | --- | --- |
| p2pk | no address; the key itself (early mining rewards) | always, from the moment coins arrive |
| bare multisig | no address; the keys themselves | always |
| p2tr (Taproot) | `bc1p...` | always: a Taproot address *is* an output key |
| p2pkh | `1...` | after the address first spends |
| p2wpkh | `bc1q...` (42 characters) | after the address first spends |
| p2sh | `3...` | after first spend (the script and its keys) |
| p2wsh | `bc1q...` (62 characters) | after first spend (the script and its keys) |
| SegWit v2 (BIP-360 draft) | `bc1z...` | **not active: do not use** |

Once a hashed address has spent, its key is public, and anything still there or sent there later sits behind it.
That is why address reuse matters.

**Until a soft fork adds a quantum-resistant output type, the best protection is to hold coins on addresses whose
public key has never been revealed, and to use each address only once.** In practice: a hashed type (p2wpkh is the
usual choice) that has never spent. When you move coins, empty the address in a single transaction.

What this does and does not buy you:

- **Spending always reveals the key.** While a sweep waits in the mempool, its keys are public. Only
  post-quantum signatures, which Bitcoin does not have, would close that window. Sign and broadcast promptly.
- **Hidden is not the same as quantum-safe.** A fresh hashed address keeps the key off the chain, and that is
  all it does. If the key leaks some other way (a shared xpub, a reused key on another address type, a wallet
  backup), the key is exposed anyway.
- **xpubs and descriptors contain public keys.** Run `audit` only on your own machine, against an API you are
  comfortable with. To keep your addresses from mempool.space and blockstream.info, point `--api` at your own
  Esplora.
- **Address privacy.** The public APIs see which addresses you ask about. Sweeping several addresses in one
  transaction links them on-chain; `--split per-address` avoids that.
- **BIP-360 (P2MR) is a draft.** It is not active. See [docs/BIP-360.md](docs/BIP-360.md) for its status with
  dates and sources.
- **No quantum proposal is active.** `explain --proposals` lists BIP-360, BIP-361, Hourglass, QRAMP and SHRINCS
  with their dates, status, sources and what each would change for your coins if it ever activated (data in
  [src/proposals.ts](src/proposals.ts), last checked 2026-12-07).

## Usage

### explain

```sh
bitcoin-quantum-tools explain --proposals            # the tracked proposals, dated and sourced
bitcoin-quantum-tools explain --proposals bc1p...     # only those that would affect this address type
```

```sh
bitcoin-quantum-tools explain bc1p5cyxnuxmeuwuvkwfem96lqzszd02n6xdcjrs20cac6yqjjwudpxqkedrcr
bitcoin-quantum-tools explain p2wpkh
bitcoin-quantum-tools explain            # every type
```

### audit

```sh
# Addresses, and raw public keys for p2pk coins:
bitcoin-quantum-tools audit bc1q... 1Abc... 04678afdb0...

# An account key: receive (0/*) and change (1/*) branches, stopping after 20 unused addresses in a row:
bitcoin-quantum-tools audit zpub6r...

# A descriptor with key origin, so a PSBT can carry full derivation paths for a hardware signer:
bitcoin-quantum-tools audit "wpkh([73c5da0a/84h/0h/0h]xpub6C.../<0;1>/*)"

# From a file, one input per line; JSON output:
bitcoin-quantum-tools audit --file my-wallet.txt --json
```

For each address the audit reports one of the following:

- `EXPOSED`: there are coins behind a visible key. The coins are listed one by one.
- `hidden`: there are coins, but only a hash is on-chain so far.
- `empty`: nothing is held there.
- `NOT ACTIVE`: a SegWit v2 or later output type that no soft fork has activated.
- `unread`: the API did not answer.

A spend that is still in the mempool already counts as exposure.

Supported watch inputs: any address; raw public keys (p2pk); `xpub`/`ypub`/`zpub` and their `tpub`/`upub`/`vpub`
test-network forms; descriptors `pkh()`, `wpkh()`, `sh(wpkh())`, `tr(KEY)` and `addr()`, with key origins,
BIP-389 `<0;1>` multipath and BIP-380 checksums. Multisig descriptors and Taproot script trees are refused with a
message. Use `--script pkh|sh-wpkh|wpkh|tr` with a plain `xpub`, which does not say its script type.

### plan-move

```sh
bitcoin-quantum-tools plan-move zpub6r... \
  --to bc1q<fresh address from your wallet> \
  --fee-rate hour \
  --dry-run

bitcoin-quantum-tools plan-move zpub6r... --to bc1q<fresh> --fee-rate 3 --out sweep.psbt
```

The planner re-runs the audit, takes every exposed coin (or only the ones you pick with `--coin txid:vout`), and
builds one unsigned PSBT that sends them to your destination:

- **Fee rate:** a number in sat/vB, or a preset read from the API: `fastest`, `half-hour`, `hour`, `economy`,
  `minimum`. Sizes are estimated worst-case, so the real rate is never lower than the one you chose. Rates above
  500 sat/vB, or a fee above half the amount, need `--allow-high-fee`.
- **Destinations** must be fresh. They are checked through the API and refused if they have any history. They
  must not be one of the swept addresses. They must be a hashed type: Taproot needs `--allow-taproot`, and p2pk,
  `bc1z` and other inactive types are always refused.
- **`--split per-address`** builds one PSBT per swept address, each to its own `--to`, so the sweep does not link
  your addresses.
- **What each input carries:** the full previous transaction (checked against the txid, amount and script) for
  legacy inputs, and for SegWit v0 inputs when it can be read. SegWit and Taproot inputs also carry their witness
  UTXO. Taproot inputs carry their internal key when a descriptor gave it, and every input carries its BIP-32
  derivation when it came from an xpub or descriptor.
- **Transaction settings:** RBF is on (`nSequence = 0xfffffffd`), and the lock time is the current block height
  (anti fee-sniping).
- **Self-check:** each PSBT is decoded again and verified to be unsigned, with the planned output and fee, before
  it is shown.

Open the PSBT in your own wallet (Sparrow, Bitcoin Core, a hardware wallet's companion app, ...). Check it, sign it
and broadcast it there. Inputs whose spending script the tool cannot know, such as p2wsh, p2sh not from a descriptor
or p2pk, need your wallet to add it, and the plan says so.

### Network and API options

`--network mainnet|testnet|testnet4|signet|regtest`, `--api <url>` (repeatable; also `BQT_API`),
`--min-interval-ms` (default 250, at least 100), `--timeout-ms`, `--json`. Requests are GET only, one at a time.
A 429 answer pauses all requests, honouring `Retry-After`, and a failing server falls back to the next API.

## Library

```ts
import { ChainReader, Esplora, NETWORKS, parseDescriptor, scanSpecs, planMove, parseAddress } from "bitcoin-quantum-tools";

const chain = new ChainReader(new Esplora({ bases: NETWORKS.mainnet.esplora }));
const report = await scanSpecs(chain, [parseDescriptor("zpub6r...")], NETWORKS.mainnet);
const plan = await planMove({
  utxos: report.exposedUtxos,
  destinations: [parseAddress("bc1q...")!],
  feeRate: 3,
  net: NETWORKS.mainnet,
  chain,
});
console.log(plan.psbts[0].psbt); // base64, unsigned
```

## Tests

```sh
npm test          # offline: fixtures and mocked APIs only, no network
npm run smoke     # manual: read-only GET requests to the live public APIs
```

The suite includes:

- the BIP-174 test vectors (valid PSBTs round-trip byte for byte, invalid ones are rejected, the creator vector
  is rebuilt exactly)
- the BIP-173/350 address vectors, the BIP-380 checksum and key-expression vectors, and BIP-32 public derivation
- the BIP-44/49/84/86 address vectors
- checks on the source itself: no signing, finalising, broadcasting or private-key code paths, and dependencies
  pinned to exact versions

## Status

Version 0.2.0. Not audited. Not published to npm; install from this repository. See [SECURITY.md](SECURITY.md) and
[CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
