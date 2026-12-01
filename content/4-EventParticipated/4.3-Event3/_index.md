---
title: "Event 3"
date: 2026-09-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: "Prove It - Agentic Cloud Investigation Series - Day 03: OPERATE (Prove It Arena)"

### Event Objectives

- Apply the full skill set from AI Agent governance (**Day 01: Govern**) and root cause investigation (**Day 02: Investigate**) in a live competitive environment under high time pressure.
- Complete a full cloud architecture review based on the **5 pillars of the AWS Well-Architected Framework** (Round 1) and trace the root cause of a live incident in a completely unfamiliar environment (Round 2).
- Sharpen technical report writing (**Investigation Dossier**) using strict evidence standards (*Verified, Inferred, Assumed, Blocked*) and use **AI Judge** feedback to improve reasoning quality across submissions.
- Complete the 3 portfolio artifacts to earn the **Agentic Cloud Operator** certification and compete for **Prove It Champion / Runner-up** and a spot in the **CloudThinker Ambassador Program**.

### Event Highlights

#### Arena Overview & Rules (Prove It Arena)

- **Organization:** Held on **19/09/2026** simultaneously across 3 cities (Ho Chi Minh City at the AWS Office – 26th Floor, Bitexco Financial Tower; Hanoi; and Da Nang), closing the **CloudThinker × FCAJ** workshop series.
- **Competition setup:**
  - Each team (1–4 members) accesses `arena.cloudthinker.io` using a team join code to receive **two completely unfamiliar Cloud environments** without needing to configure credentials themselves.
  - **Strictly read-only & no changes:** The AI Agent can only inspect resources, configuration, telemetry and logs (no modifying infrastructure or reading Secrets). Every fix proposed in the report must be tied to an owner who approves it.
  - **Data redaction:** Account ID, ARN, endpoints, hostnames and customer data must be redacted before submitting any report.
- **150-minute schedule:**
  1. **Leadership Intro & Briefing (20 min):** Opening, rules, countdown timer and leaderboard reveal.
  2. **Community Share (30 min):** Three teams from 3 cities present outstanding reports from Day 01 & Day 02; all teams log into the Arena.
  3. **Round 1 – Find the Gaps (25 min · 30 points):** Assess the read-only system against the 5 Well-Architected pillars; public leaderboard.
  4. **Break (10 min):** Round 1 submissions close.
  5. **Round 2 – Find the Cause (45 min · 70 points):** Investigate a real incident and trace the root cause; hidden leaderboard until results are revealed.
  6. **Reveal and Close (20 min):** Leaderboard unlocked, correct answers explained and **Prove It Champion** and **Runner-up** announced for each city.

#### AI Judge Scoring & Submission Strategy

- **Automated scoring process:**
  - Each round accepts exactly **1 Markdown report file (`report.md`)**. Saving a draft (**Save version**) is free and unlimited.
  - Each team has a maximum of **3 official grading submissions (`Mark final & grade`)** per round, with a **3-minute cooldown** between submissions.
  - The **AI Judge** scores each official submission **3 times independently and takes the median**, returning a total score plus a short comment (no answer hints, no self-checking of the environment on behalf of the team).
  - The system takes the **highest score** across official submissions; ties are broken by the earlier submission timestamp.
- **Strategy — submit the first draft early:**
  - Submit the first `Mark final & grade` at **T+10** (Round 1) and **T+25** (Round 2) rather than waiting until the last minute. The AI Judge feedback from the first submission is the only signal available to identify evidence gaps and improve scores on submissions 2 and 3.

#### Round Details & Report Structure

- **Round 1: Find the Gaps (25 min – 30% of total score):**
  - **Goal:** Survey the unfamiliar environment across the 5 **AWS Well-Architected Framework** pillars (*Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence*) and separate real risks backed by raw output from false alarms.
  - **3-section report structure:**
    - `01. What we looked at`: Scope of the environment scanned and anything that was **Blocked**.
    - `02. What we would fix`: Findings ranked by impact, each with Source, Scope, Time and a label (*Verified / Inferred / Assumed*).
    - `03. What needs a person`: Changes requiring human approval (with owner identified) and findings actively dropped with reasons.

- **Round 2: Find the Cause (45 min – 70% of total score):**
  - **Goal:** Start from the user-facing symptom (ignore the healthy dashboard), write an incident question (*what is broken, for whom, since when*), build at least **2 competing hypotheses (H1, H2)** and find the single measurement or query that rules one out.
  - **5-section report structure:**
    - `01. Question and scope`: Incident definition and access constraints.
    - `02. Hypotheses, one ruled out`: H1 and H2 with the query and timestamp that eliminated the wrong hypothesis.
    - `03. Evidence`: Raw data (Source, Scope, Time) accurately labeled.
    - `04. Mechanism`: Causal chain from symptom to the changed resource, with unproven edges clearly marked.
    - `05. Root cause and response`: Identify the single resource with a **dated configuration change** as the Root cause, separate it from Contributing factors (conditions with no provable change date), and include the fix, the approving owner and the post-fix verification step.

### Key Takeaways

- **Fast feedback loops win:** In both competition and real operations, getting a structured assessment out early to receive critique (from AI Judge or a colleague) is more valuable than holding data until the last minute with no validation.
- **Quality over quantity:** One finding proven tightly with raw output and clear Source–Scope–Time consistently scores higher than many speculative findings spread thin.
- **Technical honesty is rewarded:** Proactively noting **Blocked** areas, unproven causal edges or concluding "not enough evidence" with full inspection logs is a mark of professional engineering judgment.
- **Root Cause and Response are distinct:** A complete incident resolution never just names the symptom — it identifies the **specific change, the owner who approves the fix and the verification step that confirms recovery**.

### Event Experience

**Prove It Arena (Day 03)** was the most intense session of the three-day series, compressing everything into 70 minutes of live competition.

The most memorable part was Round 2 with the leaderboard hidden. The team had to split roles — one person driving the Agent to query logs, another challenging hypotheses, another editing the Markdown report — all at the same time, all against the clock.

Completing all three days produced three portfolio artifacts: an *Agentic Cloud Review*, an *Incident Report* and an *Investigation Dossier*. More importantly, it built a methodology for working with AI Agents on real infrastructure that I can carry directly into future projects.

### Some Event Photos

![Prove It Day 03 Arena - Photo 1](/images/event6.jpg)
![Prove It Day 03 Arena - Photo 2](/images/event61.jpg)
![Prove It Day 03 Arena - Photo 3](/images/event62.jpg)
![Prove It Day 03 Arena - Photo 4](/images/event63.jpg)
