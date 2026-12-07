# ChatType

The type of the chat. `session`: A session chat. `exhibitor`: An exhibitor chat. `discussion`: A text discussion. `attendee`: A 1:1 attendee message. `group`: A group message.

## Example Usage

```typescript
import { ChatType } from "@cvent/sdk/models/components";

let value: ChatType = "session";
```

## Values

```typescript
"session" | "exhibitor" | "discussion" | "attendee" | "group"
```