# Project 1: Secure AWS Account Baseline + Static Website on S3 & CloudFront

> **Live site:** https://djzn533tf053s.cloudfront.net
> **Services:** IAM · S3 · CloudFront (with built-in WAF) · CloudWatch · SNS · AWS Budgets · CloudTrail
> **Cost:** $0/month (CloudFront Free flat-rate plan + Free Tier)
> **Built:** December 2026 · Region: us-east-1

## Overview
I set up a new AWS account following security best practices and used it to host my portfolio site. The site is served globally over HTTPS through Amazon CloudFront from an S3 bucket that is **completely private**. Only my CloudFront distribution can read from it, using Origin Access Control (OAC). Then I deliberately broke it three times to practise diagnosing the failures a Cloud Support Engineer sees.

## Architecture
```
Browser ──HTTPS──▶ CloudFront (edge cache, HTTP→HTTPS redirect, WAF, custom 404 page)
                        │  signed requests (OAC)
                        ▼
                   S3 bucket: Block Public Access ON · SSE-S3 encryption · versioning

Billing ──▶ AWS Budgets (zero-spend + $5 monthly) ──▶ email
Billing ──▶ CloudWatch alarm (> $3, 6 h max) ──▶ SNS topic "Billing-Alerts" ──▶ email
```

## What I built

**Account security**
- MFA on the root user; root is used only for account-level tasks
- Daily work done as an IAM admin user with its own MFA
- IAM access to billing activated, so the admin user can manage costs without root
- Reviewed CloudTrail event history to audit who made each setup change, when, and from where

**Cost guardrails**
- Free Tier usage alerts
- Zero-spend budget and a $5 monthly cost budget with email alerts
- CloudWatch billing alarm (`EstimatedCharges` > $3) publishing to an SNS topic, which I'll reuse in later projects

**Website**
- Private S3 bucket (Block Public Access, SSE-S3, versioning)
- CloudFront distribution on the **Free flat-rate plan** ($0/month, includes WAF and DDoS protection)
- Origin Access Control with a bucket policy restricted to my distribution's ARN (`AWS:SourceArn`)
- Default root object `index.html`, HTTP→HTTPS redirect, custom error response 403 → `/error.html` (404)

| Site live over HTTPS | Custom 404 page | Direct S3 access denied |
|---|---|---|
| ![site](screenshots/site-live.png) | ![404](screenshots/error-page-404.png) | ![denied](screenshots/s3-direct-access-denied.png) |

## Key decisions
| Decision | Why |
|---|---|
| CloudFront + OAC instead of S3 static website hosting | The bucket stays private, and S3 website endpoints don't support HTTPS. OAC replaces the legacy OAI |
| `s3:GetObject` only, no `s3:ListBucket` | Least privilege. Missing files return 403 instead of revealing which objects exist |
| Custom 403 → 404 error page | Visitors see a friendly page rather than raw S3 XML |
| CloudFront Free flat-rate plan | Fixed $0 cost with no overage charges, and WAF is included |
| IAM user instead of IAM Identity Center | Single-person lab account. In an organisation I'd use Identity Center with AWS Organizations |
| Billing alerts in three layers | Budgets forecast spend. The CloudWatch → SNS route can trigger automation later |

## Troubleshooting lab
I broke the working site on purpose, predicted the result before checking, then diagnosed and fixed it.

| # | What I broke | What the visitor saw | Root cause | Fix |
|---|---|---|---|---|
| 0 | Updated `index.html` and re-uploaded it | **Old version** still served | CloudFront edge cache (default TTL 24 h) | Invalidation `/*`; versioning kept the old copy |
| 1 | Deleted the bucket policy | Raw XML **AccessDenied** ([screenshot](screenshots/break1-no-bucket-policy.png)) | Nothing allowed CloudFront to read the bucket, so S3 denied by default. The custom error page couldn't load either, because `error.html` is on the same denied origin | Restored the policy and invalidated |
| 2 | Renamed `index.html` → `home.html` | Friendly **404 page** ([screenshot](screenshots/break2-missing-index.png)) | The default root object requested `/index.html`. Without `ListBucket`, S3 returned 403 for the missing object, which the custom error response mapped to `/error.html` | Copied the file back and invalidated |
| 3 | Changed `AWS:SourceArn` to a different distribution ID | Raw XML **AccessDenied** ([screenshot](screenshots/break3-wrong-sourcearn.png)) | The policy condition no longer matched the distribution making the request | Corrected the ARN. The site recovered **without an invalidation**, because errors are cached only for the error caching TTL (10 s), not the 24 h default |

**What I learned:** tests 1 and 2 both started as a 403 from S3, but the visitor saw completely different pages. When a customer reports "403" or "404" on CloudFront, I check three things in order:
1. Does the object exist?
2. Do the origin permissions (OAC and bucket policy `SourceArn`) match?
3. Is the response cached? (`x-cache` header, TTLs, invalidations)

## Screenshots
| | |
|---|---|
| Budgets | ![](screenshots/budgets.png) |
| SNS subscription confirmed | ![](screenshots/sns-subscription.png) |
| CloudWatch billing alarm | ![](screenshots/billing-alarm.png) |
| Bucket policy generated by CloudFront | ![](screenshots/bucket-policy.png) |
| Distribution: Free plan, default root object | ![](screenshots/cloudfront-general.png) |
| Invalidations | ![](screenshots/invalidations.png) |

*Account ID and email redacted.*

## SAA-C03 topics covered
- **1.1 Secure access:** root MFA, IAM users/groups, billing access, CloudTrail
- **1.3 Data security:** bucket policies with conditions, Block Public Access, SSE-S3, versioning
- **3.4 Content delivery:** CloudFront, OAC, TTLs, invalidations, custom error responses
- **4.1 Cost controls:** Budgets, billing alarms, CloudFront pricing plans

## What I'd do next
- Custom domain with Route 53 (alias record) + ACM certificate
- Deploy automatically with GitHub Actions (S3 sync + invalidation) using an IAM role with OIDC
- Move human access to IAM Identity Center

## CV bullet
> Secured a new AWS account (root MFA, IAM, budgets and CloudWatch/SNS billing alarms) and deployed a portfolio site from a private S3 bucket via CloudFront with Origin Access Control and WAF, then diagnosed three injected 403/404 and caching faults, at $0/month.
