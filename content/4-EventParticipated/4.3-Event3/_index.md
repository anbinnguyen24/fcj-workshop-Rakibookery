---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: "First Cloud AI Journey Community Day"

### Event Objectives

- Learn from speakers coming from both businesses and fellow interns in the FCAJ program.
- Explore practical topics around AI-assisted development, serverless architecture, async systems and open source.
- Learn how to study AWS effectively through the experience of people who started just a few weeks earlier.

### Event Highlights

#### Building a Software Factory with AI

**Henry Duc Bui, Head of Engineering at Cloudthinker**, shared his experience integrating AI across the full software development lifecycle. The number he gave was striking: a team of around 5–6 people completed nearly **3,000 merge requests in one month** — about 100 per day — roughly three times the previous month, with most of it done by AI.

He grouped companies into three categories: startups still hesitant to invest in AI, big tech firms cautious about AI breaking their systems, and companies spending around **$200–400 per employee** on AI subscriptions. His key point was that once token cost is no longer the bottleneck, the problem shifts from cost optimization to maximizing team output.

#### AWS Lambda Web Functions

This session introduced Lambda's native HTTP support and **128-request concurrency**, which changes how serverless web applications are designed. There was a live performance comparison between Lambda and Docker on EC2/ECS, which was useful for understanding when to use each.

#### Amazon SQS and Async Systems

This session explained why modern systems need asynchronous processing and how SQS helps decouple components. It connected directly to what I had been studying in Week 7, so it was easy to follow.

#### An Intern's AWS Journey — Tran Minh Tuan

This was the most practical session for me. **Tran Minh Tuan**, a student from FPT University, shared his AWS learning path after 1.5 months of a 3-month internship.

Three resources he recommended:
- **AWS Study Group**: step-by-step labs in Vietnamese, good for getting started.
- **AWS Skill Builder**: Cloud Practitioner with 13 modules, Cloud Quest and Builder Labs.
- **AWS Builder Center**: community, blog posts, hackathons and the Student Builder group.

Suggested path: build a foundation on Skill Builder → practice labs → record errors → build a small project → write a post on Builder Center.

The most important tip he gave: **always clean up resources after every lab**. Someone in his group forgot to clean up, used up $200 in credits and ran up a bill of around **$760 in one week**. After hearing that, I finally understood why every workshop ends with a cleanup section.

#### Open Source

The final session walked through making a first open source contribution from scratch and building a habit of contributing regularly. I had never thought about this before, so it opened up a direction I want to explore later.

### Key Takeaways

- The AWS learning path does not need to be complicated: Skill Builder → labs → project → write about it.
- Cleaning up resources after every lab is a mandatory habit, not optional.
- AI increases productivity the most when integrated into the whole workflow, not just used for writing code.
- SQS and Lambda are two services worth practicing more deeply after this event.

### Applying to Work

- Follow the path Tuan suggested: practice labs, record errors, then write about it.
- Clean up AWS resources after every practice session to stay in control of costs.
- Look further into Lambda Web Functions for the group project.
- Try using AI at more stages of the work process, not just when writing code.

### Event Experience

Community Day felt different from Event 1 and 2 because the speakers were not only industry professionals — some were interns just like me. That made the content feel closer to the problems I was actually dealing with.

The session I found most valuable was Tuan's. When someone sharing is only a few weeks ahead of you, what they say is specific and immediately usable. The story about the $760 bill will probably stick with me longer than any AWS Cost Management lab.

### Some Event Photos

![First Cloud AI Journey Community Day - Photo 1](/fcj-workshop-nhat/images/fcaj_community.jpg)
![First Cloud AI Journey Community Day - Photo 2](/fcj-workshop-nhat/images/aws_builder.jpg)
