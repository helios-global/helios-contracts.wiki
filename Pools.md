Liquidity Pools, referred to as "Pools" in the Helios protocol are utilized to aggregate funding from Liquidity Providers and loan it out to earn interest. There are three main actors that interact with Pools:

* Liquidity Providers
* Pool Delegates

## Liquidity Providers

Liquidity Providers provide capital to the Pool. The capital is then applied to fund loans to Borrowers which are approved by the Pool Delegate.

Liquidity Providers are able to perform the following actions:

* `deposit`: Deposits funds (e.g. USDC) into the Pool (funds are actually held in the LiquidityLocker).
* `approve`: Approve contracts to use a certain amount of PoolFDTs.
* `withdraw`: Withdraws funds (e.g. USDC) from the Pool.
* `withdrawYield`: Claims interest earned to-date.
* `reinvestYield`: Reinvest interest earned as new deposit.
* Other ERC20 functionality

## Pool admin is able to perform the following actions (with the exception of claim, which can also be called by a Pool Admin):

* `borrow`: Get funds from pool
* `repay`: Make Payment to pool
* `distributeYields`: Calculate yields of Liquidity Providers
* `concludePendingWithdrawal`: Manual action - used for unhappy path after yield withdraw failure
* `concludePendingYield`: Manual action - unhappy path after withdrawal failure