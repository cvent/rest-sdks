# SessionQaActionType

The action that the attendee performed on the question.
 `question.asked`: The attendee asked a question.
 `question.upvoted`: The attendee upvoted a question.
 `question.statusUpdated`: The status of a question changed.
 `question.answered`: A question got an answer, or its answer changed.
 `answer.deleted`: An answer was deleted.

## Example Usage

```csharp
using Cvent.SDK.Models.Components;

var value = SessionQaActionType.QuestionAsked;
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `QuestionAsked`         | question.asked          |
| `QuestionUpvoted`       | question.upvoted        |
| `QuestionStatusUpdated` | question.statusUpdated  |
| `QuestionAnswered`      | question.answered       |
| `AnswerDeleted`         | answer.deleted          |