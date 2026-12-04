# ChatReaction

A reaction to a chat message.

## Example Usage

```typescript
import { ChatReaction } from "@cvent/sdk/models/components";

let value: ChatReaction = {
  type: "lol",
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            | Example                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                 | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | The type of the reaction. The message has a reaction when the action type is `reaction.created` or `reaction.deleted`. | lol                                                                                                                    |