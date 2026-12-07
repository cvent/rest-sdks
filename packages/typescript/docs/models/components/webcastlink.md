# WebcastLink

Link details for a webcast.

## Example Usage

```typescript
import { WebcastLink } from "@cvent/sdk/models/components";

let value: WebcastLink = {
  href: "https://example.com/webcast/123",
  code: "1456ZS78",
};
```

## Fields

| Field                           | Type                            | Required                        | Description                     | Example                         |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `href`                          | *string*                        | :heavy_minus_sign:              | A url to the webcast.           | https://example.com/webcast/123 |
| `code`                          | *string*                        | :heavy_minus_sign:              | Access code of webcast link.    | 1456ZS78                        |