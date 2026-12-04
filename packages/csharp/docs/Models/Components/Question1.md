# Question1

A question that an attendee asked in a session.


## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           | Example                                               |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `Id`                                                  | *string*                                              | :heavy_check_mark:                                    | The ID of the question.                               | 2385098a-ab4e-4e06-b3b7-487cad288587                  |
| `Text`                                                | *string*                                              | :heavy_minus_sign:                                    | The text of the question.                             | Will the slides be available after the session?       |
| `Status`                                              | *string*                                              | :heavy_minus_sign:                                    | The status of the question.                           | approved                                              |
| `Anonymous`                                           | *bool*                                                | :heavy_minus_sign:                                    | If true, the attendee asked the question anonymously. | true                                                  |
| `Answer`                                              | *string*                                              | :heavy_minus_sign:                                    | The text of the answer.                               | Yes. We will email the slides to all attendees.       |