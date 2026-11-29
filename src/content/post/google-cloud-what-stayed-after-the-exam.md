---
title: "Google Cloud: What Stayed After the Exam"
description: "Roughly 100 hours, 720 flashcards, and a Google Cloud exam: what I learned, what wasted time, and why I kept only 120 cards."
publishDate: "2026-11-29T09:01:14Z"
tags: ["learning", "cloud", "ai", "career", "reflection", "decision-making"]
hidden: false
---

In my [revised AI career roadmap](/posts/strategic-ai-career-roadmap-v2/), I put cloud competence on the list for a practical reason. If I want to build something for myself, I need to be able to deploy and run it without turning the infrastructure into a separate project.

I am not going to build a data center and install OpenShift every time I have an idea.

Most of my platform experience came from on-premises environments, OpenShift, and Kubernetes. I wanted cloud to become another environment I could use comfortably: choose the services, connect the pieces, deploy something, and understand what I was doing. It would also give me a foundation for exploring cloud AI and ML services later.

I chose Google Cloud because I had already started learning it twice over the previous six years and never finished. This time I wanted to close the loop.

Learning was the main objective. But there was also an exam voucher through Partner Certification Kickstart, and I am not going to pretend that a little vanity played no part. A "free" certification at the end of work I wanted to do anyway was an attractive bonus. Google Cloud Associate Cloud Engineer gave the process a structure and a finish line.

On November 25, I passed the exam easily. Getting there took considerably more time than I had intended.

The useful record of this block is what I learned along the way, why it became so expensive in hours, and what I decided to keep once the exam was over.

## A Finite Task Meets My Approach to Learning

I spent roughly 100 hours working through the official learning path, labs, documentation, practice questions, and the technical detours they triggered. I took the material seriously because I wanted to learn it properly. If something did not make sense, I stopped and investigated rather than clicking through to the next module.

The original path was advertised at roughly 65 hours. With videos at double speed, I had expected the core work to take closer to 50. In practice, studying carefully, doing the labs, making flashcards, and following the gaps took roughly twice my original time budget.

Google also managed to complicate the process. While I was already working through the path, its advertised duration jumped from roughly 65 hours to around 130. An advanced, 72-hour GKE course, *Manage Scalable Workloads in GKE*, appeared, while modules covering Cloud Run, database selection, and AI infrastructure disappeared.

This mattered because completing the path was tied to an exam voucher within a fixed program window. Changing the requirements underneath people already doing the work is a poor way to run that program. Shame on Google for that.

After emails and discussions, support acknowledged an "inadvertent error." They confirmed that the GKE course would be removed and the missing modules restored. This was a mistake they rolled back, rather than a deliberate expansion of what candidates were expected to learn.

The material itself also needed tighter quality control. In my notes, I counted at least six substantially outdated statements, six factual errors or contradictions, and three problems with the path or labs. The foundation was useful, but I spent too much time checking whether something was wrong in my understanding or wrong in the material.

I find it difficult to encounter a gap, recognize it as a gap, and then move on because it is outside the exam scope. I want to understand why something works. A service description becomes a question about the underlying architecture. That question exposes another concept I only half understand. There goes the afternoon.

I still struggle to put a sensible boundary around that process. Thoroughness produces depth, but it also consumes time I had allocated to something else. Calling it diligence does not make the opportunity cost disappear.

## The Side Quests Were a Large Part of the Value

Working through another vendor's platform was useful in itself. I could compare approaches and see how Google solves problems I already knew from other environments. It also exposed concepts I had encountered for years without ever examining carefully enough.

Several areas deserved those detours:

- **Messaging and application communication.** I spent more time on messaging systems and clarified the differences between polling, Server-Sent Events, and WebSocket. I wanted a more coherent picture of how applications exchange information and how clients receive updates.
- **Identity and security.** I had gaps in OAuth 2.0 and OpenID Connect that I should have closed earlier. Authentication and authorization became much clearer. I also sorted out TLS, the older SSL terminology, and mTLS, including how to think about them within the networking stack and the OSI model.
- **Reliability and observability.** SLI, SLO, SLA, alerting quality, observability, telemetry, application profiling, and load balancing received more deliberate attention. These were familiar terms, but I wanted the relationships between them to be more precise.
- **Databases.** I went deeper into key-value, document, wide-column, and graph models, as well as transactions, ACID, OLTP, OLAP, and HTAP. This became one of the more substantial branches of the whole exercise. I wanted to understand the workload and trade-offs behind a database choice, beyond recognizing a product name.
- **Data processing and infrastructure.** I clarified batch versus streaming in data pipelines, got an initial look at Apache Beam and Apache Spark, and spent more serious time with Terraform.
- **Accelerators and their ecosystem.** I explored some GPU and TPU fundamentals: ALUs, MXUs, multiply-accumulate operations, systolic arrays, XLA, and JAX. This was introductory work, but it gave me a better map of concepts relevant to AI infrastructure.

I came away with different levels of understanding across those subjects. Some gaps closed properly. Others became clearer questions for future work. An introduction to Spark does not make me a data engineer, and a detour through systolic arrays does not qualify me to design accelerators.

Still, the overall picture became more connected. That matters when working with AI platforms, where infrastructure, identity, data, networking, and application behavior keep meeting in the same system.

## 720 Flashcards In, 120 Kept

During preparation, I created around **720 Anki flashcards**. By my standards, that is a ridiculous number for one learning block.

After passing, I reduced the active set to roughly **120**.

The 720 cards supported exam preparation. The 120 I kept are mostly general industry knowledge that I strengthened along the way: concepts I expect to reuse across platforms and projects. That is the part of this exercise I am very happy with.

The ratio also says something less flattering about certification. Preparing for the exam meant memorizing a lot of Google-specific detail that I had little reason to keep afterward. Product trivia, command parameters, and other exam crap can consume a surprising share of the effort.

That detail may matter when I am using a particular service. I can look it up then. Keeping hundreds of cards in rotation indefinitely would turn a completed exam into a recurring tax on my time.

The 120 remaining cards are a much better record of what I actually wanted to gain from the work.

## The Mock Exams Nearly Talked Me Out of Taking the Real One

After working carefully through the official path, I tried Udemy mock exams from an author whose credentials gave me reason to trust the material. My first score was **42%**. Roughly half the material felt unfamiliar, and I nearly postponed the real exam.

It reminded me of technical interviews. Some interviewers ask sensible questions to check your understanding and reasoning. Others seem determined to prove something. They dig out obscure details and contrived questions until the candidate feels small. Your assessment of your own competence can depend far too much on who happens to be across the table.

Those mocks felt like the second kind: elaborate scenarios, obscure details, and specific command parameters. A competition to find something the candidate would not remember.

Google's actual exam felt like the first kind. Reasonable questions about what services do, when to use them, and how to approach a problem. I could reason toward an answer without recalling some particular command flag.

I passed easily. The mocks had made me doubt whether I should even attempt it. That is a serious calibration failure, however impressive the author's credentials look.

## Closing the Block

I am glad I did this. I understand Google Cloud better, have a broader view beyond my usual platform environment, and closed several gaps that would have followed me into future work.

I also spent too long on it. Both conclusions belong in the record.

The next step is to use that knowledge in systems I build and operate. Prometheus is another longstanding gap I want to close through actual use. I am not extending this into a sequence of increasingly advanced cloud certifications.

This block already gave me enough to work with: a passed exam, about 120 cards worth maintaining, and a much clearer understanding of several things I had previously known only in pieces.
