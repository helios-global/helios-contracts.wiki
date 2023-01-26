Liquidity Pools, referred to as "Pools" in the Helios protocol are utilized to aggregate funding from Liquidity Providers and loan it out to earn interest. There are three main actors that interact with Pools:

* Liquidity Providers
* Pool Delegates

## Liquidity Providers

Liquidity Providers provide capital to the Pool. The capital is then applied to fund loans to Borrowers which are approved by the Pool Delegate.

Liquidity Providers are able to perform the following actions:

* `deposit`: Deposits funds (e.g. USDC) into the Pool (funds are actually held in the LiquidityLocker).
* `approve`: Approve contracts to use a certain amount of PoolFDTs.
* `withdraw`: Withdraws funds (e.g. USDC) from the Pool (all interests will be withdrawn by withdrawFunds).
* `transfer`: Transfer PoolFDTs (allowing for potential integrations/secondary markets).
* `withdrawFunds`: Claims interest earned to-date.
* Other ERC20 functionality

## Borrowers
Borrowers are able to perform the following actions:
* `drawdown`: Get funds from pool
* `makePayment`: Make Payment to pool

## Pool Delegates

Pool Delegates are in charge of managing the Pool's liquidity in a way that will earn an attractive yield. In order to open a Pool, a Pool Delegate must first be whitelisted by the Helios Globals address. Once the Pool has been finalized, the Pool Delegate can start earning a portion of the interest earned using the capital from the LiquidityLocker.

Pool Delegates are able to perform the following actions (with the exception of claim, which can also be called by a Pool Admin):
* `finalize`: Finalize Pool so LPs can deposit funds.
* `deactivate`: Deactivates the Pool, permanently shutting it down.
* `setBorrower`: Allow borrower drawdown and makePayment.