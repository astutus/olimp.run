---
title: "Closing the Observability Gap: Prometheus PCA"
description: "Three weeks of focused study, a 93% first-attempt PCA result, and another technical gap closed on my roadmap."
publishDate: "2026-12-22T15:23:55Z"
tags: ["prometheus", "observability", "ai", "learning", "career"]
hidden: false
---

On December 21, 2026, I passed the Prometheus Certified Associate (PCA) exam on my first attempt with a score of **93%**.

Another piece of the puzzle in my [Strategic AI Career Roadmap V2](/posts/strategic-ai-career-roadmap-v2/) is in place.

## The Gap

Working with OpenShift for years, I was certainly not new to Prometheus or metrics. I could read dashboards, interpret metrics and use them when troubleshooting. But much of that interpretation was intuitive, and I knew there were gaps in my understanding.

Working more closely with AI/ML workloads and OpenShift AI made those gaps increasingly obvious. Understanding how to observe the behavior of a system is just as important as understanding how to deploy it.

I wanted to understand the entire path from application instrumentation to the decisions made based on the data.

## Three Weeks of Focused Work

I started on November 29. The process was familiar by now: study, hands-on labs, Anki flashcards, repetition, mock exams, and another round of work wherever my understanding was incomplete.

I focused on the following areas:

- Instrumentation, exporters, metric types, labels and cardinality.
- The Prometheus data model, scraping, service discovery, relabeling and TSDB.
- PromQL, particularly vector matching, aggregation, histograms and quantiles.
- Grafana dashboards, recording rules, alerting rules and Alertmanager.

The biggest shift in my understanding was the time dimension of PromQL. The distinction between instant and range vectors, evaluation timestamps, lookback, offsets, and aggregation across series versus aggregation over time changed how I think about queries.

A syntactically correct query can produce a perfectly plausible graph while answering a completely different question from the one I intended to ask.

That is exactly the kind of gap I wanted to eliminate.

I worked through five mock exams and documented numerous technical issues in the course material itself. After passing the exam, I went back through roughly 250 flashcards, filtering them down to the knowledge I actually want to carry forward.

## Another Piece in Place

I chose the certification because it gave me a structured learning path, a measurable result and an independent check on the work I had put in.

But the more certifications I complete, the more one particular aspect bothers me: the exam syllabus is not necessarily the optimal learning syllabus.

Alongside genuinely valuable knowledge, there is always a certain amount of material I would never deliberately spend time learning. Details I would look up in seconds if I ever needed them, yet have to temporarily store in my head simply to reproduce them on exam day.

The real cost is not the exam fee. It is the time I spend memorizing things of little practical value instead of going deeper into the things that matter.

That trade-off is becoming increasingly difficult for me to justify.

I still value the structure and the verification. I am increasingly questioning the overhead.

I put the gap on my roadmap in October, turned it into a concrete learning objective, and spent the last three weeks working toward it.

Daily grind. Another item crossed off the roadmap.

Now back to building.
