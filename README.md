# Terraform Provider for TimedGate (`timedgate/timedgate`)

[![CI](https://github.com/timedgate/terraform-provider-timedgate/actions/workflows/ci.yml/badge.svg)](https://github.com/timedgate/terraform-provider-timedgate/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

Official Terraform and OpenTofu provider (Protocol v6, built on `terraform-plugin-framework`) for [TimedGate](https://timedgate.com) Zero-Custody Privileged Access Management.

Declaratively manage:
- `timedgate_connector_pool` (outbound-only VPC Connector pools and vault bindings)
- `timedgate_target` (SSH, Windows RDP, and read-only PostgreSQL targets using vault/SSH-CA URIs without storing secrets in Terraform state)
- `timedgate_vendor_group` (contractor, engineering, and sponsored agent groups)
- `timedgate_access_policy` (time-boxed approvals, 2-person quorum, Jira/Linear ticket verification, and PagerDuty break-glass)

## Usage

```hcl
terraform {
  required_providers {
    timedgate = {
      source  = "timedgate/timedgate"
      version = "~> 1.3.0"
    }
  }
}

provider "timedgate" {
  # Reads TG_API_KEY ("tg_live_...") and optional TG_API_URL from environment variables
}
```

See [`examples/main.tf`](./examples/main.tf) and [`docs/`](./docs/) for complete resource reference.

## Related Open-Source Repositories

- [`timedgate/timedgate`](https://github.com/timedgate/timedgate): Apache-2.0 `tg` CLI (`tg ssh`, `tg db`, `tg mcp`), VPC Connector, Postgres v3 wire firewall, `mvdan.cc/sh` AST shell guard, and Helm chart.

## License

Apache License 2.0. See [`LICENSE`](./LICENSE).
