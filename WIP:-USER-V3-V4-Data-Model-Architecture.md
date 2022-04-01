> NOTE: The following is implementation examples for discussion on future models for DAOs

## User Data
```rust
pub struct ComposableUser {
  pub attestations: LookupMap<AttestationHash, Vec<SignedAttestation>>,
  pub attributions: LookupSet<Attribution>,
  pub notaries: LookupSet<AccountId>,
  pub preferences: UnorderedMap<Hash, Vec<u8>>,
}
```


## Attestation Data
```rust
/// Attestations are signed data that can be proven by some type of cryptographic signature to verify its authenticity. This enforces portability for other entities to validate the source of some attestation.
pub struct SignedAttestation {
  pub name: String,
  pub description: String,
  pub signer: PublicKey,
  pub proof_type: String,
  pub proof_hash: CryptoHash,
  pub proof_data: Vec<u8>,
  pub metadata: {},
  /// Simple Semver: Major (requires data migration), Minor (code change only)
  pub version: [u8; 2],
  pub spec_uri: Vec<u8>,
  pub reference_uri: Vec<u8>,
}
```



## Attribution Data
```rust
/// Attributions are unsigned free-form data that allow entities to give where helpful. Think of this like a tag or nickname - a non-crucial piece of data, which can aid in usage of specific systems (EX: filtering).
pub struct Attribution {
  pub name: String,
  pub description: String,
  pub origin: AccountId,
  pub data: Vec<u8>,
}
```