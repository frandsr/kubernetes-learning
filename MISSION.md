# Mission

## Why I'm learning Kubernetes

My team already runs on Kubernetes. I need to **operate it competently day-to-day** —
read what's deployed, understand why things behave the way they do, debug problems, and
make changes with confidence. The goal is fluency for real work, **not** passing a
certification exam.

## Where I'm starting

- I've run some `kubectl` commands and followed tutorials, but **it hasn't stuck**.
- The commands feel like memorized incantations — the underlying **mental model hasn't clicked yet**.
- I'm comfortable as a developer; infrastructure/ops is the less familiar part.

## Definition of success (basic → medium)

I'll consider myself at a solid "medium" level when I can, without hand-holding:

1. Explain *why* Kubernetes does what it does (the reconciliation model), not just *what command to type*.
2. Read a running cluster: `get` / `describe` / `logs` across Pods, Deployments, Services, ConfigMaps.
3. Trace a request from outside the cluster down to a container (Ingress → Service → Pod).
4. Debug a broken deployment from `describe` output and events.
5. Make a safe change: edit a Deployment, roll it out, watch it, and roll it back.
6. Understand config & secrets injection, health probes, and resource limits.

## Learning preferences

- **Concept first**, then practice. I want the model explained before I drill commands.
- Short lessons with a single tangible win I can build on.

## Notes

- Mission established 2026-06-10. Revisit once I can comfortably operate Deployments + Services
  to decide whether to push toward Helm / StatefulSets / RBAC or a CKA-style track.
