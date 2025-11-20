# src/LimitingPaymaster.sol  
**Package / component name**    
`LimitingPaymaster`  
  
---  
  
## Imports    
  
| Import | Purpose |  
|--------|---------|  
| `@account-abstraction/core/BasePaymaster.sol` | Base contract providing the paymaster interface and ownership logic. |  
| `@openzeppelin/contracts/utils/cryptography/ECDSA.sol` | ECDSA helper for signing / recovering signatures. |  
  
---  
  
## External data & input sources    
  
* **UserOperation** – calldata passed to all functions that interact with an account abstraction entry point.    
* **paymasterAndData** – a packed byte array supplied by the off‑chain signer, containing validity windows, spend key/max, bundler flag and the signature.    
* **msg.sender / tx.origin** – used in constructor (for verifyingSigner) and in `_postOp` to validate allowed bundlers.  
  
---  
  
## TODO comments    
  
No explicit `TODO:` markers were found in the source file.  
  
---  
  
# Summary of major code parts  
  
### 1. State variables & constants  
```solidity  
uint256 public constant newSenderPostOpOverhead = 23231;  
uint256 public constant oldSenderPostOpOverhead = 6143;  
  
address public immutable verifyingSigner;  
  
mapping (uint32 => uint96) public spent;  
mapping (address => bool) public bundlerAllowed;  
```  
* `newSenderPostOpOverhead` / `oldSenderPostOpOverhead` – gas overhead for new/old senders.    
* `verifyingSigner` – external signer that authorises the paymaster data.    
* `spent` – tracks how much gas has been spent per spend key.    
* `bundlerAllowed` – whitelist of bundlers allowed to call `_postOp`.  
  
### 2. Constructor  
```solidity  
constructor(IEntryPoint _entryPoint, address _verifyingSigner) BasePaymaster(_entryPoint) Ownable() {  
    require(address(_entryPoint).code.length > 0, "Paymaster: passed _entryPoint is not currently a contract");  
    require(_verifyingSigner != address(0), "Paymaster: verifyingSigner cannot be address(0)");  
    require(_verifyingSigner != msg.sender, "Paymaster: verifyingSigner cannot be the owner");  
    verifyingSigner = _verifyingSigner;  
}  
```  
Initialises the base paymaster and stores the external signer.    
*Checks*: entry point is a contract; signer is non‑zero and not the caller.  
  
### 3. `getHash`  
```solidity  
function getHash(UserOperation calldata userOp, uint48 validUntil, uint48 validAfter,  
                  uint32 spentKey, uint96 spentMax, bool allowAnyBundler)  
    public view returns (bytes32) { … }  
```  
Creates the hash that will be signed off‑chain.    
The hash covers all fields of `UserOperation` except `paymasterAndData`.    
Used by the external service to sign and later verified in `_validatePaymasterUserOp`.  
  
### 4. `_validatePaymasterUserOp`  
```solidity  
function _validatePaymasterUserOp(UserOperation calldata userOp, bytes32 /*userOpHash*/,  
                                   uint256 requiredPreFund)  
    internal view override returns (bytes memory context, uint256 validationData) { … }  
```  
* Parses the paymaster data.    
* Checks that enough gas has been pre‑funded (`spent[spentKey] + requiredPreFund <= spentMax`).    
* Computes the ECDSA hash and verifies the signature against `verifyingSigner`.    
* Packs context for later use in `_postOp` and returns validation data.  
  
### 5. `_packContextData`  
```solidity  
function _packContextData(UserOperation calldata userOp, uint32 spentKey,  
                           bool allowAnyBundler) internal pure returns (bytes memory) { … }  
```  
Encodes the fields that will be decoded in `_postOp`: `maxFeePerGas`, `maxPriorityFeePerGas`,  
`spentKey` and `allowAnyBundler`.  
  
