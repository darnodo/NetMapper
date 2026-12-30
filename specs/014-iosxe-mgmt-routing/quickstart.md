# Quickstart: validating the IOS-XE management and routing families

Run guide. What each recipe sends and fills is in
[contracts/cisco-iosxe-families.md](contracts/cisco-iosxe-families.md), the decisions in
[research.md](research.md).

Section 1 needs no lab. Sections 2 and 3 use two Cat9kv of the fabric that runs on the `NetLab` VM:
`core3` (`172.16.0.12`, OSPF and BGP) and `campus-access2` (`172.16.0.62`, layer 2). Do not redeploy the
fabric before section 3: a new deploy loses the license and the routing of `core3` (research R19).

## 1. Automated checks (no lab)

Same environment as [007's quickstart](../007-device-management-facts/quickstart.md) section 1.
Move the original recordings folder away first, so a test that still reads it fails (spec SC-002):

```sh
go test -count=1 ./...
```

Expected: everything passes, nothing skipped, and in particular:

| Test | Proves |
| ---- | ------ |
| `packs` `TestPacks` | every new `testdata/hw` recording parses with its template and matches its `.yml` when there is one; `_empty` ones give no row |
| `packs` `TestFamiliesFromLab` (now over `testdata/*`) | each `<alias>_<family>.facts.yml` gives its `status` and `rows` at its `version`: rows on 17.6.2 and 17.15.4, `empty` on the devices with nothing, `parse_failed` for the refused BGP commands |
| `packs` `TestRefusedIsNotEmpty` | a refused output of a pack, on any step, gives `parse_failed` |
| `packs` `TestNoSecretInRecordedOutput` | no `.raw`, `.txt` or `.facts.yml` holds a community string, a key, a password or a hash (types 1, 5 to 9); in particular none of the fake `config-backup` keys (research R1) |
| `internal/fact` or `internal/parse` ASN test | `64512.1` gives 4227858433, `65000` stays 65000, `1.65536` is refused (research R12) |
| `packs` `TestFamiliesFromLab`, legacy AAA fixture | a count other than 0 on the legacy host step gives `parse_failed` (research R8) |
| `internal/pack`, `internal/parse` join key tests | a `_name` key links two steps, is absent from the rows, and is refused below `pack_schema: 4` (research R18) |

Secret check by hand: every command of the new recipes, run against every pattern of R5's list,
matches none of them.

```sh
grep -hE '^\s+- command:' packs/cisco_iosxe/recipes/*.yaml
```

Expected: no `section`, no `username`, no `community`, no `key`, no `password`.

## 2. Check the commands on the lab (done on 2026-12-30)

The recordings, the scripts and the configuration are on NetLab in `~/netmapper-iosxe-lab`; the results
are in research R19. To record again, as `netmapper` with its lab password in `SSHPASS`:

```sh
cd ~/netmapper-iosxe-lab
HOST=172.16.0.12 ./record.sh core3 netmapper
HOST=172.16.0.62 ./record.sh campusaccess2 netmapper
```

### 2a. Copy the recordings

From the repository root:

```sh
mkdir -p specs/014-iosxe-mgmt-routing/recordings
scp 'NetLab:netmapper-iosxe-lab/recordings/*.raw' 'NetLab:netmapper-iosxe-lab/recordings/*_show_version.txt' \
  specs/014-iosxe-mgmt-routing/recordings/
grep -rlE 'evpnlab-|(key|password|md5) [0-9] |secret [0-9] ' specs/014-iosxe-mgmt-routing/recordings
```

Expected: the `grep` finds nothing. Every secret of the lab starts with `evpnlab-`. On any hit, do not
commit the file and fix the filter. Do not copy the `.log` files: they hold the configuration that was
sent, secrets included.

The files move to `packs/cisco_iosxe/testdata/lab/` with the story that reads them.

### 2b. What each alias shows

| Alias | State of the device |
| ----- | ------------------- |
| `core3` | full management configuration, OSPF and BGP |
| `campusaccess2` | full management configuration, no routing, `show bgp all` refused by the license |
| `core3norouting` | before the routing configuration: `% BGP not active`, blank OSPF outputs |
| `core3private` | a `server-private` line in a group: a count of 1 |
| `core3vty` | `line vty 0 4` closed before `line vty 5 15` open to SSH |
| `core3http` | `ip http server` on |
| `core3ess`, `core3legacy` | not needed: the same BGP refusal as `campusaccess2`, and a count of 0 (R19) |

`core3vty` and `core3http` were recorded before `netconf-yang` was set, so they give no `netconf` row.

Not recorded, to write by hand as `core3norow_<template base>_empty.raw` from lines seen on the lab: each
output that holds only lines giving no row.

## 3. Crawl the lab

Same setup as [013's quickstart](../013-cisco-iosxe-pack/quickstart.md) section 4, run where
`172.16.0.0/24` is reachable, with a build of this branch and its own database: the NetMapper of the
fabric runs a released version. For the configuration, copy `configs/netmapper/netmapper.yaml` of the
fabric outside the repository and change two values, so that the crawl stays on the two Catalysts:

- the perimeter `include`: `[172.16.0.12/32, 172.16.0.62/32]`;
- the seed `targets`: `[172.16.0.12, 172.16.0.62]`.

Check first that `core3` still has its two BGP sessions (`show bgp all summary`).

```sh
netmapper run --config <copy> --perimeter evpn-lab --seed-set spines
curl -s -H "Authorization: Bearer $TOKEN" localhost:8080/v1/devices/core3/facts/bgp_peers | jq
```

Expected:

| Family | `core3` | `campus-access2` |
| ------ | ------- | ---------------- |
| the five management families | `collected` | `collected` |
| `bgp_peers` | `collected`, 4 peers, 2 established | `parse_failed` (license, R19) |
| `ospf_interfaces`, `ospf_neighbours` | `collected`, 7 interfaces and 2 neighbours | `empty` |
| `local_users` | `unsupported`, `no_recipe` (FR-015) | the same |
| the 013 families | `collected` or `empty` at privilege 15 (R17) | the same |

The stored raw output of every new command holds no lab secret (SC-003):

```sh
grep -rE 'evpnlab-|key 7 [0-9A-F]{6,}|secret [589] ' <object store export of the snapshot>
```

Replay check: replaying the snapshot's stored outputs through the pack gives the same rows.
