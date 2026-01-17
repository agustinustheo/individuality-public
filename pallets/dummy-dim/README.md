# Dummy DIM Pallet

A test/development module simulating a Device Identification Module (DIM) for testing personhood operations without external verification hardware.

## Overview

The Dummy DIM pallet provides a simple interface to interact with a Proof-of-Personhood system through the `PeopleTrait` interface. It allows privileged origins to manually control personhood operations that would normally require external device verification, making it useful for development, testing, and demonstration purposes.

## Key Features

- **ID Reservation**: Reserve personal IDs for future personhood recognition
- **Direct Registration**: Register people without external verification
- **Suspension Control**: Suspend and resume personhood
- **Mutation Sessions**: Start and end mutation sessions for batch operations

## Architecture

### System Overview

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

### PersonalId State Machine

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

### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `ReservedIds` | `Map<PersonalId, ()>` | Personal IDs that are reserved but not yet recognized |
| `People` | `Map<PersonalId, Record>` | Recognized people with their keys and suspension status |

### Types

```rust
/// The record of recognized people
pub struct Record<Key> {
    /// The cryptographic key of the person
    pub key: Key,
    /// Flag describing the suspension status
    pub suspended: bool,
}
```

## Dispatchable Functions

### `reserve_ids`

Reserve a batch of personal IDs for future recognition.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `count`: Number of IDs to reserve (up to `MaxPersonBatchSize`)
- **Events**: `IdsReserved { count }`

```rust
DummyDim::reserve_ids(RuntimeOrigin::root(), 10)?;
```

### `renew_id_reservation`

Renew an existing ID reservation that hasn't been used.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to renew
- **Events**: `IdRenewed { id }`

### `cancel_id_reservation`

Cancel a personal ID reservation, freeing it for reuse.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to cancel
- **Events**: `IdUnreserved { id }`

### `recognize_personhood`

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

### `suspend_personhood`

Suspend the personhood of recognized people.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `ids`: Vector of personal IDs to suspend (up to `MaxPersonBatchSize`)
- **Events**: `PeopleSuspended { count }`
- **Requirements**: People must not already be suspended

### `resume_personhood`

Resume a suspended person's personhood.

- **Origin**: `UpdateOrigin` or Root
- **Parameters**:
  - `id`: The personal ID to resume
- **Events**: `PersonhoodResumed { id }`
- **Requirements**: Person must currently be suspended

### `start_mutation_session`

Start a mutation session in the underlying `People` interface. Required before suspension operations.

- **Origin**: `UpdateOrigin` or Root
- **Events**: `SuspensionsStarted`

### `end_mutation_session`

End a mutation session in the underlying `People` interface.

- **Origin**: `UpdateOrigin` or Root
- **Events**: `SuspensionsEnded`

## Configuration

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

## Events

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

## Errors

| Error | Description |
|-------|-------------|
| `NotPerson` | The personal ID doesn't belong to a recognized person |
| `NotSuspended` | The person is not currently suspended |
| `NotReserved` | The personal ID is not reserved |
| `TooManyPeople` | Batch size exceeds `MaxPersonBatchSize` |

## Usage Workflow

### Registering New People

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

### Suspending People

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

### Resuming People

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

## Example Usage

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

## Security Considerations

This pallet is intended for **development and testing only**. It bypasses the normal device verification process that a real DIM would perform. In production:

- Use a real DIM implementation with proper hardware verification
- Restrict `UpdateOrigin` to trusted governance mechanisms
- Consider additional verification steps before granting personhood

## License

GPL-3.0
