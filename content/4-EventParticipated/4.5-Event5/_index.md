---
title: "Event 5"
date: 2026-09-12
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Summary Report: "Prove It - Agentic Cloud Investigation Series - Day 02: INVESTIGATE"

### Event Objectives

- Master the alert noise reduction process to accurately identify which signals are worth investigating before activating an AI Agent.
- Clearly distinguish between a **Trigger** (the initiating event), a **Root Cause** (the resource with a dated configuration change) and a **Contributing Factor** (a condition that contributed but has no provable change timestamp).
- Practice connecting a **read-only AI Agent** to a **Kubernetes** cluster via a read-only `kubeconfig` (`get`, `list`, `watch`), build at least two competing rival hypotheses for a real incident and find the single query that rules one out.
- Complete a 5-section **Incident Report** following evidence standards, redact sensitive data and back every conclusion with raw output.

### Event Highlights

#### Event Overview & Lab Rules (CloudThinker × FCAJ)

- **Organization:** Held on **12/09/2026** at the AWS Office (26th Floor, Bitexco Financial Tower, Ho Chi Minh City), co-hosted by **CloudThinker** and **First Cloud AI Journey (FCAJ)**, led by **Huynh Hoang Long** and **Nguyen Anh Thu**.
- **110-minute structure (4 parts):** **Learn 35 min** (noise reduction theory and investigation mindset) → **Keynote 25 min** (*The Integration Problem Was a Context Problem* – why an Agent only investigates effectively when it has access to the right data context) → **Practice 30 min** (continuous, no break) → **Share 20 min** (presentations and critique).
- **Rules of the room:**
  - **Strictly read-only on Kubernetes:** Connect the cluster (preferably a staging environment) using the `cloudthinker-reader` Service Account with only `get`, `list`, `watch` permissions and **no access to Secrets**. The Agent cannot restart, scale, deploy or modify any resources.
  - **Humans decide & Data security:** Account owners connect on their own screen, no fix is applied to the system during the lab, and Account ID, ARN, endpoints, hostnames and customer data must be redacted before submitting the report.

#### 8 Core Principles from the Learn Section (35 minutes)

1. **You cannot investigate what you cannot rank:**
   - When an incident happens, on-call engineers are often overwhelmed by multiple alerts firing at once. Traditional responses like raising thresholds, muting chat channels or opening more dashboards all create blind spots. Managing input signals is the governance problem from Day 01 applied to the alert stream.

2. **Noise reduction works in ordered layers:**
   - The signal processing chain follows: **Ingest → Suppress → Group → Classify & Route**.
   - Common noise reduction layers in priority order: **Deduplication** (remove exact duplicate events) → **Rate limit** (cap frequency from one source) → **Snooze** (intentional temporary suppression) → **Prior verdict** (alert patterns previously confirmed as noise) → **Flapping** (metrics oscillating continuously across a threshold) → **Cascade** (downstream effects of a known upstream incident). On CloudThinker, the **Signals** mechanism learns from past conclusions to automatically suppress recurring noise patterns.

3. **Every suppression rule needs an escape hatch:**
   - Permanent silencing hides real incidents. Suppression duration for a noise pattern should increase in cycles (**6 hours → 24 hours → 7 days**) so the system re-checks periodically. **Critical/High** severity events always bypass rate limit and prior verdict filters.

4. **Noise reduction makes using AI Agents economically viable:**
   - Calling an Agent to perform Root Cause Analysis is expensive. Before triggering an Agent, the signal group must pass 3 gates: at least one actionable signal present, something new rather than a pure repeat, and no overlap with an investigation that just ran within the cooldown window.

5. **Split the question, not the work:**
   - A rigorous investigation must break down into **hypotheses** clear enough for a single query to falsify them. The core skill is finding the **single query that returns different results depending on which hypothesis is correct** — this is the query that rules out the wrong hypothesis rather than just confirming the initial bias.

6. **Sequence is not causation:**
   - Avoid 3 common errors: *After isn't because* (event A happened before B but there is no connecting path), *Both are symptoms* (two metrics rose together because of a separate upstream cause), and *The trigger is gone* (the original trigger like a database failover ended long ago, but the system is still slow because unlimited client-side retries created a new load source).

