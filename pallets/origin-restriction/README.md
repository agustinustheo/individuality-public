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

### Usage Flow

```
┌────────────────────────────────────────────────────────────────────┐
│                       USAGE RESTRICTION FLOW                        │
└────────────────────────────────────────────────────────────────────┘

1. Transaction arrives with restricted origin
   └─> Entity extracted from origin

2. Check current usage (with recovery applied)
   └─> usage = stored_usage - (blocks_elapsed × recovery_rate)

3. Calculate new usage
   └─> new_usage = usage + transaction_fee

4. Validate against allowance
   ├─> If new_usage ≤ max_allowance → VALID
   ├─> If usage = 0 AND call in OneTimeExcess → VALID
   └─> Otherwise → INVALID (Payment error)

5. After dispatch
   └─> If Pays::No → Restore consumed usage
```

### Recovery Mechanism

```
Usage
  │
  │ ████                          max_allowance
  │ ████████                      ─────────────
  │ ████████████
  │ ████████████████
  │ ████████████████████
  │ ████████████████████████
  │ ██████████████████████████████
  └──────────────────────────────────► Blocks
    ^                            ^
    Transaction                  Usage fully
    submitted                    recovered
```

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
