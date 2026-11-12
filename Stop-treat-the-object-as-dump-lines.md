# Stop Treating Objects as Dump Lines

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Code:** `src/QuizNova.Domain/`
- **Related Notes:** [Learning Domain-Driven Design](DDD.md)

---

## The Procedural CRUD Trap

My brain had created a pipeline of these steps whenever I built a feature:

1. Endpoints
2. `XXXXXRequest`
3. `XXXXXRequestMapper` (this mapper is used to map the request to a command or
   query)
4. `XXXXXCommand`
5. `XXXXXCommandValidator`
6. `XXXXXCommandHandler`
7. `XXXXXDTO`: this is the response that will be returned to the controller

If it is like a Create Request, you will make a static factory method, and in it
you will validate the input again. And finally, you will return the response or
`Result<Created>`.

I forgot the system and the meaning of the objects. **I treated them as dump
lines.**

---

## Why Objects Should Interact

But imagine: I have `QuizAttempt`. I created this with the same process I
mentioned before, so I really take the input, validate it, create the object via
a static factory method, and return a DTO; no interaction between the objects,
no methods inside the class other than creating, and this is bad—the objects now
have no behavior.

I don't list every theoretical reason why it is bad, but this is bad because in
real life this object isn't created from thin air. It is created from
**interaction between two objects** in the system.

You have a `Student` and you have a `Quiz` (some instructor creates it), so
someone gives you the paper (`Quiz`) and you start interacting with the quiz—not
just creating the result or the attempt from the air.

```mermaid
sequenceDiagram
    actor Student
    participant Course
    participant Quiz
    participant Question

    Student->>Course: course.Enroll(student)
    Course-->>Student: Result<Enrollment>

    Student->>Quiz: quiz.StartAttempt(studentId)
    Quiz-->>Student: Result<QuizAttempt>

    Student->>Question: question.Solve(answer, studentId, attemptId)
    Question-->>Student: Result<QuestionAnswer>
```

So, instead of creating it without interaction, make the two objects interact in
a method called:

```csharp
question.Solve(studentAnswer, studentId, attemptId);
```

The result from this is a solved `QuestionAnswer`; the point is the object is
created via interaction, not from thin air.

- Instead of calling the command `CreateQuestionAnswer`, call it
  `SolveQuestionCommand`; it is much better.
- Instead of `Enrollment.Create(student, course)`, do this:

```csharp
course.Enroll(student);
```

And the result is the enrollment.

---

[Back to Wiki Home](Home.md)
