# Attachment2

A file attached to a communication log message.

## Example Usage

```typescript
import { Attachment2 } from "@cvent/sdk/models/components";

let value: Attachment2 = {
  link: "https://example.com/attachments/agenda.pdf",
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `link`                                     | *string*                                   | :heavy_check_mark:                         | The link to download the attachment.       | https://example.com/attachments/agenda.pdf |