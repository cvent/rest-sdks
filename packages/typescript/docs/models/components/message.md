# Message

The message content or a link to download the message. The structure depends on the message type.


## Supported Types

### `components.EmailMessage`

```typescript
const value: components.EmailMessage = {
  link: "https://example.com/emails/welcome-email.eml",
};
```

### `components.ChatMessage`

```typescript
const value: components.ChatMessage = {
  actionType: "message.created",
  chatType: "session",
  attendee: {
    id: "d19fc2b6-caa9-447b-92d9-153dd5e95c03",
  },
  message: {
    id: "5aa3b5fe-08da-4847-bf9f-bf593daff08b",
    textHtml: "Great presentation today!",
  },
  parentMessage: {
    id: "5aa3b5fe-08da-4847-bf9f-bf593daff08b",
    textHtml: "Great presentation today!",
  },
  reaction: {
    type: "lol",
  },
  channel: {
    id: "!members-l_YMstmzbS4lmlS0rQ3XexWJSdQwyEfsCHP1zrSd4uM",
  },
};
```

### `components.SessionQaMessage`

```typescript
const value: components.SessionQaMessage = {
  actionType: "question.asked",
  attendee: {
    id: "d19fc2b6-caa9-447b-92d9-153dd5e95c03",
  },
  question: {
    id: "2385098a-ab4e-4e06-b3b7-487cad288587",
    text: "Will the slides be available after the session?",
    status: "approved",
    anonymous: true,
    answer: "Yes. We will email the slides to all attendees.",
  },
};
```

