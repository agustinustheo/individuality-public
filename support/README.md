# Individuality Support Library

Shared traits, types, and utilities for the Individuality SDK pallets.

## Overview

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

## Modules

### `traits` - Core Trait Definitions

Contains traits for modeling the personhood system.

### `fungibles` - Fungible Asset Utilities

Utilities for working with Substrate's fungibles traits.

### `genesis` - Genesis Configuration Helpers

Helper functions for runtime genesis configuration, particularly for Ring-VRF setup.

## Core Types

### Identity Types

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

### Communication Types

```rust
/// Public key for E2E encrypted communication (65 bytes)
pub type CommunicationIdentifier = [u8; 65];

/// Username with max 32 bytes
pub type Username = BoundedVec<u8, ConstU32<32>>;
```

### Contextual Alias

```rust
/// Combines an alias with its context
pub struct ContextualAlias {
    pub alias: Alias,
    pub context: Context,
}
```

## Core Traits

### `AddOnlyPeopleTrait`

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

### `PeopleTrait`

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

### `CountedMembers`

Trait to track active member counts.

```rust
pub trait CountedMembers {
    /// Returns the number of active members
    fn active_count() -> u32;

    #[cfg(feature = "runtime-benchmarks")]
    fn set_active_count(count: u32);
}
```

### `ConsumerRegistrar`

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

## Fungibles Module

### `CombineAssetsWithHolder`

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

## Genesis Module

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

## Default Implementations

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

## Type Compatibility Notes

### Context and Alias

These types must remain equivalent to the corresponding types in the `verifiable` crate:

```rust
// From verifiable crate - must match
pub type Context = [u8; 32];
pub type Alias = [u8; 32];
```

### Username Length

The `Username` type has a maximum length of 32 bytes. Changing this requires migrations in all pallets using it:

```rust
pub type Username = BoundedVec<u8, ConstU32<32>>;
```

## Usage in Pallets

### Configuring People Trait

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// The people registry
    type People: PeopleTrait<Member = Self::Member>;
}
```

### Using ConsumerRegistrar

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

## Cargo Features

- `std` - Standard library support (default disabled for `no_std`)
- `runtime-benchmarks` - Benchmarking utilities (mock key generation, count setters)

## Dependencies

- `codec` - SCALE encoding/decoding
- `scale-info` - Type information for metadata
- `frame-support` - Substrate frame utilities
- `sp-runtime` - Substrate runtime primitives
- `verifiable` - Ring-VRF implementation

## License

GPL-3.0
