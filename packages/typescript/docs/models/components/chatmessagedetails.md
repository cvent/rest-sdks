# ChatMessageDetails

The details of a chat message, such as its ID and its content.

## Example Usage

```typescript
import { ChatMessageDetails } from "@cvent/sdk/models/components";

let value: ChatMessageDetails = {
  id: "5aa3b5fe-08da-4847-bf9f-bf593daff08b",
  textHtml: "Great presentation today!",
};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         | Example                                             |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `id`                                                | *string*                                            | :heavy_check_mark:                                  | The ID of the chat message in the messaging system. | 5aa3b5fe-08da-4847-bf9f-bf593daff08b                |
| `textHtml`                                          | *string*                                            | :heavy_minus_sign:                                  | The HTML content of the chat message.               | Great presentation today!                           |