# Security Model

## Implemented controls

- Default server binding is `127.0.0.1`; it is not exposed to other hosts unless the operator changes `--host`.
- Static file resolution decodes URL paths, rejects `..`, resolves canonical paths and verifies the result remains under `web/`.
- JSON request bodies are capped at 1 MiB and must decode to an object.
- Write-capable state transitions stop at `awaiting_approval`.
- Remediation, execution and verification are different Agent identities.
- Audit events form a recalculable SHA-256 forward chain.
- JSON persistence uses atomic replacement.
- Browser rendering uses `textContent` and DOM construction rather than injecting API text as HTML.
- Responses set `nosniff`, frame denial and no-referrer headers.

## Agent permissions

| Role | Read evidence | Propose change | Execute | Verify | Approve |
|---|---:|---:|---:|---:|---:|
| Commander | yes | no | no | no | no |
| Evidence | yes | no | no | no | no |
| Diagnosis | yes | no | no | no | no |
| Remediation | yes | yes | no | no | no |
| Execution | required context only | no | yes | no | no |
| Verification | baseline and candidate | no | no | yes | no |
| Human | visible | review | authorize | observe | yes |

## Deployment requirements

- When binding to `0.0.0.0`, place ProofOps behind an authenticated HTTPS gateway; the local MVP does not bundle Internet-facing authentication.
- Configure AgentTeams/Higress `allowedConsumers` or equivalent MCP tool allowlists per Worker; prompt instructions are not a permission system.
- Keep provider keys and repository credentials in the gateway, never in Worker manifests or Skill packages.
- Replace `HOST`, `PORT` and `MODEL_NAME` placeholders before applying the AgentTeams resources.
- Real deployment adapters must use short-lived credentials, explicit idempotency keys, scoped rollback points and environment allowlists.

## Residual work

- Add gateway authentication tests and per-Worker tool scopes before any shared-network deployment.
- Export audit traces to an OpenTelemetry collector and sign release artifacts.
- Add dependency and container image scanning when third-party runtime dependencies are introduced.
