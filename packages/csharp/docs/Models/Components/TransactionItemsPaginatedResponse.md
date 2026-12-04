# TransactionItemsPaginatedResponse

The response to a request to list transaction items, including the paging object.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Paging`                                                                            | [Paging](../../Models/Components/Paging.md)                                         | :heavy_check_mark:                                                                  | Represents pagination information for a collection of resources.                    |
| `Data`                                                                              | List<[TransactionItemResponse](../../Models/Components/TransactionItemResponse.md)> | :heavy_check_mark:                                                                  | Collection of transaction items.                                                    |