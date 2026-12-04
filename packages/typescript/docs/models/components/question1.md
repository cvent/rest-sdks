# Question1

A question that an attendee asked in a session.

## Example Usage

```typescript
import { Question1 } from "@cvent/sdk/models/components";

let value: Question1 = {
  id: "2385098a-ab4e-4e06-b3b7-487cad288587",
  text: "Will the slides be available after the session?",
  status: "approved",
  anonymous: true,
  answer: "Yes. We will email the slides to all attendees.",
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           | Example                                               |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `id`                                                  | *string*                                              | :heavy_check_mark:                                    | The ID of the question.                               | 2385098a-ab4e-4e06-b3b7-487cad288587                  |
| `text`                                                | *string*                                              | :heavy_minus_sign:                                    | The text of the question.                             | Will the slides be available after the session?       |
| `status`                                              | *string*                                              | :heavy_minus_sign:                                    | The status of the question.                           | approved                                              |
| `anonymous`                                           | *boolean*                                             | :heavy_minus_sign:                                    | If true, the attendee asked the question anonymously. | true                                                  |
| `answer`                                              | *string*                                              | :heavy_minus_sign:                                    | The text of the answer.                               | Yes. We will email the slides to all attendees.       |