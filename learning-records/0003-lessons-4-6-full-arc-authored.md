# 0003 — Lessons 4–6: the full core arc, authored ahead of practice

**Date:** 2026-07-11
**Status:** Active

## Context

Learner explicitly asked to "implementa todas las lecciones faltantes" — build every remaining
lesson of the planned arc now. Built Lessons 4 (Config & Secrets), 5 (Networking), and
6 (Probes & Resources), closing the core curriculum mapped to the mission's six success criteria.

## Deliberate trade-off (flag for future sessions)

This batch-authoring **outpaces the ZPD pacing** the teach method prefers: the learner has read
Lesson 1 but has NOT yet confirmed doing any hands-on (Lessons 2–6 practice is pending). Risk:
reading six lessons ≈ illusion of competence without skills.

**Mitigations built in:**
- Every lesson's hands-on reuses prior lessons' skills (L3 debugging uses L2 describe/Events;
  L4 gotcha resolves via L3 rollout restart; L6 failures are read with L2 reflexes).
- Lesson 6's nextbox is a checkpoint gate: learner must do hands-on 4–6 and say "checkpoint",
  where we run retrieval practice against the six mission criteria before any new track.

## Curriculum decisions

- **L4:** the ConfigMap-doesn't-update gotcha is the centerpiece (most common real-world confusion);
  "config change = rollout" ties it to L3. Base64 ≠ encryption stated bluntly with a decode demo.
- **L5:** taught as a hop-by-hop trace (mission criterion #3). Killercoda lacks an ingress
  controller, so Ingress is practiced as YAML reading + a "trace a real ingress at work" exercise —
  arguably more mission-relevant than a sandbox ingress anyway.
- **L6:** probes answer the question L3 planted ("Ready according to whom?"). The
  liveness-on-dependency anti-pattern gets a danger callout (restart storms). Hands-on causes
  all three failure signatures on purpose (liveness restart, OOMKill, unschedulable Pending).

## Still unanswered (ask at checkpoint)

- Work platform (EKS / GKE / AKS / self-hosted) — matters for Ingress/LB specifics.
- Whether learner has kubectl access at work (several lessons include "at work" exercises assuming yes).
- Which lessons' hands-on were actually completed.

## Next

Checkpoint session: retrieval quiz across the six criteria → update MISSION.md (possibly a new
mission for the "medium+" tier) → choose next track (Helm / RBAC / StatefulSets / observability / CKA).
