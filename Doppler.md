# Managing Secrets with Doppler

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Code:** `quiznova-infra/` and `quiznova-api/terraform/`
- **Related Notes:** [Infrastructure as Code (IaC) Journey](IaC.md)

---

## The Problem with Local `terraform.tfvars`

This was another pain I faced with Terraform: at the beginning, I had to keep
all my secrets in a local file called `terraform.tfvars`.

Even though this file is ignored in Git, it caused two problems:

1. Putting all the secrets in a plain-text file on disk is a security risk.
2. I moved lately to **cloud / remote development** (in AWS or GCP) because
   building open-source projects locally on my machine was a pain—I couldn't
   really build heavy projects without making my laptop burn.

Because I was working across different machines and remote environments, I
needed to copy those secrets everywhere. Having them in multiple places with no
sync violated the **DRY** (Don't Repeat Yourself) principle—I was constantly
repeating myself.

---

## How Doppler Solved It

**Doppler** solves this by storing the secrets in the cloud per environment
(`dev`, `stg`, `prd`) and injecting them at runtime into the current shell
process or CI/CD pipeline.

```mermaid
flowchart LR
    Doppler["Doppler Cloud\n(dev / stg / prd configs)"] -->|doppler run| Shell["Local / Remote Shell"]
    Doppler -->|OIDC Action| GHA["GitHub Actions Runner"]
    Shell --> TF["terraform plan / apply"]
    GHA --> TF
```

Instead of running `terraform plan` with a local `.tfvars` file, I simply run:

```bash
doppler run -- terraform plan
```

And you have the secrets injected right when you need them—you don't need to
store plain-text secret files on your machine anymore.

---

[Back to Wiki Home](Home.md)
