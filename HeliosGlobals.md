HeliosGlobals is an administrative contract that acts as a central source for information/parameters needed by various contracts in the protocol. HeliosGlobals parameters are governed by the Governor multisig, which will eventually progress to be a token-conrolled DAO contract.

HeliosGlobals will also have the capability to stop every function in the protocol with a security multisig. This is to protect against any possible exploits that could occur. Once the protocol is stable and considered to be in a safe state, this functionality will be revoked.

HeliosGlobals governs the following parameters:

* globalAdmin - The Global Admin of the whole network. Has the power to switch off/on the functionality of entire protocol.
* governor - Governor address that has authority to adjust all of these parameters

HeliosGlobals also governs allowlisting for:

* Pool Delegates
* Pool Factories
