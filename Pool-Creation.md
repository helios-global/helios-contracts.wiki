Creating a Pool in Helios is a multi-step process, which requires the following prerequisite transactions (assuming that the Helios protocol is in a fresh, newly deployed state)

### Governor Transactions (all one-time transactions, prerequisite to the creation of a Pool)

1. Deploy PoolFactory
2. `globals.setValidPoolFactory(address(poolFactory), true);` - Validate PoolFactory
3. `globals.setPoolDelegateAllowlist(address(poolDelegate), true);` - Validate PoolDelegate
4. `setValidBalancerPool(address(bPool), true);` - Validate Balancer pool

### PoolDelegate Transactions
1. Create a Pool from the PoolFactory:
`function createPool()`