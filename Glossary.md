## Smart Contracts

* PoolLib: External library that performs calculations for Pool.
* SafeMathInt: SafeMath library.
* SafeMathUint: SafeMath library.
* BasicFDT: Basic FDT implementation for revenue, abstract.
* FDT: ERC-2222 token for distributing funds to token holders.
* PoolFDT: Pool inheritance of ExtendedFDT.
* LiquidityLocker: Holds custody of the liquidityAsset of a Pool.
* LiquidityLockerFactory: Deploys LiquidityLockers.
* HeliosGlobals: Central contract for managing allowlists (factories, pool delegates, calculators, assets) and general parameters for the protocol. Controlled by the governor.
* Pool: Contains all logic for LP deposits, withdrawals, Pool funding, claiming, all accounting related to Pool.
* PoolFactory: Deploys Pools.

## Terminology/Variables

### Tokens
* liquidityAsset: ERC-20 contract of asset used as liquidity for Pools.
* FDT: Funds Distribution Token - used to distributed gains/losses to token holders.
* PoolFDT: FDT issued to Pool Liquidity Providers to register gains/losses from a Pool.
* principalOut: Sum of all outstanding principal on Loans.
* lockupPeriod: Unix timestamp during which withdrawal is not allowed.

### Helios Globals
* governor: Governor is responsible for management of global Helios variables.
* globalAdmin: Admin of the whole network, has the power to switch off/on the functionality of entire protocol.
* protocolPaused: Switch to paused the functionality of the entire protocol.
* isValidLiquidityAsset: Mapping of valid liquidityAssets.
* isValidPoolDelegate: Validation data structure for Pool Delegates (prevent invalid addresses from creating pools).
* isValidPoolFactory: Mapping of valid pool factories.
* validSubFactories: Mapping of valid sub factories.