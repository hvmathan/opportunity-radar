# Opportunity Radar

An always-on personal AI agent that finds relevant hackathons, grants, credits, community programs, AI launches, and open-source opportunities while you are away. It runs automatically each morning and emails a concise, Bedrock-ranked digest.

Built for the **Build an Always-On Agent Weekend Challenge**.

## Architecture

```text
EventBridge Scheduler (daily, 7:00 AM IST)
              |
              v
          AWS Lambda
       /      |       \
RSS/API   DynamoDB    Bedrock
sources   dedupe      rank + summarize
              |
              v
          Amazon SES
              |
              v
         Email digest
```

## What it does

1. Collects recent posts from AWS and Hugging Face RSS feeds plus GitHub's official search API.
2. Checks DynamoDB for previously delivered URLs.
3. Asks Amazon Bedrock to select, rank, and summarise opportunities against your profile.
4. Emails only items that meet your relevance threshold, then stores URL hashes for 90 days.

The initial source set deliberately uses public feeds and an official API. Add other sources only where their terms and supported interfaces permit automated access.

## Manual AWS setup

Use one AWS Region throughout. A Region with Amazon Bedrock Nova access is recommended.

### 1. Enable the Bedrock model

In **Amazon Bedrock**, enable `Amazon Nova 2 Lite`. In US Regions use the current inference-profile model ID `us.amazon.nova-2-lite-v1:0`.

### 2. Verify SES addresses

In **Amazon SES**, verify the email address that will send the digest and the address that will receive it. While SES remains in sandbox mode, both addresses must be verified.

### 3. Create the DynamoDB table

Create an on-demand table named `opportunity-radar-seen`:

- Partition key: `item_id` (String)
- Turn on Time to Live using the attribute name `expires_at`

### 4. Create the Lambda function

Create a Python 3.12 Lambda named `opportunity-radar`. Package the source and dependencies as a ZIP (instructions below), upload it, and set its handler to:

```text
src.handler.lambda_handler
```

Set a 60-second timeout and 512 MB memory. Add these environment variables:

| Name | Example value |
| --- | --- |
| `DEDUPLICATION_TABLE` | `opportunity-radar-seen` |
| `SENDER_EMAIL` | your verified sender address |
| `RECIPIENT_EMAIL` | your verified recipient address |
| `BEDROCK_MODEL_ID` | `us.amazon.nova-2-lite-v1:0` |
| `RADAR_PROFILE_JSON` | `{"interests":["AI agents","AWS","LLMs","open source","hackathons"],"skills":["Python","AWS","TypeScript","SQL"],"minimum_relevance_score":7}` |

Attach a least-privilege execution role that allows CloudWatch Logs, `dynamodb:GetItem` and `dynamodb:PutItem` on this table, `bedrock:InvokeModel` for the chosen model, and `ses:SendEmail` from the verified sender.

### 5. Add the schedule

In **Amazon EventBridge Scheduler**, create a schedule targeting the Lambda:

- Schedule pattern: recurring cron
- Expression: `cron(0 7 * * ? *)`
- Time zone: `Asia/Kolkata`
- Flexible time window: Off

The Lambda can also be invoked manually for its first test. Check CloudWatch Logs, then your inbox.

## Package and test locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pytest

New-Item -ItemType Directory -Force package | Out-Null
pip install -r requirements.txt -t package
Copy-Item -Recurse src package\src
Compress-Archive -Path package\* -DestinationPath opportunity-radar.zip -Force
```

Upload `opportunity-radar.zip` to the Lambda function. Do not upload `.venv`, tests, or credentials.

## Cost and safety

- DynamoDB uses on-demand billing and automatically expires old rows.
- Bedrock runs once per daily digest and receives only a small candidate set.
- `GITHUB_TOKEN` is optional; if configured in Lambda, it increases GitHub API rate limits. Store it in Secrets Manager for a production-grade deployment.
- Set an AWS Budget alert before increasing schedule frequency or source volume.

## Challenge evidence to capture

- EventBridge Scheduler showing the scheduled trigger.
- CloudWatch logs showing an unattended Lambda invocation.
- The delivered SES digest.
- This repository and its architecture diagram.
