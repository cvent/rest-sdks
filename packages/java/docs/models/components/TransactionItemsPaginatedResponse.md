# TransactionItemsPaginatedResponse

The response to a request to list transaction items, including the paging object.


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `paging`                                                                             | [Paging](../../models/components/Paging.md)                                          | :heavy_check_mark:                                                                   | Represents pagination information for a collection of resources.                     |
| `data`                                                                               | List\<[TransactionItemResponse](../../models/components/TransactionItemResponse.md)> | :heavy_check_mark:                                                                   | Collection of transaction items.                                                     |