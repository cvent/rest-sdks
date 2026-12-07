# CommunicationLogMessage

A message in the communication log, such as an email, a chat message, or a session question.

## Example Usage

```typescript
import { CommunicationLogMessage } from "@cvent/sdk/models/components";

let value: CommunicationLogMessage = {
  id: "ed36e3de-7b34-4c38-91f6-ecb9c24a3dcd",
  type: "email",
  created: new Date("2019-07-15T09:00:39Z"),
  tags: {
    "eventId": "11111111-0dc3-487b-953e-86d6abbdf7d3",
  },
  message: {
    link: "https://example.com/emails/welcome-email.eml",
  },
  attachments: [
    {
      link: "https://example.com/attachments/agenda.pdf",
    },
  ],
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                   | *string*                                                                                               | :heavy_check_mark:                                                                                     | The ID of the communication log message.                                                               | ed36e3de-7b34-4c38-91f6-ecb9c24a3dcd                                                                   |
| `type`                                                                                                 | [components.CommunicationLogMessageType](../../models/components/communicationlogmessagetype.md)       | :heavy_check_mark:                                                                                     | The type of communication log message.                                                                 |                                                                                                        |
| `created`                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)          | :heavy_check_mark:                                                                                     | The date and time when the communication log message was created, in ISO 8601 format with a time zone. | 2019-07-15T09:00:39Z                                                                                   |
| `tags`                                                                                                 | Record<string, *string*>                                                                               | :heavy_minus_sign:                                                                                     | The key-value pairs that label the message for searches and filters, such as the event ID.             | {<br/>"eventId": "11111111-0dc3-487b-953e-86d6abbdf7d3"<br/>}                                          |
| `message`                                                                                              | *components.Message*                                                                                   | :heavy_check_mark:                                                                                     | The message content or a link to download the message. The structure depends on the message type.      |                                                                                                        |
| `attachments`                                                                                          | [components.Attachment2](../../models/components/attachment2.md)[]                                     | :heavy_minus_sign:                                                                                     | The attachments of the message.                                                                        |                                                                                                        |