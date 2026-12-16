# Kanatoko integrator demo

Test a local Soroban contract against the Soroswap router and pool captured
from Stellar mainnet. [Kanatoko](https://github.com/roman-karpovich/kanatoko)
runs the swap on your machine. Advance the clock, move the price with another
swap, then check whether your contract still trades.

[Run the demo](#run-it) · [Read the Rust test](tests/demo.rs) ·
[Use the Kanatoko agent skill](skills/kanatoko/SKILL.md)

- This is an example contract. It is not audited and not for production.
- It is not affiliated with Soroswap.
- The Soroswap router and pair run their original WASM from the capture.
- Funding and authorization are mocked locally. No transaction is submitted.
- Ledger time and price here are local test conditions. They say nothing about
  how the network or market will behave.
- A passing test does not prove fees, transaction admission, ordering or state
  archival.

## What it shows

`contracts/dca` lets a user swap through a router at most once per day, and only
while the quote meets the user's limit. Its settings are fixed at installation.
The test deploys it locally and runs it against the real Soroswap router
`CAG5LRYQ5JVEUI5TEID72EYOVX44TTUJT5BQR2J6J77FH65PCCFAJDDH` and XLM/USDC pair
`CAM7DY53G63XA4AJRS24Z6VFYAFSSF76C3RZ45BE5YU3FQS5255OOABP`.

```rust
let limit = quote_ten_usdc(fork) * 9 / 10;
let settings = (router.clone(), user, usdc_to_xlm(fork), TEN_USDC, limit);
let dca_address = fork.deploy(dca::WASM, settings);
let dca = dca::Client::new(env, &dca_address);

// The first run swaps through the real router and moves the real pool.
let (xlm_before, usdc_before) = pool_reserves(fork);
let xlm_out = dca.execute();
let expected = (xlm_before - xlm_out, usdc_before + TEN_USDC);
assert_eq!(pool_reserves(fork), expected);

// Immediately again: the contract refuses.
assert_eq!(dca.try_execute(), Err(Ok(dca::Error::TooEarly)));

// One day later it runs again.
env.ledger().set_timestamp(env.ledger().timestamp() + DAY);
let second_xlm_out = dca.execute();
```

## Observed results

Captured at [mainnet ledger 66026344](https://horizon.stellar.org/ledgers/66026344)
on Protocol 30. The table uses base units (10,000,000 per XLM or USDC).
The limit is 90% of the starting quote for a swap of 10 USDC.

| Step | Result |
| --- | --- |
| Starting reserves (XLM, USDC) | `(96997066744, 11184425744)` |
| First `execute` | `100000000` USDC units in, `857009906` XLM units out. Reserves become `(96140056838, 11284425744)` |
| Immediately again | `TooEarly` |
| One day later | `100000000` USDC units in, `841976264` XLM units out |
| Another account swaps `2276885148` USDC units | The next quote falls to `575658509` XLM units, below the limit of `771308915` |
| Next day | `BelowLimit`, with both reserves unchanged |
| Read the router's uncaptured USDC balance | `UnknownLedgerKeys` (one missing key) |

`cargo test --locked -- --nocapture` prints these swap and quote values.

## Run it

Install Git and rustup. This repository pins Rust 1.91.0, which rustup
downloads if it is not already installed. The contract WASM
and capture are committed, so you do not need Stellar CLI, a wallet or an RPC
endpoint to run the tests.

```sh
git clone https://github.com/roman-karpovich/kanatoko-integrator-demo.git
cd kanatoko-integrator-demo
cargo test --locked
```

Two tests pass and one is ignored. The DCA scenario and the missing-key check
always run offline, even if the bundle is missing. Only the explicit refresh
test reads from RPC. Once Cargo has downloaded the dependencies, run again
with network access disabled for Cargo as well.

```sh
cargo test --locked --offline
```

This revision pairs Kanatoko 30.1.1 with a Protocol 30 capture. The
[Protocol 29 demo](https://github.com/roman-karpovich/kanatoko-integrator-demo/tree/3b05feacd1a9fe01dc63482a2e0b6b9412aa987f)
remains available with its original lockfile and fixture.

## Re-capture

To replace `fixtures/capture.json`, first check that the Kanatoko major
matches the live protocol. Run the ignored test alone. It reads from
`https://mainnet.sorobanrpc.com` and runs the same DCA scenario locally.

```sh
cargo test --locked --test demo refresh_dca_capture -- --ignored --exact
cargo test --locked --offline --test demo -- --nocapture
```

Review the changed ledger, WASM hashes and results before committing a new
capture. Update the table and `NOTICE` to match.

## Rebuild the contract

The committed `fixtures/dca.wasm` was built with stellar-cli 30.0.1 and
Rust 1.92.0. The CLI embeds its version in the WASM.

```sh
RUSTUP_TOOLCHAIN=1.92.0 stellar contract build \
  --manifest-path contracts/dca/Cargo.toml \
  --out-dir fixtures \
  --optimize \
  --locked
```

If you change the contract, rebuild it separately and check the new SHA-256
against the pin in `tests/demo.rs`. Update the pin for the build you intend
to test before rerunning the offline tests.

## License

Licensed under either the MIT License or the Apache License, Version 2.0, at
your option. See `LICENSE-MIT`, `LICENSE-APACHE` and `NOTICE`.
