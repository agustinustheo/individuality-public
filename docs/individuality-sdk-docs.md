# Individuality SDK Documentation Book

This document consolidates all documentation for the Individuality SDK, a Polkadot SDK-based Proof-of-Personhood blockchain system.

---

## Table of Contents

- [Part 1: Overview](#part-1-overview)
  - [Introduction](#introduction)
  - [Project Structure](#project-structure)
  - [Core Concepts](#core-concepts)
  - [Key Workflows](#key-workflows)
- [Part 2: Pallets](#part-2-pallets)
  - [Chapter 1: People Lite Pallet](#chapter-1-people-lite-pallet)
  - [Chapter 2: People Multi Pallet](#chapter-2-people-multi-pallet)
  - [Chapter 3: Dummy DIM Pallet](#chapter-3-dummy-dim-pallet)
  - [Chapter 4: Origin Restriction Pallet](#chapter-4-origin-restriction-pallet)
  - [Chapter 5: Resources Pallet](#chapter-5-resources-pallet)
- [Part 3: Support Library](#part-3-support-library)
  - [Chapter 6: Individuality Support Library](#chapter-6-individuality-support-library)
- [Part 4: Building & Configuration](#part-4-building--configuration)

---

# Part 1: Overview

## Introduction

The Individuality SDK is a set of Polkadot SDK Pallets and Libraries to create a Proof-of-Personhood (PoP) blockchain. It provides a modular system for managing proven individuals while preserving privacy through cryptographic ring-based structures.

**License**: GPL-3.0
**Version**: 0.1.0
**Edition**: Rust 2021

### What the SDK Enables

- **Personhood Verification**: Registration and management of verified individuals
- **Privacy-Preserving Identity**: Uses Ring-VRF (Ring Verifiable Random Functions) to prove membership anonymously
- **Dual-Track Identity System**: Supports both "lite" persons (simplified verification) and "full" persons (cryptographic proof rings)
- **Resource Management**: Allocates blockchain resources based on personhood status
- **Decentralized Identity**: No central authority; verification can be delegated to Device Identification Modules (DIMs)

## Project Structure

```
individuality-public/
├── pallets/                    # Modular blockchain pallets
│   ├── people-lite/           # Lite person registry (simplified recognition)
│   ├── people-multi/          # Full person registry (with rings and proofs)
│   ├── dummy-dim/             # Device Identification Module simulator
│   ├── origin-restriction/    # Rate limiting for restricted origins
│   └── resources/             # Resource allocation and username management
├── support/                    # Shared traits and utilities
│   ├── traits/                # Core trait definitions
│   ├── fungibles/             # Fungible asset utilities
│   └── genesis/               # Genesis configuration helpers
├── Cargo.toml                 # Workspace configuration
└── LICENSE                    # GPL-3.0 license
```

## Core Concepts

### Key Types

| Type | Definition | Description |
|------|------------|-------------|
| `PersonalId` | `u64` | Immutable identifier for each individual |
| `Context` | `[u8; 32]` | Application context identifier |
| `Alias` | `[u8; 32]` | Anonymous identity within a context |
| `RingIndex` | `u32` | Index of a cryptographic ring |
| `CommunicationIdentifier` | `[u8; 65]` | Public key for E2E encryption |
| `Username` | `BoundedVec<u8, 32>` | Max 32-byte username |

### Privacy Model

The SDK uses **Ring-VRF** (Ring Verifiable Random Functions) to enable users to prove they are a verified person without revealing which specific person they are. This is achieved by:

1. Grouping people into cryptographic "rings"
2. Computing ring roots (cryptographic commitments) for each ring
3. Allowing users to generate proofs that they belong to a ring without revealing their specific key

### Dual-Track Identity

The system supports two parallel identity tracks:

1. **Lite Persons**: Simplified verification via device attestation, suitable for basic personhood claims
2. **Full Persons**: Cryptographic ring-based proofs for maximum privacy and stronger guarantees

## Key Workflows

### Lite Person Registration

```
1. Verifier gets attestation quota via people-lite::increase_attestation_allowance()
2. Candidate proves device ownership via signatures (account key + Ring-VRF key)
3. Verifier calls people-lite::attest_account_lite()
4. Pallet verifies signatures and stores LitePersonInfo
5. Consumer registration in resources pallet happens automatically
6. Candidate can now use LitePerson origin in transactions
```

### Full Person Registration

```
1. Person's keys are recognized via people-multi::force_recognize_personhood()
2. Keys are queued in OnboardingQueue (paginated)
3. Hook: batch >= OnboardingSize → onboard people to ring
4. Hook: build ring roots
5. Ring-VRF proofs can now be generated using the ring root
6. Person sets alias account via people-multi::set_alias_account()
7. Transactions dispatched with ring proofs via AsPerson extension
8. Resources registered via resources::register_consumer_with_alias()
```

### Key Migration

```
1. Person queues new key via people-multi::migrate_included_key()
2. Hook: Start mutation session to allow key changes
3. Hook: Execute pending migrations (enact key replacement)
4. Hook: Rebuild affected ring roots from scratch
5. New key is now active in rings
```

### Suspension Flow

```
1. DIM starts mutation session
2. DIM suspends persons via PeopleTrait
3. Suspended keys added to PendingSuspensions
4. Hook: Remove suspended keys from rings
5. Hook: Reset and rebuild affected ring roots
```

---

# Part 2: Pallets

---

## Chapter 1: People Lite Pallet

**Source**: [`pallets/people-lite/`](./pallets/people-lite/)

A simplified personhood registry for "lite" persons verified through device attestation.

### Overview

The People Lite pallet provides a streamlined path to personhood recognition for users who can prove unique device ownership. Unlike the full `people-multi` pallet which uses cryptographic rings for maximum privacy, this pallet offers simpler verification while still providing meaningful personhood guarantees.

**Warning**: This pallet must be configured with a spam prevention mechanism. The recommended approach is to use `pallet-origin-restriction` to limit how many calls the `LitePerson` origin can make.

### Key Features

- **Device-Based Verification**: Users prove personhood through unique device attestation
- **Attestation Quota System**: Verifiers receive quotas to register lite persons
- **Custom Origin**: Provides `LitePerson(AccountId)` origin for authenticated transactions
- **Consumer Registration**: Automatic integration with the resources pallet for username allocation
- **Transaction Extension**: `PeopleLiteAuth` validates lite person origins and manages nonces

### Architecture

#### System Overview

```mermaid
flowchart TB
    subgraph Actors
        Root[Root/Governance]
        Verifier[Verifier/Attester]
        Candidate[Candidate]
    end

    subgraph PeopleLitePallet[People Lite Pallet]
        AA[Attestation Allowance Storage]
        LP[LitePeople Registry Storage]
        PLA[PeopleLiteAuth Extension]
    end

    subgraph External
        RP[Resources Pallet]
    end

    Root -->|grant quota| AA
    Verifier -->|attest| LP
    AA --> LP
    PLA --> LP
    Candidate -->|use origin| PLA
    LP -->|ConsumerRegistrar| RP
```

#### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `LitePeople` | `Map<AccountId, LitePersonInfo>` | Registry of lite persons with their Ring-VRF keys and recognition method |
| `AttestationAllowance` | `Map<AccountId, u32>` | Number of attestations available to each verifier |

#### Types

```rust
/// Information about a registered lite person
pub struct LitePersonInfo<Member, Method> {
    /// The user's Ring-VRF key
    pub ring_vrf_key: Member,
    /// The method through which the user was registered
    pub method: RecognitionMethod,
}

/// Recognition methods
pub enum RecognitionMethod<Account> {
    /// User has a unique device, corroborated by the attester
    UniqueDevice(Account),
}
```

#### Origin

The pallet provides a custom origin type:

```rust
pub enum Origin<T: Config> {
    /// A person litely recognized
    LitePerson(AccountId),
}
```

### Dispatchable Functions

#### `increase_attestation_allowance`

Grant attestation quota to an account so they can attest new lite persons.

- **Origin**: `AttestationAllowanceManager` (typically root)
- **Parameters**:
  - `account`: The verifier account to grant quotas to
  - `count`: Number of attestations to grant

#### `clear_attestation_allowance`

Remove all attestation allowance from an account.

- **Origin**: `AttestationAllowanceManager`
- **Parameters**:
  - `account`: The verifier account to revoke quotas from

#### `attest`

Register a new lite person. The verifier must have attestation allowance.

- **Origin**: Signed (verifier with attestation allowance)
- **Parameters**:
  - `candidate`: The account to be recognized as a lite person
  - `candidate_signature`: Signature from the candidate proving account ownership
  - `ring_vrf_key`: The Ring-VRF key to associate with the lite person
  - `proof_of_ownership`: Ring-VRF signature proving key ownership
  - `consumer_registration`: Optional params to auto-register as a consumer

**Signature Message Format**:
The message to be signed is: `b"pop:people-lite:register using" || candidate.encode() || ring_vrf_key.encode()`

#### `dispatch_as_signer`

Dispatch a call as a signed origin from a lite person origin.

- **Origin**: `LitePerson`
- **Parameters**:
  - `call`: The call to dispatch with the lite person's account as signer

### Transaction Extension

The `PeopleLiteAuth` transaction extension enables lite persons to authenticate transactions:

```rust
pub struct PeopleLiteAuth<T> {
    nonce: Nonce,
}
```

This extension:
1. Validates that the caller is a registered lite person
2. Manages nonces for replay protection
3. Transforms the origin to `LitePerson(AccountId)`

### Registration Workflow

#### Sequence Diagram

```mermaid
sequenceDiagram
    participant Root
    participant Verifier
    participant Candidate
    participant PeopleLite as People Lite Pallet

    Root->>PeopleLite: increase_attestation_allowance(verifier, 100)
    PeopleLite-->>PeopleLite: Store allowance in storage

    Candidate->>Verifier: Request attestation
    Verifier->>Candidate: Send message to sign

    Note over Candidate: Sign with account key<br/>Sign with Ring-VRF key

    Candidate->>Verifier: Return signatures

    Verifier->>PeopleLite: attest(candidate, sig, key, proof, consumer_reg)

    Note over PeopleLite: 1. Check allowance<br/>2. Verify signatures<br/>3. Store LitePerson<br/>4. Register consumer<br/>5. Decrement quota

    PeopleLite-->>Verifier: Success
    PeopleLite-->>Candidate: Now a LitePerson!
```

#### Registration Flow Chart

```mermaid
flowchart TD
    A[Start: Lite Person Registration] --> B[Root grants attestation quota to verifier]
    B --> C[Candidate generates signatures]
    C --> D[Sign message with account key]
    C --> E[Sign message with Ring-VRF key]
    D --> F[Verifier submits attestation]
    E --> F
    F --> G{Pallet Verification}
    G --> H[Verify candidate_signature]
    G --> I[Verify proof_of_ownership]
    H --> J{Valid?}
    I --> J
    J -->|No| K[Reject: Invalid signature]
    J -->|Yes| L[Store LitePersonInfo in LitePeople]
    L --> M{Consumer registration provided?}
    M -->|Yes| N[Register consumer in Resources pallet]
    M -->|No| O[Skip consumer registration]
    N --> P[Success: Candidate is now a LitePerson]
    O --> P
    P --> Q[Can use LitePerson origin with PeopleLiteAuth extension]
```

#### Transaction Extension Flow

```mermaid
flowchart TD
    A[Transaction with PeopleLiteAuth] --> B[Extract AccountId from transaction]
    B --> C{Is account in LitePeople storage?}
    C -->|No| D[REJECT: InvalidTransaction]
    C -->|Yes| E[Validate nonce]
    E --> F{Nonce matches expected value?}
    F -->|No| G[REJECT: Stale/Future nonce]
    F -->|Yes| H[Transform origin to LitePerson]
    H --> I[Increment nonce]
    I --> J[Execute transaction]
```

### Configuration

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Weight information for extrinsics
    type WeightInfo: WeightInfo;

    /// Origin that can issue quotas to verifiers
    type AttestationAllowanceManager: EnsureOrigin<Self::RuntimeOrigin>;

    /// Cryptographic proof system (Ring-VRF)
    type Crypto: GenerateVerifiable;

    /// Signature type for attestations
    type AttestationSignature: Verify + Parameter;

    /// Consumer registration service
    type LiteConsumerRegistrar: ConsumerRegistrar<Self::AccountId>;
}
```

### Origin Guards

The pallet provides `EnsureLitePerson` to verify origins in other pallets:

```rust
// In another pallet
T::EnsureLitePerson::ensure_origin(origin)?; // Returns AccountId
```

### Events

| Event | Description |
|-------|-------------|
| `AllAttestationAllowanceCleared` | All attestation allowance removed for a verifier |

### Errors

| Error | Description |
|-------|-------------|
| `NoAttestationAllowance` | Verifier has no attestation quota remaining |
| `InvalidAttestationSignature` | The candidate's account signature is invalid |
| `InvalidProofOfOwnership` | The Ring-VRF key signature is invalid |
| `AlreadyRegistered` | The candidate is already a lite person |

### Usage Example

```rust
// Grant verifier 100 attestation slots
PeopleLite::increase_attestation_allowance(
    RuntimeOrigin::root(),
    verifier_account,
    100
)?;

// Verifier attests a new lite person
PeopleLite::attest(
    RuntimeOrigin::signed(verifier_account),
    candidate_account,
    candidate_signature,
    ring_vrf_key,
    proof_of_ownership,
    Some(consumer_params), // Optional auto-registration
)?;

// Candidate can now dispatch as lite person
// (via transaction with PeopleLiteAuth extension)
```

### Integration with Resources Pallet

When `consumer_registration` is provided to `attest`, the pallet automatically registers the lite person as a consumer in the resources pallet, allowing them to:
- Claim a username
- Reserve a username for future full-person registration
- Use the statement store

---

## Chapter 2: People Multi Pallet

**Source**: [`pallets/people-multi/`](./pallets/people-multi/)

A pallet managing the registry of proven individuals with privacy-preserving cryptographic rings.

### Overview

The People pallet stores and manages identifiers of individuals who have proven their personhood. It
tracks their personal IDs, organizes their cryptographic keys into rings, and allows them to use
contextual aliases through authentication in extensions. When transactions include cryptographic
proofs of belonging to the people set, the pallet's transaction extension verifies these proofs
before allowing the transaction to proceed. This enables other pallets to check if actions come from
unique persons while preserving privacy through the ring-based structure.

The pallet accepts new persons after they prove their uniqueness elsewhere, stores their
information, and supports removing persons via suspensions. While other systems (e.g., wallets)
generate the proofs, this pallet handles the storage of all necessary data and verifies the proofs
when used.

### Key Features

- **Stores Identity Data**: Tracks personal IDs and cryptographic keys of proven persons
- **Organizes Keys**: Groups keys into rings to enable privacy-preserving proofs
- **Verifies Proofs**: Checks personhood proofs attached to transactions
- **Links Accounts**: Allows connecting blockchain accounts to contextual aliases
- **Manages Registry**: Adds proven persons and supports suspending them
- **State Machine**: Coordinated ring membership changes with mutation sessions

### Architecture

#### System Overview

```mermaid
flowchart TB
    subgraph Actors
        DIM[DIM - Device ID Module]
        Root[Root/Governance]
        Wallet[External Wallet]
    end

    subgraph PeopleMultiPallet[People Multi Pallet]
        OQ[Onboarding Queue]
        RS[Rings Storage]
        KMQ[Key Migration Queue]
        RR[Ring Roots]
        AAM[Alias ↔ Account Mappings]
        TE[Transaction Extension - AsPerson]
        SM[State Machine]
    end

    DIM -->|PeopleTrait| SM
    Root -->|force_recognize| OQ
    Wallet -->|Ring-VRF Proofs| TE

    OQ --> RS
    KMQ --> RR
    RS --> RR
    TE --> RS
    TE --> AAM

    SM --> OQ
    SM --> RS
    SM --> KMQ
```

#### Ring Lifecycle

```mermaid
flowchart TD
    subgraph OnboardingQueue[Onboarding Queue]
        K1[Key 1]
        K2[Key 2]
        K3[Key 3]
        K4[...]
    end

    OQ{Batch size >= OnboardingSize?}

    subgraph RingN[Ring N]
        subgraph RingKeys[RingKeys Storage]
            KA[Key A]
            KB[Key B]
            KC[Key C]
            KD[Key D]
            KE[...]
        end

        subgraph RingRoot[Root Storage]
            RR[RingRoot: commitment + revision + intermediate]
        end

        Status[RingKeysStatus: total, included]
    end

    OnboardingQueue --> OQ
    OQ -->|Yes| RingKeys
    RingKeys -->|Build Ring Root| RingRoot
    RingRoot --> Status

    Full{Ring N full?}
    Status --> Full
    Full -->|Yes| NewRing[Create Ring N+1<br/>CurrentRingIndex = N+1]
    Full -->|No| Continue[Continue adding to Ring N]
```

#### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `Root` | `Map<RingIndex, RingRoot>` | Cryptographic ring commitments |
| `CurrentRingIndex` | `u32` | Index of the ring currently being populated |
| `OnboardingSize` | `u32` | Minimum batch size for onboarding |
| `RingBuildingPeopleLimit` | `Option<u32>` | Max people per ring building call |
| `RingKeys` | `Map<RingIndex, Vec<Member>>` | Keys in each ring |
| `RingKeysStatus` | `Map<RingIndex, RingStatus>` | Key counts and inclusion status |
| `PendingSuspensions` | `Map<RingIndex, Vec<u32>>` | Suspended key positions per ring |
| `ActiveMembers` | `u32` | Total active members across all rings |
| `Keys` | `Map<Member, PersonalId>` | Reverse lookup from key to person |
| `KeyMigrationQueue` | `Map<PersonalId, Member>` | Pending key migrations |
| `People` | `Map<PersonalId, PersonRecord>` | Person records with key and position |
| `AliasToAccount` | `Map<ContextualAlias, AccountId>` | Alias to account mapping |
| `AccountToAlias` | `Map<AccountId, RevisedContextualAlias>` | Account to alias mapping |
| `AccountToPersonalId` | `Map<AccountId, PersonalId>` | Account to personal ID mapping |
| `Chunks` | `Map<PageIndex, Vec<StaticChunk>>` | Verifiable crypto chunks |
| `NextPersonalId` | `PersonalId` | Next available personal ID |
| `RingsState` | `RingMembersState` | Current state machine state |
| `ReservedPersonalId` | `Map<PersonalId, ()>` | Reserved but unrecognized IDs |
| `QueuePageIndices` | `(PageIndex, PageIndex)` | Head and tail of onboarding queue |
| `OnboardingQueue` | `Map<PageIndex, Vec<Member>>` | Paginated queue of pending keys |

#### Types

```rust
/// State machine for ring membership operations
pub enum RingMembersState {
    /// Accept new keys, build roots incrementally
    AppendOnly,
    /// Mutation session active (with nesting counter)
    Mutating(u8),
    /// Pending key migrations being enacted
    KeyMigration,
}

/// Position of a person's key
pub enum RingPosition {
    /// In onboarding queue
    Onboarding { queue_page: PageIndex },
    /// Included in a ring
    Included { ring_index: RingIndex, ring_position: u32, scheduled_for_removal: bool },
    /// Suspended
    Suspended,
}

/// Record of a person
pub struct PersonRecord<Member, AccountId> {
    pub key: Member,
    pub position: RingPosition,
    pub account: Option<AccountId>,
}

/// Ring root with revision tracking
pub struct RingRoot<T> {
    pub root: Members,
    pub revision: RevisionIndex,
    pub intermediate: Intermediate,
}
```

#### Origins

```rust
pub enum Origin {
    /// Represents a specific person by their immutable ID
    PersonalIdentity(PersonalId),
    /// Represents a person via a contextual alias
    PersonalAlias(ContextualAlias),
}
```

### State Machine

The pallet uses a state machine to coordinate ring operations:

```mermaid
stateDiagram-v2
    [*] --> AppendOnly

    AppendOnly --> Mutating: start_mutation_session()
    Mutating --> Mutating: start_mutation_session()\n[increment n]
    Mutating --> KeyMigration: end_mutation_session()\n[when n = 1]
    Mutating --> Mutating: end_mutation_session()\n[when n > 1, decrement n]
    KeyMigration --> AppendOnly: end_key_migration()

    state AppendOnly {
        [*] --> NormalOp
        NormalOp: Accept new keys
        NormalOp: Build ring roots incrementally
    }

    state Mutating {
        [*] --> SuspensionActive
        SuspensionActive: n = nesting counter
        SuspensionActive: Multiple DIMs can suspend
        SuspensionActive: Ring merges blocked
    }

    state KeyMigration {
        [*] --> MigratingKeys
        MigratingKeys: Enact pending migrations
        MigratingKeys: Replace old keys with new
        MigratingKeys: Rebuild affected ring roots
    }
```

**State Descriptions:**
- **AppendOnly**: Normal operation. New keys can be added, ring roots built incrementally.
- **Mutating(n)**: Suspension session active. n tracks nested mutation sessions from multiple DIMs.
- **KeyMigration**: After mutations, pending key migrations are enacted before returning to AppendOnly.

### Dispatchable Functions

#### Account/Alias Management

- `set_alias_account(origin, account)`: Link an account to a contextual alias. Once linked, this
   allows the account to dispatch transactions as a person with the alias origin using a regular
   signed transaction with a nonce, providing a simpler alternative to attaching full proofs.
- `unset_alias_account(origin)`: Remove an account-alias link.
- `set_personal_id_account(origin, account)`: Set a personal ID account.
- `unset_personal_id_account(origin)`: Unset the personal ID account.

#### Ring Management

- `merge_rings(origin, ring_a, ring_b)`: Merge the people in two rings into a single, new ring.
- `build_ring_manual(origin)`: Manually build a ring root by including registered people. The transaction
   fee is refunded on a successful call.
- `onboard_people_manual(origin)`: Manually onboard people into a ring. The transaction fee is refunded on
   a successful call.

#### Personhood Management

- `force_recognize_personhood(origin, people)`: Recognize a set of people without any additional checks (root only).
- `migrate_included_key(origin, new_key)`: Migrate the key for a person who is currently included in a ring.
- `migrate_onboarding_key(origin, new_key)`: Migrate the key for a person who is currently onboarding. The operation
   is instant, replacing the old key in the onboarding queue.

#### Configuration

- `set_onboarding_size(origin, size)`: Force set the onboarding size for new people (root only).

### Automated Tasks (Hooks)

The pallet performs these operations automatically during block execution:

1. **Ring Building**: Processes queued keys into ring commitments in batches. Batch processing enhances privacy by obscuring when individual keys were added.

2. **People Onboarding**: Moves keys from the onboarding queue to rings when batch size requirements are met.

3. **Suspension Cleaning**: Removes suspended people's keys from rings and resets affected ring roots.

4. **Key Migration**: Enacts pending key migrations after mutation sessions complete.

5. **Queue Defragmentation**: Merges sparse onboarding queue pages to prevent stalling.

### Transaction Extension

The `AsPerson` extension enables personhood-authenticated transactions:

```rust
pub enum AsPersonData<Proof, Signature> {
    /// Full ring proof of membership
    Proof { proof: Proof, ring: RingIndex },
    /// Signature proving key ownership
    Signature { signature: Signature, ring: RingIndex },
    /// Use linked account's alias
    Alias,
    /// Use linked account's personal ID
    Identity,
}
```

The extension verifies proofs and transforms the origin into `PersonalIdentity` or `PersonalAlias`.

### Origin Guards

Other pallets can verify personhood using these guards:

| Guard | Returns | Description |
|-------|---------|-------------|
| `EnsurePersonalIdentity` | `PersonalId` | Verifies the origin represents a specific person |
| `EnsurePersonalAlias` | `Alias` | Verifies the origin has a valid alias (any context) |
| `EnsurePersonalAliasInContext` | `Alias` | Verifies the origin has a valid alias for a specific context |
| `EnsureRevisedPersonalAlias` | `RevisedAlias` | Alias with ring revision for suspension tracking |
| `EnsureRevisedPersonalAliasInContext` | `RevisedAlias` | Context-specific alias with revision |

### Configuration

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Weight information
    type WeightInfo: WeightInfo;

    /// Cryptographic proof system (Ring-VRF)
    type Crypto: GenerateVerifiable;

    /// Contexts allowed to have account aliases
    type AccountContexts: Contains<Context>;

    /// Number of chunks per storage page
    type ChunkPageSize: Get<u32>;

    /// Maximum people per ring
    type MaxRingSize: Get<u32>;

    /// Maximum people per onboarding queue page
    type OnboardingQueuePageSize: Get<u32>;
}
```

### Workflows

#### Full Person Registration

```mermaid
sequenceDiagram
    participant DIM
    participant Root
    participant Pallet as People Multi Pallet
    participant Person

    DIM->>Pallet: reserve_new_id()
    Pallet-->>DIM: PersonalId

    Root->>Pallet: force_recognize_personhood([(id, key), ...])
    Note over Pallet: Store in OnboardingQueue

    loop Block Hook - Onboarding
        Pallet->>Pallet: Check batch size >= OnboardingSize
        Pallet->>Pallet: Move keys to RingKeys
    end

    loop Block Hook - Ring Building
        Pallet->>Pallet: Build ring root
        Note over Pallet: Cryptographic commitment computed
    end

    Person->>Pallet: set_alias_account(account)
    Note over Pallet: Link alias to account

    Person->>Pallet: Authenticate via AsPerson extension
    Note over Person: Can use proof, signature, or alias
```

```mermaid
flowchart TD
    A[DIM reserves PersonalId] --> B[Root calls force_recognize_personhood]
    B --> C[Keys stored in OnboardingQueue]
    C --> D{Batch size >= OnboardingSize?}
    D -->|No| E[Wait for more people]
    E --> D
    D -->|Yes| F[Hook: Move keys to RingKeys]
    F --> G[Hook: Build ring root]
    G --> H[Person calls set_alias_account]
    H --> I[Person can authenticate]
    I --> J[Use AsPerson extension with proof/signature/alias]
```

#### Suspension Flow

```mermaid
sequenceDiagram
    participant DIM
    participant Pallet as People Multi Pallet

    Note over Pallet: State: AppendOnly

    DIM->>Pallet: start_people_set_mutation_session()
    Note over Pallet: State: Mutating(1)

    DIM->>Pallet: suspend_personhood([id1, id2, ...])
    Note over Pallet: Keys added to PendingSuspensions

    DIM->>Pallet: end_people_set_mutation_session()
    Note over Pallet: State: KeyMigration

    loop Block Hook - Key Migration
        Pallet->>Pallet: Enact pending key migrations
    end

    loop Block Hook - Suspension Cleaning
        Pallet->>Pallet: Remove keys from rings
        Pallet->>Pallet: Reset ring roots
    end

    Note over Pallet: State: AppendOnly
    Pallet->>Pallet: Rebuild ring roots from scratch
```

```mermaid
flowchart TD
    A[State: AppendOnly] --> B[DIM starts mutation session]
    B --> C[State: Mutating 1]
    C --> D[DIM suspends people]
    D --> E[Keys added to PendingSuspensions]
    E --> F[DIM ends mutation session]
    F --> G[State: KeyMigration]
    G --> H[Hook: Enact pending key migrations]
    H --> I[Hook: Remove suspended keys from rings]
    I --> J[Hook: Reset affected ring roots]
    J --> K[State: AppendOnly]
    K --> L[Rebuild ring roots from scratch]
```

#### Key Migration

```mermaid
sequenceDiagram
    participant Person
    participant Pallet as People Multi Pallet

    Person->>Pallet: migrate_included_key(new_key)
    Note over Pallet: Added to KeyMigrationQueue

    Note over Pallet: Wait for mutation session...

    loop Next Mutation Session Completes
        Note over Pallet: State enters KeyMigration
    end

    loop Block Hook - Enact Migrations
        Pallet->>Pallet: Replace old key with new key
        Pallet->>Pallet: Invalidate ring root
    end

    loop Block Hook - Rebuild
        Pallet->>Pallet: Rebuild ring root with new key
    end

    Note over Person: New key is now active in ring
```

```mermaid
flowchart TD
    A[Person requests key migration] --> B[migrate_included_key called]
    B --> C[Key added to KeyMigrationQueue]
    C --> D[Wait for mutation session to complete]
    D --> E[State enters KeyMigration]
    E --> F[Hook: Replace old key with new key]
    F --> G[Ring root invalidated]
    G --> H[Hook: Rebuild ring root]
    H --> I[New key active in ring]
```

### Privacy Model

The pallet uses Ring-VRF to enable:

1. **Anonymous Proofs**: Users prove membership without revealing which specific person they are
2. **Contextual Aliases**: Different aliases per application context prevent cross-context tracking
3. **Batch Privacy**: Onboarding in batches obscures when specific keys were added
4. **Revision Tracking**: Ring revisions enable detecting potentially suspended aliases

---

## Chapter 3: Dummy DIM Pallet

**Source**: [`pallets/dummy-dim/`](./pallets/dummy-dim/)

A test/development module simulating a Device Identification Module (DIM) for testing personhood operations without external verification hardware.

### Overview

The Dummy DIM pallet provides a simple interface to interact with a Proof-of-Personhood system through the `PeopleTrait` interface. It allows privileged origins to manually control personhood operations that would normally require external device verification, making it useful for development, testing, and demonstration purposes.

### Key Features

- **ID Reservation**: Reserve personal IDs for future personhood recognition
- **Direct Registration**: Register people without external verification
- **Suspension Control**: Suspend and resume personhood
- **Mutation Sessions**: Start and end mutation sessions for batch operations

### Architecture

#### System Overview

```mermaid
flowchart TB
    subgraph Actors
        Root[Root/UpdateOrigin]
    end

    subgraph DummyDIM[Dummy DIM Pallet]
        RI[ReservedIds Storage]
        PP[People Storage]
        PT[PeopleTrait Interface]
    end

    subgraph External[People Multi Pallet]
        PM[People Registry]
    end

    Root -->|reserve_ids| RI
    Root -->|recognize_personhood| PP
    Root -->|suspend/resume| PP
    RI --> PP
    PP -->|PeopleTrait| PT
    PT --> PM
```

#### PersonalId State Machine

```mermaid
stateDiagram-v2
    [*] --> Free: Initial state

    Free --> Reserved: reserve_ids()
    Reserved --> Free: cancel_id_reservation()
    Reserved --> Reserved: renew_id_reservation()
    Reserved --> Recognized: recognize_personhood()

    Recognized --> Suspended: suspend_personhood()
    Suspended --> Recognized: resume_personhood()
```

#### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `ReservedIds` | `Map<PersonalId, ()>` | Personal IDs that are reserved but not yet recognized |
| `People` | `Map<PersonalId, Record>` | Recognized people with their keys and suspension status |

#### Types

```rust
/// The record of recognized people
pub struct Record<Key> {
    /// The cryptographic key of the person
    pub key: Key,
    /// Flag describing the suspension status
    pub suspended: bool,
}
```

### Dispatchable Functions

#### `reserve_ids`

Reserve a batch of personal IDs for future recognition.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `count`: Number of IDs to reserve (up to `MaxPersonBatchSize`)
- **Events**: `IdsReserved { count }`

```rust
DummyDim::reserve_ids(RuntimeOrigin::root(), 10)?;
```

#### `renew_id_reservation`

Renew an existing ID reservation that hasn't been used.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to renew
- **Events**: `IdRenewed { id }`

#### `cancel_id_reservation`

Cancel a personal ID reservation, freeing it for reuse.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to cancel
- **Events**: `IdUnreserved { id }`

#### `recognize_personhood`

Grant personhood to candidates with reserved IDs.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `ids_and_keys`: Vector of `(PersonalId, Member)` pairs (up to `MaxPersonBatchSize`)
- **Events**: `PeopleRegistered { count }`

```rust
DummyDim::recognize_personhood(
    RuntimeOrigin::root(),
    vec![(id1, key1), (id2, key2)].try_into().unwrap()
)?;
```

#### `suspend_personhood`

Suspend the personhood of recognized people.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `ids`: Vector of personal IDs to suspend (up to `MaxPersonBatchSize`)
- **Events**: `PeopleSuspended { count }`
- **Requirements**: People must not already be suspended

#### `resume_personhood`

Resume a suspended person's personhood.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to resume
- **Events**: `PersonhoodResumed { id }`
- **Requirements**: Person must currently be suspended

#### `start_mutation_session`

Start a mutation session in the underlying `People` interface. Required before suspension operations.

- **Origin**: `UpdateOrigin` or Root
- **Events**: `SuspensionsStarted`

#### `end_mutation_session`

End a mutation session in the underlying `People` interface.

- **Origin**: `UpdateOrigin` or Root
- **Events**: `SuspensionsEnded`

### Configuration

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Weight information for extrinsics
    type WeightInfo: WeightInfo;

    /// Origin that can command personhood updates (Root always allowed)
    type UpdateOrigin: EnsureOrigin<Self::RuntimeOrigin>;

    /// Maximum number of people per batch operation
    type MaxPersonBatchSize: Get<u32>;

    /// The people registry to update
    type People: PeopleTrait;
}
```

### Events

| Event | Description |
|-------|-------------|
| `IdsReserved { count }` | A batch of personal IDs was reserved |
| `IdRenewed { id }` | A reservation was renewed |
| `IdUnreserved { id }` | A reservation was cancelled |
| `PeopleRegistered { count }` | People were registered |
| `PeopleSuspended { count }` | People were suspended |
| `PersonhoodResumed { id }` | A person's status was resumed |
| `SuspensionsStarted` | A mutation session began |
| `SuspensionsEnded` | A mutation session ended |

### Errors

| Error | Description |
|-------|-------------|
| `NotPerson` | The personal ID doesn't belong to a recognized person |
| `NotSuspended` | The person is not currently suspended |
| `NotReserved` | The personal ID is not reserved |
| `TooManyPeople` | Batch size exceeds `MaxPersonBatchSize` |

### Usage Workflow

#### Registering New People

```mermaid
sequenceDiagram
    participant Root
    participant DummyDIM as Dummy DIM
    participant PeopleMulti as People Multi

    Root->>DummyDIM: reserve_ids(count)
    Note over DummyDIM: Store IDs in ReservedIds

    Root->>DummyDIM: recognize_personhood([(id, key), ...])
    Note over DummyDIM: Verify IDs are reserved
    DummyDIM->>PeopleMulti: PeopleTrait::recognize_personhood()
    Note over PeopleMulti: Add to OnboardingQueue

    Note over PeopleMulti: People can now use<br/>people-multi features
```

```mermaid
flowchart TD
    A[Start] --> B[reserve_ids with count]
    B --> C[IDs stored in ReservedIds]
    C --> D[recognize_personhood with IDs and keys]
    D --> E{All IDs reserved?}
    E -->|No| F[Error: NotReserved]
    E -->|Yes| G[Call PeopleTrait::recognize_personhood]
    G --> H[People added to underlying registry]
    H --> I[Can use people-multi features]
```

#### Suspending People

```mermaid
sequenceDiagram
    participant Root
    participant DummyDIM as Dummy DIM
    participant PeopleMulti as People Multi

    Root->>DummyDIM: start_mutation_session()
    DummyDIM->>PeopleMulti: PeopleTrait::start_mutation_session()
    Note over PeopleMulti: State: Mutating

    Root->>DummyDIM: suspend_personhood([id1, id2, ...])
    DummyDIM->>PeopleMulti: PeopleTrait::suspend_personhood()
    Note over DummyDIM: Mark as suspended locally
    Note over PeopleMulti: Add to PendingSuspensions

    Root->>DummyDIM: end_mutation_session()
    DummyDIM->>PeopleMulti: PeopleTrait::end_mutation_session()
    Note over PeopleMulti: Process suspensions
```

```mermaid
flowchart TD
    A[Start Suspension] --> B[start_mutation_session]
    B --> C[State enters Mutating mode]
    C --> D[suspend_personhood with IDs]
    D --> E{All IDs are valid people?}
    E -->|No| F[Error: NotPerson]
    E -->|Yes| G[Mark suspended in local storage]
    G --> H[Forward to PeopleTrait]
    H --> I[end_mutation_session]
    I --> J[Underlying registry processes]
```

#### Resuming People

```mermaid
sequenceDiagram
    participant Root
    participant DummyDIM as Dummy DIM
    participant PeopleMulti as People Multi

    Root->>DummyDIM: resume_personhood(id)
    Note over DummyDIM: Verify person is suspended
    DummyDIM->>PeopleMulti: PeopleTrait::recognize_personhood(id, None)
    Note over DummyDIM: Clear suspended flag
    Note over PeopleMulti: Re-add to registry
```

```mermaid
flowchart TD
    A[Start Resume] --> B[resume_personhood with ID]
    B --> C{Is person suspended?}
    C -->|No| D[Error: NotSuspended]
    C -->|Yes| E[Call PeopleTrait::recognize_personhood]
    E --> F[Clear suspended flag locally]
    F --> G[Person can use system again]
```

### Example Usage

```rust
// Reserve 5 personal IDs
DummyDim::reserve_ids(RuntimeOrigin::root(), 5)?;

// Register 3 people
let people = vec![
    (0, key0),
    (1, key1),
    (2, key2),
].try_into().unwrap();
DummyDim::recognize_personhood(RuntimeOrigin::root(), people)?;

// Start mutation session for suspensions
DummyDim::start_mutation_session(RuntimeOrigin::root())?;

// Suspend person 1
DummyDim::suspend_personhood(
    RuntimeOrigin::root(),
    vec![1].try_into().unwrap()
)?;

// End mutation session
DummyDim::end_mutation_session(RuntimeOrigin::root())?;

// Later, resume person 1
DummyDim::resume_personhood(RuntimeOrigin::root(), 1)?;
```

### Security Considerations

This pallet is intended for **development and testing only**. It bypasses the normal device verification process that a real DIM would perform. In production:

- Use a real DIM implementation with proper hardware verification
- Restrict `UpdateOrigin` to trusted governance mechanisms
- Consider additional verification steps before granting personhood

---

## Chapter 4: Origin Restriction Pallet

**Source**: [`pallets/origin-restriction/`](./pallets/origin-restriction/)

A rate limiting pallet and transaction extension for restricting usage from specific origins.

### Overview

The Origin Restriction pallet tracks "fee usage" for certain origins and limits how much they can accumulate. Usage gradually recovers as blocks pass, providing a fair and sustainable rate limiting mechanism. This is particularly useful for limiting spam from lite persons or other restricted origin types.

The pallet extracts an "entity" from restricted origins, where the entity represents the granularity of usage tracking. For example, a DAO origin with different voter percentages can be tracked at the DAO level, ensuring usage restrictions apply to the DAO as a whole.

### Key Features

- **Usage Tracking**: Monitors fee consumption per entity
- **Gradual Recovery**: Usage recovers at a configurable rate per block
- **One-Time Excess**: Certain operations can exceed limits when starting from zero usage
- **Transaction Extension**: Validates usage before dispatch
- **Fee Refunds**: `Pays::No` calls restore consumed usage

### How It Works

#### System Overview

```mermaid
flowchart TB
    subgraph Transaction[Incoming Transaction]
        TX[Transaction with Origin]
    end

    subgraph OriginRestriction[Origin Restriction Pallet]
        RE[RestrictedEntity Trait]
        US[Usages Storage]
        TE[Transaction Extension]
    end

    subgraph Validation
        VA{Validate Allowance}
    end

    TX --> TE
    TE --> RE
    RE -->|Extract Entity| US
    US --> VA
    VA -->|Pass| Execute[Execute Transaction]
    VA -->|Fail| Reject[Reject Transaction]
```

#### Usage Flow

```mermaid
flowchart TD
    A[Transaction arrives with restricted origin] --> B[Extract entity from origin]
    B --> C[Calculate current usage with recovery]
    C --> D[current = stored - blocks_elapsed × recovery_rate]
    D --> E[Calculate new usage]
    E --> F[new_usage = current + transaction_fee]
    F --> G{Validate against allowance}

    G --> H{new_usage ≤ max_allowance?}
    H -->|Yes| L[VALID: Proceed]
    H -->|No| I{current_usage = 0?}
    I -->|Yes| J{Call in OneTimeExcess?}
    I -->|No| K[INVALID: Payment error]
    J -->|Yes| L
    J -->|No| K

    L --> M[Execute transaction]
    M --> N{Pays::No?}
    N -->|Yes| O[Restore consumed usage]
    N -->|No| P[Keep usage consumed]
```

```mermaid
sequenceDiagram
    participant TX as Transaction
    participant Ext as RestrictOrigin Extension
    participant Storage as Usages Storage
    participant Runtime

    TX->>Ext: Validate transaction
    Ext->>Ext: Extract entity from origin

    alt Non-restricted origin
        Ext->>Runtime: Pass through
    else Restricted origin (disabled)
        Ext->>TX: Reject as invalid
    else Restricted origin (enabled)
        Ext->>Storage: Get current usage
        Storage-->>Ext: Usage { used, at_block }
        Ext->>Ext: Apply recovery calculation
        Ext->>Ext: Add transaction fee to usage

        alt Usage within allowance
            Ext->>Storage: Store updated usage
            Ext->>Runtime: Execute transaction
            Runtime-->>Ext: Result (with Pays info)
            alt Pays::No
                Ext->>Storage: Refund usage
            end
        else Usage exceeds allowance
            Ext->>TX: Reject: Payment error
        end
    end
```

#### Recovery Mechanism

```mermaid
xychart-beta
    title "Usage Recovery Over Time"
    x-axis "Blocks" [0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
    y-axis "Usage" 0 --> 1000
    line "Usage Level" [1000, 900, 800, 700, 600, 500, 400, 300, 200, 100, 0]
    line "Max Allowance" [1000, 1000, 1000, 1000, 1000, 1000, 1000, 1000, 1000, 1000, 1000]
```

**Recovery Timeline:**
- Transaction submitted at block 0 → Usage at max (1000)
- Recovery rate: 100 units/block
- After 10 blocks → 900 remaining
- After 50 blocks → 500 remaining
- After 100 blocks → Fully recovered (0)

### Architecture

#### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `Usages` | `Map<Entity, Usage>` | Current usage per entity |

#### Types

```rust
/// The allowance for an entity
pub struct Allowance<Balance> {
    /// Maximum usage allowed before transactions are restricted
    pub max: Balance,
    /// Amount of usage recovered per block
    pub recovery_per_block: Balance,
}

/// Current usage state for an entity
pub struct Usage<Balance, BlockNumber> {
    /// Amount of usage consumed at block `at_block`
    pub used: Balance,
    /// Block number when usage was last updated
    pub at_block: BlockNumber,
}
```

#### RestrictedEntity Trait

Implement this trait to define restricted origins:

```rust
pub trait RestrictedEntity<OriginCaller, Balance>: Sized {
    /// Get the allowance for this entity
    fn allowance(&self) -> Allowance<Balance>;

    /// Extract entity from origin (None if not restricted)
    fn restricted_entity(caller: &OriginCaller) -> Option<Self>;
}
```

### Transaction Extension

The `RestrictOrigin<T>` extension validates and tracks usage:

```rust
pub struct RestrictOrigin<T>(bool, PhantomData<T>);

impl<T> RestrictOrigin<T> {
    /// Create new extension (enabled/disabled)
    pub fn new(enable: bool) -> Self;
}
```

#### Extension Behavior

1. **Non-restricted origins**: Pass through without tracking
2. **Restricted origins (disabled extension)**: Rejected as invalid
3. **Restricted origins (enabled)**:
   - Calculate current usage with recovery
   - Add transaction fee to usage
   - Check against allowance
   - Store updated usage
   - After dispatch: Refund if `Pays::No`

### Dispatchable Functions

#### `clean_usage`

Remove usage tracking for an entity when usage is zero.

- **Origin**: Any (except None)
- **Parameters**:
  - `entity`: The entity to clean
- **Returns**: `Pays::No` on success

```rust
OriginRestriction::clean_usage(origin, entity)?;
```

### Configuration

```rust
#[pallet::config]
pub trait Config: frame_system::Config + pallet_transaction_payment::Config {
    /// Weight information
    type WeightInfo: WeightInfo;

    /// The entity type for usage tracking
    type RestrictedEntity: RestrictedEntity<OriginCaller, Balance>
        + Parameter
        + MaxEncodedLen;

    /// Calls allowed to exceed max allowance (when usage is zero)
    type OperationAllowedOneTimeExcess: ContainsPair<Self::RestrictedEntity, Self::RuntimeCall>;
}
```

### Events

| Event | Description |
|-------|-------------|
| `UsageCleaned { entity }` | Usage for an entity was cleaned (removed from storage) |

### Errors

| Error | Description |
|-------|-------------|
| `NoUsage` | The entity has no usage tracked |
| `NotZero` | Cannot clean usage that isn't zero |

### Usage Examples

#### Configuring for Lite Persons

```rust
// Define entity type
#[derive(Encode, Decode, Clone, PartialEq, Eq, TypeInfo, MaxEncodedLen)]
pub struct LitePersonEntity(AccountId);

impl RestrictedEntity<RuntimeOrigin, Balance> for LitePersonEntity {
    fn allowance(&self) -> Allowance<Balance> {
        Allowance {
            max: 1_000_000,           // Max 1M units
            recovery_per_block: 100,  // Recover 100 units/block
        }
    }

    fn restricted_entity(caller: &RuntimeOrigin) -> Option<Self> {
        match caller {
            RuntimeOrigin::LitePerson(account) => Some(LitePersonEntity(account.clone())),
            _ => None,
        }
    }
}
```

#### Allowing One-Time Excess

```rust
// Allow registration call to exceed limit (when starting from zero)
pub struct AllowRegistration;
impl ContainsPair<LitePersonEntity, RuntimeCall> for AllowRegistration {
    fn contains(entity: &LitePersonEntity, call: &RuntimeCall) -> bool {
        matches!(call, RuntimeCall::Resources(resources::Call::register_lite_person { .. }))
    }
}
```

#### Transaction Extension Setup

```rust
// In runtime
pub type TxExtension = (
    // ... other extensions
    RestrictOrigin<Runtime>,
    // ... other extensions
);

// Creating a transaction
let ext = RestrictOrigin::<Runtime>::new(true); // Enable restriction
```

### Integration with People Lite

This pallet is designed to work with `people-lite` to prevent spam from lite persons:

```rust
// Configure people-lite warning
// Warning: This pallet must be configured with some spam prevention mechanism.
// The spam prevention mechanism must limit how many calls the origin
// `LitePerson` can do.
// The recommended approach is to use pallet-origins-restriction.
```

### Recovery Calculation

When checking usage, the pallet applies recovery:

```rust
let elapsed = current_block - usage.at_block;
let recovered = recovery_per_block * elapsed;
let current_usage = usage.used.saturating_sub(recovered);
```

This means:
- A user who waits longer can do more
- Usage automatically clears over time
- No manual intervention needed for recovery

### Security Considerations

- **Allowance Configuration**: Set appropriate `max` and `recovery_per_block` values
- **One-Time Excess**: Only allow for calls with bounded, reasonable weight/length
- **Entity Granularity**: Choose appropriate entity granularity (per-account vs per-origin-type)
- **Fee Estimation**: Usage is based on estimated fees, not actual execution cost

---

## Chapter 5: Resources Pallet

**Source**: [`pallets/resources/`](./pallets/resources/)

Resource allocation pallet for usernames, communication identifiers, and consumer management based on personhood status.

### Overview

The Resources pallet manages blockchain resources for verified persons, including usernames and communication identifiers. It supports a dual-track system where lite persons can register with basic resources and later upgrade to full person status with additional privileges.

The pallet uses a specific context for the resources domain:
```rust
pub const RESOURCES_CONTEXT: Context = *b"pop:polkadot.network/resources  ";
```

### Key Features

- **Dual Username System**: Lite person username (required) + optional full person username
- **Consumer Registry**: Maps accounts to their resources and credibility level
- **Username Reservations**: Temporary holds with expiration for future registrations
- **Statement Store Integration**: Validates statements for consumers
- **Credibility Tracking**: Distinguishes between lite persons and full persons

### Architecture

#### System Overview

```mermaid
flowchart TB
    subgraph Actors
        Root[Root/Governance]
        LitePerson[Lite Person]
        FullPerson[Full Person]
    end

    subgraph ResourcesPallet[Resources Pallet]
        CO[Consumers Storage]
        UO[UsernameOwnerOf Storage]
        RU[ReservedUsernames Storage]
        AA[AccountOfAlias Storage]
    end

    subgraph External
        PL[People Lite Pallet]
        PM[People Multi Pallet]
        SS[Statement Store]
    end

    LitePerson -->|register_lite_person| CO
    FullPerson -->|register_person| CO
    Root -->|via ConsumerRegistrar| CO

    CO --> UO
    CO --> RU
    CO --> AA

    PL -->|ConsumerRegistrar| CO
    PM -->|provides alias| FullPerson
    CO -->|validate_statement| SS
```

#### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `Consumers` | `Map<AccountId, ConsumerInfo>` | Consumer records with usernames and credibility |
| `UsernameOwnerOf` | `Map<Username, AccountId>` | Reverse lookup from username to owner |
| `ReservedUsernames` | `Map<Username, UsernameReservation>` | Username reservations with expiration |
| `AccountOfAlias` | `Map<Alias, AccountId>` | Alias to account mapping for full persons |

#### Types

```rust
/// Consumer information record
pub struct ConsumerInfo {
    /// E2E encryption public key
    pub identifier_key: CommunicationIdentifier,
    /// Username for full person (optional)
    pub full_username: Option<Username>,
    /// Username for lite person identity
    pub lite_username: Username,
    /// Credibility level
    pub credibility: Credibility,
}

/// Credibility levels
pub enum Credibility {
    /// Recognized as a lite person
    Lite,
    /// Recognized as a full person with alias and last activity timestamp
    Person { alias: Alias, last_update: u64 },
}

/// Username reservation
pub struct UsernameReservation<Account> {
    /// Owner of the reserved username
    pub owner: Account,
    /// Timestamp when reserved (seconds since UNIX epoch)
    pub since: u64,
}

/// Username choice for full person registration
pub enum PersonalUsernameChoice {
    /// Use a new standalone username
    Standalone(Username),
    /// Use a previously reserved username
    Reservation(Username),
}
```

#### Username Rules

**Lite Person Usernames:**
- Format: `{letters}.{digits}` (e.g., `alice.42`, `bob.123`)
- Letters: At least `MinUsernameLength` lowercase ASCII letters
- Separator: `.` (period)
- Digits: At least 2 ASCII digits

**Full Person Usernames:**
- Format: Lowercase alphanumeric only
- Length: At least `MinUsernameLength` characters
- No separator or digits required

### Dispatchable Functions

#### `register_lite_person`

Register a lite person as a consumer with a username.

- **Origin**: `EnsureLitePerson`
- **Parameters**:
  - `identifier_key`: E2E communication public key
  - `username`: Lite person username (with `.{digits}` suffix)
  - `reserved_username`: Optional username to reserve for future full person upgrade
- **Returns**: `Pays::No`

```rust
Resources::register_lite_person(
    origin,
    identifier_key,
    b"alice.42".to_vec().try_into().unwrap(),
    Some(b"alice".to_vec().try_into().unwrap()), // Reserve "alice" for later
)?;
```

#### `register_person`

Register a full person by linking to an existing lite identity.

- **Origin**: `EnsurePerson` (with RESOURCES_CONTEXT)
- **Parameters**:
  - `linked_lite_identity`: Account of the lite person to upgrade
  - `lite_identity_proof`: Signature proving ownership of the lite account
  - `username_choice`: New username or use reservation
- **Returns**: `Pays::No`

The `lite_identity_proof` signature must sign the alias bytes using the lite consumer's account key.

```rust
Resources::register_person(
    origin, // PersonalAlias origin
    lite_account,
    signature_of_alias,
    PersonalUsernameChoice::Reservation(b"alice".to_vec().try_into().unwrap()),
)?;
```

#### `touch_person_authorization`

Refresh the person's authorization timestamp to maintain active status.

- **Origin**: `EnsurePerson` (with RESOURCES_CONTEXT)
- **Returns**: `Pays::No`
- **Requirements**: At least `MinPersonAuthUpdateInterval` seconds since last update

```rust
Resources::touch_person_authorization(origin)?;
```

#### `remove_expired_username_reservation`

Remove a username reservation that has expired.

- **Origin**: `EnsureLitePerson`
- **Parameters**:
  - `username`: The reserved username to remove
- **Returns**: `Pays::No`
- **Requirements**: Reservation must be older than `UsernameReservationDuration`

#### `update_identifier_key`

Update the communication identifier key for a consumer.

- **Origin**: Signed (must be the consumer's account)
- **Parameters**:
  - `identifier_key`: New communication public key

```rust
Resources::update_identifier_key(
    RuntimeOrigin::signed(account),
    new_identifier_key,
)?;
```

### Configuration

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Weight information
    type WeightInfo: WeightInfo;

    /// Cryptographic proof system (Ring-VRF)
    type Crypto: GenerateVerifiable;

    /// Maximum username length (including digits)
    #[pallet::constant]
    type MaxUsernameLength: Get<u32>;

    /// Minimum username length
    #[pallet::constant]
    type MinUsernameLength: Get<u32>;

    /// Duration (seconds) for person authorization validity
    #[pallet::constant]
    type PersonAuthDuration: Get<u32>;

    /// Minimum interval (seconds) between authorization updates
    #[pallet::constant]
    type MinPersonAuthUpdateInterval: Get<u32>;

    /// How to verify full person origins
    type EnsurePerson: EnsureOriginWithArg<OriginFor<Self>, Context, Success = Alias>;

    /// How to verify lite person origins
    type EnsureLitePerson: EnsureOrigin<OriginFor<Self>, Success = Self::AccountId>;

    /// Time source
    type Clock: UnixTime;

    /// Signature type for account ownership proofs
    type OffchainSignature: Verify + Parameter;

    /// Duration (seconds) for username reservations
    type UsernameReservationDuration: Get<u64>;

    /// Statement store limit for lite persons
    type LitePersonStatementLimit: Get<ValidStatement>;
}
```

### Events

| Event | Description |
|-------|-------------|
| `PersonRegistered { alias, account }` | Full person registered as consumer |
| `LitePersonRegistered { account }` | Lite person registered as consumer |

### Errors

| Error | Description |
|-------|-------------|
| `InvalidUsername` | Username doesn't meet format requirements |
| `UsernameTaken` | Username is already owned or reserved |
| `AlreadyRegistered` | Consumer is already registered |
| `InvalidProofOfOwnership` | Signature doesn't verify |
| `NotRegistered` | Account is not a registered consumer |
| `NotFullPerson` | Operation requires full person status |
| `TouchNotReady` | Authorization update attempted too soon |
| `NoReservation` | Referenced reservation doesn't exist |
| `InvalidUsernameSignature` | Reserved username signature invalid |
| `UsernameReservationTaken` | Reservation already exists |
| `ReservationFresh` | Reservation hasn't expired yet |
| `NoLinkedIdentity` | Lite identity to link doesn't exist |
| `AlreadyLinked` | Lite identity already linked to full person |

### Statement Store Integration

The pallet implements statement validation for the Substrate statement store:

```rust
impl<T: Config> Pallet<T> {
    /// Validate a statement for the statement store
    pub fn validate_statement(
        source: StatementSource,
        statement: Statement,
    ) -> Result<ValidStatement, InvalidStatement>;
}
```

**Validation Requirements:**
- Statement must be signed (Ed25519, Sr25519, or Secp256k1Ecdsa)
- Signer must be a registered consumer
- Returns `LitePersonStatementLimit` on success

### Workflows

#### Lite Person Registration

```mermaid
sequenceDiagram
    participant User
    participant PeopleLite as People Lite Pallet
    participant Resources as Resources Pallet

    User->>PeopleLite: Prove lite personhood
    PeopleLite-->>User: LitePerson origin

    User->>Resources: register_lite_person(identifier_key, "alice.42", Some("alice"))

    Note over Resources: Validate username format (letters.digits)

    alt Username valid and available
        Resources->>Resources: Store ConsumerInfo with Credibility::Lite
        Resources->>Resources: Map username to account
        Resources->>Resources: Reserve "alice" for upgrade (optional)
        Resources-->>User: Success (Pays::No)
    else Invalid or taken
        Resources-->>User: Error: InvalidUsername / UsernameTaken
    end
```

```mermaid
flowchart TD
    A[Start: Lite Person Registration] --> B[User proves lite personhood via people-lite]
    B --> C[Gets LitePerson origin]
    C --> D[Call register_lite_person]
    D --> E{Username format valid?}
    E -->|No| F[Error: InvalidUsername]
    E -->|Yes| G{Username available?}
    G -->|No| H[Error: UsernameTaken]
    G -->|Yes| I[Store ConsumerInfo with Credibility::Lite]
    I --> J[Map username to account]
    J --> K{Reserved username provided?}
    K -->|Yes| L[Reserve username for future upgrade]
    K -->|No| M[Skip reservation]
    L --> N[Success: Lite Person Registered]
    M --> N
```

#### Full Person Upgrade

```mermaid
sequenceDiagram
    participant User
    participant PeopleMulti as People Multi Pallet
    participant Resources as Resources Pallet

    User->>PeopleMulti: Prove full personhood
    PeopleMulti-->>User: PersonalAlias origin with alias

    Note over User: Sign alias with lite account key

    User->>Resources: register_person(lite_account, signature, username_choice)

    Note over Resources: Verify signature over alias
    Note over Resources: Validate lite account is registered

    alt Valid and not already linked
        Resources->>Resources: Update credibility to Person { alias, last_update }
        Resources->>Resources: Set full_username if provided
        Resources->>Resources: Map alias to account
        Resources-->>User: Success (Pays::No)
    else Invalid
        Resources-->>User: Error
    end
```

```mermaid
flowchart TD
    A[Start: Full Person Upgrade] --> B[User proves full personhood via people-multi]
    B --> C[Gets PersonalAlias origin with alias]
    C --> D[Sign alias with lite account key]
    D --> E[Call register_person]
    E --> F{Signature valid?}
    F -->|No| G[Error: InvalidProofOfOwnership]
    F -->|Yes| H{Lite account registered?}
    H -->|No| I[Error: NoLinkedIdentity]
    H -->|Yes| J{Already linked to full person?}
    J -->|Yes| K[Error: AlreadyLinked]
    J -->|No| L[Update credibility to Person]
    L --> M{Username choice?}
    M -->|Standalone| N[Add new full_username]
    M -->|Reservation| O[Use reserved username]
    N --> P[Map alias to account]
    O --> P
    P --> Q[Success: Upgraded to Full Person]
```

#### Credibility Expiration

```mermaid
xychart-beta
    title "Full Person Authorization Timeline"
    x-axis "Time (seconds)" [0, 1000, 2000, 3000, 4000, 5000, 6000, 7000]
    y-axis "Status" 0 --> 2
    line "Authorization Valid" [2, 2, 2, 2, 2, 1, 0, 0]
```

```mermaid
flowchart LR
    subgraph Timeline["Authorization Timeline"]
        A[last_update] -->|"MinPersonAuthUpdateInterval"| B[Can Touch]
        B -->|"Time passes..."| C[PersonAuthDuration]
        C --> D[Authorization Expires]
    end

    D --> E[Resource allowances fall back to lite person levels]
    E --> F[Call touch_person_authorization to renew]
    F -->|"Updates timestamp"| A
```

```mermaid
stateDiagram-v2
    [*] --> LitePerson: register_lite_person()

    LitePerson --> FullPerson: register_person()
    FullPerson --> FullPerson: touch_person_authorization()
    FullPerson --> ExpiredPerson: PersonAuthDuration elapsed

    ExpiredPerson --> FullPerson: touch_person_authorization()

    note right of FullPerson : Full resource allowances
    note right of ExpiredPerson : Lite person resource levels
```

### ConsumerRegistrar Implementation

The pallet implements the `ConsumerRegistrar` trait for integration with `people-lite`:

```rust
impl<T: Config> ConsumerRegistrar<T::AccountId> for Pallet<T> {
    type Error = Error<T>;

    fn register_lite_consumer(
        account: T::AccountId,
        identifier_key: CommunicationIdentifier,
        username: Username,
        reserved_username: Option<Username>,
    ) -> Result<(), Error<T>>;
}
```

This allows `people-lite` to automatically register consumers during attestation.

### Security Considerations

- **Username Squatting**: Reserved usernames expire after `UsernameReservationDuration`
- **Authorization Freshness**: Full person benefits require periodic `touch_person_authorization`
- **Signature Verification**: All ownership claims verified cryptographically
- **Statement Limits**: Consumers have bounded statement store usage

---

# Part 3: Support Library

---

## Chapter 6: Individuality Support Library

**Source**: [`support/`](./support/)

Shared traits, types, and utilities for the Individuality SDK pallets.

### Overview

The `indiv-support` crate provides the foundational types and traits used across all Individuality SDK pallets. It defines the core abstractions for personhood management, consumer registration, and resource allocation.

### Library Architecture

```mermaid
flowchart TB
    subgraph IndivSupport[indiv-support Library]
        direction TB
        Traits[traits module]
        Fungibles[fungibles module]
        Genesis[genesis module]
        Types[Core Types]
    end

    subgraph Pallets[Dependent Pallets]
        PL[people-lite]
        PM[people-multi]
        DD[dummy-dim]
        OR[origin-restriction]
        RS[resources]
    end

    subgraph External[External Dependencies]
        FS[frame-support]
        SR[sp-runtime]
        VR[verifiable crate]
    end

    Types --> Traits
    Traits --> PL
    Traits --> PM
    Traits --> DD
    Traits --> RS
    Fungibles --> RS
    Genesis --> PM
    VR --> Genesis
    FS --> IndivSupport
    SR --> IndivSupport
```

### Modules

#### `traits` - Core Trait Definitions

Contains traits for modeling the personhood system.

#### `fungibles` - Fungible Asset Utilities

Utilities for working with Substrate's fungibles traits.

#### `genesis` - Genesis Configuration Helpers

Helper functions for runtime genesis configuration, particularly for Ring-VRF setup.

### Core Types

#### Identity Types

```rust
/// Immutable identifier for each individual (never changes)
pub type PersonalId = u64;

/// Application context identifier (32 bytes)
pub type Context = [u8; 32];

/// Individual's alias within a context (32 bytes)
pub type Alias = [u8; 32];

/// Ring identifier
pub type RingIndex = u32;

/// The zero ring index constant
pub const RI_ZERO: RingIndex = 0;
```

#### Communication Types

```rust
/// Public key for E2E encrypted communication (65 bytes)
pub type CommunicationIdentifier = [u8; 65];

/// Username with max 32 bytes
pub type Username = BoundedVec<u8, ConstU32<32>>;
```

#### Contextual Alias

```rust
/// Combines an alias with its context
pub struct ContextualAlias {
    pub alias: Alias,
    pub context: Context,
}
```

### Core Traits

#### `AddOnlyPeopleTrait`

Base trait for managing personhood recognition.

```rust
pub trait AddOnlyPeopleTrait {
    type Member: Parameter + MaxEncodedLen;

    /// Reserve a new ID for a future person
    fn reserve_new_id() -> PersonalId;

    /// Renew a reservation for a personal ID
    fn renew_id_reservation(personal_id: PersonalId) -> Result<(), DispatchError>;

    /// Cancel a personal ID reservation
    fn cancel_id_reservation(personal_id: PersonalId) -> Result<(), DispatchError>;

    /// Recognize a person (new or resuming)
    /// - maybe_key: Some for new person, None for resuming suspended
    fn recognize_personhood(
        who: PersonalId,
        maybe_key: Option<Self::Member>,
    ) -> Result<(), DispatchError>;
}
```

**PersonalId Lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> Free: Initial state

    Free --> Reserved: reserve_new_id()
    Reserved --> Free: cancel_id_reservation()
    Reserved --> Recognized: recognize_personhood(id, Some(key))

    Recognized --> Suspended: suspend_personhood()
    Suspended --> Recognized: recognize_personhood(id, None)
```

```mermaid
flowchart TD
    subgraph Lifecycle["PersonalId Lifecycle"]
        F[Free] -->|"reserve_new_id()"| R[Reserved]
        R -->|"cancel_id_reservation()"| F2[Free]
        R -->|"recognize_personhood(id, Some key)"| REC[Recognized]
        REC -->|"suspend_personhood()"| S[Suspended]
        S -->|"recognize_personhood(id, None)"| REC2[Recognized]
    end
```

#### `PeopleTrait`

Extended trait for full personhood management including suspensions.

```rust
pub trait PeopleTrait: AddOnlyPeopleTrait {
    /// Suspend a set of people (must be in mutation session)
    fn suspend_personhood(suspensions: &[PersonalId]) -> DispatchResult;

    /// Check if mutation session can be started
    fn can_start_people_set_mutation_session() -> bool;

    /// Start a mutation session
    fn start_people_set_mutation_session() -> DispatchResult;

    /// End a mutation session
    fn end_people_set_mutation_session() -> DispatchResult;
}
```

**Mutation Session Flow:**

```mermaid
sequenceDiagram
    participant DIM as DIM / Governance
    participant People as People Pallet

    DIM->>People: can_start_people_set_mutation_session()?
    People-->>DIM: true

    DIM->>People: start_people_set_mutation_session()
    Note over People: State: Mutating

    loop Suspend Operations
        DIM->>People: suspend_personhood([id1, id2, ...])
        People-->>DIM: Ok(())
    end

    DIM->>People: end_people_set_mutation_session()
    Note over People: State: KeyMigration → AppendOnly
```

```mermaid
flowchart TD
    A[Check can_start_mutation_session] --> B{Can start?}
    B -->|No| C[Wait or error]
    B -->|Yes| D[start_people_set_mutation_session]
    D --> E[State enters Mutating mode]

    subgraph MutationSession["Mutation Session"]
        E --> F[suspend_personhood ids]
        F --> G{More suspensions?}
        G -->|Yes| F
        G -->|No| H[end_people_set_mutation_session]
    end

    H --> I[State: KeyMigration]
    I --> J[State: AppendOnly]
```

#### `CountedMembers`

Trait to track active member counts.

```rust
pub trait CountedMembers {
    /// Returns the number of active members
    fn active_count() -> u32;

    #[cfg(feature = "runtime-benchmarks")]
    fn set_active_count(count: u32);
}
```

#### `ConsumerRegistrar`

Service trait for registering consumers in the resources pallet.

```rust
pub trait ConsumerRegistrar<AccountId> {
    type Error;

    /// Register a lite consumer
    /// NOTE: Does not verify authorization - caller must ensure
    /// the account is a lite person with proper consent
    fn register_lite_consumer(
        account: AccountId,
        identifier_key: CommunicationIdentifier,
        username: Username,
        reserved_username: Option<Username>,
    ) -> Result<(), Self::Error>;
}
```

### Fungibles Module

#### `CombineAssetsWithHolder`

A utility type to combine separate asset and holder implementations into a unified fungibles interface.

```rust
/// Combines an asset implementation with a holder implementation
/// when the holder doesn't implement Mutate traits
pub struct CombineAssetsWithHolder<A, H>(PhantomData<(A, H)>);
```

**Implemented Traits:**
- `fungibles::Inspect<AccountId>`
- `fungibles::Mutate<AccountId>`
- `fungibles::Unbalanced<AccountId>`
- `fungibles::InspectHold<AccountId>`
- `fungibles::MutateHold<AccountId>`
- `fungibles::UnbalancedHold<AccountId>`
- `fungibles::Create<AccountId>`
- `fungibles::Balanced<AccountId>`

**Usage:**
```rust
// When you have separate asset and holder pallets
type CombinedFungibles = CombineAssetsWithHolder<
    pallet_assets::Pallet<Runtime>,
    pallet_assets_holder::Pallet<Runtime>,
>;

// Use CombinedFungibles wherever fungibles traits are needed
```

### Genesis Module

Helper functions for setting up Ring-VRF verifier parameters at genesis.

```rust
/// Get ring verifier builder params as StaticChunks
pub fn ring_verifier_builder_params() -> Vec<StaticChunk>;

/// Get raw encoded ring verifier builder params
pub fn ring_verifier_builder_params_raw() -> Vec<u8>;
```

**Usage in Runtime Genesis:**
```rust
// In chain_spec.rs or similar
use indiv_support::genesis::ring_verifier_builder_params;

let chunks = ring_verifier_builder_params();
// Store chunks in people-multi pallet's Chunks storage
```

### Default Implementations

The crate provides no-op implementations for testing:

```rust
// AddOnlyPeopleTrait for ()
impl AddOnlyPeopleTrait for () {
    type Member = ();
    fn reserve_new_id() -> PersonalId { 0 }
    fn renew_id_reservation(_: PersonalId) -> Result<(), DispatchError> { Ok(()) }
    fn cancel_id_reservation(_: PersonalId) -> Result<(), DispatchError> { Ok(()) }
    fn recognize_personhood(_: PersonalId, _: Option<()>) -> Result<(), DispatchError> { Ok(()) }
}

// PeopleTrait for ()
impl PeopleTrait for () {
    fn suspend_personhood(_: &[PersonalId]) -> DispatchResult { Ok(()) }
    fn can_start_people_set_mutation_session() -> bool { true }
    fn start_people_set_mutation_session() -> DispatchResult { Ok(()) }
    fn end_people_set_mutation_session() -> DispatchResult { Ok(()) }
}

// ConsumerRegistrar for ()
impl<Account> ConsumerRegistrar<Account> for () {
    type Error = &'static str;
    fn register_lite_consumer(...) -> Result<(), Self::Error> { Ok(()) }
}
```

### Type Compatibility Notes

#### Context and Alias

These types must remain equivalent to the corresponding types in the `verifiable` crate:

```rust
// From verifiable crate - must match
pub type Context = [u8; 32];
pub type Alias = [u8; 32];
```

#### Username Length

The `Username` type has a maximum length of 32 bytes. Changing this requires migrations in all pallets using it:

```rust
pub type Username = BoundedVec<u8, ConstU32<32>>;
```

### Usage in Pallets

#### Configuring People Trait

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// The people registry
    type People: PeopleTrait<Member = Self::Member>;
}
```

#### Using ConsumerRegistrar

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Consumer registration service
    type LiteConsumerRegistrar: ConsumerRegistrar<Self::AccountId, Error: Into<DispatchError>>;
}

// In implementation
fn register_user(account: T::AccountId, ...) -> DispatchResult {
    T::LiteConsumerRegistrar::register_lite_consumer(
        account,
        identifier_key,
        username,
        reserved_username,
    ).map_err(|e| e.into())?;
    Ok(())
}
```

### Cargo Features

- `std` - Standard library support (default disabled for `no_std`)
- `runtime-benchmarks` - Benchmarking utilities (mock key generation, count setters)

### Dependencies

- `codec` - SCALE encoding/decoding
- `scale-info` - Type information for metadata
- `frame-support` - Substrate frame utilities
- `sp-runtime` - Substrate runtime primitives
- `verifiable` - Ring-VRF implementation

---

# Part 4: Building & Configuration

## Cargo Features

- `std` - Standard library support
- `runtime-benchmarks` - Benchmarking utilities
- `try-runtime` - Runtime upgrade testing

## Build Profiles

- `dev` - Development (debug, fast compile)
- `release` - Release build
- `production` - LTO enabled, optimized
- `testnet` - Release with debug symbols

## Code Style

Defined in `.rustfmt.toml`:
- Max width: 100 characters
- Hard tabs for indentation
- Unix line endings
- Crate-level import granularity

## Building & Testing

### Prerequisites

- Rust 2021 edition
- Cargo

### Build

```bash
cargo build
cargo build --release
```

### Test

```bash
cargo test
cargo test --all-features
```

### Benchmarks

```bash
cargo build --release --features runtime-benchmarks
```

## Dependencies

Key dependencies include:

- **Frame**: `frame-support`, `frame-system`, `frame-benchmarking`
- **Substrate Primitives**: `sp-core`, `sp-runtime`, `sp-io`, `sp-statement-store`
- **Crypto**: `verifiable` (Ring-VRF implementation), `ed25519-zebra`
- **Encoding**: `parity-scale-codec`, `scale-info`

## Security Considerations

- **Privacy**: Ring-VRF prevents linking specific persons to their keys
- **Spam Prevention**: `origin-restriction` pallet limits usage from lite persons
- **Atomicity**: `transactional` macros ensure consistency in complex operations
- **Verification**: All proofs cryptographically verified before acceptance
- **Replay Protection**: Nonce-based protection in transaction extensions
- **Context Isolation**: Aliases are context-specific; behavior differs per application

---

## Component Quick Reference

| Component | Type | Purpose | Source |
|-----------|------|---------|--------|
| people-lite | Pallet | Simplified personhood via device attestation | [`pallets/people-lite/`](./pallets/people-lite/) |
| people-multi | Pallet | Full personhood with cryptographic rings | [`pallets/people-multi/`](./pallets/people-multi/) |
| dummy-dim | Pallet | DIM simulator for testing | [`pallets/dummy-dim/`](./pallets/dummy-dim/) |
| origin-restriction | Pallet | Usage quotas and rate limiting | [`pallets/origin-restriction/`](./pallets/origin-restriction/) |
| resources | Pallet | Username + resource allocation | [`pallets/resources/`](./pallets/resources/) |
| indiv-support | Library | Shared traits & utilities | [`support/`](./support/) |

---

## License

GPL-3.0
