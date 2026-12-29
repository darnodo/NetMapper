# Data model: Cisco IOS-XE management and routing families

No new table, no migration, no new family, no new field. Rows are stored as observations of the
existing families, with the shapes of `internal/fact`.

## Schema changes

All are vendor-neutral and approved (see [plan](plan.md), spec amendments).

| Change | Where | Why |
| ------ | ----- | --- |
| `ASN` field rule on `bgp_peers.peer_as` and `bgp_peers.local_as`: asdot `X.Y` becomes `X*65536+Y`; a plain integer is kept | `internal/fact` (rule), the parser (conversion) | IOS-XE prints asdot when configured so; without it every such device is `parse_failed` (research R12) |
| `http` and `restconf` added to `management_apis.api` | `internal/fact`, fact-families contract | IOS-XE HTTP, HTTPS and RESTCONF have no value today (research R9) |
| Temporary join key (`_name` map target), `pack_schema: 4` | `internal/pack`, `internal/parse` | Links rows of two steps on a value that is not a field; removed before validation, never stored (research R18) |

## Pack data

| Entity | What it is | Rules |
| ------ | ---------- | ----- |
| Recipe | `packs/cisco_iosxe/recipes/<family>.yaml`, one implementation | `versions: '>=17.6'`; commands start with the `show` prefix; filters as in the [contract](contracts/cisco-iosxe-families.md) |
| Template | `packs/cisco_iosxe/templates/<command>.textfsm` | skips `exec prompt timestamp` lines; an unknown line is an error |
| Recording | `packs/cisco_iosxe/testdata/hw/<alias>_<template base>.raw` | anonymised; named `_empty` when it gives no row; `_invalid_empty` when refused; `_rejected_empty` when the template must raise on it |
| Written output | the same, for an output no device recorded | legacy-host count, C9200 OSPF configuration, and any case the lab cannot produce; listed in the pack README (spec FR-008) |
| Rebuilt recording | the same, made by applying the recipe's filter to recorded configuration lines | listed in the pack README (spec FR-013) |
| Expected rows | `<alias>_<family>.facts.yml` next to the recordings, with `version:`, `status:` and `rows:` | `version` picks the implementation (research R4) |
| Template sample | `<name>.raw` + `<name>.yml` (`parsed_sample`) | for outputs with no complete family set, such as `c9500-01` |
| Device evidence | `<alias>_show_version.txt` | model and release of each recording; not parsed |

## Status per family on a Catalyst

| Situation | Status |
| --------- | ------ |
| Lines the template reads | `collected` |
| Blank output, `% BGP not active`, count 0 | `empty` |
| `% Invalid input detected`, an unknown line, legacy AAA host or `server-private` lines | `parse_failed` |
| Release below 17.6 | `unsupported`, `no_matching_version` |
| `local_users` | `unsupported`, `no_recipe` |
