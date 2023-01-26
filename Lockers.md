In order to allow for a higher degree of modularity and flexibility in the creation/management of Pools and any further concepts in the Helios protocol, used dedicated smart contracts (referred to as "Lockers") to hold custody of assets.

* `LiquidityLocker`: Holds custody of the ERC-20 asset used for liquidity for funding Loans.

In order for any new Locker strategy to be implemented, its corresponding Factory must be whitelisted in HeliosGlobals using setValidSubFactory. This ensures that every Locker strategy has been audited and vetted by the Helios smart contracts team and is considered to be safe for use.