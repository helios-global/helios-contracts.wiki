Creating a Pool in Helios is a multi-step process, which requires the following prerequisite transactions (assuming that the Helios protocol is in a fresh, newly deployed state)

### Admin Transactions (all one-time transactions, prerequisite to the creation of a Pool)

1. Deploy PoolFactory
2. Deploy LiquidityLockerFactory
3. `globals.setValidPoolFactory(address(poolFactory), true);` - Validate PoolFactory
4. `globals.setValidSubFactory(address(poolFactory), address(LiquidityLockerFactory), true)` - Validate SubFactory
5. `globals.setLiquidityAsset(address(ASSET), true)` - set allowed Liquidity Asset


### PoolDelegate Transactions
1. Create a Pool from the PoolFactory:
`function createPool()`