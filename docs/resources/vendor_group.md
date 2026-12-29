---
page_title: "timedgate_vendor_group Resource - terraform-provider-timedgate"
subcategory: ""
description: |-
  Manages a Contractor, Engineer, or Vendor Group in TimedGate.
---

# timedgate_vendor_group (Resource)

Manages a Contractor, Engineer, or Vendor Group used to scope access policies.

## Example Usage

```terraform
resource "timedgate_vendor_group" "data_contractors" {
  name        = "External Analytics Consultants"
  description = "Read-only SQL and audited SSH maintenance contractors"
}
```

## Schema

### Required

- `name` (String) Name of the group.

### Optional

- `description` (String) Optional group description.

### Read-Only

- `id` (String) Unique identifier of the group.
