# AWS Hands-On Portfolio Roadmap

**Goal:** a portfolio that gets you hired as a Cloud Support Associate, Cloud Support Engineer or Technical Account Manager, and that doubles as SAA-C03 prep.

**How the roadmap works**
- Each project reuses what the one before it built, so by Project 6 you've touched every core service on your list.
- Every project ends with a **GitHub README**, a **one-line CV bullet**, and a **"break it on purpose" troubleshooting lab**. Support interviews tend to test how you troubleshoot more than how you build.
- 💰 marks anything that can cost money. Each project also ends with a teardown step.

---

## Cost ground rules (read once)

AWS changed its Free Tier in July 2025. A new account now gets:
- **Free plan:** up to **$200 in credits** ($100 when you sign up, plus up to $100 more for finishing "Explore AWS" activities on Console Home). It lasts **6 months or until the credits run out**. Some expensive services are blocked on the Free plan, and the account is **suspended** when it ends unless you upgrade.
- **Always-free allowances** that never expire. These include Lambda, DynamoDB, CloudFront, SNS, SQS and CloudWatch, each up to a monthly limit.
- **Paid plan:** no blocked services. Usage beyond your credits gets billed.

Rules for this portfolio:
1. **Project 1 sets up budget alarms first**, before you build anything.
2. Anything billed by the hour (NAT Gateway, ALB, RDS, EC2) gets **deleted the same day** you finish with it. That's why every project ends with a teardown step.
3. **Don't enable AWS Organizations or Control Tower yet.** Doing that makes the extra-credit activities ineligible.
4. Use **us-east-1 (N. Virginia)** for the labs. Billing metrics and CloudFront certificates only live there, and most tutorials assume it.

---

## The roadmap at a glance

| # | Project | Core services | Builds on | Est. cost | SAA-C03 focus |
|---|---------|---------------|-----------|-----------|---------------|
| 1 | **Secure account baseline + static site on S3 & CloudFront** | IAM, MFA, Budgets, CloudWatch, SNS, S3, CloudFront, (Route 53 optional) | none | $0 (💰 domain optional) | 1.1, 1.3, 3.4, 4.1 |
| 2 | **Custom VPC + monitored EC2 web server** | VPC, subnets, IGW, route tables, SGs, NACLs, EC2, IAM roles, SSM Session Manager, CloudWatch agent and alarms, SNS | P1's IAM, SNS, alarms | ~$0–1 from credits | 1.2, 3.2, 3.4, 4.2 |
| 3 | **Serverless support-ticket API** (log a ticket, P1 tickets page the on-call) | API Gateway, Lambda, DynamoDB, SNS, CloudWatch Logs, IAM roles | P1 SNS, P2 IAM roles | $0 (always free) | 1.2, 2.1, 3.3, 3.5 |
| 4 | **Async triage + SLA breach alerts** | SQS (+ dead-letter queue), Lambda, EventBridge Scheduler, DynamoDB streams, CloudWatch dashboard | P3's API and table | $0 (always free) | 2.1, 2.2, 3.5 |
| 5 | **Highly available 3-tier web app, then rebuilt as code** | ALB, Auto Scaling, EC2, RDS (MySQL/Postgres), Route 53 health checks, **CloudFormation** | P2's VPC design, P1 alarms | 💰 ~$1–3 from credits if torn down the same day | 2.2, 3.2, 3.3, 4.2, 4.3 |
| 6 | **Capstone: Support Ops & incident lab** (TAM-style) | CloudTrail, CloudWatch Logs Insights, AWS Config, Trusted Advisor, Cost Explorer, CloudFormation drift | Everything | ~$0–2 | 1.1, 1.2, 2.2, 4.x |

---

## Project summaries

### 1. Secure account baseline + static site
Lock the account down the way a support engineer would expect a customer to: MFA on the root user, a named admin user instead of root, budgets and billing alarms that page you by email through SNS. Then host a personal landing page on a **private** S3 bucket, served worldwide through CloudFront with Origin Access Control.
**Why employers care:** IAM and S3 permission errors ("403 AccessDenied") are some of the most common AWS support tickets.
→ Full walkthrough: [project-1/guide.md](project-1/guide.md)

