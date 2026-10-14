This was another pain I faced with Terraform. I need to keep the secrets in a file called

terraform.tfvars

This file is ignored in Git, but it is hard to first put all the secrets in plain text file because it is a security risk, and second i moved lately to cloud development

I mean remote development in AWS or GCP because building open-source projects on my machine was a pain, and I can't really build the project; it makes my laptop burn

So I need to share these secrets to the cloud, so I now must have them in two places, no sync, and violating principle of DRY i really repeating myself

Doppler solves this by storing the secrets in the cloud per environment (dev, stage, prod) and injecting them at runtime in the current shell process

by running instead of terraform plan

doopler run -- terrform plan

And you have the secrets now; you don't need to put it in you machine