# SessionQaActionType

The action that the attendee performed on the question.
 `question.asked`: The attendee asked a question.
 `question.upvoted`: The attendee upvoted a question.
 `question.statusUpdated`: The status of a question changed.
 `question.answered`: A question got an answer, or its answer changed.
 `answer.deleted`: An answer was deleted.

## Example Usage

```typescript
import { SessionQaActionType } from "@cvent/sdk/models/components";

let value: SessionQaActionType = "question.asked";
```

## Values

```typescript
"question.asked" | "question.upvoted" | "question.statusUpdated" | "question.answered" | "answer.deleted"
```