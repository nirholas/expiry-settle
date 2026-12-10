# AGENTS.md

Notes for AI coding agents working in this repository. Everything here comes from the files in the tree.

## What this repository is

ExpirySettle is a Uniswap v4 hook (Solidity 0.8.26, Foundry, EVM `cancun`). It claims `afterInitialize`, `beforeAddLiquidity` and `beforeSwap` (address mask `0x1880`), overrides the LP fee with a quadratic ramp from `baseFee` to `settlementFee` over the last `windowSeconds` before `maturity`, reverts swaps and liquidity adds from maturity on (removal is never blocked) and exposes the frozen price as `settlementPrice`. It has no owner and holds no funds. It is unaudited.

## Layout

- `src/hooks/ExpirySettleHook.sol`: the hook. The NatSpec holds the summary, prior art and limitation that feed `hook.json` and the site.
- `src/base/`: `ForgeFeeHook` (OpenZeppelin `BaseOverrideFee` plus metadata), `PoolConfigurable` (permissionless per-pool configuration, locked by pool initialization), `ForgeMetadata`.
- `src/libraries/`: `FeeMath` (fee validation, clamped add), `Chains` (v4 `PoolManager` address per chain id).
- `src/demo/` and `script/DeployLocal.s.sol`: faucet tokens, a router and a local-chain deploy for the site's demo.
- `test/ExpirySettleHook.t.sol`: unit and fuzz tests against a real `PoolManager`. `test/utils/ForgeTest.sol` is the shared harness.
- `script/Deploy.s.sol`: mines a CREATE2 salt and deploys.
- `hook.json`: generated manifest (permissions, errors, deployments). `specURI()` points at its published copy.
- `web/`: static site. `web/src/index.html` is the source, `web/build.mjs` writes `web/dist` (gitignored).
- `docs/`: `deploying.md`, `integrating.md`. `lib/`: git submodules.

## Commands

```bash
git clone --recurse-submodules https://github.com/nirholas/expiry-settle
forge build
forge test            # 16 tests, fuzz runs 512 by default
node web/build.mjs    # builds web/dist, no npm install needed
```

There is no npm install step: `package.json` only names scripts that call `forge` and `node`.

## Rules

- A change to a permission flag changes the required address bits (`0x1880`). Update `Deploy.s.sol` `FLAGS`, the test's `deployHookTo` flags, `hook.json` and the README together.
- `configure` is locked by pool initialization only, so a second call before `initialize` overwrites the first. Do not describe it as one-shot.
- The maturity is checked against the time of the `configure` call, not of `initialize`. A pool initialized after its maturity is born matured.
- No swap ever pays exactly `settlementFee`: the ramp reaches it at maturity, when swaps already revert.
- Liquidity removal must stay unblocked after maturity.
- Do not describe the hook as deployed, audited or production-ready. The addresses in `hook.json` marked `deterministic` have no code at them.
- Never commit `.env` or a private key. `PRIVATE_KEY` and `RPC_URL` come from the environment.
- Do not add GitHub Actions workflows.
- Commit messages follow `type(scope): what changed and why`.

## Where to raise things

- Bugs and ideas: https://github.com/nirholas/expiry-settle/issues
- Security issues: https://github.com/nirholas/expiry-settle/security/advisories/new, never a public issue.
