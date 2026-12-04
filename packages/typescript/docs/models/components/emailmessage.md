# EmailMessage

An email message in the communication log.

## Example Usage

```typescript
import { EmailMessage } from "@cvent/sdk/models/components";

let value: EmailMessage = {
  link: "https://example.com/emails/welcome-email.eml",
};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    | Example                                        |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `link`                                         | *string*                                       | :heavy_check_mark:                             | The link to download the stored email message. | https://example.com/emails/welcome-email.eml   |