7. **Root Cause is the resource with a configuration change:**
   - A Causal Graph has 5 node types: **Trigger** (the initiating event), **Root cause** (the single resource whose configuration deviated from baseline — must have a provable change timestamp such as `creationTimestamp` or `revision history`), **Contributing factor** (a condition that contributed but cannot be given a change date, e.g. missing circuit breaker), **Impact** (actual user-facing damage) and **Recovery** (what helped restore the system). The resource showing the worst errors is usually a victim, not the cause.

8. **A system that grades itself proves nothing:**
   - Every conclusion must be backed by traceable evidence (matching CloudThinker levels: **Strong evidence / Verified**, **Probable / Inferred**, **Possible / Assumed**, and **Blocked** when access was denied). When AI auto-investigate is off, the system only groups open incidents and waits for a human to click Investigate.

#### Kubernetes Incident Investigation Practice (30 minutes)

- **Scenario:** *"Hotel Search Degradation After Traffic Recovery"* — users reported hotel search returning slow or no results after traffic recovered, even though monitoring dashboards still showed the system as healthy.
- **5-stage practice (no break):**
  - **T+00:** Upload `cloudthinker-kubeconfig.yaml` to CloudThinker, disable write access and open a chat session to get a cluster overview.
  - **T+05:** Write an Incident question that clearly states: *what is broken, who is affected, since when* — along with a list of **Blocked** resources (e.g. Secrets).
  - **T+10:** Build at least **2 competing hypotheses** that both fit the current data (e.g. *H1:* `search-api` pod was CPU-starved when traffic returned; *H2:* a new deployment of `search-api` reduced `CACHE_SIZE`).
  - **T+18:** Run the discriminating query and save the raw output (e.g. checking `search-api` CPU usage from 14:00 shows it stayed below 40% of its limit → H1 ruled out; checking Deployment history finds `search-api` revision 7 created at 14:02 had a reduced `CACHE_SIZE` → H2 retained).
  - **T+25:** Complete and submit the **Incident Report** in 5 sections: *(01) Incident question & scope*, *(02) Hypotheses (with ruling-out queries)*, *(03) Key evidence (Source, Scope, Time & Label)*, *(04) Mechanism (causal chain and unproven edges)*, *(05) Root cause vs Contributing factors*.

#### Share & Critique Session (20 minutes)

- Groups volunteered to present for **5 minutes** (**3 min** for the fault mechanism, hypotheses and ruling-out query; **2 min** Q&A with the room).
- The whole class compared approaches against the same Kubernetes cluster: why did different groups build different hypotheses and reach different evidence angles from the same access level.

### Key Takeaways

- **Falsification over Confirmation:** When investigating with AI, do not accept the Agent's first confident answer. Force the Agent to generate at least two opposing hypotheses, then design a query to **rule one out** rather than just collecting confirming evidence.
- **Date the Root Cause:** To identify something as the Root cause, you must prove its configuration changed over time (revision, timestamp). Every suspect that cannot be given a change date must honestly be classified as a Contributing factor.
- **Start from user impact, not dashboards:** A green dashboard does not mean there is no problem. Every investigation must start from the actual impact on end users.
- **Control Agent cost at the signal layer:** Alert noise reduction (dedup, rate limit, snooze, cascade suppression) is a prerequisite before bringing AI Agents into an automated on-call workflow.

### Event Experience

**Prove It - Day 02: INVESTIGATE** simulated an on-call incident response with 30 minutes of continuous pressure and no break.

The scenario of *"dashboard shows healthy but users are still experiencing errors"* — combined with the challenge of separating the Trigger (traffic recovery) from the Root Cause (the cache config deployment) — was the sharpest exercise in investigation thinking I had encountered so far.

The most practical skill gained: knowing how to configure safe read-only Kubernetes access (`get`, `list`, `watch`, no Secrets), how to interrogate an AI Agent to extract raw output as evidence, and how to structure a report that defends its conclusions. All of that fed directly into **Day 03: Prove It Arena**.

### Some Event Photos

![Prove It Day 02 - Photo 1](/fcj-workshop-nhat/images/prove_it_day02_1.jpg)
![Prove It Day 02 - Photo 2](/fcj-workshop-nhat/images/prove_it_day02_2.jpg)
