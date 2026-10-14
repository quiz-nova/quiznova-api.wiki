When I started this project, like any beginner, I had no choice but to use SQL And Relations because most beginner courses acadmic courses teach us relational databases and don't give us a choice other than this.

And I reached this schema; it looks pretty good, structured, and well-designed, and it was impressive far away when you see the tables connected with arrows.

<img src="https://github.com/quiz-nova/quiznova-api/blob/main/docs/images/relational-schema.png" alt="Relational Model" width="600">

---

But when I see this code during a feature I was working on
Almost, I do 5 joins to fetch one GET REQUEST
You can find this code in the old git commits; now it has changed to a document model.

```csharp
var quiz = await dbContext.Quizzes
            .AsNoTracking()
            .Include(q => q.Questions)
            .Include(q => q.Questions.OfType<Mcq>())
            .ThenInclude(q => q.Choices)
            .FirstOrDefaultAsync(q => q.Id == request.QuizId, ct);
```

and this insigt from my cv:

> Migrated persistence from relational modeling to document modeling in MongoDB, cutting quiz creation from 35ms to 8ms (4.4x)

for i have to join the 4 tables to satisfy one request, and this can be exploded more and more if added more types, like colums match question, so I would need to join the left column with the right and maybe have a column for the right answers, so it is a very complex schema, and it's very expensive in terms of performance

while i reading chapter in design data intensive applicaitons i find the comparison of the data models and SQL vs. NoSQL, and then I remembered this pain, and I decided to move to NoSQL databases, especially the Document Databases

It was really hard to make sure everything was working correctly, but thanks to the tests I made before in the codebase, i would have mental model of what the intended behaviour and working with AI agents to refactor this was a great experience, so I learned two things here:

- You need to analyze your system requirements well, and the choices are suitable for it, before you start implementing

See, now it is one line and not only one line: the quiz and all related data to the quiz in one document

```csharp
var quiz = await mongoContext.Quizzes
           .Find(q => q.Id == request.QuizId)
           .FirstOrDefaultAsync(ct);
```

And here are the numbers; these were done using a testing script to test the performance between the new model and the old modeling two things to note: these tests run locally on my machine, and I want to test it in the cloud in production, but two things the free tier of the managed services like Neon Postgres and MongoDB Atlas was not the same, wo i will break the factor of the make the compute and storage fixed and i was loacking good experience in running alot of things and we pipelines to auto doeploy

and this insight from my cv:

> Migrated persistence from relational modeling to document modeling in MongoDB, cutting quiz creation from 35ms to 8ms (4.4x)

<img src="https://github.com/quiz-nova/quiznova-api/blob/main/docs/images/quiznova-document-schema.png" alt="Document Model" width="600">