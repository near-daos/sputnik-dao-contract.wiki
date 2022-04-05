> NOTE: The following is implementation examples for discussion on future models for DAOs

## DAO Registry Example
```rust
// This is just extending the normal dao data, allowing registries to offload logic & state
pub struct DAOContract {  
  /// Governance modules are unowned math libraries that are only responsible for data computation. They follow a rigid definition governance spec/interface that the DAO can utilize within proposals.
  pub governance_modules: UnorderedSet<AccountId>,
  /// Extensions keep track of registry of DAO approved extensions (keys), where state requirements are wrapped in value - if specific data needs to remain within the DAO vs inside the extension. (Think of DAO preferences or pagination indexes)
  pub extension_modules: UnorderedMap<AccountId, Vec<u8>>,
  
  /// NOTE: Policy may need changes to support diff groups control over governance modules/extensions
}
```


## DAO Proposal Data
```rust
pub struct Proposal {
// ---- ORIGINAL UNCHANGING ----------------------------
    /// Original proposer.
    pub proposer: AccountId,
    /// Description of this proposal.
    pub description: String,
    /// Kind of proposal with relevant information.
    pub kind: ProposalKind,
    /// Current status of the proposal.
    pub status: ProposalStatus,
    /// Submission time (for voting period).
    pub submission_time: U64,
// ---- CHANGING PROPOSAL ----------------------------
    /// DEPRECATE: Count of votes per role per decision: yes / no / spam. (Can be safely deprecated upon all active proposals being finalized)
    pub vote_counts: HashMap<String, [Balance; 3]>,
    /// DEPRECATE: Map of who voted and how. (Can be safely deprecated upon all active proposals being finalized)
    pub votes: HashMap<AccountId, Vote>,
// ---- NEW PROPOSAL DATA ----------------------------
    /// The module used to compute data against
    pub governance_module: AccountId,
    /// Set of actions on which proposals that this role is allowed to execute.
    pub permissions: UnorderedSet<Policy>,
    /// For each proposal kind, defines voting policy.
    pub vote_policy: HashMap<String, VotePolicy>,
    /// Proofs are votes with a more discrete / flexible payload the math modules can utilize
    pub proofs: UnorderedMap<ProofHash, Proof>,
    /// metadata, allowing extensions or other innovations
    pub metadata: Vec<u8>,
}
```


## Governance Module Example
```rust
// no state please, math only
// no owners allowed, confirm no access keys before use
pub trait Governance {
  /// Implements a function that call tally a set of data, returning the collated value
  pub fn compute(&self, input: Base64VecU8) -> PromiseOrValue<Base64VecU8>;
  /// hash function specifies a unique hash method allowing entity to compute the hash they need to attribute their vote proof to submittee without collisions
  pub fn proof_hash(&self, origin: AccountId, kind: String, nonce: U128, salt: Option<String>) -> CryptoHash;
}
```