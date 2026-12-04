# TransactionDetailsPaginatedResponse

The response to a request to list transactions, including the paging object.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `Paging`                                                                                | [Paging](../../Models/Components/Paging.md)                                             | :heavy_check_mark:                                                                      | Represents pagination information for a collection of resources.                        |
| `Data`                                                                                  | List<[TransactionDetailResponse](../../Models/Components/TransactionDetailResponse.md)> | :heavy_check_mark:                                                                      | Collection of transaction details.                                                      |