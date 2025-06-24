status: draft

# Cashu Deterministic Secrets

Agicash uses the user's seed from OpenSecret to deterministically create ecash.

This means that all funds can be recovered with the seed.

Here we will layout exactly how to get the user's master seed to derive a child seed which will be used to generate the ecash.

## OpenSecret and BIP-85

[OS](https://github.com/OpenSecretCloud/OpenSecret-SDK?tab=readme-ov-file#key-derivation-options) allows us to pull down a child seed that is derived from the master seed within the user's TEE.

`m/83696968'/39'/0'/12'/0'` is the derivation path used to get the BIP-32 12 word mnemonic. The seed is now on the client.

## Agicash and NUT-13

Now that the seed is on the client we can use [NUT-13](https://github.com/cashubtc/nuts/blob/main/13.md) to derive output data.

> A future improvement would be to derive the secrets and blinding factors in the TEE using a combination of BIP-85 and BIP-32 so that we only ever pull the derived data onto the client. This way the child seed can stay in the TEE

```mermaid
sequenceDiagram
    participant TEE as TEE/OpenSecret
    participant Agicash as Agicash and NUT-13
    participant Mint as Cashu Mint
    
    Note over TEE: Master Seed (Secure)
    Agicash->>TEE: HTTP GET request for derived mnemonic
    TEE->>TEE: BIP-85 Derivation<br/>Path: m/83696968'/39'/0'/12'/0'
    TEE->>Agicash: HTTP Response with BIP-32 12-word mnemonic
    Note over Agicash: Child seed on client
    
    Agicash->>Agicash: Generate deterministic:<br/>• Secrets<br/>• Blinding factors
    Agicash->>Mint: Send deterministic data
    Mint->>Agicash: Return ecash
    
```