### 2. Custom VPC + monitored EC2 web server
Build a VPC by hand: public and private subnets in two Availability Zones, an internet gateway, route tables, security groups and NACLs. Launch an EC2 web server that you manage through **SSM Session Manager** (no SSH keys or open port 22), install the CloudWatch agent, and alarm on CPU and status checks to the SNS topic from P1.
**Break-fix lab:** "my website won't load". Walk the full path: DNS, IGW, route table, NACL, security group, OS firewall, web server.
💰 Skip the NAT Gateway (about $1/day). We'll use VPC endpoints instead and explain why.

### 3. Serverless support-ticket API
`POST /tickets` → API Gateway → Lambda (Python, explained line by line) → DynamoDB. Priority-1 tickets publish to SNS and you get an email. Add `GET /tickets/{id}`.
**Draws on your background:** this is a stripped-down helpdesk, so you can explain the business logic from experience.
**Break-fix lab:** 502 from API Gateway, Lambda `AccessDeniedException`, timeouts, and reading CloudWatch Logs.

### 4. Async triage + SLA breach alerts
Decouple P3: the API drops tickets onto an **SQS** queue, a triage Lambda processes them, and failures go to a **dead-letter queue**. A scheduled Lambda (EventBridge Scheduler) checks for tickets that have breached their SLA and alerts through SNS. A CloudWatch dashboard shows ticket volume, queue depth and errors, which is basically your old KPI reporting rebuilt in the cloud.
**SAA angle:** loose coupling, retries, visibility timeouts and idempotency all come up often on the exam.

### 5. Highly available 3-tier app, then rebuilt as code
Day 1: ALB → Auto Scaling group of EC2 instances in private subnets → RDS in a DB subnet group. Kill an instance and watch it self-heal.
Day 2: tear it all down and **rebuild it with one CloudFormation template**. You'll learn stack events, rollbacks and change sets.
💰 The ALB and RDS bill by the hour. Build, screenshot and delete everything in one sitting. The template means rebuilding later takes minutes.

### 6. Capstone: Support Ops & incident lab
Deploy the P5 stack from CloudFormation, then run **five scripted incidents** (deleted security group rule, full disk, IAM policy regression, DB connection exhaustion, manual drift). For each one, find the cause using CloudTrail, CloudWatch Logs Insights and Config, then write a **post-incident report** in the format you used as a Team Leader. Finish with a Trusted Advisor and Cost Explorer review written as a TAM-style "account health" memo.
**This is the project to bring to interviews.** It shows support judgement, not only build skills.

---

## SAA-C03 coverage map

Domain weights: **1 Secure** 30%, **2 Resilient** 26%, **3 High-performing** 24%, **4 Cost-optimized** 20%.

| Task statement | P1 | P2 | P3 | P4 | P5 | P6 |
|---|---|---|---|---|---|---|
| 1.1 Secure access to AWS resources (IAM, MFA, roles) | ● | ● | ● | | ● | ● |
| 1.2 Secure workloads and applications (VPC, SGs, NACLs) | | ● | ● | | ● | ● |
| 1.3 Data security controls (encryption, bucket policies) | ● | | ● | | ● | |
| 2.1 Scalable, loosely coupled architectures | | | ● | ● | ● | |
| 2.2 Highly available / fault-tolerant architectures | | ○ | | ● | ● | ● |
| 3.1 High-performing storage | ● | ● | | | | |
| 3.2 High-performing compute | | ● | ● | | ● | |
| 3.3 High-performing databases | | | ● | ● | ● | |
| 3.4 High-performing networking (CloudFront, Route 53, VPC) | ● | ● | | | ● | |
| 3.5 Data ingestion and transformation | | | ○ | ● | | |
| 4.x Cost-optimized storage, compute, DB, network | ● | ● | ● | | ● | ● |

● = core focus, ○ = touched on
