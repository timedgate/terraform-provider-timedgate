---
page_title: "timedgate_access_policy Resource - terraform-provider-timedgate"
subcategory: ""
description: |-
  Manages a time-boxed Quorum and Governance Access Policy in TimedGate.
---

# timedgate_access_policy (Resource)

Manages time-boxed access governance rules, M-of-N passkey approval quorum, Jira/Linear ticket verification, and PagerDuty on-call break-glass rules for a Vendor Group.

## Example Usage

```terraform
resource "timedgate_access_policy" "prod_quorum_policy" {
  name                 = "Prod 2-of-N Quorum + Jira Gate"
  vendor_group_id      = timedgate_vendor_group.data_contractors.id
  target_env_filter    = "production"
  ticket_required      = true
  verify_ticket_api    = true
  required_approvals   = 2
  pagerduty_breakglass = true
  max_duration_sec     = 3600
  clipboard_policy     = "paste_in_only"
}
```

## Schema

### Required

- `name` (String) Policy name.
- `vendor_group_id` (String) Vendor Group ID governed by this policy.

### Optional

- `approver_group_name` (String) Approver group label. Defaults to `"Security Approvers"`.
- `auto_approve_nonprod` (Boolean) Auto-approve non-production requests without waiting for manual review. Defaults to `false`.
- `clipboard_policy` (String) Session clipboard policy (`disabled`, `paste_in_only`, `bidirectional`). Defaults to `"disabled"`.
- `max_duration_sec` (Number) Maximum grant duration in seconds. Defaults to `7200`.
- `pagerduty_breakglass` (Boolean) Allow active PagerDuty on-call responders to self-elevate during live incidents. Defaults to `false`.
- `required_approvals` (Number) Number of distinct FIDO2 passkey approvals required (`1` or `2`). Defaults to `1`.
- `target_env_filter` (String) Environment matched by this policy (`production`, `staging`, `development`). Defaults to `"production"`.
- `ticket_required` (Boolean) Require an incident or change ticket ID on access requests. Defaults to `true`.
- `verify_ticket_api` (Boolean) Verify ticket existence and open status against Jira/Linear/ServiceNow API. Defaults to `false`.

### Read-Only

- `id` (String) Unique identifier of the access policy.
