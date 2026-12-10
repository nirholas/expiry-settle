# ExpirySettle

ExpirySettle is a Uniswap v4 hook that gives a pool a maturity: swap fees ramp up on a quadratic curve across the last `windowSeconds` before it, swaps revert once it has passed, and the pool's final price is then readable as its settlement price. It is unaudited.

- **Site:** https://expiry-settle.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/ExpirySettleHook.sol`](src/hooks/ExpirySettleHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeAddLiquidity`, `beforeSwap` (3 of 14, address mask `0x1880`) |
| Fee | Dynamic LP fee through OpenZeppelin's `BaseOverrideFee`. The pool must be created with `DYNAMIC_FEE_FLAG`. Outside the window a swap pays `baseFee`, inside it the fee climbs to `settlementFee` |
| Ramp | `fee(t) = baseFee + (settlementFee - baseFee) * elapsed^2 / windowSeconds^2`, where `elapsed` is how far into the window `t` is |
| At maturity | Swaps revert with `Matured(maturity)`. Adding liquidity reverts too. Removing liquidity is never blocked |
| Settlement price | `settlementPrice(id)` returns the pool's `sqrtPriceX96` and tick after maturity, and reverts with `NotYetMatured` before it |
| Where value goes | The fee is an LP fee, paid to in-range liquidity. The hook has no payable function and takes no balance delta, so it holds no funds |
| Pools served | Any number of pools, each with its own maturity, window and fees |
| Admin | None. No owner, no pause key, no upgrade path. Anyone may call `configure` for a pool that is not initialized yet |
| Constructor | `ExpirySettleHook(IPoolManager poolManager)` |

## How it works

Any dated instrument that settles against a market price has the same problem at the end of its life. The payoff of pushing the price around is largest in the final minutes, because nobody has time left to push it back, and the cost of pushing it is the same as at any other moment. Traditional markets answer with a settlement window: the official price is an average over the closing period, so a manipulator pays for the whole window instead of one instant.

A pool cannot average its own price without an oracle, but it can change what moving the price costs. Across the last `windowSeconds` before maturity this hook ramps the fee from `baseFee` towards `settlementFee`:

```
fee(t) = baseFee + (settlementFee - baseFee) * elapsed^2 / windowSeconds^2
```

The curve is quadratic, so halfway through the window the fee has covered a quarter of the spread, and the last moments cost several times the early ones. Acting early is cheap but leaves time for others to trade against you. Acting late is expensive per basis point of move and leaves no time to respond.

At maturity the pool stops trading. Every swap reverts, so the tick can no longer move, and `settlementPrice` is simply the pool's final tick and price. Liquidity can still be removed afterwards, so a matured pool is never a trap. Adding liquidity after maturity reverts.

Four things follow from the code and are worth knowing before you pick parameters:

- **Nobody pays exactly `settlementFee`.** The ramp reaches it at the maturity timestamp, which is also the first moment swaps revert. The dearest swap possible is one second before, at a fee just under it (`feeAt` returns `settlementFee` for any time at or after maturity, but no swap can use it).
- **The maturity is validated when you configure, not when you initialize.** `configure` requires `maturity` to be more than `windowSeconds` in the future at that moment. If the pool is initialized later, nothing re-checks it: a pool initialized after its maturity is born matured and never trades. A test pins this.
- **The fee is a rate, not a cap on the move.** A larger swap pays the same percentage as a smaller one at the same time, and the whole swap is charged the fee in force when it starts. The hook raises the cost of manipulating the price, it does not bound the size of a move.
- **The hook knows nothing about what the pool settles.** It exposes a final price. Whatever references that price has to read `settlementPrice` itself.

## Prior art

Dated AMMs exist (YieldSpace and Pendle-style curves converge to par at maturity), and hooks that halt trading on a schedule exist. Settlement-window design is standard in traditional derivatives. Making the cost of moving an AMM's price rise on a convex curve into its own settlement, as the on-chain substitute for a time-averaged settlement price, is the contribution here.

## Where it does not help

It raises the cost of manipulation, it does not prevent it. A manipulator whose payoff exceeds the ramped fee will still pay it, and the right response is to size `settlementFee` against the notional settling on the price rather than against ordinary trading. The hook also cannot know what the pool settles for, so if nothing actually references `settlementPrice`, the ramp is pure cost with no benefit.

## Using it

Deploy the hook with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address needs the `0x1880` bits, so the deploy script mines a CREATE2 salt). Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band: call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists its parameters can no longer change, and a pool initialized without a configuration reverts with `PoolNotConfigured`.

