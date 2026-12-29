---
page_title: "TimedGate Provider"
description: |-
  Declaratively manage TimedGate Zero-Custody PAM Connector Pools, SSH/RDP/PostgreSQL Targets, Vendor Groups, and Quorum Access Policies.
---

# TimedGate Provider

The TimedGate provider manages outbound-only VPC Connector Pools, SSH/RDP/PostgreSQL targets, contractor/engineer groups, and time-boxed quorum access policies on [TimedGate](https://timedgate.com).

Target credentials never pass through Terraform or TimedGate Cloud: `timedgate_target` stores only in-VPC vault URIs (`aws-sm://`, `vault://`, `gcp-sm://`, `az-kv://`, `op://`, `k8s-secret://`) or ephemeral OpenSSH User CA principals (`ssh-ca://ephemeral/<principal>`).

## Example Usage

```terraform
terraform {
  required_providers {
    timedgate = {
      source  = "timedgate/timedgate"
      version = "~> 1.3.0"
    }
  }
}

provider "timedgate" {
  # Recommended: export TG_API_KEY="tg_live_..." in CI
}
```

## Schema

### Optional

- `api_key` (String, Sensitive) Scoped Service Account API Key (`tg_live_*`). Defaults to the `TG_API_KEY` environment variable.
- `api_url` (String) TimedGate Control Plane URL. Defaults to `TG_API_URL` or `https://api.timedgate.com`.
