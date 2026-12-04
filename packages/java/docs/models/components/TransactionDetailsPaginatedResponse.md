# TransactionDetailsPaginatedResponse

The response to a request to list transactions, including the paging object.


## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `paging`                                                                                 | [Paging](../../models/components/Paging.md)                                              | :heavy_check_mark:                                                                       | Represents pagination information for a collection of resources.                         |
| `data`                                                                                   | List\<[TransactionDetailResponse](../../models/components/TransactionDetailResponse.md)> | :heavy_check_mark:                                                                       | Collection of transaction details.                                                       |