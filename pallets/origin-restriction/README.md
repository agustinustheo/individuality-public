# Origin Restriction Pallet

A rate limiting pallet and transaction extension for restricting usage from specific origins.

## Overview

The Origin Restriction pallet tracks "fee usage" for certain origins and limits how much they can accumulate. Usage gradually recovers as blocks pass, providing a fair and sustainable rate limiting mechanism. This is particularly useful for limiting spam from lite persons or other restricted origin types.

The pallet extracts an "entity" from restricted origins, where the entity represents the granularity of usage tracking. For example, a DAO origin with different voter percentages can be tracked at the DAO level, ensuring usage restrictions apply to the DAO as a whole.

## Key Features

- **Usage Tracking**: Monitors fee consumption per entity
- **Gradual Recovery**: Usage recovers at a configurable rate per block
- **One-Time Excess**: Certain operations can exceed limits when starting from zero usage
- **Transaction Extension**: Validates usage before dispatch
- **Fee Refunds**: `Pays::No` calls restore consumed usage

## How It Works

### System Overview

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

### Usage Flow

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

### Recovery Mechanism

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

## Architecture

### Storage

| Storage Item | Type | Description |
|-------------|------|-------------|
| `Usages` | `Map<Entity, Usage>` | Current usage per entity |

### Types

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

### RestrictedEntity Trait

Implement this trait to define restricted origins:

```rust
pub trait RestrictedEntity<OriginCaller, Balance>: Sized {
    /// Get the allowance for this entity
    fn allowance(&self) -> Allowance<Balance>;

    /// Extract entity from origin (None if not restricted)
    fn restricted_entity(caller: &OriginCaller) -> Option<Self>;
}
```

## Transaction Extension

The `RestrictOrigin<T>` extension validates and tracks usage:

```rust
pub struct RestrictOrigin<T>(bool, PhantomData<T>);

impl<T> RestrictOrigin<T> {
    /// Create new extension (enabled/disabled)
    pub fn new(enable: bool) -> Self;
}
```

### Extension Behavior

1. **Non-restricted origins**: Pass through without tracking
2. **Restricted origins (disabled extension)**: Rejected as invalid
3. **Restricted origins (enabled)**:
   - Calculate current usage with recovery
   - Add transaction fee to usage
   - Check against allowance
   - Store updated usage
   - After dispatch: Refund if `Pays::No`

## Dispatchable Functions

### `clean_usage`

Remove usage tracking for an entity when usage is zero.

- **Origin**: Any (except None)
- **Parameters**:
  - `entity`: The entity to clean
- **Returns**: `Pays::No` on success

```rust
OriginRestriction::clean_usage(origin, entity)?;
```

## Configuration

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

## Events

| Event | Description |
|-------|-------------|
| `UsageCleaned { entity }` | Usage for an entity was cleaned (removed from storage) |

## Errors

| Error | Description |
|-------|-------------|
| `NoUsage` | The entity has no usage tracked |
| `NotZero` | Cannot clean usage that isn't zero |

## Usage Examples

### Configuring for Lite Persons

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

### Allowing One-Time Excess

```rust
// Allow registration call to exceed limit (when starting from zero)
pub struct AllowRegistration;
impl ContainsPair<LitePersonEntity, RuntimeCall> for AllowRegistration {
    fn contains(entity: &LitePersonEntity, call: &RuntimeCall) -> bool {
        matches!(call, RuntimeCall::Resources(resources::Call::register_lite_person { .. }))
    }
}
```

### Transaction Extension Setup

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

## Integration with People Lite

This pallet is designed to work with `people-lite` to prevent spam from lite persons:

```rust
// Configure people-lite warning
// Warning: This pallet must be configured with some spam prevention mechanism.
// The spam prevention mechanism must limit how many calls the origin
// `LitePerson` can do.
// The recommended approach is to use pallet-origins-restriction.
```

## Recovery Calculation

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

## Security Considerations

- **Allowance Configuration**: Set appropriate `max` and `recovery_per_block` values
- **One-Time Excess**: Only allow for calls with bounded, reasonable weight/length
- **Entity Granularity**: Choose appropriate entity granularity (per-account vs per-origin-type)
- **Fee Estimation**: Usage is based on estimated fees, not actual execution cost

## License

GPL-3.0
