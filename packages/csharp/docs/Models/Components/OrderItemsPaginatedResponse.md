# OrderItemsPaginatedResponse

The response to a request to list order items, including the paging object.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `Paging`                                                                | [Paging](../../Models/Components/Paging.md)                             | :heavy_check_mark:                                                      | Represents pagination information for a collection of resources.        |
| `Data`                                                                  | List<[OrderItemResponse](../../Models/Components/OrderItemResponse.md)> | :heavy_check_mark:                                                      | Collection of order items.                                              |