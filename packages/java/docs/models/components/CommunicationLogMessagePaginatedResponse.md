# CommunicationLogMessagePaginatedResponse

A paginated list of communication log messages.


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `paging`                                                                             | [Paging](../../models/components/Paging.md)                                          | :heavy_check_mark:                                                                   | Represents pagination information for a collection of resources.                     |
| `data`                                                                               | List\<[CommunicationLogMessage](../../models/components/CommunicationLogMessage.md)> | :heavy_check_mark:                                                                   | The communication log messages on the current page.                                  |