### 6. `_postOp`  
```solidity  
function _postOp(PostOpMode mode, bytes calldata context,  
                 uint256 actualGasCost) internal override { … }  
```  
* Decodes the packed context.    
* Validates that the bundler is allowed (unless `allowAnyBundler` is true).    
* Calculates overhead based on whether this is a new or old sender.    
* Computes gas price as the minimum of `maxFeePerGas` and `maxPriorityFeePerGas + block.basefee`.    
* Updates the spent mapping with the actual cost plus overhead.  
  
### 7. `parsePaymasterAndData`  
```solidity  
function parsePaymasterAndData(bytes calldata paymasterAndData)  
    internal pure returns(uint48 validUntil, uint48 validAfter,  
                          uint32 spentKey, uint96 spentMax,  
                          bool allowAnyBundler, bytes calldata signature) { … }  
```  
Splits the off‑chain data into its constituent fields.    
The layout is documented in the comment block above.  
  
### 8. Ownership & bundler management  
```solidity  
function renounceOwnership() public override view onlyOwner { revert("Paymaster: renouncing ownership is not allowed"); }  
  
function transferOwnership(address newOwner) public override onlyOwner { … }  
  
function addBundler(address bundler) public onlyOwner { bundlerAllowed[bundler] = true; }  
  
function removeBundler(address bundler) public onlyOwner { bundlerAllowed[bundler] = false; }  
```  
* `renounceOwnership` is intentionally left unimplemented.    
* `transferOwnership` updates the owner and checks that the new owner is not zero or the verifying signer.    
* `addBundler` / `removeBundler` whitelist/unwhitelist bundlers.  
  
### 9. Utility  
```solidity  
function min(uint256 a, uint256 b) internal pure returns (uint256) { return a < b ? a : b; }  
```  
Simple helper used in `_postOp`.  
  
### 10. Receive function  
```solidity  
receive() external payable {  
    (bool callSuccess, ) = payable(address(entryPoint)).call{value: address(this).balance}("");  
    require(callSuccess, "Deposit failed");  
}  
```  
Allows the contract to receive ETH and forwards it to the entry point.  
  
---  
  
## Security & edge‑cases  
  
| Aspect | Observation |  
|--------|-------------|  
| **Arithmetic safety** | All arithmetic uses Solidity 0.8.20’s checked math; no unchecked casts are present. |  
| **State variable packing** | `verifyingSigner` (immutable) is followed by two mappings; could be reordered to pack more tightly if gas cost is critical. |  
| **Delegatecall slots** | If this contract is used as a paymaster, the constructor passes `BasePaymaster(_entryPoint)` and `Ownable()` – ensure that Ownable’s storage layout aligns with BasePaymaster. |  
| **Constructor arguments** | `_entryPoint` (IEntryPoint) and `_verifyingSigner`. The constructor also calls `Ownable()`, which should initialise ownership. |  
| **Public / external / internal functions** | Listed above; all modifiers (`override`, `onlyOwner`) are correctly applied. |  
| **Emit calls** | None in this file – the contract relies on inherited events from BasePaymaster if any. |  
| **Modifier interactions** | `_validatePaymasterUserOp` and `_postOp` override BasePaymaster’s virtual functions; they use the same storage layout as defined in BasePaymaster. |  
| **Require / assert checks** | `require` statements guard constructor, `_validatePaymasterUserOp`, `_postOp`, and ownership transfer. No explicit `assert`s are used. |  
| **msg.sender / balance interactions** | The receive function forwards the entire contract balance to the entry point; this is a critical entry/exit point for testing. |  
  
---  
  
# src/Paymaster.sol  
# Paymaster Contract – Summary    
  
## 1. Package / Component    
**Name:** `Paymaster`    
**Imports:**    
```solidity  
import "@account-abstraction/core/BasePaymaster.sol";  
import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";  
```  
The contract extends `BasePaymaster`, which itself inherits from the account‑abstraction core library. It also uses OpenZeppelin’s `ECDSA` for signature handling.  
  
---  
  
