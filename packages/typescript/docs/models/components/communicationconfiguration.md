# CommunicationConfiguration

The communication compliance configuration of an account. It sets the communication types that the communication log records.

## Example Usage

```typescript
import { CommunicationConfiguration } from "@cvent/sdk/models/components";

let value: CommunicationConfiguration = {
  enabledMessageTypes: [],
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `enabledMessageTypes`                                                                              | [components.CommunicationLogMessageType](../../models/components/communicationlogmessagetype.md)[] | :heavy_check_mark:                                                                                 | The message types that the communication log records.                                              |