# CommunicationLogMessagePaginatedResponse

A paginated list of communication log messages.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Paging`                                                                            | [Paging](../../Models/Components/Paging.md)                                         | :heavy_check_mark:                                                                  | Represents pagination information for a collection of resources.                    |
| `Data`                                                                              | List<[CommunicationLogMessage](../../Models/Components/CommunicationLogMessage.md)> | :heavy_check_mark:                                                                  | The communication log messages on the current page.                                 |