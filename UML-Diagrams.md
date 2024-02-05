# HeliosGlobals UML Class Diagram


```plaintext
+------------------------+
| <<  Smart Contract  >> |
|    HeliosGlobals       |
+------------------------+
| - protocolPaused: bool |
| - isValidPoolFactory: mapping(address => bool) |
| - isValidLiquidityAsset: mapping(address => bool) |
| - isValidLiquidityLockerFactory: mapping(address => bool) |
+------------------------+
| <<      state         >>|
| - USER_ROLE: bytes32   |
+------------------------+
| <<      event         >>|
| - ProtocolPaused(bool: _pause) |
| - Initialized()        |
| - LiquidityAssetSet(asset: _asset, decimals: uint256, symbol: string, valid: bool) |
| - ValidPoolFactorySet(poolFactory: address, valid: bool) |
| - ValidLiquidityLockerFactorySet(liquidityLockerFactory: address, valid: bool) |
+------------------------+
| <<  constructor  >>    |
| + HeliosGlobals(_admin: address) |
+------------------------+
| <<    external    >>   |
| + isAdmin(_account: address): bool |
| + setProtocolPause(_pause: bool): external |
| + setValidPoolFactory(_poolFactory: address, _valid: bool): external |
| + setValidLiquidityLockerFactory(_liquidityLockerFactory: address, _valid: bool): external |
| + setLiquidityAsset(_asset: address, _valid: bool): external |
+------------------------+
| <<  modifiers  >>      |
| - onlyAdmin(): modifier|
+------------------------+
