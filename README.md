# terraform-hcloud-snapshot

> Keep the last N snapshots, and never let the retention rule eat the newest one.

**Status:** 🚧 In development

## Overview

Terraform module that manages Hetzner Cloud server snapshots and a retention policy, deleting snapshots past a keep-count while refusing to drop the most recent one.

## Features

- Creates `hcloud_snapshot` resources for one or more servers, with a description carrying the source server and timestamp
- Keep-count retention that sorts by creation time and prunes only the tail
- Hard refusal to delete the most recent snapshot for a server, whatever the keep-count is set to
- Dry-run output listing exactly which snapshot IDs a real apply would delete
- Label-based selection, so retention applies only to snapshots this module created
- Outputs snapshot IDs per server for use as an image in the server module

## Stack

Terraform + the hetznercloud/hcloud provider.

## Usage

```hcl
module "snapshots" {
  source = "github.com/moveeeax/terraform-hcloud-snapshot"

  servers = {
    "db-01"  = module.db_server.id
    "app-01" = module.app_server.id
  }

  keep_count  = 7
  description = "nightly"

  labels = {
    managed_by = "terraform-hcloud-snapshot"
  }
}
```

## License

MIT
