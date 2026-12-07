# GeneralLedgerAllocationType

The method used to allocate an order item amount to a general ledger code. `FixedAmount` is a fixed amount, `Percentage` is a percentage of the order item amount, and `Remainder` is what is left after the fixed amounts.

## Example Usage

```typescript
import { GeneralLedgerAllocationType } from "@cvent/sdk/models/components";

let value: GeneralLedgerAllocationType = "FixedAmount";
```

## Values

```typescript
"FixedAmount" | "Percentage" | "Remainder"
```