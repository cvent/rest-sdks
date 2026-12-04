# OrderDetailsPaginatedResponse

The response to a request to list orders, including the paging object.


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `Paging`                                                         | [Paging](../../Models/Components/Paging.md)                      | :heavy_check_mark:                                               | Represents pagination information for a collection of resources. |
| `Data`                                                           | List<[OrderDetail](../../Models/Components/OrderDetail.md)>      | :heavy_check_mark:                                               | Collection of order details.                                     |