---
page_title: "timedgate_connector_pool Resource - terraform-provider-timedgate"
subcategory: ""
description: |-
  Manages an outbound-only VPC Connector Pool in TimedGate.
---

# timedgate_connector_pool (Resource)

Manages a VPC Connector Pool in TimedGate, defining the secret vault backend, local TTL ceiling, and allowed private CIDR ranges that Connectors in this pool may dial.

## Example Usage

```terraform
resource "timedgate_connector_pool" "eks_prod" {
  name                = "eks-us-east-prod"
  preferred_relay     = "us-east-1"
  vault_provider      = "ssh_ephemeral_ca"
  vault_secret_prefix = "timedgate/"
  local_max_ttl_sec   = 14400
  allowed_cidrs       = ["10.20.0.0/16"]
}
```

## Schema

### Required

- `name` (String) Human-readable name for the Connector Pool.

### Optional

- `allowed_cidrs` (Set of String) Private CIDRs this Connector Pool is permitted to dial. Defaults to `["10.0.0.0/8"]`.
- `local_max_ttl_sec` (Number) Maximum session TTL enforced locally by the Connector in seconds. Defaults to `14400`.
- `preferred_relay` (String) Preferred regional relay (`us-east-1`). Defaults to `"us-east-1"`.
- `vault_provider` (String) In-VPC credential source (`aws_secrets_manager`, `ssh_ephemeral_ca`, `hashicorp_vault`, `gcp_secret_manager`, `azure_key_vault`, `onepassword_connect`, `kubernetes_secrets`). Defaults to `"aws_secrets_manager"`.
- `vault_secret_prefix` (String) Required secret path prefix enforced inside the VPC Connector. Defaults to `"timedgate/"`.

### Read-Only

- `id` (String) Unique identifier of the Connector Pool.
