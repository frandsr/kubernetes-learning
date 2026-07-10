# Notes — teaching preferences & working memory

## Learner preferences
- **Concept first, then practice.** Always explain the model before drilling commands.
- Learns for **real-world operation at work**, not certification. Keep lessons grounded in
  "what you'll actually do day-to-day."
- Short lessons, one tangible win each.

## What's been taught
- Lesson 01 — the reconciliation model (declarative loop, controllers, Pod→ReplicaSet→Deployment
  nesting, why deleted Pods come back). Includes a 3-question self-check quiz.
- Lesson 02 — reading a live cluster: the four read-only verbs (get/describe/logs/events),
  logs-vs-describe distinction, labels/selectors as the glue, Service→Endpoints tracing,
  empty-Endpoints diagnosis. Hands-on on Killercoda + "extra credit" relabel experiment.
- Lesson 03 — safe changes: rolling update mechanics (new ReplicaSet, gradual shift),
  old ReplicaSets as undo history, the ritual (set image → rollout status → describe → undo),
  hands-on break-it-on-purpose with ImagePullBackOff rescue.
- Reference 01 — Glossary (living doc, v2: added Event, Endpoints, Rollout/revision).

## To find out (will sharpen future lessons)
- Which platform does their work cluster run on? (EKS / GKE / AKS / self-hosted) → tailors
  networking + Ingress lessons.
- What do their apps look like? (stateless web / stateful / jobs)
- Do they have `kubectl` access to a real cluster, or should I lean on Killercoda/minikube?

## Planned arc
1. ✅ Reconciliation model (mental unlock)
2. ✅ Reading a live cluster: get / describe / logs; trace Service → Pod via labels
3. ✅ Making a safe change: edit Deployment, rollout, rollback
4. Config & secrets injection ← NEXT (wait for learner to do lessons 2-3 hands-on first)
5. Networking: Service types → Ingress → request path from outside
6. Health probes + resource limits (why Pods restart / get evicted)
7. Checkpoint: re-evaluate mission → Helm / StatefulSets / RBAC or CKA track

## Publicación (acceso móvil)
- Sitio en vivo: **https://frandsr.github.io/kubernetes-learning/** (GitHub Pages, repo público).
- Repo: https://github.com/frandsr/kubernetes-learning · cuenta `frandsr` (personal).
- `index.html` es el índice del sitio — actualizarlo al agregar lecciones nuevas.
- **Para actualizar el sitio tras crear/editar una lección:**
  `git add -A && git commit -m "..." && git push` → Pages re-buildea solo en ~1-2 min.

## Style notes for lessons
- Beautiful, print-friendly HTML. Cite trusted sources inline. Always recommend one primary source.
- Always include the "ask your teacher" reminder. Always link glossary + next lesson.
