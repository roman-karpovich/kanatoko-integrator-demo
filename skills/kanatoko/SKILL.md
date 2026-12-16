---
name: kanatoko
description: Write and run Rust integration tests for a local Soroban Wasm contract against Stellar mainnet state captured with Kanatoko. Use for fork tests, real protocol integrations such as Soroswap, or reproducing a contract outcome offline without deploying.
---

# Test a local Soroban contract with Kanatoko

Start with the behavior the developer cares about. Identify the local contract,
the external contracts it calls, and an observable result such as the amount
received, a change in pool reserves, or a specific refusal with no balance change.
Work in the developer's repository when they provide one.

## Run the reference scenario

For a working example, use the [integrator demo](https://github.com/roman-karpovich/kanatoko-integrator-demo).
Use an existing checkout or clone it into a fresh directory. From its root, with
Rust installed via rustup, run the following. Skip the fetch if already cached
and working offline.

```sh
cargo fetch --locked
cargo test --locked --offline --test demo -- --nocapture
```

The two replay tests should pass. The refresh test is intentionally ignored.
The committed Wasm and fixture suffice. No wallet, Stellar CLI or RPC is
required for replay.

In [tests/demo.rs](https://github.com/roman-karpovich/kanatoko-integrator-demo/blob/main/tests/demo.rs),
`run_dca` swaps 10 USDC through Soroswap. The immediate retry fails with
`TooEarly`. One day later the swap succeeds. A second account then trades
against the same pool, pushing the next quote below the contract's limit.
`BelowLimit` must leave both reserves unchanged.

## Adapt the test to the developer's contract

1. Locate the project's Wasm build command, constructor arguments and integration
   test package. Rebuild the local Wasm after source changes. Check the file
   consumed by `contractimport!` and its SHA-256 if pinned. Cargo can otherwise
   keep testing an older binary.
2. Keep Kanatoko in the host-side test package. For the demo's Protocol 30
   fixture the dev dependency is
   `kanatoko = { version = "=30.1.1", features = ["capture"] }`.
   Import SDK types from `kanatoko::soroban_sdk` in the test. For a different
   fixture, check its network, protocol and original lockfile before choosing
   a version. Keep the contract's own SDK dependencies separate.
3. In the scenario closure, use `fork.contract(address)` for the real protocol
   and `fork.deploy(wasm, constructor_args)` for the local build. Use a generated
   client with `fork.env()`. For a caller with assets, follow the demo's
   `local_user` setup. A funded account may still need a trustline. Keep account
   setup, funding and any `mock_all_auths()` explicit and local.
4. Calculate expected values from the fixture in integer base units. Assert
   both the return value or typed error and the relevant state change. Keep
   calls in one closure when testing a sequence. Start a fresh replay for an
   independent case.

For example, add this independent case to the demo's `tests/demo.rs` to test
the daily boundary. Reuse its user label and setup so the fixture covers the
same ledger keys. Run it with `cargo test --locked --offline --test demo daily_boundary`.

```rust
#[test]
fn daily_boundary() {
    mainnet()
        .cache(BUNDLE)
        .offline()
        .run(|fork| {
            fork.mock_all_auths();
            let env = fork.env();
            let router = fork.contract(ROUTER);
            let user = local_user(fork, "dca-user", 10 * TEN_USDC);
            let limit = quote_ten_usdc(fork) * 9 / 10;
            let settings = (router, user, usdc_to_xlm(fork), TEN_USDC, limit);
            let address = fork.deploy(dca::WASM, settings);
            let dca = dca::Client::new(env, &address);

            dca.execute();
            let (xlm, usdc) = pool_reserves(fork);
            let next = env.ledger().timestamp() + DAY;
            env.ledger().set_timestamp(next - 1);
            assert_eq!(dca.try_execute(), Err(Ok(dca::Error::TooEarly)));
            assert_eq!(pool_reserves(fork), (xlm, usdc));

            env.ledger().set_timestamp(next);
            let out = dca.execute();
            assert_eq!(pool_reserves(fork), (xlm - out, usdc + TEN_USDC));
        })
        .expect("replay the daily boundary");
}
```

## Capture only when needed

Use `mainnet().cache(path).offline().run(...)` for a saved mainnet fixture.
Cargo's `--offline` only controls dependency access. Kanatoko's `.offline()`
prevents RPC reads. A missing key (`UnknownLedgerKeys`) means the bundle lacks
evidence for that read. Do not substitute zero or infer a contract failure.

For a new integration needing live state, confirm that read-only RPC access
is in scope and that the [Kanatoko version](https://github.com/roman-karpovich/kanatoko#your-contract-against-mainnet)
supports the network protocol. Capture to a new path with
`mainnet().cache(path).refresh().run(...)`, then replay the same closure
offline. Discovery can execute the closure several times. Keep external
side effects out of it. Preserve existing reference fixtures unless the
developer wants to replace them. The demo's ignored `refresh_dca_capture`
test explicitly replaces its bundle.

Report the test command, ledger and protocol from the fixture's `provenance`,
the inputs and actual result, and any mocked authorization or time changes.
Separate the local result from claims about signatures, transaction inclusion,
fees or live market prices. This workflow needs no signing or submission.
