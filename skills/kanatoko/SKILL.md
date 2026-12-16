---
name: kanatoko
description: Write or adapt Rust integration tests for a local Soroban Wasm contract against Stellar mainnet state with Kanatoko. Use for fork tests, interactions with deployed protocols such as Soroswap, or offline replay of a saved ledger fixture. Skip for isolated unit tests and live deployments.
---

# Test a local Soroban contract with Kanatoko

Start in the developer's repository. Identify the local contract, the deployed
protocol it calls, and the observable result the developer cares about. Use a
capture when actual protocol code or ledger state matters. A local SDK asset
is often enough for generic token behavior.

## Test the developer's contract

1. Find the integration test package, constructor and Wasm build command.
   Rebuild changed contract sources using the project's toolchain. Check the
   path and SHA-256 of the Wasm consumed by `contractimport!`. A
   matching hash identifies the pinned file. It cannot tell you whether
   the file was built from the current source. Verify the build before
   updating a pin.
2. Keep Kanatoko in the host test package. For the reference Protocol 30
   fixture, use `kanatoko = { version = "=30.1.1", features = ["capture"] }`
   under `[dev-dependencies]`. The feature exposes the offline runner too.
   Import test SDK types from `kanatoko::soroban_sdk`. Preserve the contract's
   own dependencies. For an existing fixture, check its network, protocol and
   original lockfile before choosing a version.
3. In the scenario closure, use `fork.deploy(wasm, constructor_args)` for the
   local build and `fork.contract(address)` for the captured protocol. Create
   typed clients with `fork.env()`. Keep setup deterministic. The demo's
   `local_user` creates a classic account and uses a trustline and mocked
   admin mint for a Stellar Asset Contract. Other tokens may need different
   funding. State explicitly when `mock_all_auths()` replaces authorization.
4. Derive expected amounts from the fixture in integer base units. Check both
   the result and the state change, including unchanged balances on refusal.
   Keep related calls in one closure and replay independent cases separately.
   Propagate or assert the result of `.run(...)` so a fixture error fails the test.

## Choose a fixture

For an existing mainnet bundle, use `mainnet().cache(path).offline().run(...)`.
Kanatoko's `.offline()` prevents RPC reads. Cargo's `--offline` only controls
dependency access.

The demo bundle covers a specific set of ledger keys. A different contract,
account label or extra read can produce `UnknownLedgerKeys`. Treat that as a
gap in the fixture. Never substitute zero or infer a contract failure.

If new state is needed, check that read-only RPC access is in scope and that
[Kanatoko](https://github.com/roman-karpovich/kanatoko#your-contract-against-mainnet)
supports the network protocol. The reference version defaults to
`https://mainnet.sorobanrpc.com`. Use a new path and run the same scenario
first with `.cache(path).refresh()`, then with `.cache(path).offline()`.
Discovery may run the closure several times. Keep external side effects out
of it. Preserve existing reference fixtures unless replacement was requested.

## Run the reference swap

Use the [tested demo revision](https://github.com/roman-karpovich/kanatoko-integrator-demo/tree/24f5f391b0c70a2115a25a532aaf7588cdad6b88)
in a separate checkout. Its committed Wasm and fixture suffice for replay.
The first setup may download Rust 1.91.0 via rustup and Cargo dependencies.
Skip the fetch if already cached and working offline.

```sh
cargo fetch --locked
cargo test --locked --offline --test demo -- --nocapture
```

Expect two passes and one ignored refresh test. In
[tests/demo.rs](https://github.com/roman-karpovich/kanatoko-integrator-demo/blob/24f5f391b0c70a2115a25a532aaf7588cdad6b88/tests/demo.rs),
`run_dca` swaps 10 USDC through Soroswap. An immediate retry returns
`TooEarly`. One day later the swap succeeds. Another account moves the price,
then `BelowLimit` leaves both reserves unchanged. The ignored
`refresh_dca_capture` test replaces the committed fixture if explicitly run.

## Add a boundary case

Append this independent test to the demo's `tests/demo.rs`. Reuse the demo's
setup and account label so the same fixture covers the required keys.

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

Run `cargo test --locked --offline --test demo daily_boundary -- --exact`.
Confirm `test daily_boundary ... ok` and `1 passed`. A successful exit with
zero matching tests does not verify the scenario.

Report the command, test count, Wasm hash, fixture ledger and protocol from
`provenance`, inputs, observed results and mocked conditions. Local replay
does not establish signature validity, inclusion, ordering, fees, archival
or live prices. It requires no wallet, signing or submission.
