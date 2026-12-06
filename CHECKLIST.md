# Master Checklist (10 weeks, ~8-10 hrs/week)

## Phase 1: IT & Linux Foundations (Weeks 1-3)
### Networking
- [ ] Split a /16 into /24s by hand; verify with python `ipaddress`
- [ ] Explain TCP handshake, DNS lookup, TLS handshake, HTTP request in order
- [ ] Explain stateful vs stateless firewalls (maps to SG vs NACL)
- [ ] Run: ip a, ip route, ss -tulpn, dig, curl -v, nc -zv, tcpdump, openssl s_client
- [ ] Explain "timed out" vs "refused"
### Linux
- [ ] Read octal and symbolic permissions interchangeably; chmod/chown
- [ ] Find SUID and world-writable files with find
- [ ] grep | awk | sort | uniq -c pipeline on auth.log
- [ ] ps, top, free -m, df -h, journalctl, systemctl
- [ ] ed25519 key auth; disable password auth and root login in sshd_config
- [ ] vim survival set
### Security
- [ ] CIA triad with an example each; AuthN vs AuthZ; MFA factors
- [ ] Hash vs encrypt vs sign; symmetric vs asymmetric; at rest vs in transit
- [ ] Name one preventive and one detective control per common threat
### Platforms
- [ ] Cisco: Networking Basics badge
- [ ] Cisco: Introduction to Cybersecurity badge
- [ ] IBM SkillsBuild: Cybersecurity Fundamentals badge
- [ ] LFS101 completed
- [ ] Lab 1 pushed with README + evidence
- [ ] AWS account prep: root MFA, IAM admin user, budget alert, student verification started

## Phase 2: Cloud Concepts & Core AWS (Weeks 4-6)
- [ ] Hypervisor vs container; IaaS/PaaS/SaaS; Shared Responsibility by service
- [ ] IAM: policy evaluation logic, trust vs permission policy, conditions
- [ ] Write and test a least-privilege S3 policy; use simulate-principal-policy
- [ ] VPC: public vs private subnet = route table; SG vs NACL; reserved IPs; S3 gateway endpoint
- [ ] EC2: IMDSv2 required, SSM Session Manager, no port 22
- [ ] S3: Block Public Access, bucket owner enforced, TLS-only policy
- [ ] RDS: private subnets, not publicly accessible, SG-to-SG rule, encryption at creation
- [ ] Lambda: least-privilege execution role; secrets not in env vars
- [ ] Lab 2 pushed with diagram + evidence; everything torn down
- [ ] Builder Center article #1 published

## Phase 3: Security, Monitoring & Governance (Weeks 7-8)
- [ ] KMS: key types, key policy as root of trust, envelope encryption, rotation
- [ ] CloudTrail: multi-region trail, log validation, lookup-events
- [ ] CloudWatch: metric filters, alarms, SNS, Logs Insights
- [ ] Config: recorder + 5-7 managed rules, observe NON_COMPLIANT -> COMPLIANT
- [ ] GuardDuty sample findings; Security Hub score before/after (Paid plan trial window)
- [ ] Incident report written
- [ ] GuardDuty, Security Hub, Config disabled; CMK scheduled for deletion

## Phase 4: IaC (Weeks 9-10)
- [ ] Terraform workflow; state handling; variables/outputs/modules
- [ ] Modules: vpc, ec2, s3, cloudtrail
- [ ] CI: fmt, validate, tflint, checkov passing
- [ ] Cold-start deploy proven; plan shows no changes after apply
- [ ] CloudFormation: rebuild bucket + SG, write comparison
- [ ] README with diagram, threat model, cost, destroy steps
- [ ] Builder Center write-up published
