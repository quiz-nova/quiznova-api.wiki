# From Relational Modeling to Document Modeling

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Code:** `src/QuizNova.Infrastructure/Persistence/Mongo/`
- **Related Notes:** [Eventual Consistency](Eventual-Consistency.md)

---

## Starting with Relational Tables

When I started this project, like any beginner, I had no choice but to use SQL
and relations because most beginner academic courses teach us relational
databases and don't give us a choice other than this.

And I reached this schema; it looks pretty good, structured, and well-designed,
and it was impressive from far away when you see the tables connected with
arrows. Note: I still keep PostgreSQL in the project today for the outbox
pattern, while all the main domain data now lives in MongoDB.

![Relational Model](https://raw.githubusercontent.com/quiz-nova/quiznova-api/main/docs/images/relational-schema.png)

---

## The Pain of 5 Joins for One Request

But when I saw this code during a feature I was working on, I realized I was
doing almost 5 joins just to satisfy one `GET` request. You can find this code
in the old git commits; now it has changed to a document model:

```csharp
var quiz = await dbContext.Quizzes
    .AsNoTracking()
    .Include(q => q.Questions)
    .Include(q => q.Questions.OfType<Mcq>())
    .ThenInclude(q => q.Choices)
    .FirstOrDefaultAsync(q => q.Id == request.QuizId, ct);
```

I had to join 4 or 5 tables to satisfy one request, and this could explode more
and more if I added more question types, like a column-match question, where I
would need to join the left column with the right and maybe have a table for the
right answers. It became a very complex schema, and very expensive in terms of
performance.

```mermaid
flowchart LR
    subgraph SQL["Old Relational Model (Multiple Joins)"]
        T1["Quizzes Table"] --> T2["Questions Table"]
        T2 --> T3["McqQuestions Table"]
        T3 --> T4["Choices Table"]
    end

    subgraph Doc["New MongoDB Document Model (Single Read)"]
        D1["Quiz Document\n- Embedded Questions[]\n  - Embedded Choices[]"]
    end

    SQL -->|Migrated to| Doc
```

---

## Moving to MongoDB Document Modeling

While reading a chapter in _Designing Data-Intensive Applications_, I found the
comparison of data models and SQL vs. NoSQL. I remembered this pain, and I
decided to move the domain data to a NoSQL Document Database (MongoDB).

It was really hard to make sure everything was working correctly, but thanks to
the tests I made before in the codebase, I had a clear mental model of the
intended behavior, and working with AI agents to refactor this was a great
experience. I learned an important lesson here:

- You need to analyze your system requirements well, and make sure the storage
  choices are suitable for them, before you start implementing.

See, now it is one query, and the quiz with all its related questions and
choices lives together in one document:

```csharp
var quiz = await mongoContext.Quizzes
    .Find(q => q.Id == request.QuizId)
    .FirstOrDefaultAsync(ct);
```

> **Performance Insight:** Migrated persistence from relational modeling to
> document modeling in MongoDB, cutting quiz creation from **35ms to 8ms
> (4.4x)**.

Two things to note about these numbers: these tests were run locally on my
machine using a testing script to compare the new model and the old model. I
wanted to benchmark it in the cloud in production as well, but the free tiers of
managed services like Neon Postgres and MongoDB Atlas do not have identical
compute and storage specs, and I was still gaining experience setting up
automated cloud benchmark pipelines.

![Document Model](https://raw.githubusercontent.com/quiz-nova/quiznova-api/main/docs/images/quiznova-document-schema.png)

---

[Back to Wiki Home](Home.md)
