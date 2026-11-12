# Infrastructure as Code (IaC) Journey

- **Author:** [Moamen Elbarky](https://github.com/moamenelbarky)
- **Related Code:** `quiznova-infra/terraform/` and `quiznova-api/terraform/`
- **Related Notes:** [Managing Secrets with Doppler](Doppler.md)

---

## First Time in the Cloud: Fighting the Azure Portal UI

At first, I didn't really know the concept of Infrastructure as Code (IaC), but
I clearly remember the pain I faced when I tried to deploy my container on Azure
Container Apps (ACA) for the first time. It was my first time landing in the
cloud, and I didn't know all the pieces I needed to get my app running.

I created some resources in the Azure Portal, and when I tried to launch them
and reached the last step, the page told me I needed another resource first—like
a network subnet or a resource group—and the Azure Portal didn't give me the
ability to create that missing resource in place.

I kept going back to create the missing resource, seeing another error message
saying _"Hey, you should create this also,"_ going back again, and repeating the
cycle. It was a rough and frustrating experience. I couldn't imagine doing this
manually for the rest of my life—until I finally got the app deployed and
running, after I had truly touched the pain.

---

## Discovering Terraform

After someone told me that you can write code to provision everything without
fighting the portal UI, I watched a crash course and wrote Terraform code to
make it happen—and the result was amazing.

```mermaid
flowchart LR
    Code["Terraform Code (.tf)"] -->|terraform apply| RG["Azure Resource Group"]
    RG --> ACA["Azure Container Apps\n(dev / stg / prd)"]
    RG --> KV["Azure Key Vault"]
    RG --> State["Azure Storage (tfstate)"]
```

Writing Terraform gave me huge benefits:

- **Version control**: Everything is tracked in Git.
- **Visibility**: I can see what I actually have in the cloud by reading the
  code instead of clicking through a million pages in the portal.
- **Repeatable environments**: The same module (`api_environment`) now spins up
  `dev`, `stg`, and `prd` cleanly.

---

[Back to Wiki Home](Home.md)
