---
page_title: "timedgate_target Resource - terraform-provider-timedgate"
subcategory: ""
description: |-
  Manages an SSH, RDP, or PostgreSQL target in TimedGate using external Vault or Ephemeral SSH-CA references.
---

# timedgate_target (Resource)

Manages an SSH, Windows RDP, or PostgreSQL target routed through a TimedGate VPC Connector Pool. Only vault URIs or ephemeral SSH CA references are stored (`secret_ref`), never plaintext passwords or private keys.

## Example Usage

```terraform
resource "timedgate_target" "prod_rds_analytics" {
  pool_id      = timedgate_connector_pool.eks_prod.id
  name         = "prod-rds-postgres-replica"
  environment  = "production"
  protocol     = "postgres"
  host         = "10.20.8.40"
  port         = 5432
  secret_ref   = "aws-sm://us-east-1/timedgate/prod-rds-readonly"
  db_read_only = true
  max_ttl_sec  = 7200
}
```

## Schema

### Required

- `host` (String) Private hostname or IP dialable from the Connector's VPC.
- `name` (String) Display name of the target.
- `pool_id` (String) Connector Pool ID that routes to this target.
- `port` (Number) TCP port (`22` for SSH, `3389` for RDP, `5432` for PostgreSQL).
- `protocol` (String) Target protocol (`ssh`, `rdp`, or `postgres`).
- `secret_ref` (String) In-VPC Vault URI or `ssh-ca://ephemeral/<principal>` reference.

### Optional

- `ai_auditor_enabled` (Boolean) Enable post-session AI risk summary for this target. Defaults to `true`.
- `auto_kill_critical` (Boolean) Immediately terminate sessions on critical AST shell or SQL wire violations. Defaults to `false`.
- `cert_fingerprint` (String) Optional pinned SHA-256 certificate fingerprint for upstream TLS verification.
- `clipboard_policy` (String) Browser clipboard DLP policy (`disabled`, `paste_in_only`, `bidirectional`). Defaults to `"disabled"`.
- `db_read_only` (Boolean) Enforce PostgreSQL v3 wire-level read-only firewall (`pgproxy`). Defaults to `false`.
- `environment` (String) Environment tag (`production`, `staging`, `development`). Defaults to `"production"`.
- `max_ttl_sec` (Number) Maximum session duration in seconds. Defaults to `3600`.
- `ssh_ca_principal` (String) Override Linux principal minted in ephemeral OpenSSH User CA certificates.

### Read-Only

- `id` (String) Unique identifier of the target.
