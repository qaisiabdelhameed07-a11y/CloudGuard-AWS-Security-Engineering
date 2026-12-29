
# CloudGuard – Security Validation Report

## Objective

The purpose of this assessment was to verify that the security controls implemented in my AWS infrastructure worked as intended.

## Test Results

| Security Control | Observed Result | Status |
|---|---|---|
| Public SSH access | Successfully connected | PASS |
| Private SSH access | Connected through ProxyJump | PASS |
| Private internet isolation | External connections timed out | PASS |
| Public HTTP access | Website accessible | PASS |
| Unauthorized port 3306 | Connection failed | PASS |
| IMDSv2 without token | HTTP 401 | PASS |
| IMDSv2 with token | HTTP 200 | PASS |
| CloudWatch logging | Test event received | PASS |
| Unauthorized EC2 API access | Permission denied | PASS |
| Unauthorized CloudWatch API access | Permission denied | PASS |

## Findings

- Network segmentation restricted direct internet access to the private server.
- Authorized SSH connections worked as intended.
- IMDSv2 required token-based metadata requests.
- The custom IAM policy restricted unnecessary AWS permissions.
- CloudWatch successfully received a test security event.

## Recommended Improvements

- Implement HTTPS encryption.
- Configure continuous security log collection.
- Restrict outbound firewall permissions.
- Automate infrastructure deployment using Terraform.

## Conclusion

All planned validation tests passed. The results demonstrate that the implemented security controls behaved as expected within the tested scenarios.

This was a controlled learning environment, not a comprehensive production security assessment.
