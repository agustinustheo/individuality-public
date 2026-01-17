# Resources Pallet

Resource allocation pallet for usernames, communication identifiers, and consumer management based on personhood status.

## Overview

The Resources pallet manages blockchain resources for verified persons, including usernames and communication identifiers. It supports a dual-track system where lite persons can register with basic resources and later upgrade to full person status with additional privileges.

The pallet uses a specific context for the resources domain:
```rust
pub const RESOURCES_CONTEXT: Context = *b"pop:polkadot.network/resources  ";
```

## Key Features

- **Dual Username System**: Lite person username (required) + optional full person username
- **Consumer Registry**: Maps accounts to their resources and credibility level
- **Username Reservations**: Temporary holds with expiration for future registrations
- **Statement Store Integration**: Validates statements for consumers
- **Credibility Tracking**: Distinguishes between lite persons and full persons

## Architecture

### System Overview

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

### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `Consumers` | `Map<AccountId, ConsumerInfo>` | Consumer records with usernames and credibility |
| `UsernameOwnerOf` | `Map<Username, AccountId>` | Reverse lookup from username to owner |
| `ReservedUsernames` | `Map<Username, UsernameReservation>` | Username reservations with expiration |
| `AccountOfAlias` | `Map<Alias, AccountId>` | Alias to account mapping for full persons |

### Types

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

### Username Rules

**Lite Person Usernames:**
- Format: `{letters}.{digits}` (e.g., `alice.42`, `bob.123`)
- Letters: At least `MinUsernameLength` lowercase ASCII letters
- Separator: `.` (period)
- Digits: At least 2 ASCII digits

**Full Person Usernames:**
- Format: Lowercase alphanumeric only
- Length: At least `MinUsernameLength` characters
- No separator or digits required

## Dispatchable Functions

### `register_lite_person`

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

### `register_person`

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

### `touch_person_authorization`

Refresh the person's authorization timestamp to maintain active status.

- **Origin**: `EnsurePerson` (with RESOURCES_CONTEXT)
- **Returns**: `Pays::No`
- **Requirements**: At least `MinPersonAuthUpdateInterval` seconds since last update

```rust
Resources::touch_person_authorization(origin)?;
```

### `remove_expired_username_reservation`

Remove a username reservation that has expired.

- **Origin**: `EnsureLitePerson`
- **Parameters**:
  - `username`: The reserved username to remove
- **Returns**: `Pays::No`
- **Requirements**: Reservation must be older than `UsernameReservationDuration`

### `update_identifier_key`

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

## Configuration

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

## Events

| Event | Description |
|-------|-------------|
| `PersonRegistered { alias, account }` | Full person registered as consumer |
| `LitePersonRegistered { account }` | Lite person registered as consumer |

## Errors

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

## Statement Store Integration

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

## Workflows

### Lite Person Registration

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

### Full Person Upgrade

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

### Credibility Expiration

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

## ConsumerRegistrar Implementation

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

## Security Considerations

- **Username Squatting**: Reserved usernames expire after `UsernameReservationDuration`
- **Authorization Freshness**: Full person benefits require periodic `touch_person_authorization`
- **Signature Verification**: All ownership claims verified cryptographically
- **Statement Limits**: Consumers have bounded statement store usage

## License

GPL-3.0