```solidity
hook.configure(
    key, // key.fee must be LPFeeLibrary.DYNAMIC_FEE_FLAG
    ExpirySettleHook.Config({
        maturity: uint64(block.timestamp + 30 days),
        windowSeconds: 1 hours,   // the ramp starts one hour before maturity
        baseFee: 500,             // 0.05%, hundredths of a bip
        settlementFee: 50_000     // 5%, approached as maturity nears
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

`configure` is not locked by the first call, only by initialization: until the pool exists, anyone can call it again and overwrite the terms. Configure and initialize in the same transaction, from a script or a multicall, so nobody can slip in between. It reverts with `InvalidWindow` if `windowSeconds` is zero, `MaturityTooSoon` if the maturity is not past now plus the window, `SettlementFeeBelowBase` if the ramp would fall, and `FeeTooLarge` above 100%.

Read state with `feeAt(id, timestamp)` (reproduces the whole ramp off-chain), `quoteFee(id)`, `timeToMaturity(id)`, `hasMatured(id)` and `configOf(id)`. Inside the window every swap emits `SettlementRamp(id, secondsToMaturity, fee)`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `maturity` | `uint64` | unix seconds, more than `windowSeconds` after the `configure` call |
| `windowSeconds` | `uint32` | seconds, non-zero |
| `baseFee` | `uint24` | hundredths of a bip (`3000` = 0.30%), charged outside the window |
| `settlementFee` | `uint24` | hundredths of a bip, at least `baseFee`, at most 100% |

## FAQ

### What is ExpirySettle?

A Uniswap v4 hook that gives a pool an end date. Swap fees rise on a quadratic curve through the last `windowSeconds` before `maturity`, swaps stop at maturity, and the pool's final tick and price become its settlement price.

### Why make the fee rise towards maturity?

Because that is when moving the price pays most. With a flat fee, pushing the price in the final minutes costs the same as pushing it any other time, and nobody can react. The ramp makes each basis point of move several times dearer exactly then. It raises the price of manipulation, it does not prevent it.

### What happens after maturity?

Swaps revert with `Matured`, so the price is frozen. `settlementPrice(id)` returns that frozen `sqrtPriceX96` and tick. Adding liquidity also reverts. Removing liquidity always works, so providers can leave against the final price.

### How big is the fee at a given moment?

`feeAt(id, timestamp)` returns it. Outside the window it is `baseFee`. Inside it, the share of the spread you pay is the square of how far through the window you are: a quarter of it halfway through, nine sixteenths three quarters through. It is just under `settlementFee` one second before maturity.

### Who gets the fee?

In-range liquidity providers. The hook overrides the pool's LP fee, so the fee is paid to liquidity and never to the hook. The hook has no owner and no way to take funds.

### Can the maturity or fees be changed after launch?

Not once the pool is initialized. Before that, anyone can call `configure` for the pool key and the last call wins, so configure and initialize in one transaction. `configure` only checks the maturity against the time of the call, so a pool initialized after its maturity is born matured and cannot trade.

### Does the hook decide what the pool settles?

No. It only freezes the price and exposes it. Any contract or process that settles against the pool has to read `settlementPrice` itself. If nothing does, the ramp is a cost with no benefit.

### Which chains does it work on, and is it audited?

Any chain with a Uniswap v4 `PoolManager`. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) lists the `PoolManager` for 18 chains and the deploy script picks it from `block.chainid`. The `deterministic` addresses in [`hook.json`](hook.json) are mined CREATE2 results with no code at them: nothing here is deployed. No third party has audited the contract. It is built on OpenZeppelin's `BaseHook` and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidWindow()` | `windowSeconds` was zero, which would turn the ramp into a cliff at maturity. |
| `Matured(uint64)` | The pool has matured. Its price is final and it no longer trades. |
| `MaturityTooSoon()` | The maturity must be far enough ahead to contain the whole settlement window. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `NotYetMatured(uint64)` | The pool has not matured, so it has no settlement price yet. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SettlementFeeBelowBase()` | `settlementFee` must be at least `baseFee`; a ramp that gets cheaper into settlement inverts the point. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 3 of the fourteen:

- `afterInitialize`
- `beforeAddLiquidity`
- `beforeSwap`

Mask: `0x1880`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # ExpirySettle
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # expiry, settlement, dynamic-fee, derivatives, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/expiry-settle
cd expiry-settle
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/expiry-settle` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/expiry-settle/issues) or [start a discussion](https://github.com/nirholas/expiry-settle/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
