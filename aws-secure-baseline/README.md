# aws-secure-baseline

Terraform baseline: custom VPC, locked-down SG, EC2 (IMDSv2, SSM, encrypted EBS), hardened S3 bucket, and multi-region CloudTrail.

## Architecture
Diagram in `docs/`.

## Deploy
```bash
terraform init
terraform fmt -check && terraform validate
terraform plan -out tfplan
terraform apply tfplan
```

## Destroy
```bash
terraform destroy
```

## Control mapping
| Resource | Control | Maps to lab |
|---|---|---|
| S3 | Block Public Access, SSE-KMS, TLS-only | Lab 2 / 3 |
| SG | no 22, minimal ingress | Lab 2 |
| EC2 | IMDSv2, SSM, encrypted EBS | Lab 2 |
| CloudTrail | multi-region, log validation | Lab 3 |

## Scan results
checkov / tflint output, and any accepted-risk exceptions with reasons.

## Cost
Approximate cost and teardown notes.

## Threat model and what I'd harden next
