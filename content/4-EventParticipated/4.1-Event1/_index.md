---
title: "Event 1"
date: 2026-09-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: "Prove It - Agentic Cloud Investigation Series - Day 01: GOVERN"

### Event Objectives

- Understand the difference between running an AI Agent on source code versus on real Cloud infrastructure.
- Learn the 5 core principles of AI Agent control: setting operational boundaries, IAM-layer permissions, Approvals and Evidence standardization.
- Practice connecting a read-only AI Agent to a real AWS account through CloudThinker, survey the system for optimization opportunities (cost, security, reliability, performance) and label each finding with an appropriate confidence level.
- Complete an Agentic Cloud Review optimization report following security standards (redacting sensitive information) and backing every conclusion with raw output.

### Event Highlights

#### Event Overview & Lab Rules (CloudThinker × FCAJ)

- **Organization:** Co-hosted by CloudThinker and First Cloud AI Journey (FCAJ) at the AWS Office (26th Floor, Bitexco Financial Tower, Ho Chi Minh City), led by Huynh Hoang Long and Nguyen Anh Thu.
- **150-minute structure:** 35 min Learn (foundational theory), then 95 min Practice (group work + 10-min break), then 20 min Share (presentations and critique).
- **Rules of the room:**
  - **Strictly read-only:** Connect the AWS account (preferably a staging/sandbox environment) using a read-only IAM Role (`ReadOnlyAccess`) and disable the Allow writes switch on CloudThinker.
  - **Credential and data security:** Account owners connect on their own screen and do not share credentials. Account ID, ARN, endpoints, hostnames and customer data must be redacted before submitting or presenting any report.
  - **Humans make decisions:** *The agent recommends. People decide.* No changes are made to infrastructure during the lab.

#### 5 Core Principles from the Learn Section (35 minutes)

1. **An Agent is a combination of Model and Environment:**
   - Agents operate in a loop: *act, observe the result, act again, check, then stop*.
   - The Model decides which tool to call, what input to pass and when to finish. But the Environment determines which tools exist, what permissions apply and whether an action can be undone.

2. **Cloud has no single workspace boundary:**
   - Unlike a code folder on a personal machine, Cloud spans multiple accounts, regions and roles. If the Agent does not report on a resource, it does not mean that resource does not exist — the current IAM Role may simply not have visibility into it.
   - On CloudThinker, the boundary sits in two layers outside the Agent: the AWS IAM Role (controls which API calls are allowed) and Approvals (controls which actions require human sign-off).

3. **Auto-approve needs a clearly defined objective:**
   - When someone is actively prompting, an AI reviewer has context to block dangerous actions. But when the system runs automatically (such as a 3 AM alert), operational intent must be documented through: Runbook (what to do), Boundary (how far to go), Permission (what is allowed), Human approval (who signs off on irreversible steps) and Audit log (what happened).

4. **A single tool call passes through multiple control layers:**
   - The flow goes through 5 layers: Agent (proposes action), then Sandbox (protects the local machine only, not Cloud), then Permission mode / Approvals (rules and Manual/Auto mode), then IAM Role (the layer that actually protects the AWS account), then Resource (executes the command).

5. **Every Cloud finding needs Source, Scope, Time and an Evidence label:**
   - Each finding must answer 3 questions: Source (which command was called, with raw output attached), Scope (which account, region and role) and Time (when the check was performed).
   - Label each finding using one of 4 categories:
     - Verified (*Strong evidence*): Directly proven by raw output, so it is actionable.
     - Inferred (*Probable*): Logical inference from a verified data point, so it needs re-checking before use.
     - Assumed (*Possible*): No supporting data yet, so it must be verified or discarded.
     - Blocked: IAM Role was denied access and the check could not be performed; record it in the report as a valid result.

#### Practice Workflow & Report Structure (95 minutes)

- **Group practice timeline:**
  - **Step 1 (10 min):** Create a shared workspace, invite members, write a Bounded task (clear question, tool limits, explicit stop condition).
  - **Step 2 (10 min):** Run a script in AWS CloudShell to create a `ReadOnlyAccess` IAM Role, paste the Role ARN into CloudThinker, disable Allow writes and verify the connection.
  - **Step 3 (25 min):** Use the Agent to collect raw output across 4 dimensions: *Cost, Security, Reliability, Performance*. Always ask the Agent to specify the resource, region, API call and any denied access.
  - **Step 4 (10 min):** Break (keep the chat session open to preserve the audit trail).
  - **Step 5 (40 min):** Cross-check raw output against each Agent tool call, label each finding and complete the group report.
- **3 required sections of the Agentic Cloud Review:**
  - **01. What we looked at:** Scope of the account scanned, regions covered, IAM role used and a list of services/data that were Blocked (e.g. Cost Explorer not enabled).
  - **02. What we would fix:** Findings ranked by impact, each with Source, Scope, Time and a label (*Verified / Inferred / Assumed / Blocked*).
  - **03. What needs a person:** Changes requiring human approval (with the owner identified) and findings that were actively dropped with the reason explained.

#### Share & Review Session (20 minutes)

- Selected groups (especially those who ran against their own AWS account) presented for 5 minutes directly from their report and raw output — no slides: 2 min for scope and the most important finding, 2 min for evidence and dropped items, 1 min for items requiring approval.
- The room evaluated the strength of evidence together using 4 decision states: Observe (keep monitoring), Recommend (suggest to the system owner), Request approval (ready to deploy, waiting for sign-off) and Stop (drop due to insufficient evidence).

### Key Takeaways

#### Working with AI Agents

- **The weakest link determines confidence level:** A long reasoning chain from the AI only needs one unverified intermediate step for the whole conclusion to stay at *Inferred*. Saying "not enough evidence" or actively discarding an unsupported assumption is a good outcome — better than keeping a poorly grounded finding.
- **Agent silence does not mean safety:** If the Agent does not flag an issue in a service, check immediately whether the IAM Role was Blocked there before concluding the system is clean.

#### Technical Perspective

- **Separate the protection layers:** A local sandbox cannot protect Cloud infrastructure. The real safeguard is the Least Privilege IAM Role combined with Approvals.
- **Audit trail:** Storing the raw API call input and output with timestamps is essential for cross-checking AI results.

### Applying to Work

- Define a Bounded task (clear goal, tool constraints, explicit stop) every time an AI Agent is used to review AWS or Kubernetes infrastructure.
- Always configure a read-only IAM Role and disable writes during investigation and diagnosis phases; only enable execution permissions when a human approval process is in place.
- Apply the 4-label system (Verified, Inferred, Assumed, Blocked) and the Source/Scope/Time triplet to bug analysis reports, security audits and cost optimization work.
- Prepare knowledge of Kubernetes and Root Cause Analysis methodology for the next session: Day 02 – INVESTIGATE.

### Event Experience

Day 01 took place at the AWS office in Bitexco Financial Tower. We ran an AI Agent against a real AWS account instead of just chatting with an LLM, and the difference was easy to see because the Agent could make real API calls.

Checking each line of the Agent's answer against the raw output made it hard to trust the AI just because it sounded confident. The main lesson for me is to set up guardrails before granting permissions, and to back every decision with evidence I can trace.

### Some Event Photos

![Prove It Day 01 - Photo 1](/images/event4.jpg)
![Prove It Day 01 - Photo 2](/images/event41.jpg)
![Prove It Day 01 - Photo 3](/images/event42.jpg)
![Prove It Day 01 - Photo 4](/images/event43.jpg)
