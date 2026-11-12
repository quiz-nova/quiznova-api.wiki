# Eventual Consistency & Denormalization

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Notes:**
  [From Relational Modeling to Document Modeling](From-Relational-Modeling-to-Document-Modeling.md)

---

## Normalization vs. Denormalization in Documents

After I migrated (see
[From Relational Modeling to Document Modeling](From-Relational-Modeling-to-Document-Modeling.md)),
I solved a big issue with the joins. I had more questions with normalization
because the document, by definition, is in one place—for example, keeping the
instructor name in the document to prevent making one more join in MongoDB, or
keeping the data normalized.

So I chose to denormalize to get better performance because it is a learning
project and doesn't matter a lot here, whereas in a real business we need to
know what the intended behavior is based on the business requirements.

We could also make it denormalized, and when the instructor changes his name, we
send a message and eventually edit all his names that ended up in the quizzes,
so we set a nice middle ground.

```mermaid
sequenceDiagram
    actor Instructor
    participant UserDoc as Instructor Document
    participant Event as Domain Event / Message
    participant QuizDoc as Quiz Documents

    Instructor->>UserDoc: Update Instructor Name
    UserDoc->>Event: Publish Name Changed Message
    Event-->>QuizDoc: Eventually update embedded Instructor Name in Quizzes
```

---

[Back to Wiki Home](Home.md)
