# People Pallet

A pallet managing the registry of proven individuals with privacy-preserving cryptographic rings.

## Overview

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

## Key Features

- **Stores Identity Data**: Tracks personal IDs and cryptographic keys of proven persons
- **Organizes Keys**: Groups keys into rings to enable privacy-preserving proofs
- **Verifies Proofs**: Checks personhood proofs attached to transactions
- **Links Accounts**: Allows connecting blockchain accounts to contextual aliases
- **Manages Registry**: Adds proven persons and supports suspending them
- **State Machine**: Coordinated ring membership changes with mutation sessions

## Architecture

### Storage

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

### Types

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

### Origins

```rust
pub enum Origin {
    /// Represents a specific person by their immutable ID
    PersonalIdentity(PersonalId),
    /// Represents a person via a contextual alias
    PersonalAlias(ContextualAlias),
}
```

## State Machine

The pallet uses a state machine to coordinate ring operations:

```
┌─────────────┐     start_mutation     ┌───────────────┐
│ AppendOnly  │ ─────────────────────► │ Mutating(n)   │
│             │ ◄───────────────────── │               │
└─────────────┘   end_mutation (n=1)   └───────────────┘
       ▲                                      │
       │                                      │ end_mutation (n=1)
       │         end_key_migration            ▼
       └────────────────────────────── ┌───────────────┐
                                       │ KeyMigration  │
                                       └───────────────┘
```

- **AppendOnly**: Normal operation. New keys can be added, ring roots built incrementally.
- **Mutating(n)**: Suspension session active. n tracks nested mutation sessions from multiple DIMs.
- **KeyMigration**: After mutations, pending key migrations are enacted before returning to AppendOnly.

## Dispatchable Functions

### Account/Alias Management

- `set_alias_account(origin, account)`: Link an account to a contextual alias. Once linked, this
   allows the account to dispatch transactions as a person with the alias origin using a regular
   signed transaction with a nonce, providing a simpler alternative to attaching full proofs.
- `unset_alias_account(origin)`: Remove an account-alias link.
- `set_personal_id_account(origin, account)`: Set a personal ID account.
- `unset_personal_id_account(origin)`: Unset the personal ID account.

### Ring Management

- `merge_rings(origin, ring_a, ring_b)`: Merge the people in two rings into a single, new ring.
- `build_ring_manual(origin)`: Manually build a ring root by including registered people. The transaction
   fee is refunded on a successful call.
- `onboard_people_manual(origin)`: Manually onboard people into a ring. The transaction fee is refunded on
   a successful call.

### Personhood Management

- `force_recognize_personhood(origin, people)`: Recognize a set of people without any additional checks (root only).
- `migrate_included_key(origin, new_key)`: Migrate the key for a person who is currently included in a ring.
- `migrate_onboarding_key(origin, new_key)`: Migrate the key for a person who is currently onboarding. The operation
   is instant, replacing the old key in the onboarding queue.

### Configuration

- `set_onboarding_size(origin, size)`: Force set the onboarding size for new people (root only).

## Automated Tasks (Hooks)

The pallet performs these operations automatically during block execution:

1. **Ring Building**: Processes queued keys into ring commitments in batches. Batch processing enhances privacy by obscuring when individual keys were added.

2. **People Onboarding**: Moves keys from the onboarding queue to rings when batch size requirements are met.

3. **Suspension Cleaning**: Removes suspended people's keys from rings and resets affected ring roots.

4. **Key Migration**: Enacts pending key migrations after mutation sessions complete.

5. **Queue Defragmentation**: Merges sparse onboarding queue pages to prevent stalling.

## Transaction Extension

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

## Origin Guards

Other pallets can verify personhood using these guards:

| Guard | Returns | Description |
|-------|---------|-------------|
| `EnsurePersonalIdentity` | `PersonalId` | Verifies the origin represents a specific person |
| `EnsurePersonalAlias` | `Alias` | Verifies the origin has a valid alias (any context) |
| `EnsurePersonalAliasInContext` | `Alias` | Verifies the origin has a valid alias for a specific context |
| `EnsureRevisedPersonalAlias` | `RevisedAlias` | Alias with ring revision for suspension tracking |
| `EnsureRevisedPersonalAliasInContext` | `RevisedAlias` | Context-specific alias with revision |

## Configuration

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

## Workflows

### Full Person Registration

```
1. DIM reserves PersonalId
   └─> reserve_new_id() → PersonalId

2. Root recognizes personhood with key
   └─> force_recognize_personhood([(id, key), ...])

3. Person added to OnboardingQueue
   └─> Keys stored in paginated queue

4. Hook: Onboard when batch size met
   └─> Keys moved to RingKeys

5. Hook: Build ring root
   └─> Cryptographic commitment computed

6. Person sets up alias account
   └─> set_alias_account(account)

7. Person can now authenticate
   └─> Via AsPerson extension (proof, signature, or alias)
```

### Suspension Flow

```
1. DIM starts mutation session
   └─> start_people_set_mutation_session()
   └─> State: AppendOnly → Mutating(1)

2. DIM suspends people
   └─> suspend_personhood([id1, id2, ...])
   └─> Keys added to PendingSuspensions

3. DIM ends mutation session
   └─> end_people_set_mutation_session()
   └─> State: Mutating(1) → KeyMigration

4. Hook: Enact key migrations
   └─> Pending migrations applied

5. Hook: Clean suspensions
   └─> Keys removed from rings
   └─> Ring roots reset

6. State returns to AppendOnly
   └─> Ring roots rebuilt from scratch
```

### Key Migration

```
1. Person requests migration
   └─> migrate_included_key(new_key)
   └─> Added to KeyMigrationQueue

2. Next mutation session completes
   └─> State enters KeyMigration

3. Hook: Enact migrations
   └─> Old key replaced with new key
   └─> Ring root invalidated

4. Hook: Rebuild ring root
   └─> New root includes new key
```

## Privacy Model

The pallet uses Ring-VRF to enable:

1. **Anonymous Proofs**: Users prove membership without revealing which specific person they are
2. **Contextual Aliases**: Different aliases per application context prevent cross-context tracking
3. **Batch Privacy**: Onboarding in batches obscures when specific keys were added
4. **Revision Tracking**: Ring revisions enable detecting potentially suspended aliases

## License

GPL-3.0
