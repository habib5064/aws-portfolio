# Project 1: Secure Account Baseline + Static Website on S3 & CloudFront

**Time:** about 2–3 hours over one or two sittings
**Cost:** $0 if you follow the steps. 💰 A custom domain (optional Part D) costs about $14/year plus $0.50/month.
**You'll end with:** a hardened AWS account with spending alarms, plus a live portfolio landing page at `https://xxxx.cloudfront.net`, served from a **private** S3 bucket.

### Why this project first
Every later project depends on two things: a safe way to sign in (IAM) and an early warning if something starts costing money (Budgets, CloudWatch, SNS). The website half teaches the S3 + IAM permission model. "Why am I getting 403 AccessDenied?" is one of the most common tickets a Cloud Support Associate handles.

### Architecture
```
 You (browser)
     │  HTTPS
     ▼
 CloudFront edge location ──(signed request via Origin Access Control)──▶ S3 bucket (Block Public Access ON)
                                                                           index.html / error.html

 Billing ──▶ AWS Budgets ──────────────▶ email
 Billing ──▶ CloudWatch billing alarm ──▶ SNS topic ──▶ email
```

---

## Part A: Lock down the account (about 45 min)

> 📸 **Evidence habit:** take a screenshot at each ✅ checkpoint and save it in a folder called `screenshots/`. These go in your README.

### A1. Pick your Region
Top-right of the console → choose **US East (N. Virginia) us-east-1**.
*Why:* billing metrics only exist in us-east-1, and CloudFront certificates must be created there. Working there from day one avoids "I can't find my alarm" confusion.

### A2. Put MFA on the root user
1. Sign in as root (the email you registered with) → top-right account name → **Security credentials**.
2. **Multi-factor authentication (MFA) → Assign MFA device** → name it `root-mfa` → **Authenticator app** (Google Authenticator, Microsoft Authenticator or similar) or a passkey.
3. Scan the QR code and enter two consecutive codes.
✅ *Checkpoint:* the MFA section lists one device.

**Concept:** the root user can do *everything*, including closing the account, and IAM policies can't restrict it. Best practice is to protect it with MFA and then almost never use it.

### A3. Let IAM users see billing
Still as root: account name → **Account** → scroll to **IAM user and role access to Billing information** → **Edit** → tick **Activate IAM Access** → **Update**.
*Why:* without this, even an admin IAM user gets "access denied" on billing pages. This catches a lot of people out, so remember it for interviews.

### A4. Create your everyday admin user
1. Search **IAM** → **User groups → Create group** → name `Admins` → attach the policy **AdministratorAccess** → create.
2. **Users → Create user** → name e.g. `habib-admin` → tick **Provide user access to the AWS Management Console** → **I want to create an IAM user** → custom password → untick "must create new password" if you prefer → **Next** → add to group `Admins` → create.
3. **Copy the console sign-in URL** shown (`https://<account-id>.signin.aws.amazon.com/console`) and bookmark it.
4. Open the user → **Security credentials** → **Assign MFA device** (same process as A2).
5. Sign out of root and **sign in with the new user from now on**.
✅ *Checkpoint:* the IAM dashboard shows root MFA ✔ and your user has MFA ✔.

**Concepts to be able to explain:**
- **User:** an identity for a person. **Group:** a set of users who share permissions. **Policy:** a JSON document that allows or denies actions.
- We attach policies to the *group* rather than the user. That way onboarding or offboarding someone just means changing their group membership, the same as access management on a support team.
- *In real companies* you'd use **IAM Identity Center** with **AWS Organizations** instead of IAM users. We're deliberately **not** enabling Organizations yet, because it makes your Free plan bonus-credit activities ineligible. Mention this trade-off in interviews to show you know the best practice.
- `AdministratorAccess` is broad. That's fine for your own lab admin, but in later projects you'll write **least-privilege** policies for applications.

### A5. Turn on spending alerts (three layers)

**Layer 1: Free Tier usage alerts**
Billing and Cost Management → **Billing preferences** → **Alert preferences** → Edit → tick **Receive AWS Free Tier alerts** → add your email → also tick **Receive CloudWatch billing alerts** → Save.
(The second tickbox is required for Layer 3. Without it, the billing metric never appears.)

**Layer 2: AWS Budgets**
Billing and Cost Management → **Budgets → Create budget** → **Use a template** →
1. **Zero spend budget** → email alerts to you → Create. This emails you the moment *any* charge appears.
2. Create a second one: **Monthly cost budget** → amount **$5** → email → Create. It alerts at 85% and 100% of actual spend and when the forecast goes over 100%.

