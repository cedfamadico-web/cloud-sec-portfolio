# Lab 2: Two-Tier VPC with No Open SSH

## Architecture
Diagram here.

| Resource | CIDR / setting |
|---|---|
| VPC | 10.20.0.0/16 |
| Public subnets | 10.20.1.0/24 (AZ-a), 10.20.2.0/24 (AZ-b) |
| Private subnets | 10.20.11.0/24, 10.20.12.0/24 |
| Routes | public: 0.0.0.0/0 -> IGW; private: local only |

## Security controls
| Control | Setting | Why |
|---|---|---|
| sg-web | 80/443 from anywhere, no 22 | |
| sg-db | DB port from sg-web only | |
| EC2 | IMDSv2 required, SSM role | |
| RDS | private, not public, encrypted | |
| S3 | Block Public Access, TLS-only policy | |
| IAM | prefix-scoped read policy | |

## Validation evidence
- [ ] From instance via SSM: `nc -zv <rds-endpoint> <port>` succeeds
- [ ] From laptop: same connection times out
- [ ] AccessDenied reading a different bucket
- [ ] TLS-only policy blocks plain HTTP requests
- [ ] `simulate-principal-policy` output

## NAT Gateway note
Completed in a sandbox lab, not left running in my account.

## Teardown log
Order and confirmation that nothing is left (EIPs, EBS, RDS, buckets).

## What could go wrong (threat model)
