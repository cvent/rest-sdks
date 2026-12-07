# ExistingAttendeeLinkInput

An existing attendee link with an ID.

## Example Usage

```typescript
import { ExistingAttendeeLinkInput } from "@cvent/sdk/models/components";

let value: ExistingAttendeeLinkInput = {
  webcast: {
    id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  },
  event: {
    id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  },
  session: {
    id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  },
  attendee: {
    id: "04ca6ae2-0dc3-487b-953e-86d6abbdf7d3",
  },
  sourceId: "kBBBAAcccdddd8U==",
  join: {
    href: "https://example.com/webcast/123",
    code: "1456ZS78",
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `webcast`                                                                        | [components.Uuid](../../models/components/uuid.md)                               | :heavy_check_mark:                                                               | The reference to the related entity. Contains only the ID of the related entity. |                                                                                  |
| `event`                                                                          | [components.Uuid](../../models/components/uuid.md)                               | :heavy_minus_sign:                                                               | The reference to the related entity. Contains only the ID of the related entity. |                                                                                  |
| `session`                                                                        | [components.Uuid](../../models/components/uuid.md)                               | :heavy_minus_sign:                                                               | The reference to the related entity. Contains only the ID of the related entity. |                                                                                  |
| `attendee`                                                                       | [components.Uuid](../../models/components/uuid.md)                               | :heavy_check_mark:                                                               | The reference to the related entity. Contains only the ID of the related entity. |                                                                                  |
| `sourceId`                                                                       | *string*                                                                         | :heavy_minus_sign:                                                               | Source ID of the webcast provider.                                               | kBBBAAcccdddd8U==                                                                |
| `join`                                                                           | [components.WebcastLink](../../models/components/webcastlink.md)                 | :heavy_minus_sign:                                                               | Link details for a webcast.                                                      |                                                                                  |