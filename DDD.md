# Learning Domain-Driven Design (DDD)

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Code:** `src/QuizNova.Domain/`
- **Related Notes:**
  [Stop Treating Objects as Dump Lines](Stop-treat-the-object-as-dump-lines.md)

---

## Core Domain vs. Supporting Domain

When I was reading _Learning Domain-Driven Design_ by Vlad Khononov, I noticed I
invest a lot of time to make some CRUD and some dashboards in quite a long time;
it is a supporting domain, not the core domain.

Like the creation of the Student, Admin, Instructor, and Courses—I mean the data
entry forms and basic information.

I was learning components in Angular and how to make reusable components and
integrate some sort of UI library; it was my first time, so I promise I will
never invest time in this again because it is very bad to invest time in
something that doesn't add any value. Of course, the system doesn't have meaning
without them, but I can do them quickly in the remaining time or in the future.

The point here: **invest your time in something that would add value for you and
your business.**

```mermaid
flowchart TB
    subgraph Core["Core Domain (Where the Real Value Is)"]
        Quizzes["Quizzes & Polymorphic Questions"]
        Attempts["Quiz Attempts & Grading Logic"]
    end

    subgraph Supporting["Supporting Domain (Necessary CRUD)"]
        Users["Student / Instructor / Admin Forms"]
        Courses["Course & Enrollment Management"]
        Chat["Course Chat Rooms"]
    end

    Courses --> Quizzes
    Quizzes --> Attempts
    Users -.-> Attempts
```

---

## Thinking About Quiz Attempts as Events

For example, in the same book I'm learning something new called event sourcing.
I don't really remember the details right now; I will review this point, but it
gives you auditability and can restore the object in any state you want when you
replay the events that happened to the object to reach the current status.

It is very suitable for the core domain here because the quiz attempt is really
some sort of events:

1. Student starts quiz
2. Solve first question
3. Flag the second
4. Skip the third
5. Solve the fourth
6. Change the answer for the fourth
7. Delete the answer of the first one

```mermaid
stateDiagram-v2
    [*] --> Started: Student starts quiz
    Started --> Answering: Solve 1st question
    Answering --> Flagged: Flag 2nd question
    Flagged --> Skipped: Skip 3rd question
    Skipped --> Answering: Solve 4th question
    Answering --> Updated: Change answer for 4th / Delete 1st
    Updated --> Completed: Submit attempt
    Completed --> [*]
```

So, if it is a real business, I would have an idea for adding something in the
UI that acts like a **VAR**—the instructor can press some button to see what the
student made to reach the current result.

Or making some sort of ML work, which is much more complex, on the patterns that
the students made in the quiz while they were solving. It is complex because
this is the core domain; this is the added value, but I didn't do that because I
have a lot of things to do, and this is not a real business, so I don't think it
adds value right now.

---

[Back to Wiki Home](Home.md)
