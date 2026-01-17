# People Lite Pallet

A simplified personhood registry for "lite" persons verified through device attestation.

## Overview

The People Lite pallet provides a streamlined path to personhood recognition for users who can prove unique device ownership. Unlike the full `people-multi` pallet which uses cryptographic rings for maximum privacy, this pallet offers simpler verification while still providing meaningful personhood guarantees.

**Warning**: This pallet must be configured with a spam prevention mechanism. The recommended approach is to use `pallet-origin-restriction` to limit how many calls the `LitePerson` origin can make.

## Key Features

- **Device-Based Verification**: Users prove personhood through unique device attestation
- **Attestation Quota System**: Verifiers receive quotas to register lite persons
- **Custom Origin**: Provides `LitePerson(AccountId)` origin for authenticated transactions
- **Consumer Registration**: Automatic integration with the resources pallet for username allocation
- **Transaction Extension**: `PeopleLiteAuth` validates lite person origins and manages nonces

## Architecture

### System Overview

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

### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `LitePeople` | `Map<AccountId, LitePersonInfo>` | Registry of lite persons with their Ring-VRF keys and recognition method |
| `AttestationAllowance` | `Map<AccountId, u32>` | Number of attestations available to each verifier |

### Types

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

### Origin

The pallet provides a custom origin type:

```rust
pub enum Origin<T: Config> {
    /// A person litely recognized
    LitePerson(AccountId),
}
```

## Dispatchable Functions

### `increase_attestation_allowance`

Grant attestation quota to an account so they can attest new lite persons.

- **Origin**: `AttestationAllowanceManager` (typically root)
- **Parameters**:
  - `account`: The verifier account to grant quotas to
  - `count`: Number of attestations to grant

### `clear_attestation_allowance`

Remove all attestation allowance from an account.

- **Origin**: `AttestationAllowanceManager`
- **Parameters**:
  - `account`: The verifier account to revoke quotas from

### `attest`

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

### `dispatch_as_signer`

Dispatch a call as a signed origin from a lite person origin.

- **Origin**: `LitePerson`
- **Parameters**:
  - `call`: The call to dispatch with the lite person's account as signer

## Transaction Extension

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

## Registration Workflow

### Sequence Diagram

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

### Registration Flow Chart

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

### Transaction Extension Flow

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

## Configuration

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

## Origin Guards

The pallet provides `EnsureLitePerson` to verify origins in other pallets:

```rust
// In another pallet
T::EnsureLitePerson::ensure_origin(origin)?; // Returns AccountId
```

## Events

| Event | Description |
|-------|-------------|
| `AllAttestationAllowanceCleared` | All attestation allowance removed for a verifier |

## Errors

| Error | Description |
|-------|-------------|
| `NoAttestationAllowance` | Verifier has no attestation quota remaining |
| `InvalidAttestationSignature` | The candidate's account signature is invalid |
| `InvalidProofOfOwnership` | The Ring-VRF key signature is invalid |
| `AlreadyRegistered` | The candidate is already a lite person |

## Usage Example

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

## Integration with Resources Pallet

When `consumer_registration` is provided to `attest`, the pallet automatically registers the lite person as a consumer in the resources pallet, allowing them to:
- Claim a username
- Reserve a username for future full-person registration
- Use the statement store

## License

GPL-3.0
