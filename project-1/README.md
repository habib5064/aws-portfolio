# Project 1: Secure AWS Account Baseline + Static Website on S3 & CloudFront

> **Live site:** https://YOUR-DISTRIBUTION.cloudfront.net (added after deployment)
> **Services:** IAM · S3 · CloudFront · CloudWatch · SNS · AWS Budgets · CloudTrail
> **Cost:** $0/month (Free Tier and always-free allowances)

## Overview
I set up a new AWS account following security best practices and used it to host my portfolio site. The site is served globally over HTTPS through Amazon CloudFront from an S3 bucket that is **completely private**. Only my CloudFront distribution can read from it, using Origin Access Control (OAC).

## Architecture
```
Browser ──HTTPS──▶ CloudFront (edge cache, HTTP→HTTPS redirect, custom error page)
                        │  signed requests (OAC)
                        ▼
                   S3 bucket: Block Public Access ON, SSE-S3 encryption, versioning

Billing ──▶ AWS Budgets (zero-spend + $5 monthly) ──▶ email
Billing ──▶ CloudWatch alarm (> $3) ──▶ SNS topic ──▶ email
```
<!-- Optional: replace with a diagram exported from draw.io → screenshots/architecture.png -->

## What I built
**Account security**
- MFA on the root user; daily work done as an IAM admin user with MFA, with permissions granted through a group
- IAM access to billing enabled; CloudTrail event history reviewed to audit setup actions

**Cost guardrails**
- Zero-spend and $5 monthly budgets with email alerts
- CloudWatch billing alarm publishing to an SNS topic (reused in later projects)

**Website**
- Private S3 bucket (Block Public Access, SSE-S3, versioning)
- CloudFront distribution with OAC, HTTPS redirect, default root object, custom 403→404 error page
- Bucket policy restricted to my distribution's ARN with `AWS:SourceArn` (prevents the confused deputy problem)

## Key decisions
| Decision | Why |
|---|---|
| CloudFront + OAC instead of S3 static website hosting | The bucket stays private; S3 website endpoints don't support HTTPS |
| IAM user instead of IAM Identity Center | Lab account only. Enabling AWS Organizations would end Free plan credit activities. In production I'd use Identity Center |
| Billing alerts in three layers | Budgets forecast spend; the CloudWatch alarm → SNS route can trigger automation later |

## Troubleshooting log
| Test | What I saw | Root cause | Fix |
|---|---|---|---|
| Deleted the bucket policy | _e.g. 403 AccessDenied XML from CloudFront_ | _CloudFront had no permission to call s3:GetObject_ | _Restored the policy_ |
| Renamed index.html | | | |
| Wrong SourceArn in policy | | | |
| Updated page, saw old version | | _Edge cache TTL_ | _Invalidation `/*`_ |

## Screenshots
| | |
|---|---|
| Root + IAM MFA | `screenshots/iam-mfa.png` |
| Budgets and billing alarm | `screenshots/budgets.png` |
| Private bucket (direct URL denied) | `screenshots/s3-denied.png` |
| Site live on CloudFront | `screenshots/site-live.png` |

## SAA-C03 topics covered
1.1 Secure access (IAM, MFA) · 1.3 Data security (bucket policies, encryption) · 3.4 Content delivery (CloudFront, OAC, caching) · 4.1 Cost controls (Budgets, price classes)

## What I'd do next
- Add a custom domain with Route 53 + ACM certificate
- Deploy updates automatically with GitHub Actions (S3 sync + invalidation)
- Move to IAM Identity Center once using AWS Organizations

## CV bullet
> Secured a new AWS account (root MFA, IAM groups, budgets and CloudWatch/SNS billing alarms) and deployed a portfolio site from a private S3 bucket via CloudFront with Origin Access Control and HTTPS, at $0/month.
