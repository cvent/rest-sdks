# TransactionItemCreate

A product and amount to include in a transaction.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `product`                                                                              | [Optional\<ProductOrderItem>](../../models/components/ProductOrderItem.md)             | :heavy_minus_sign:                                                                     | This is used to denote the product details in an order item                            |                                                                                        |
| `amount`                                                                               | *Optional\<Double>*                                                                    | :heavy_minus_sign:                                                                     | Amount of the transaction allocated to the specified product, in the event's currency. | 15.25                                                                                  |