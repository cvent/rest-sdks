# ChatActionType

The action that the attendee performed in the chat.

## Example Usage

```csharp
using Cvent.SDK.Models.Components;

var value = ChatActionType.MessageCreated;
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `MessageCreated`  | message.created   |
| `MessageUpdated`  | message.updated   |
| `MessageDeleted`  | message.deleted   |
| `ReactionCreated` | reaction.created  |
| `ReactionDeleted` | reaction.deleted  |