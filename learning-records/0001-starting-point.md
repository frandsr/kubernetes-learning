# 0001 — Starting point

**Date:** 2026-06-10
**Status:** Active

## Context

First session. Established the mission via a short intake. The learner's team already runs
on Kubernetes; the goal is day-to-day operational fluency, not certification.

## Key insight driving the curriculum

The learner has *already* run `kubectl` and done tutorials, but **it didn't stick**. This is
the diagnostic signal: the problem is **not** a lack of command exposure — it's that the
**declarative reconciliation model hasn't clicked**. Commands without the model feel like
memorized incantations, which is exactly what the learner reported.

Therefore the first lesson is **concept-first on the reconciliation loop and the object
hierarchy** (Pod → ReplicaSet → Deployment → Service), not a command drill. Everything else
builds on this. Get the model to lock in, and prior command knowledge will suddenly cohere.

## Zone of proximal development

- Knows: containers/Docker basics, has typed `kubectl get/describe`, understands "YAML describes things."
- Does NOT yet have: a working mental model of *why* the cluster self-heals, what a controller is,
  how the objects nest, and why "desired state vs actual state" matters.
- Next stretch: the reconciliation loop as the unifying idea.

## Decisions

- Teach concept-first per stated preference.
- Build a glossary reference doc early — K8s is nomenclature-heavy and consistent terms matter.
- Lesson 1 = mental model. Lesson 2 (planned) = reading a live cluster with get/describe/logs.

## Open questions to revisit

- Which managed platform does their work use (EKS / GKE / AKS / self-hosted)? Tailor networking
  + Ingress lessons once known.
- What do their apps look like (stateless web services? stateful? jobs?)?
