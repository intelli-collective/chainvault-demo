# ChainVault demo

One small Hardhat 3 project with an **Escrow** contract, used to try and test
[ChainOps](https://github.com/intelli-collective/ChainOps). It has a known Slither finding on
purpose. Test fixture only. Never deploy it with real funds.

## Contents

| Path | What it is |
|---|---|
| `contracts/Escrow.sol` | Escrow with a known Slither finding (default) |
| `contracts/Escrow.t.sol` | Hardhat Solidity test (2 tests, no `forge-std`) |
| `variants/fixed/Escrow.sol` | Same contract without the finding (checks-effects-interactions in `release()`) |
| `hardhat.config.js` | Hardhat 3.24.0, solc 0.8.31 |

- Constructor: `constructor(address arbiter_, address payable payee_)`. Both must be non-zero.
  The deployer is the depositor.
- Functions: `deposit()` (payable, depositor only), `release()` and `refund()` (arbiter only).
- Events: `Deposited`, `Released`, `Refunded`.

The Solidity test lives in `contracts/`, not `test/`: crytic-compile 0.4.2 (used by
Slither 0.11.6) maps only `project/contracts/...` source names from Hardhat 3 build info, and
fails with `Unknown file: project/test/...` otherwise.

## Commands

```bash
npm ci                  # first install: needs the network
npx hardhat compile     # first run downloads solc 0.8.31 into the Hardhat cache
npx hardhat test        # 2 passing (2 solidity)
```

After the first install and compile, both commands work offline (checked with `unshare -rn`).

## Expected Slither findings

Slither 0.11.6, `slither .` in this folder, default detectors (checked 2026-12-05).

| Detector | Impact | File | Default | Fixed variant |
|---|---|---|---|---|
| `reentrancy-eth` | High | `contracts/Escrow.sol` (`release()`) | 1 | 0 |
| `reentrancy-events` | Low | `contracts/Escrow.sol` (`release()`) | 1 | 0 |
| `low-level-calls` | Informational | `contracts/Escrow.sol` (`release()`, `refund()`) | 2 | 2 |
| `incorrect-equality` | Medium | `contracts/Escrow.t.sol` (balance checks in the test) | 2 | 2 |
| `naming-convention` | Informational | `contracts/Escrow.t.sol` (`test_...` names) | 2 | 2 |

The two `reentrancy-*` rows are the known findings. To get the variant without them (for
example, to show a finding become Fixed in a later scan):

```bash
cp variants/fixed/Escrow.sol contracts/Escrow.sol
```

ASSUMPTION: other Slither or crytic-compile versions may report different detectors or counts;
re-check this table when the runner image pins a different version.

## Source

Copied from `apps/api/test/fixtures/chainvault/` in
[ChainOps](https://github.com/intelli-collective/ChainOps). Change the fixture there first, then
copy it here. This repository holds no secrets.

.

TM4 pipeline verification trigger - 2026-12-27.
