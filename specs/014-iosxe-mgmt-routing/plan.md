# Implementation Plan: Cisco IOS-XE management and routing families

**Branch**: `014-iosxe-mgmt-routing` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/014-iosxe-mgmt-routing/spec.md`

## Summary

Eight new recipes in `packs/cisco_iosxe`, tested from the anonymised hardware recordings copied
under `testdata/hw/`. `local_users` stays without a recipe (spec FR-015). Each recipe claims
`>=17.6` (research R15).

| Family | Commands | Research |
| ------ | -------- | -------- |
| snmp | `show snmp user` (v3 only) | R7 |
| aaa_servers | filtered `include` of the server blocks, plus a `count` of legacy host and `server-private` lines | R8 |
| aaa_methods | `show running-config \| include ^aaa` | R11 |
| management_apis | filtered `include` of named `ip http` forms, `netconf-yang`, `restconf`, `line vty` | R9 |
| management_servers | filtered `include` of `ntp server`, `logging host`, `ip name-server` | R10 |
| bgp_peers | `show bgp all summary`, `show bgp all neighbors` | R12, R13 |
| ospf_interfaces | `show ip ospf interface`, filtered `include` of `router ospf` and area types | R14 |
| ospf_neighbours | `show ip ospf neighbor detail`, plus the two above for instance and VRF | R14 |

IOS-XE has no sanitized configuration. Every configuration step uses one `| include` with
patterns that match no secret-bearing line; `| section` is never used (R5).

The account moves to a plain privilege 15 account (spec FR-006, R16). Implementation step 1 records
every new command form with it on the lab before anything else.

Go changes, all vendor-neutral: an `ASN` field rule for asdot AS numbers (R12), `http` and
`restconf` in the `management_apis` enum (R9), a temporary join key in the pack format
(`pack_schema: 4`, R18), and pack test changes (per-file `version:` (R4), `_empty` and `_rejected_`
recordings, wider secret patterns, a vendor-neutral refused-output test replacing the IOS-XE one).

## Spec amendments from research, approved 2026-11-29 and applied to the spec

1. **FR-008** (R3): copy the outputs a recipe step reads, the outputs that show a required status
   (`empty`, refused), and each device's `show version`, and leave out the rest. Also leave out
   the `c9500-01` configuration outputs, which are blank because no configuration was available
   (R2), and the two `config-backup` files with fake keys in clear form (R1). The README lists what was left
   out.
2. **FR-001** (R12): state that the parser gains one vendor-neutral rule (asdot to asplain) and
   that the projector, API and transports still need no change.
3. **US1 scenario 4 and FR-001** (R9): add `http` and `restconf` to the `management_apis` enum
   (recommended), or drop HTTP, HTTPS and RESTCONF from the scenario and list them as a gap.
4. **FR-009 and edge cases** (R7): on IOS-XE, `snmp` `empty` means "no SNMPv3 user"; a v2c-only
   device is `empty`; there is no `snmp` row in `management_apis`.
5. **Edge case "BGP on a platform without it"** (R13): the C9300LM on 17.9.10 refuses
   `show bgp all neighbors` too, so it is not C9200-only.
6. **New edge case** (R8): a device with legacy `tacacs-server host` or `radius-server host` lines
   is `aaa_servers` `parse_failed`, because those lines carry the key.

Approved 2026-12-29 and applied to the spec: the temporary join key (FR-001, R18), and the two
written outputs (FR-008, R15).

## Technical Context

**Language/Version**: Go 1.27.4 (changes: R4, R9, R12, R18, secret patterns).

**Primary Dependencies**: existing only: `gotextfsm`, `go.yaml.in/yaml/v3`. New templates written
for this pack; any adapted from ntc-templates is recorded in `NOTICE`, as in 013.

**Storage**: none new. No migration.

**Testing**: `go test ./...`. `TestPacks` and `TestNoSecretInRecordedOutput` pick up
`testdata/hw` by glob. `TestFamiliesFromLab` widens to `testdata/*` with a per-file `version`
(R4). New tests: the `ASN` conversion (R12), the temporary join key (R18), and wider secret
patterns. Legacy AAA host lines giving `parse_failed` (R8) is pack data, not a new test. None names a
recorded device (constitution V).

**Target Platform**: collector against Catalyst 9200, 9300, 9500 and 9600 on IOS-XE 17.6 or later.
Fixtures come from hardware (17.6.2, 17.9.3, 17.9.10, 17.15.4) and from the Cat9kv lab (17.15.1).

**Project Type**: single Go service with data packs.

**Performance Goals**: no target. About eleven distinct commands per Catalyst for the eight
families; some are sent once per step that reads them (R18).
`show bgp all neighbors` is the longest (1509 lines on the C9606R); one session reads up to 32767
lines without paging (013, R3).

**Constraints**: tests pass with no lab and without the original recordings folder. The lab is
needed for the account (R16) and the new filter forms (R5, R8, R9), checked on 2026-12-30 (R19), and for
the final crawl.

**Scale/Scope**: eight recipes, about twenty templates, about 60 recordings from five devices, about
20 `facts.yml` files.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Touched | How the plan complies |
| --------- | ------- | --------------------- |
| I. Evidence travels with the answer | no | Rows go through the existing observation and facts endpoints. |
| II. Observations immutable, rest rebuildable | yes | The raw output is stored as printed and never edited, which is why secrets are kept off the device's output (R5) rather than removed later. Every recipe is checked by replay over stored recordings. |
| III. Credentials stay in the collector | yes | No command prints a community string, a key or a hash (R5, R7, R8). `local_users` has no recipe for that reason (FR-015). No new credential kind. |
| IV. Read only, outward | yes | Every command starts with the `show` prefix. The loader refuses any other command, and the platform definition never sends `enable` or `configure terminal`. The account itself could configure, since IOS-XE has no read-only role at privilege 15 (R16); the deploy guide says so. |
| V. Vendor specifics are data | yes | Commands, templates, values and filters are in `packs/cisco_iosxe`. The Go changes are vendor-neutral: asdot is RFC 5396 (R12), the join key is a pack-format feature any platform can use (R18), and the test changes name no device (R4). |

Workflow rules:

- recipe bounds move only with recorded outputs (R15); the written legacy-host count moves no bound,
  which rests on the outputs of the other steps;
- every new output form is seen on a device before its fixture is rebuilt for other releases (R5);
- the root README, the pack README, `docs/how-to/deploy.md` (IOS-XE account), `write-a-pack.md`
  and `test/lab-iosxe/` are updated in the same change (spec FR-013, FR-014);
- the `ASN` rule and the enum values go into the fact-families contract in the same change.

Gate: pass, no violation. Re-checked after Phase 1: unchanged.

## Project Structure

### Documentation (this feature)

```text
specs/014-iosxe-mgmt-routing/
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── cisco-iosxe-families.md   # commands and field mapping per family
└── tasks.md             # /speckit-tasks
```

### Source Code (repository root)

```text
packs/cisco_iosxe/
├── pack.yaml                 # version bump
├── README.md                 # releases, rebuilt fixtures, gaps, account
├── recipes/                  # + snmp, aaa_servers, aaa_methods, management_apis,
│                             #   management_servers, bgp_peers, ospf_interfaces, ospf_neighbours
├── templates/                # + one per new command
└── testdata/
    ├── hw/                   # + <alias>_*.raw, <alias>_<family>.facts.yml, <alias>_show_version.txt
    └── lab/                  # + core3 and campusaccess2 recordings of the new commands (R19)
packs/packs_test.go           # testdata/*, version per file, _empty and _rejected_, secret patterns
internal/fact/fact.go         # ASN rule; http and restconf in management_apis
internal/parse/               # asdot conversion; temporary join key; tests
internal/pack/registry.go     # pack_schema 4: temporary join key
README.md                     # IOS-XE families and models
docs/how-to/deploy.md         # IOS-XE account: privilege 15
docs/how-to/write-a-pack.md   # no sanitized config: filter by line; version: in facts.yml
test/lab-iosxe/cat1.cfg       # privilege 15 account
test/lab-iosxe/README.md      # record as the new account
```

**Structure Decision**: recordings from hardware go to `testdata/hw/` next to 013's C9300LM files.
Lab recordings stay in `testdata/lab/`. No new directory kind.

## Implementation order

1. Lab check (quickstart section 2): done on 2026-12-30 on `core3` and `campus-access2` (R19). What is
   left is to copy the recordings into the repository.
2. Test harness: `TestFamiliesFromLab` over `testdata/*` with `version:` (R4). It must still pass
   on the existing fixtures before any new one is added.
3. `ASN` rule and its test (R12), the enum values (R9), the temporary join key (R18).
4. Recordings come in story by story, management then routing, so `TestPacks` never holds a
   routing recording without its template: copy them (R3), skipping R1 and R2, rebuild the
   filtered fixtures (R5), and run `TestNoSecretInRecordedOutput`.
5. One family at a time, each with its template, fixtures and `facts.yml`, each seen failing
   first: `aaa_methods`, `management_servers`, `management_apis`, `aaa_servers`, `snmp`,
   `ospf_interfaces`, `ospf_neighbours`, `bgp_peers`. This goes from the simplest to the
   longest output.
6. Live crawl of `core3` and `campus-access2` (quickstart section 3).
7. Documentation (FR-013, FR-014) and pack version bump.

## Complexity Tracking

No violation to justify.