## 2. External Data & Input Sources    
| Source | Description |  
|--------|-------------|  
| `UserOperation calldata userOp` | The on‑chain UserOperation that contains all fields needed to compute the hash and validate the paymaster data. |  
| `_entryPoint` (constructor) | Address of the EntryPoint contract used by `BasePaymaster`. |  
| `_verifyingSigner` (constructor) | External signer address that will sign the off‑chain request. |  
  
The contract also reads from:    
- `block.chainid` – chain identifier for the hash.    
- `address(this)` – its own address, included in the hash.    
  
---  
  
## 3. TODOs    
No explicit `TODO:` comments are present in the file; however, the following items could be considered future work:    
1. Add unit tests for `_validatePaymasterUserOp`.    
2. Optimize packing of validation data returned by `_packValidationData`.    
  
---  
  
## 4. Major Code Parts (Markdown Sub‑Headers)  
  
### 4.1 Contract Overview  
`Paymaster` is a paymaster that relies on an external signer to validate the UserOperation. It signs off‑chain, then validates on‑chain using `ECDSA.toEthSignedMessageHash`.  
  
### 4.2 State Variables & Constants    
```solidity  
address public immutable verifyingSigner;  
uint256 private constant VALID_TIMESTAMP_OFFSET = 20;  
uint256 private constant SIGNATURE_OFFSET = VALID_TIMESTAMP_OFFSET + 64; // 84  
```  
- `verifyingSigner` is set once in the constructor and never changes.    
- The two offsets define how the paymaster data is sliced: first 20 bytes for the address, next 64 bytes for timestamps, remainder for signature.  
  
### 4.3 Constructor    
```solidity  
constructor(IEntryPoint _entryPoint, address _verifyingSigner)  
    BasePaymaster(_entryPoint) Ownable() {  
    require(address(_entryPoint).code.length > 0,  
            "Paymaster: passed _entryPoint is not currently a contract");  
    require(_verifyingSigner != address(0),  
            "Paymaster: verifyingSigner cannot be address(0)");  
    require(_verifyingSigner != msg.sender,  
            "Paymaster: verifyingSigner cannot be the owner");  
    verifyingSigner = _verifyingSigner;  
}  
```  
- Passes `_entryPoint` to `BasePaymaster`.    
- Validates that the entry point is a contract and that the signer address is non‑zero and distinct from the deployer.    
  
### 4.4 Hash Generation (`getHash`)    
```solidity  
function getHash(UserOperation calldata userOp,  
                 uint48 validUntil, uint48 validAfter)  
    public view returns (bytes32) {  
    return keccak256(  
        abi.encode(  
            userOp.getSender(),  
            userOp.nonce,  
            calldataKeccak(userOp.initCode),  
            calldataKeccak(userOp.callData),  
            userOp.callGasLimit,  
            userOp.verificationGasLimit,  
            userOp.preVerificationGas,  
            userOp.maxFeePerGas,  
            userOp.maxPriorityFeePerGas,  
            block.chainid,  
            address(this),  
            validUntil,  
            validAfter  
        )  
    );  
}  
```  
- Produces the hash that will be signed off‑chain.    
- Uses `calldataKeccak` to hash initCode and callData, ensuring deterministic hashing.  
  
### 4.5 Paymaster Validation (`_validatePaymasterUserOp`)    
```solidity  
function _validatePaymasterUserOp(UserOperation calldata userOp,  
                                   bytes32 /*userOpHash*/,  
                                   uint256 /*requiredPreFund*/)  
    internal view override returns (bytes memory context,  
                                     uint256 validationData) {  
    (uint48 validUntil, uint48 validAfter, bytes calldata signature)  
        = parsePaymasterAndData(userOp.paymasterAndData);  
    require(signature.length == 65,  
            "Paymaster: invalid signature length in paymasterAndData");  
    bytes32 hash = ECDSA.toEthSignedMessageHash(  
                        getHash(userOp, validUntil, validAfter));  
  
    if (verifyingSigner != ECDSA.recover(hash, signature)) {  
        return ("", _packValidationData(true, validUntil, validAfter));  
    }  
    return ("", _packValidationData(false, validUntil, validAfter));  
}  
```  
- Parses the paymaster data to extract timestamps and signature.    
- Computes the hash via `ECDSA.toEthSignedMessageHash`.    
- Returns a context (empty bytes) and packed validation data; the boolean flag indicates success.  
  
