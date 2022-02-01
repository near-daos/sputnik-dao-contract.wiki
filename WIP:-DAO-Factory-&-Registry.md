## Registry
* [ ] Registry of all DAO factories (See notes below)
* [ ] Registry of DAO Preferences (Optional)
  * [ ] account_id - the DAO
  * [ ] push_upgrade: bool - whether the factory should submit upgrade proposals whenever new compatible release is available (This could be moved to being an automatic upgrade + migration directly, but I think using the proposal flow keeps the DAO informed and in control.)
  * [ ] auto_upgrade: bool - would allow the factory to maintain & push releases to a DAO without proposal flow. Def not a fan, but presenting as a possibility to discuss.
* [ ] Releases Data:
  * [ ] code_hash
  * [ ] semver, as `Vec<u8>: [1,0,0]`
  * [ ] contract code bytes (the deployed source code)
  * [ ] owner (Should this also check if owner is part of council?)
  * [ ] metadata:
    * [ ] code_hash
    * [ ] version (change to Semver so contracts could programmatically check backward compat, as `Vec<u8>: [1,0,0]`)
    * [ ] commit_id
    * [ ] changelog_url
    * [ ] types - export an "ABI" that can both serve as methods list + arguments, that contracts could interpret as well as clients could bootstrap within their apps. See: https://github.com/DA0-DA0/dao-contracts/tree/main/types

### New Upgrade Proposal: (Possible flow)
1. Pulls list from registry, allows an owner or designated acceptable council group to query the list of compatible versions to upgrade and migrate to. 
2. Need to calculate how much upgrades would cost. (Helpful for migrations, if no migration only need diff in storage cost for core code)
3. Need to inform (list of changelogs) to the users what is changing. 
4. New proposal is submitted with the version the DAO would like to move to (code_hash or similar single value). 
5. Lock the contract/DAO until DAO upgrade + migration is done. 
6. Complete any/all migrate steps (can be triggered by owner, or approved signer -- IE: Croncat). 
7. Migration completion includes unlocking DAO and allowing continuation of all other functions.

### Factory Upgrade Proposal: (Possible flow)
This would be used for DAOs that configure their preference of being automatically upgraded. (If that is even feasible :P)
1. New release is approved by Factory DAO council
2. Factory would iterate over DAO preferences (only DAOs that have opted in) and submit upgrade proposals
3. Upgrade flow happens when DAO approves the upgrade.

### Backward compatibility Questions:
  * [ ] Old contracts, how do they opt-in for upgrades? (Registry could keep track of ALL DAOs because Each dao could lie about its version unless code_hash was exposed)
  * [ ] How can registry check if contracts are compatible?

### Registry ownership Questions:
  * [ ] DAO based? Who is on the council?
  * [ ] when can 100% Keyless be possible?
  * [ ] Who/How does registry upgrade/update? Need a way to propose official versions/releases. I would expect council members to be trusted to submit releases, approved by > 5 council members
  * [ ] Malicious possible attacks? Do not want code upgrading a DAO that affects governance policies negatively, or was not presented before upgrade. I would expect all governance policy scenarios would be tested with upgrade flows.


Known Code Hash:
- V2 [sputnik-dao.near](https://explorer.near.org/accounts/openshards.sputnik-dao.near): 8RMeZ5cXDap6TENxaJKtigRYf3n139iHmTRe8ZUNey6N
- V1 [sputnikdao.near](https://explorer.near.org/accounts/learnnear-tokenhub.sputnikdao.near): 8FP33Hcqq2kbxGWDbgrhQvEfgPv8rLzEDUMKC8mRncno
- V2 [sputnikv2.testnet](https://explorer.testnet.near.org/accounts/croncat.sputnikv2.testnet): ZGdM2TFdQpcXrxPxvq25514EViyi9xBSboetDiB3Uiq
- V1 [sputnik-v1.testnet](https://explorer.testnet.near.org/accounts/scorpion.sputnik-v1.testnet): 69kGmjgaQXqoEREqeYUCGsDeu6gti4B9sQVUJc1a96yb
- V0 [sputnik-2.testnet](https://explorer.testnet.near.org/accounts/genesis.sputnik-2.testnet): HgcSLMDMytDRunBw6nikAS8P47MBcRBAVbGa5CNExiSD