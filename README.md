# AWS-EC2-Teragrunt (circuit-stg)

This repository contains Terraform configuration for a simple staging environment (VPC, subnets, ALB, ECS Fargate service, Redis, and WAF) used by the CIRCUIT staging deployment.

## Contents

- `main.tf` - primary Terraform resources (VPC, subnets, SGs, ECS, ALB, WAF, Redis)
- `variables.tf` - input variables for the configuration
- `outputs.tf` - outputs exported by the configuration
- `.gitignore` - ignores Terraform state, provider cache, etc.
- `.gitattributes` - enforces LF for Terraform files and prevents CRLF warnings

## Requirements

- Terraform 1.4+ (or compatible release) installed on your machine
- AWS credentials configured in your environment (ENV vars, shared credentials file, or AWS SSO)

## Quick start (WSL / Linux)

1. Open a terminal in the repository root (example shown for WSL / Linux):

```bash
cd /home/sus/aws-circuit-stg
```

2. Initialize Terraform providers and backend (if using remote state):

```bash
terraform init
```

3. Validate the configuration:

```bash
terraform validate
```

4. See what will change (optional):

```bash
terraform plan -out=tfplan
```

5. Apply changes (careful — this will create AWS resources):

```bash
terraform apply tfplan
# or
terraform apply
```

## Quick start (Windows PowerShell)

Open PowerShell and run:

```powershell
# Enter the WSL path or use WSL to run terraform
wsl -d Ubuntu-24.04 -- bash -lc "cd /home/sus/aws-circuit-stg && terraform init && terraform validate"
```

Alternatively, run Terraform natively on Windows if you have Terraform for Windows installed and AWS credentials available.

## Important notes

- DO NOT commit Terraform state files (`terraform.tfstate`, `terraform.tfstate.backup`) or the `.terraform` provider cache to the repository. This repo already contains a `.gitignore` that excludes those files and a `.gitattributes` to reduce LF↔CRLF warnings.
- If you see Git warnings like `LF will be replaced by CRLF`, ensure your environment uses LF for repo files, or keep `.gitattributes` in place to enforce line endings for `.tf` files.
- Secrets (AWS keys, etc.) must not be committed. Use environment variables, the AWS shared credentials file, or a secure secrets manager.

## Variables

See `variables.tf` for configurable options. Provide any sensitive values via `terraform.tfvars` (which is ignored by `.gitignore`) or as environment variables.

## Git & CRLF hints

- To reduce CRLF-related warnings on Windows, you can set Git locally for this repo:

```bash
# run in WSL or Git Bash
git config core.autocrlf false
```

- Or rely on the provided `.gitattributes` which enforces LF for `*.tf` files.

## License

Add a LICENSE file if you want to publish this repo with an open-source license.

## Next steps

- Run `terraform init` and `terraform validate` to verify the configuration in your environment.
- If you want, I can: add a minimal `terraform.tfvars.example`, remove state files from the Git index for you, and push changes to GitHub.
