# OrderItemsPaginatedResponse

The response to a request to list order items, including the paging object.


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `paging`                                                                 | [Paging](../../models/components/Paging.md)                              | :heavy_check_mark:                                                       | Represents pagination information for a collection of resources.         |
| `data`                                                                   | List\<[OrderItemResponse](../../models/components/OrderItemResponse.md)> | :heavy_check_mark:                                                       | Collection of order items.                                               |