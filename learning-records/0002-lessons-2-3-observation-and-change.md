# 0002 — Lessons 2–3: observation before change

**Date:** 2026-07-09
**Status:** Active

## Context

Learner completed Lesson 1 (reconciliation model) and asked to continue ("arranca las siguientes
lecciones"). Built Lessons 2 and 3 together as a pair because they form one arc: **you must be able
to read a cluster before you can change one safely** — and Lesson 3's debugging step deliberately
exercises Lesson 2's skills (describe → Events → ImagePullBackOff).

## Curriculum decisions

- **Lesson 2 = observation only.** All four verbs (get/describe/logs/events) are read-only, so the
  learner can practice on their WORK cluster risk-free — directly serving the mission. The
  logs-vs-describe distinction ("your app talking" vs "Kubernetes talking") is the load-bearing idea.
- **Labels/selectors taught in Lesson 2, not deferred to networking.** The empty-Endpoints diagnosis
  is the most common real outage a beginner can actually solve; it also closes the loop Lesson 1
  opened ("how does anything find disposable Pods?").
- **Lesson 3 teaches the failure case as the centerpiece.** The hands-on deliberately breaks a
  rollout (nonexistent image) so the learner *feels* the safety property: stalled rollouts don't
  take down old Pods. Wisdom nugget: `apply` returning ≠ deployed; `rollout status` is how you
  stay for the ending.
- Hands-on grounded in Killercoda (no confirmation yet that learner has kubectl access at work).

## Signals to watch next session

- Did the learner actually do the Killercoda exercises, or only read? If only read, make Lesson 4
  open with a 3-minute retrieval practice (redo the break-and-rescue) before new content.
- Still unanswered: work platform (EKS/GKE/AKS/self-hosted) and app shapes. Ask again before the
  networking lesson (5) — Ingress details diverge by platform.

## Next

Lesson 4: ConfigMaps & Secrets — env vars vs mounted files, why config changes are also rollouts.
Then probes + resources (5/6 order can swap based on learner questions).
