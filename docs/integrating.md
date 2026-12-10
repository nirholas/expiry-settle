# Integrating ExpirySettle

## From Solidity

The hook's constructor takes the chain's v4 `PoolManager`; the contract must sit at an address with the `0x1880` permission bits (see [deploying](deploying.md)). The pool's `fee` must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`.

```solidity
import {ExpirySettleHook} from "expiry-settle/src/hooks/ExpirySettleHook.sol";
import {PoolKey} from "@uniswap/v4-core/src/types/PoolKey.sol";
import {LPFeeLibrary} from "@uniswap/v4-core/src/libraries/LPFeeLibrary.sol";

PoolKey memory key = PoolKey({
    currency0: currencyA,          // must sort below currency1
    currency1: currencyB,
    fee: LPFeeLibrary.DYNAMIC_FEE_FLAG,
    tickSpacing: 60,
    hooks: IHooks(address(hook))
});

// configure and initialize in the same transaction: configure is only locked by initialization
hook.configure(key, ExpirySettleHook.Config({ maturity: uint64(block.timestamp + 30 days), windowSeconds: 1 hours, baseFee: 500, settlementFee: 50_000 }));
poolManager.initialize(key, startingSqrtPriceX96);
```

## Identifying the hook from an address

Any caller holding only a hook address can find out what it is, without a registry:

```solidity
IHookMetadata(hookAddress).hookName();   // "ExpirySettle"
IHookMetadata(hookAddress).specURI();    // points at hook.json
```

The permission bits are in the address itself: the low fourteen bits of the hook address are the callbacks it implements, so a caller can read them with no call at all.

## Things that will bite you

- **The pool must be initialized with the dynamic-fee flag.** The hook reverts at `afterInitialize` otherwise. This is the single most common integration failure.
- **Configure before you initialize.** The parameters are fixed for the pool's lifetime, and a pool the hook was never configured for cannot be created at all.
- **Anyone can configure a key that has no pool yet, and the last call wins.** Until the pool is initialized, `configure` can be called again by anyone. Configure and initialize in one transaction. If someone configured your key with terms you did not want, pick a different `tickSpacing` and configure that instead. It is a different pool id and it costs them their gas.
- **The maturity is checked at `configure`.** Initialize soon after, or the pool may be born inside its window or already matured.
- **Deterministic addresses are not deployments.** An address published before a deploy is where the hook *will* be. There is no code at it until the deploy runs.

More at https://expiry-settle.pages.dev.
