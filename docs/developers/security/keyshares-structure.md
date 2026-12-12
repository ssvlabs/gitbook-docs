---
sidebar_label: 'Keyshares File Structure'
sidebar_position: 4
---

# Keyshares File Structure

Using [Distributed Key Generation](/learn/tech-overview#distributed-key-generation), the SSV protocol encrypts and splits a validator key into multiple key shares. The key shares are then distributed to multiple non-trusting nodes run by operators.

The file also includes signed data that helps detect tampering. For example, if someone changed `ownerAddress` or `ownerNonce` and tried to submit the modified file to SSV Network, the key shares would be considered invalid and ignored by network participants because the signature would no longer match the contents.

On Hoodi from the [SSV Glamsterdam fork](/developers/glamsterdam-key-shares), the signed data also binds each operator's share to the network and the SSV contract, through a proof of possession per operator.

More details about each element of the keyshares structure are below.

### An example of `keyshares.json` structure:

Current format (`v1.1.0`), used on mainnet and on Hoodi before the SSV Glamsterdam fork:
```json
{
  "version": "v1.1.0",
  "createdAt": "2025-05-14T10:23:43.794Z",
  "shares": [
    {
      "data": {
        "ownerNonce": 0,
        "ownerAddress": "OWNER_ADDRESS",
        "publicKey": "VALIDATOR_PUBKEY",
        "operators": [
          {
            "id": 1,
            "operatorKey": "OPERATOR_PUBKEY"
          },
          {...},
          {...},
          {...}
        ]
      },
      "payload": {
        "publicKey": "VALIDATOR_PUBKEY",
        "operatorIds": [1,2,3,4],
        "sharesData": "ENCRYPTED_SHARES_DATA"
      }
    }
  ]
}
```

Hoodi from the SSV Glamsterdam fork (`v2.0.0`): the file version is `v2.0.0`, and each item's `data` also records the `chainId` and `contractAddress` the shares were signed for. The `payload` fields are the same.
```json
"data": {
  "ownerNonce": 0,
  "ownerAddress": "OWNER_ADDRESS",
  "publicKey": "VALIDATOR_PUBKEY",
  "operators": [ ... ],
  "chainId": 560048,
  "contractAddress": "0x58410Bef803ECd7E63B23664C586A6DB72DAf59c"
}
```

### Details about the `sharesData` field
Below is an example of `sharesData` from a Hoodi validator with 4 operators. Each segment is highlighted with color:

<div style={{ textAlign: 'center', width: '100%', margin: '0 auto' }}>
  <img src="/img/sharesData.png" alt="" />
</div>

The image shows the current layout. On Hoodi from the SSV Glamsterdam fork, a fourth segment, the proofs of possession, follows the encrypted shares.

### Explanation of each segment
- <span style={{ color: 'black', backgroundColor: '#d4d4d4', fontWeight: 'bold' }}>Signature</span> - The first 192 characters, excluding `0x`, are a serialized BLS-signed message ([read more about SSZ](https://ethereum.org/en/developers/docs/data-structures-and-encoding/ssz/)). The message is `ownerAddress:ownerNonce`, signed by the validator private key, and can therefore be verified using the validator `publicKey`.
- <span style={{ color: 'black', backgroundColor: '#bad6a7', fontWeight: 'bold' }}>Share</span><span style={{ color: 'black', backgroundColor: '#fbe6a2', fontWeight: 'bold' }}>s' pu</span><span style={{ color: 'black', backgroundColor: '#de9d9b', fontWeight: 'bold' }}>blic </span><span style={{ color: 'black', backgroundColor: '#aac1f0', fontWeight: 'bold' }}>keys</span> - An array of concatenated BLS public keys. Each element is a public share of the validator key and is 96 characters long. The number of shares depends on the number of selected operators.
- <span style={{ color: 'black', backgroundColor: '#dce9d5', fontWeight: 'bold' }}>Encr</span><span style={{ color: 'black', backgroundColor: '#fcf5d9', fontWeight: 'bold' }}>ypte</span><span style={{ color: 'black', backgroundColor: '#edcece', fontWeight: 'bold' }}>d sh</span><span style={{ color: 'black', backgroundColor: '#d5e0f5', fontWeight: 'bold' }}>ares</span> - An array of concatenated encrypted shares. Each element is a private share of the validator key and is 512 characters long. The number of shares depends on the number of selected operators. Shares are encrypted with each operator’s public key and can only be decrypted with the corresponding private key.
- **Proofs of possession** (Hoodi from the SSV Glamsterdam fork) - An array of concatenated BLS signatures, one per operator, each 192 characters long. Each one is signed with the corresponding share key over the network chain ID, the SSV contract address, the owner address, the owner nonce, the validator public key, the share public key, the operator ID and the hash of the encrypted share. An SSV node uses it to check that the share it decrypts is the one that was registered for it.

In both layouts, the operators are in ascending operator ID order. The layout is identified by the length of `sharesData` alone:

| Operators | Current layout (96 + 304 × n bytes) | Hoodi from the SSV Glamsterdam fork (96 + 400 × n bytes) |
| --- | --- | --- |
| 4 | 1,312 bytes | 1,696 bytes |
| 7 | 2,224 bytes | 2,896 bytes |
| 10 | 3,136 bytes | 4,096 bytes |
| 13 | 4,048 bytes | 5,296 bytes |

<details>
<summary>**Proof message**</summary>

Each proof is a BLS signature by share key *i* over this 32-byte message:

```
keccak256(
  "SSV_SHARE_POP_V1"        // 16 ASCII bytes
  ‖ chainId                 // 8 bytes
  ‖ contractAddress         // 20 bytes
  ‖ ownerAddress            // 20 bytes
  ‖ ownerNonce              // 2 bytes, the nonce modulo 65,536
  ‖ validatorPublicKey      // 48 bytes
  ‖ sharePublicKey          // 48 bytes, share i
  ‖ operatorId              // 8 bytes, operator i
  ‖ keccak256(encryptedShare) // 32 bytes, the 256-byte encrypted share i
)
```

Integers are big-endian, and there are no length prefixes. The first signature of `sharesData` does not change: it is still the validator key's signature over `ownerAddress:ownerNonce`.

</details>

**If you want to learn more about keyshare verification**, you can review the [verify-keyshare repository on GitHub](https://github.com/RaekwonIII/verify-keyshares):
- The `validateSingleShares` function in `ssv-keys.ts` performs signature verification.
- The `buildSharesFromBytes` function breaks down each operator’s key share.
- The `areKeysharesValid` function then checks the signature and operators’ key shares against the validator public key.

This repository verifies the current layout only. To verify key shares with proofs of possession, use [`sdk.utils.validateSharesPreRegistration`](/developers/SSV-SDK/module-reference/utils-module#validatesharespreregistration) from SSV SDK `2.0.0-hoodi.0`.