### 4.6 Paymaster Data Parsing (`parsePaymasterAndData`)    
```solidity  
function parsePaymasterAndData(bytes calldata paymasterAndData)  
    internal pure returns(uint48 validUntil, uint48 validAfter,  
                          bytes calldata signature) {  
    (validUntil, validAfter) = abi.decode(  
        paymasterAndData[VALID_TIMESTAMP_OFFSET:SIGNATURE_OFFSET],  
        (uint48, uint48));  
    signature = paymasterAndData[SIGNATURE_OFFSET:];  
}  
```  
- Decodes the two timestamp fields from the slice defined by the constants.    
- Returns the remaining bytes as the signature.  
  
### 4.7 Ownership Functions    
```solidity  
function renounceOwnership() public override view onlyOwner {  
    revert("Paymaster: renouncing ownership is not allowed");  
}  
  
function transferOwnership(address newOwner) public override onlyOwner {  
    require(newOwner != address(0),  
            "Paymaster: owner cannot be address(0)");  
    require(newOwner != verifyingSigner,  
            "Paymaster: owner cannot be the verifyingSigner");  
    _transferOwnership(newOwner);  
}  
```  
- `renounceOwnership` is intentionally disabled (reverts).    
- `transferOwnership` allows changing the contract owner, ensuring it differs from the signer.  
  
### 4.8 Receive Function    
```solidity  
receive() external payable {  
    (bool callSuccess, ) = payable(address(entryPoint)).call{  
        value: address(this).balance}("");  
    require(callSuccess, "Deposit failed");  
}  
```  
- Allows the contract to receive ETH and forwards it to the entry point with the entire balance.  
  
---  
  
## 5. Security & Edge‑Cases    
  
| Aspect | Details |  
|--------|---------|  
| **Checked math** | All arithmetic uses Solidity 0.8.20’s checked operations; no unchecked casts are present. |  
| **State variable order** | `verifyingSigner` is declared first, followed by constants – this keeps the storage layout compact and predictable. Potential packing improvement: combine the two uint48 fields into a single `uint96` if gas savings are critical. |  
| **Delegatecall slots** | The contract does not use delegatecalls; it only forwards ETH to the entry point in `receive()`. |  
| **Constructor arguments** | `_entryPoint` and `_verifyingSigner`; both validated before assignment. |  
| **Public / external / internal functions** | - `constructor` (public) <br> - `getHash` (public view) <br> - `_validatePaymasterUserOp` (internal view override) <br> - `parsePaymasterAndData` (internal pure) <br> - `renounceOwnership` (public override view onlyOwner) <br> - `transferOwnership` (public override onlyOwner) <br> - `receive()` (external payable) |  
| **Modifiers** | `onlyOwner`, `override`. No custom modifiers are defined. |  
| **Emit calls** | None in this file; all state changes are implicit. |  
| **Assert / require usage** | Three `require` statements: constructor validation, signature length check, and ownership transfer checks. |  
| **Interaction with balances** | The `receive()` function forwards the entire contract balance to the entry point, ensuring that any ETH sent to the paymaster is immediately usable by the account abstraction. |  
  
---  
  
### Potential Vulnerabilities & Test Entry/Exit Points    
1. **Signature validation** – test that `ECDSA.recover` correctly matches `verifyingSigner`.    
2. **Hash consistency** – ensure off‑chain signer uses exactly the same hash as `getHash`.    
3. **Paymaster data slicing** – verify offsets (`VALID_TIMESTAMP_OFFSET`, `SIGNATURE_OFFSET`) correctly parse the signature.    
4. **Receive function** – confirm that ETH is forwarded to the entry point without loss.  
  
---  
  
