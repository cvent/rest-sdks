# TransactionItemCreateInput

A product and amount to include in a transaction.

## Example Usage

```typescript
import { TransactionItemCreateInput } from "@cvent/sdk/models/components";

let value: TransactionItemCreateInput = {
  product: {
    id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  },
  amount: 15.25,
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `product`                                                                              | [components.ProductOrderItemInput](../../models/components/productorderiteminput.md)   | :heavy_minus_sign:                                                                     | This is used to denote the product details in an order item                            |                                                                                        |
| `amount`                                                                               | *number*                                                                               | :heavy_minus_sign:                                                                     | Amount of the transaction allocated to the specified product, in the event's currency. | 15.25                                                                                  |