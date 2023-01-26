Liquidity Pools, referred to as "Pools" in the Helios protocol are utilized to aggregate funding from Liquidity Providers and loan it out to earn interest. There are three main actors that interact with Pools:

* Liquidity Providers
* Pool Delegates

## Liquidity Providers

Liquidity Providers provide capital to the Pool. The capital is then applied to fund loans to Borrowers which are approved by the Pool Delegate.

Liquidity Providers are able to perform the following actions:

* deposit: Deposits funds (e.g. USDC) into the Pool (funds are actually held in the LiquidityLocker).
* approve: Approve contracts to use a certain amount of PoolFDTs.
* withdraw: Withdraws funds (e.g. USDC) from the Pool, plus any interest.
* transfer: Transfer PoolFDTs (allowing for potential integrations/secondary markets).
* withdrawFunds: Claims interest earned to-date.
* Other ERC20 functionality