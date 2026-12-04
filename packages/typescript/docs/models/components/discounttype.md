# DiscountType

The method used to apply the discount. `Amount` is the amount to discount, `Percentage` is the percentage to discount, and `FlatPrice` is the final price after discount.

## Example Usage

```typescript
import { DiscountType } from "@cvent/sdk/models/components";

let value: DiscountType = "Amount";
```

## Values

```typescript
"Amount" | "Percentage" | "FlatPrice"
```