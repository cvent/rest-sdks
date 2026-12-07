# SessionQaActionType

The action that the attendee performed on the question.
 `question.asked`: The attendee asked a question.
 `question.upvoted`: The attendee upvoted a question.
 `question.statusUpdated`: The status of a question changed.
 `question.answered`: A question got an answer, or its answer changed.
 `answer.deleted`: An answer was deleted.

## Example Usage

```java
import com.cvent.models.components.SessionQaActionType;

SessionQaActionType value = SessionQaActionType.QUESTION_ASKED;
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `QUESTION_ASKED`          | question.asked            |
| `QUESTION_UPVOTED`        | question.upvoted          |
| `QUESTION_STATUS_UPDATED` | question.statusUpdated    |
| `QUESTION_ANSWERED`       | question.answered         |
| `ANSWER_DELETED`          | answer.deleted            |