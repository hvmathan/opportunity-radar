---
title: "Weekend Agent Challenge: Opportunity Radar"
published: false
description: "Building an always-on AWS agent that finds and ranks opportunities while I am away."
tags: agents, aws, bedrock, serverless
---

# Weekend Agent Challenge: Opportunity Radar

The opportunities I care about rarely arrive at a convenient time. A hackathon may be announced in a blog post, a community-builder application may have a short window, an open-source project may be looking for contributors, or a new model launch may unlock an experiment worth trying. The information exists, but it is scattered across many websites and easy to miss.

For the Build an Always-On Agent Weekend Challenge, I built **Opportunity Radar**: a personal AI-powered agent that checks selected opportunity sources every morning, filters the noise, and sends the opportunities worth my attention to my inbox. The point is not to open another dashboard. The point is to return to an inbox where the useful work has already been done.

## Vision: a personal opportunity watcher

Opportunity Radar is designed around a simple question: *what relevant opportunity appeared while I was away?*

The first version watches public AWS and Hugging Face RSS feeds along with GitHub's official search API. It looks for signals such as hackathons, competitions, grants, credits, community programs, AI model launches, beta programs, and promising open-source projects.

The agent has a personal relevance profile rather than treating every announcement equally. My current profile prioritizes AI agents, AWS, LLMs, open source, and hackathons, with Python, AWS, TypeScript, and SQL as skills. Amazon Bedrock evaluates each new candidate against that profile, assigns a relevance score, writes a short summary, and suggests a next action. Only items at or above the configured threshold make the digest.

The agent runs automatically at **7:00 AM Asia/Kolkata**. I do not click a button, paste a link, or manually start a workflow. Amazon EventBridge Scheduler wakes the agent, and the completed digest is sent through Amazon SES. That makes Opportunity Radar a scheduled watcher: it observes changes while I am away and reports back with a concise, actionable result.

## How I built it

I built the agent as a small Python AWS Lambda function. Keeping the first version small was an intentional choice. Instead of trying to scrape every source on the internet, I started with trusted public RSS feeds and GitHub's documented API. That made the collector predictable, respectful of source interfaces, and easy to extend later.

The Lambda fetches recent items, normalizes them into a common format, and checks Amazon DynamoDB for URLs that have already been processed. New candidates are sent to Amazon Bedrock using Amazon Nova 2 Lite. The prompt asks for structured JSON containing a title, source, category, relevance score, deadline when available, short summary, and next action. Lambda then formats the selected opportunities into an email and sends it with Amazon SES.

One of the most useful lessons came from testing the agent for real. My first invocation collected 45 candidates successfully, but Nova 2 Lite returned reasoning content separately from its final text response. My parser assumed the first response block contained JSON, which caused a JSON parsing error. I updated the parser to locate the actual text content block and safely extract JSON even if the model wraps it in Markdown fencing.

That failure revealed a second reliability concern: initially, URLs were marked as seen before the Bedrock and SES steps had succeeded. If an AI or email failure occurred, the agent could hide an opportunity without delivering it. I changed the flow so DynamoDB only records candidates after the digest has been successfully delivered. The manual validation run then collected 45 candidates, sent all 45 to Bedrock for review, and returned **8 relevant opportunities** in the final digest.

## AWS architecture

![Opportunity Radar architecture diagram](REPLACE-WITH-YOUR-LUCID-CHART-IMAGE-URL)

The architecture uses six AWS services:

- **Amazon EventBridge Scheduler** triggers the workflow daily at 7:00 AM IST.
- **AWS Lambda** orchestrates collection, deduplication, AI ranking, digest creation, and delivery.
- **Amazon DynamoDB** stores URL hashes for 90 days with Time to Live (TTL), preventing duplicate alerts.
- **Amazon Bedrock** with **Amazon Nova 2 Lite** ranks candidates and produces concise summaries and next actions.
- **Amazon SES** sends the completed opportunity digest to my verified email address.
- **Amazon CloudWatch** captures Lambda execution logs for monitoring and troubleshooting.

The flow is straightforward: EventBridge Scheduler invokes Lambda; Lambda collects posts from RSS feeds and GitHub; DynamoDB filters already delivered URLs; Bedrock ranks and summarizes the remaining candidates; SES sends the digest; and CloudWatch records the execution. The scheduled trigger is the important part: the agent performs this work without waiting for me to open an application.

![Successful Lambda execution showing 45 candidates and 8 sent opportunities](REPLACE-WITH-YOUR-LAMBDA-SCREENSHOT-URL)

## What I learned

This project taught me that an always-on agent is as much about reliable orchestration as it is about model output. Bedrock made it easy to add personal relevance ranking, but EventBridge Scheduler, DynamoDB, and SES are what turn a prompt into a dependable background workflow.

I also learned to test the complete path early. A manual Lambda invocation verified source collection, IAM permissions, Bedrock invocation, DynamoDB behavior, and SES delivery before I enabled the daily schedule. The parsing issue and the revised deduplication sequence were both discovered because I tested the real service integration instead of assuming a local success was enough.

The next iteration will add more approved sources, allow profile changes without code edits, and distinguish urgent deadline-based notifications from the normal daily digest. But the MVP already fulfills the goal I wanted: Opportunity Radar works while I am away and has the useful opportunities waiting when I return.

## Source code

Public GitHub repository: **REPLACE-WITH-YOUR-PUBLIC-GITHUB-REPOSITORY-URL**

If you build your own version, start small: choose a few trustworthy sources, define what “relevant” means for you, and let the schedule prove that the agent is actually always on.

