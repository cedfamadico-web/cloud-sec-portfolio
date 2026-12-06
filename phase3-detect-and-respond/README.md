# Lab 3: Detect and Respond to My Own Misconfiguration

## Detection stack
- KMS CMK (rotation on)
- Multi-region trail, log validation, SSE-KMS bucket, CloudWatch Logs
- Alarms: root login, SG ingress change, StopLogging/DeleteTrail, console login without MFA
- Config rules enabled:

## Deliberate mistakes (dummy data only)
| Mistake | Detected by | Time to detect |
|---|---|---|
| SG 22 open to 0.0.0.0/0 | | |
| Public bucket policy | | |
| IAM user without MFA | | |

## Evidence
- CloudTrail lookup-events output
- Logs Insights query + result
- Alarm email screenshot
- Config NON_COMPLIANT -> COMPLIANT screenshots

## Posture tools (Paid plan trial window)
- GuardDuty sample findings reviewed:
- Security Hub score before: ___  after: ___
- Findings remediated (3):

## Incident report
**Timeline** (from CloudTrail):
**Root cause:**
**Detection gap:**
**Fix:**
**What would have caught it faster:**

## Cleanup
- [ ] GuardDuty, Security Hub disabled
- [ ] Config recorder stopped
- [ ] CMK scheduled for deletion
