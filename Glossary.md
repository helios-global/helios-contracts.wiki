## Smart Contracts

* `PoolLibrary`: External library that defines Pool data structures.
* `LiquidityLocker`: Holds custody of the liquidityAsset of a Pool.
* `LiquidityLockerFactory`: Deploys LiquidityLockers.
* `HeliosGlobals`: Central contract for managing allowlists (factories, assets) and general parameters for the protocol. Controlled by the admin.
* `AbstractPool`: Abstraction level for Pool and Blended Pool. Just parent class of all types of Pools. 
* `Pool`: Contains all logic for LP deposits, withdrawals, Pool funding, claiming, all accounting related to Pool.
* `BlendedPool`: Another type of Pool without specific relation to concrete Project or investment limitations.
* `PoolFactory`: Deploys Pools.
* `DepositsHolder`: Store and manage liquidity providers information. Used only by pool itself. 

## Terminology/Variables

### Pool
* `liquidityAsset`: ERC-20 contract of asset used as liquidity for Pools.
* `principalOut`: Sum of all outstanding principal on Pool.
* `lockupPeriod`: Unix timestamp during which withdrawal is not allowed.
* `investmentPoolSize`: Total allowed liquidity amount for Pool
* `minInvestmentAmount`: Min allowed investment by Liquidity Provider.
* `totalDeposited`: Total ever minted tokens amount.
* `poolInfo`: Keep general pool information.

### Helios Globals
* `admin`: Admin of the whole network, has the power to switch off/on the functionality of entire protocol.
* `protocolPaused`: Switch to paused the functionality of the entire protocol.
* `isValidLiquidityAsset`: Mapping of valid Liquidity Assets.
* `isValidPoolFactory`: Mapping of valid Pool Factories.
* `isValidLiquidityLockerFactory`: Mapping of valid Liquidity Locker factories.