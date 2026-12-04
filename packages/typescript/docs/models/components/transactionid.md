# TransactionId

The transaction ID and processor transaction ID associated with a transaction item.

## Example Usage

```typescript
import { TransactionId } from "@cvent/sdk/models/components";

let value: TransactionId = {
  id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  processorTransactionId: "ch_3Lrr4TBhiDV0mZz50nZpGx4a",
};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          | Example                                                              |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | *string*                                                             | :heavy_check_mark:                                                   | A string that has to be a format matching the industry standard uuid | 04ca6ae2-0dc3-487b-953e-86d6abbdf7d3                                 |
| `processorTransactionId`                                             | *string*                                                             | :heavy_minus_sign:                                                   | This denotes the online processor transaction ID for transactions.   | ch_3Lrr4TBhiDV0mZz50nZpGx4a                                          |