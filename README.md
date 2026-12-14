# clone-lin-morpho-baddebt

Experimental **LIN** clone of Morpho Blue `liquidate` leftover **bad-debt**
(uint64-scale remaining collateral == 0, then `UtilsLib.min(totalBorrowAssets,
remainingShares.toAssetsUp(...))` socialized onto `totalSupplyAssets`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - `src/libraries/UtilsLib.sol` sha256 `481ea38f0e9f887299c4d35e1f0d8cdfcf795f805b6219d745eb052fdee234c7` blob `ab1a67ca957d05bcd21b535b579fa8783d0b6025` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_baddebt.lin`](src/lin_morpho_baddebt.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_baddebt_c11.c`](test/oracles/morpho_baddebt_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_baddebt_kernel.c`](test/oracles/morpho_baddebt_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_baddebt/` and `make morpho-baddebt-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/SharesMathLib VIRTUAL_SHARES. Not a production Morpho Blue liquidator.

Named goldens (uint64-scale leftover of `liquidate` bad-debt):

| id | inputs | result |
|---|---|---|
| should(0) | leftover of remaining coll==0 | **1** |
| should(1) | leftover of leftover collateral | **0** |
| assets_up(1000, 10000, 10000) | leftover of exact ceil | **1000** |
| assets_up(1, 10000, 3000) | leftover of ceil(10000/3000) | **4** |
| assets_up(1000, 500, 10000) | leftover of 50 exact | **50** |
| assets_up(3, 10, 3) | leftover of last-position ceil | **10** |
| assets_up(10001, 10000, 10000) | leftover of shares>tbs | **0** |
| apply socialize 1000/10000/20000 | leftover of 10% remaining shares | **1000** |
| apply leftover coll | leftover of no-op | **0** |
| apply tsa=500 | leftover of supply underflow | **0** |
| apply last wipe 1000/1000 | leftover of remaining position | **1000** |
| next_tba / next_tsa / next_tbs | leftover of 10000-1000 / 20000-1000 / 10000-1000 | **9000 / 19000 / 9000** |
| WAD / I64MIN | leftover of uint256 | **ok=0** |

Remaining collateral, remaining borrow shares, and market totals are function arguments (Solidity uses storage + SharesMathLib virtual shares + Yul `min`).
Distinct from liquidate leftover LIF compose + `_isHealthy` + seize (`clone-lin-morpho-liq`), SharesMathLib leftover, MathLib `wTaylorCompounded` leftover, and AdaptiveCurveIRM leftover.

## Reproduce proofs (in lin-open)

```
make morpho-baddebt-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked / SharesMathLib VIRTUAL_SHARES=1e6 / oracle 1e36.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