Budgets themselves are free.
✅ *Checkpoint:* two budgets listed. (Check Console Home → "Explore AWS". Setting up a budget is often one of the activities that earns bonus credits.)

**Layer 3: CloudWatch billing alarm → SNS (your first event-driven alert)**
1. Search **SNS** → **Topics → Create topic** → Type **Standard** → name `billing-alerts` → Create.
2. Inside the topic → **Create subscription** → Protocol **Email** → your email → Create.
3. **Open your inbox and click "Confirm subscription".** Until you do, SNS won't deliver anything.
4. Search **CloudWatch** (make sure you're in us-east-1) → **Alarms → All alarms → Create alarm → Select metric → Billing → Total Estimated Charge** → tick **USD** → Select metric.
5. Statistic **Maximum**, period **6 hours**, Threshold **Static / Greater than / 3** (USD).
6. Notification: **In alarm → Select existing SNS topic → billing-alerts** → name `billing-over-3-usd` → Create.

The alarm may show **Insufficient data** for a few hours until AWS publishes the first billing data point. That's normal.
✅ *Checkpoint:* the SNS subscription shows **Confirmed** and the alarm exists.

**Concepts:**
- **SNS** is publish/subscribe. One message published to a topic fans out to every subscriber (email, SMS, Lambda, SQS). You'll reuse this topic for server alarms in Project 2 and ticket alerts in Project 3.
- **CloudWatch** stores metrics and alarms on them. An alarm has three states: OK, ALARM and INSUFFICIENT_DATA. Interviewers often ask what INSUFFICIENT_DATA means.
- *Budgets vs billing alarms:* Budgets can forecast and track by service or tag. A CloudWatch alarm is a simple threshold, but it can trigger automation through SNS.

### A6. (Look, don't build) CloudTrail
Search **CloudTrail → Event history**. Every action you just took (CreateUser, CreateTopic and so on) is already recorded here, free for 90 days.
Click your `CreateUser` event and look at **who** did it, **when**, and **from which IP**. You'll rely heavily on this in Project 6.

---

## Part B: Host the website (about 60 min)

### B1. Prepare the files
Download `site/index.html` and `site/error.html` from this project folder (your name, GitHub and LinkedIn links are already filled in; edit anything you like). There's a walkthrough of what the HTML means in the "Code explained" section at the bottom.

### B2. Create a private S3 bucket
1. Search **S3 → Create bucket**.
2. Bucket type **General purpose**. Name: must be globally unique, lowercase, e.g. `habib-portfolio-site-2026`. Bucket names are shared across every AWS account worldwide, so if this one is taken add a few digits (e.g. `habib-portfolio-site-2026-kl`). Use your real bucket name everywhere this guide says `habib-portfolio-site-2026`.
3. **Object Ownership:** ACLs disabled (the default).
4. **Block all public access: leave it ON.** ← This is the important part. Many old tutorials turn it off and enable "static website hosting". That approach is outdated and is the kind of thing a security review flags.
5. Bucket Versioning: **Enable**. Then if you overwrite a file by accident, you can restore the old version.
6. Encryption: **SSE-S3** (the default) → **Create bucket**.
7. Open the bucket → **Upload** → add `index.html` and `error.html` → Upload.
✅ *Checkpoint:* open `index.html` → copy its **Object URL** → paste it into a browser. You should get **AccessDenied**. That's correct: nobody can read the bucket directly.

### B3. Create the CloudFront distribution
> **Console update (Dec 2026):** the wizard is now simplified. Choose the **Free** flat-rate plan ($0/month, includes WAF and DDoS protection, 1M requests and 100 GB a month), pick the S3 bucket as origin, and keep "Grant CloudFront access to origin" (OAC). CloudFront writes the bucket policy for you. Afterwards, set **Default root object** under General → Settings → Edit, and check **Redirect HTTP to HTTPS** under Behaviors. The numbered steps below describe the older wizard and the pay-as-you-go plan (where WAF costs extra).

1. Search **CloudFront → Create distribution**. The wizard changes now and then. If it asks you to choose a **pricing plan**, pick **Free** or pay-as-you-go. Your traffic is well under the always-free allowance (1 TB and 10 million requests a month).
2. **Origin domain:** pick your bucket from the dropdown (`habib-portfolio-site-2026.s3.us-east-1.amazonaws.com`).
   ⚠️ If it offers to "use website endpoint", **decline**. We want the REST endpoint so OAC works.
3. **Origin access:** choose **Origin access control settings (recommended)** → **Create new OAC** → defaults → Create.
4. **Viewer protocol policy:** *Redirect HTTP to HTTPS*.
5. **Web Application Firewall (WAF):** choose **Do not enable security protections**. 💰 WAF costs about $5+/month and a static page doesn't need it.
6. **Default root object:** `index.html`. Without this, visiting the bare domain returns an error.
7. **Price class:** *Use only North America and Europe* is cheapest. *Use North America, Europe, Asia...* gives faster loading in Malaysia. Both are covered by the free allowance.
8. **Create distribution.**
9. A yellow banner appears: **"The S3 bucket policy needs to be updated" → Copy policy → Go to S3 bucket permissions** → **Bucket policy → Edit** → paste → **Save**.
10. Wait about 5 minutes for **Last modified** to change from *Deploying* to a date.

### B4. Custom error page
Distribution → **Error pages → Create custom error response**: HTTP error code **403** → Customize response **Yes** → path `/error.html` → response code **404** → Create.
*Why 403?* When an object doesn't exist and CloudFront isn't allowed to *list* the bucket, S3 returns 403 (not 404) so it doesn't reveal which files exist. That's a classic support question.

### B5. Test
1. Copy the **Distribution domain name** (`d1234abcd.cloudfront.net`) → open `https://d1234abcd.cloudfront.net` → your page loads with a 🔒 padlock.
2. Open `https://d1234abcd.cloudfront.net/does-not-exist` → your error page appears.
3. The direct S3 URL from B2 should *still* return AccessDenied.
✅ *Checkpoint:* screenshot all three. Together they prove *public site, private bucket*.

### B6. Update the site (learn about caching)
1. Edit `index.html` (change a line), upload it again to S3, and refresh the CloudFront URL. **You'll probably still see the old version.** CloudFront caches files at the edge for 24 hours by default.
2. Distribution → **Invalidations → Create invalidation** → `/*` → Create. Wait about a minute and refresh, and the new version appears.
*Cost note:* the first 1,000 invalidation paths a month are free, and `/*` counts as one path.

---

## Part C: Troubleshooting lab (support interview practice)

### C1. Common problems and what to check

| Symptom | Most likely causes | What to check, in order |
|---|---|---|
| CloudFront shows **AccessDenied** XML on the home page | (a) bucket policy not pasted, (b) Default root object empty, (c) the policy references the wrong distribution | S3 → Permissions → Bucket policy: does `AWS:SourceArn` match *this* distribution's ARN? → Distribution → General → Default root object = `index.html`? → Origin → OAC attached? |
| AccessDenied only on some files | Wrong key name (S3 keys are **case-sensitive**: `Index.html` ≠ `index.html`), or a file in a subfolder | S3 object list. Compare the exact path. |
| Site works but **shows old content** | Edge cache | Create an invalidation, or check the `x-cache` response header (browser DevTools → Network). `Hit from cloudfront` = cached copy. |
| Error page not shown, raw XML instead | Custom error response missing, or `error.html` not uploaded | Distribution → Error pages; S3 object list |
| `ERR_SSL...` / cert error on a custom domain | ACM certificate not in **us-east-1**, or alternate domain name not added to the distribution | ACM region; Distribution → Alternate domain names |
| Billing alarm stuck at **Insufficient data** | Normal for the first ~6–24 h. Or the billing-alerts preference wasn't ticked, or the console is in the wrong Region | Billing preferences; Region = us-east-1 |
| No email from SNS | Subscription still **PendingConfirmation**, or it went to spam | SNS → Subscriptions → Status |
| IAM admin gets "access denied" on billing pages | IAM billing access not activated (step A3) | Sign in as root → Account → IAM access to billing |
| Lost MFA device | Can't sign in | Root: "Troubleshoot MFA" on the sign-in page (email + phone verification). IAM user: another admin removes the MFA device |

### C2. Break it on purpose
Do each one, write down what you saw, then fix it. These notes become the "Troubleshooting" section of your README.
1. **Delete the bucket policy.** Refresh the site (after an invalidation). What error do you get? Put the policy back.
2. **Rename `index.html` to `home.html`** in S3. What happens at the root URL? Why?
3. **Change `AWS:SourceArn` in the policy** to a fake distribution ID. Which part of the policy failed?
4. **Turn off "Block public access" and add `"Principal": "*"`.** The bucket now shows **Public** in red, and IAM Access Analyzer flags it. Revert immediately. Be ready to explain why OAC is better than a public bucket.

### C3. How to explain it in an interview
*"The customer says their CloudFront site returns 403. I'd first confirm whether it affects every path or only some. If it's every path, I'd check the origin access path: OAC attached, bucket policy granting `s3:GetObject` to `cloudfront.amazonaws.com` with a matching SourceArn, and Block Public Access isn't relevant because the access isn't public. If it's only some paths, I'd check object keys and case, then whether a missing object is surfacing as 403 because the distribution can't list the bucket. I'd also check CloudTrail and S3 server access logs for the denied request."*

---

## Part D: Optional custom domain with Route 53 💰
Only do this if you want `www.yourname.com`. **Costs:** domain registration about $14+/year (varies by extension, not covered by credits on some plans), hosted zone **$0.50/month**.
1. Route 53 → **Register domain** (or use one you already own and create a **hosted zone**).
2. **ACM (in us-east-1) → Request public certificate** → `yourname.com` and `www.yourname.com` → DNS validation → **Create records in Route 53**. Wait for *Issued*.
3. CloudFront → Edit → **Alternate domain names** → add both → choose the certificate → Save.
4. Route 53 → hosted zone → **Create record** → `www` → **Alias → CloudFront distribution** → pick yours. Repeat for the bare domain.
Concepts to know for SAA: **Alias vs CNAME** (an alias works at the zone apex and is free to query for AWS targets), DNS validation, TTL.

---

## Part E: Cost check and cleanup
- **Keep running:** the S3 bucket, CloudFront distribution, budgets, alarm and SNS topic. They all cost $0 at this usage, and the site is your portfolio home.
- **Check after 24 h:** Billing → **Bills** and **Free Tier** pages should show $0.00 or only credits used.
- **If you ever want to remove the site:** disable the distribution → wait → delete it → empty the bucket → delete the bucket.

---

## Part F: What this covers on SAA-C03
| Domain / task | What you practised |
|---|---|
| 1.1 Secure access | Root MFA, IAM users/groups/policies, why Identity Center + Organizations is best practice |
| 1.3 Data security | SSE-S3 encryption, Block Public Access, bucket policies with conditions, versioning |
| 3.1 Storage | S3 object storage, versioning |
| 3.4 Networking / content delivery | CloudFront edge caching, OAC, TTL/invalidations, (Route 53 alias, ACM) |
| 4.1 Cost (storage/network) | CloudFront price classes, Budgets, billing alarms |
Likely exam scenario: *"Serve S3 content globally, the bucket must not be public"* → **CloudFront + OAC**. (OAI is the legacy answer, and OAC replaces it.)

---

## Code explained

### The bucket policy CloudFront generated
```jsonc
{
  "Version": "2012-10-17",                     // policy language version (always this date; it isn't today's date)
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipal",   // a label you choose
    "Effect": "Allow",                          // Allow or Deny
    "Principal": { "Service": "cloudfront.amazonaws.com" },  // WHO: the CloudFront service
    "Action": "s3:GetObject",                   // WHAT: read a file (not list, not delete)
    "Resource": "arn:aws:s3:::habib-portfolio-site-2026/*",  // ON WHAT: every object in the bucket
    "Condition": {                              // ONLY IF...
      "StringEquals": {
        "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/E1ABCDEF"
      }                                         // ...the request comes from YOUR distribution
    }
  }]
}
```
Read it as a sentence: *"Allow the CloudFront service to read any object in this bucket, but only when the request comes from my distribution."* The Condition stops someone else's CloudFront distribution from reading your bucket. That's the "confused deputy" problem, which is good to name in an interview.
(JSON doesn't allow `//` comments. They're only here to explain, so don't paste them in.)

### index.html
- `<!DOCTYPE html>` tells the browser this is a modern HTML page.
- `<head>` holds information *about* the page: `<title>` sets the browser tab text, and `<meta name="viewport">` makes it scale properly on phones.
- `<style>` holds the visual rules (CSS): fonts, colours, spacing. You can change the colour codes freely.
- `<body>` holds what's shown: headings `<h1>`/`<h2>`, paragraphs `<p>`, a list `<ul><li>` and links `<a href="...">`.
- Nothing runs on a server. That's what "static" means, and it's why S3 + CloudFront can serve it with no EC2.

---

## Deliverables checklist
- [ ] Screenshots: root MFA, IAM user with MFA, budgets, confirmed SNS subscription, billing alarm, private bucket (Block Public Access on), CloudFront distribution, site loading, direct-S3 AccessDenied, invalidation
- [ ] Notes from the four break-it exercises
- [ ] GitHub repo `aws-portfolio` with `project-1/README.md` (template provided) + `site/` + `screenshots/`
- [ ] CV bullet added
