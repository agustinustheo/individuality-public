# Individuality SDK

The Individuality SDK is a set of Polkadot SDK Pallets and Libraries to create a Proof-of-Personhood (PoP) blockchain. It provides a modular system for managing proven individuals while preserving privacy through cryptographic ring-based structures.

**License**: GPL-3.0
**Version**: 0.1.0
**Edition**: Rust 2021

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Core Concepts](#core-concepts)
- [Pallets](#pallets)
  - [people-lite](#people-lite)
  - [people-multi](#people-multi)
  - [dummy-dim](#dummy-dim)
  - [origin-restriction](#origin-restriction)
  - [resources](#resources)
- [Support Library](#support-library)
- [Key Workflows](#key-workflows)
- [Configuration](#configuration)
- [Building & Testing](#building--testing)
- [Component Summary](#component-summary)
- [Detailed Documentation](#detailed-documentation)

## Overview

The Individuality SDK enables:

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

## Pallets

### people-lite

**Location**: `/pallets/people-lite/`

Registry for "lite" persons with simplified verification through device attestation.

**Key Features**:
- `LitePerson` origin type for authenticated transactions
- Attestation quota system for verifiers
- Transaction extension (`PeopleLiteAuth`) for origin validation
- Automatic consumer registration in resources pallet

**Storage**:
- `LitePeople<T>`: Maps `AccountId` → `LitePersonInfo` (Ring-VRF key + recognition method)
- `AttestationAllowance<T>`: Maps `AccountId` → allowance count

**Dispatchable Calls**:
- `increase_attestation_allowance()` - Grant verifier quotas (root only)
- `clear_attestation_allowance()` - Revoke quotas (root only)
- `attest_account_lite()` - Register new lite person with signatures

### people-multi

**Location**: `/pallets/people-multi/`

Complex registry with cryptographic rings and privacy-preserving proofs for full personhood.

**Key Features**:
- Ring system grouping people into cryptographic rings
- State machine for ring membership (`AppendOnly` → `Mutating` → `KeyMigration`)
- `PersonalIdentity` and `PersonalAlias` origin types
- Transaction extension (`AsPerson`) for ring proof validation

**Storage**:
- `Root<T>`: Ring index → RingRoot (cryptographic commitment)
- `People<T>`: PersonalId → PersonRecord
- `Keys<T>`: Member (key) → PersonalId mapping
- `RingKeys<T>`: RingIndex → BoundedVec of members
- `OnboardingQueue<T>`: Paginated queue of pending people
- `AliasToAccount<T>`, `AccountToAlias<T>`: Bidirectional mappings
- `KeyMigrationQueue<T>`: Persons awaiting key rotation
- `PendingSuspensions<T>`: Rings with suspended members

**State Machine**:
- `AppendOnly`: Accept new keys, build ring roots incrementally
- `Mutating(u8)`: Multiple DIMs can suspend people; nesting counter tracks active sessions
- `KeyMigration`: Pending key rotations are enacted before rebuilding roots

**Automated Tasks** (via hooks):
1. Ring building - incrementally add keys to rings in batches
2. People onboarding - move people from queue to rings
3. Suspension cleaning - remove suspended people's keys
4. Key migration - migrate rotated keys in mutation sessions
5. Queue defragmentation - merge sparse queue pages

### dummy-dim

**Location**: `/pallets/dummy-dim/`

Test/development module simulating a Device Identification Module for testing personhood operations without external verification.

**Dispatchable Calls**:
- `reserve_ids(origin, count)` - Reserve personal IDs
- `renew_id_reservation(origin, id)` - Renew expired reservation
- `register_people(origin, ...)` - Directly register persons
- `suspend_people(origin, ...)` - Suspend persons
- `resume_personhood(origin, id)` - Resume suspended person

### origin-restriction

**Location**: `/pallets/origin-restriction/`

Rate limiting and usage quotas for restricted origins (e.g., lite persons).

**Mechanism**:
- Tracks "usage" (fee consumption) per entity extracted from origin
- Usage recovers gradually per block (configurable recovery rate)
- Prevents origins from exceeding max allowance per block
- Transaction extension validates usage before dispatch

**Key Concepts**:
- `RestrictedEntity` trait: Maps origins to entities and defines allowances
- `Allowance`: Max usage + recovery per block
- `Usage`: Current consumption + last update block

### resources

**Location**: `/pallets/resources/`

Resource allocation including usernames and communication identifiers based on personhood status.

**Key Features**:
- Dual username system (lite person username + optional full person username)
- Consumer registry mapping accounts to resources
- Credibility levels (`Lite` vs `Person`)
- Username reservation with expiration

**Storage**:
- `Consumers<T>`: AccountId → ConsumerInfo
- `UsernameOwnerOf<T>`: Username → AccountId (reverse lookup)
- `ReservedUsernames<T>`: Username → UsernameReservation

**Dispatchable Calls**:
- `register_lite_consumer_as_lite_person()` - Register lite person + username
- `unregister_consumer()` - Remove consumer and free usernames
- `reserve_username()` - Hold username for future registration
- `register_consumer_with_alias()` - Register full person via alias

## Support Library

**Location**: `/support/`

Shared traits and utilities used across all pallets.

### Core Traits

**`AddOnlyPeopleTrait`**: Base trait for managing personhood
- `reserve_new_id()` → PersonalId
- `renew_id_reservation(id)` → Result
- `cancel_id_reservation(id)` → Result
- `recognize_personhood(id, key)` → Result

**`PeopleTrait`** (extends `AddOnlyPeopleTrait`):
- `suspend_personhood(ids)` → Result
- `start_people_set_mutation_session()` → Result
- `end_people_set_mutation_session()` → Result
- `can_start_people_set_mutation_session()` → bool

**`ConsumerRegistrar<AccountId>`**: Service for resource registration
- `register_lite_consumer(account, identifier_key, username, reserved_username)` → Result

**`CountedMembers`**: Track active member counts
- `active_count()` → u32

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

## Configuration

### Cargo Features

- `std` - Standard library support
- `runtime-benchmarks` - Benchmarking utilities
- `try-runtime` - Runtime upgrade testing

### Build Profiles

- `dev` - Development (debug, fast compile)
- `release` - Release build
- `production` - LTO enabled, optimized
- `testnet` - Release with debug symbols

### Code Style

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

## Component Summary

| Component | Type | Purpose | Documentation |
|-----------|------|---------|---------------|
| people-lite | Pallet | Simplified personhood via device attestation | [README](./pallets/people-lite/README.md) |
| people-multi | Pallet | Full personhood with cryptographic rings | [README](./pallets/people-multi/README.md) |
| dummy-dim | Pallet | DIM simulator for testing | [README](./pallets/dummy-dim/README.md) |
| origin-restriction | Pallet | Usage quotas and rate limiting | [README](./pallets/origin-restriction/README.md) |
| resources | Pallet | Username + resource allocation | [README](./pallets/resources/README.md) |
| indiv-support | Library | Shared traits & utilities | [README](./support/README.md) |

## Detailed Documentation

For comprehensive documentation on each component, see:

- **[BOOK.md](./BOOK.md)** - Complete documentation book with all component details
- **[pallets/people-lite/README.md](./pallets/people-lite/README.md)** - Lite person registration and attestation
- **[pallets/people-multi/README.md](./pallets/people-multi/README.md)** - Full personhood with rings and proofs
- **[pallets/dummy-dim/README.md](./pallets/dummy-dim/README.md)** - DIM simulator for development
- **[pallets/origin-restriction/README.md](./pallets/origin-restriction/README.md)** - Rate limiting system
- **[pallets/resources/README.md](./pallets/resources/README.md)** - Username and resource management
- **[support/README.md](./support/README.md)** - Shared traits and utilities
