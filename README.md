# revert-fork-helpers

Lightweight helper utilities for foundry fork tests in Security Math
disclosure repos.

Provides:
- `ForkPin.sol` — pin a fork to a specific block with auto-fallback to public RPC
- (planned) `ChainlinkTime.sol` — time travel helpers for oracle freshness tests
- (planned) `BalancerFlash.sol` — Balancer V2 flash loan test wrapper

## Install

```bash
forge install securitymath/revert-fork-helpers
```

Or as git submodule:

```bash
git submodule add https://github.com/securitymath/revert-fork-helpers.git lib/revert-fork-helpers
```

Then in your test:

```solidity
import "revert-fork-helpers/ForkPin.sol";

contract MyTest is Test {
    ForkPin fork = new ForkPin();

    function setUp() public {
        fork.pin(195_000_000);  // Arbitrum block
    }

    function testStuff() public {
        // ...
    }
}
```

## License

MIT — © 2024 Security Math
