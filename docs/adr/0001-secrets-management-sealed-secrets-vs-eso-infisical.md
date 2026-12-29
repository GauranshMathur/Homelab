---
status: proposed
date: 2026-12-28
---

# Secrets management: stay on Sealed Secrets, or move to ESO (+ Infisical)

App secrets today live in git as git-crypt `<name>.secret.yaml` files sealed with `kubeseal`. Changing one takes edit → seal → commit → push → ArgoCD sync. We looked at moving the secret *values* out of git into an external store, so git holds only a pointer and edits happen in a UI. **Not decided yet.** Current leaning: if we move at all, use **External Secrets Operator with Infisical as the backend**, one app at a time (n8n first), and keep Sealed Secrets for the bootstrap credential.

## Considered Options

- **Stay on Sealed Secrets.** It works, needs nothing new running, and secrets are versioned in git. Downside: every change takes the seal/commit/sync routine, and there's no audit log or web UI.
- **ESO + Infisical** (leaning). ESO has an official Infisical provider (`spec.provider.infisical`, `universalAuthCredentials`). Per-app `ExternalSecret`s stay the same if we later swap the backend: only the `SecretStore` changes.
- **Infisical's own operator** (`InfisicalStaticSecret`, v1beta1; `InfisicalSecret` v1alpha1 is deprecated). Rejected in favour of ESO: it only works with Infisical, so leaving Infisical would mean rewriting every per-app CRD.
- **ESO + AWS Parameter Store.** The January 2026 plan (`docs/legacy-memories/external_secrets_operator_implementation_plan.md`). About $0, nothing to host, but no friendly UI and the values live in AWS.
- **Infisical Cloud vs self-hosted.** Self-hosting needs Postgres (CNPG) + Redis and ~500m CPU / up to 2Gi per replica. That's costly on 8 GB nodes that already run near their CPU-request limit. Plan was to try Cloud first.

## Consequences

- Sealed Secrets never fully goes away: the Infisical machine-identity `clientId`/`clientSecret` (and, if self-hosted, Infisical's own `ENCRYPTION_KEY` + DB URI) must exist before ESO can fetch anything.
- `ENCRYPTION_KEY` must be backed up **outside the cluster**. Without it a restored Infisical DB can't be decrypted.
- ESO copies values into native K8s Secrets, so running apps survive an Infisical outage. A full cluster rebuild, though, now depends on the secrets backend being reachable first.
- Sealed Secrets and ESO can run side by side, so the move can happen one app at a time.
