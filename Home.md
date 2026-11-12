# QuizNova Wiki & Engineering Notes

Welcome to the **QuizNova** wiki! I am
[Moamen Elbarky](https://github.com/moamenelbarky), and this wiki is where I
share my learning journey, architecture notes, and the real problems I faced
while building this project.

> [!NOTE] **Live Demo Notice:** The live demo is hosted at
> [quiznova.dev](https://quiznova.dev) (fallback:
> [GitHub Pages](https://moamenelbarqy.github.io/quiz-nova/)) for demonstration
> purposes. Because the backend uses scale-to-zero containers and free-tier
> cloud credits, the first request may take 10–15 seconds to wake up, or the
> demo may pause if monthly credits run out.

---

## Table of Contents

### 1. Domain-Driven Design (DDD)

- **[Learning Domain-Driven Design (Core vs. Supporting Domains)](DDD.md)**  
  Why I stopped spending all my time on basic CRUD forms and started thinking
  about core domain value and event streams.
- **[Stop Treating Objects as Dump Lines](Stop-treat-the-object-as-dump-lines.md)**  
  How
  I moved away from anemic classes that only hold properties toward objects that
  actually interact with each other (`Question.Solve`, `Course.Enroll`).

### 2. Databases & Consistency

- **[From Relational Modeling to Document Modeling](From-Relational-Modeling-to-Document-Modeling.md)**  
  Why
  5 SQL joins for a single quiz request made me migrate the application data to
  MongoDB (cutting quiz creation from 35ms to 8ms), while keeping PostgreSQL for
  the outbox pattern.
- **[Eventual Consistency & Denormalization](Eventual-Consistency.md)**  
  The trade-off between keeping data normalized vs. embedding fields like the
  instructor name inside quiz documents and updating them asynchronously.

### 3. Cloud Infrastructure & Secrets

- **[Infrastructure as Code (IaC) Journey](IaC.md)**  
  The pain of clicking around the Azure Portal for the first time and why
  writing Terraform changed everything.
- **[Managing Secrets with Doppler](Doppler.md)**  
  Why keeping secrets in local `terraform.tfvars` files broke down when I moved
  to remote cloud development, and how Doppler solved it.

---

## System Overview

```mermaid
flowchart TD
    Web["quiznova-web (Angular 21)"] -->|HTTPS / SignalR| API["quiznova-api (.NET 10)"]
    API -->|All Domain Data| Mongo[("MongoDB")]
    API -->|Outbox & Identity| PG[("PostgreSQL")]
    Infra["quiznova-infra (Terraform & Doppler)"] -.->|Manages Cloud & Repos| API
    Infra -.->|Manages Cloud & Repos| Web
```

---

## Organization Repositories

- **[`quiznova-api`](https://github.com/quiz-nova/quiznova-api)**: Backend .NET
  10 API.
- **[`quiznova-web`](https://github.com/quiz-nova/quiznova-web)**: Frontend
  Angular 21 web app.
- **[`quiznova-infra`](https://github.com/quiz-nova/quiznova-infra)**: Terraform
  infrastructure for GitHub and Azure.
- **Developer**: [github.com/moamenelbarky](https://github.com/moamenelbarky)
