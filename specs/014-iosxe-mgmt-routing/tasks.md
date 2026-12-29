---
description: "Task list for the Cisco IOS-XE management and routing families"
---

# Tasks: Cisco IOS-XE management and routing families

**Input**: Design documents from `/specs/014-iosxe-mgmt-routing/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md,
contracts/cisco-iosxe-families.md, quickstart.md

**Tests**: Included. The specification requires replayable pack fixtures, the fact-harness
changes (R4), the ASN unit test (R12) and the legacy AAA host-line test (R8); the pack's
constitution also requires template changes to be verified against recorded output.

**Organization**: Tasks are grouped by user story. The lab gate and shared infrastructure come
first because every new recipe depends on the recorded command forms and on the per-recording
version support in `packs/packs_test.go`. US1 is the MVP.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: User story from spec.md (US1 to US4)
- All paths are relative to the repository root.
- Fixtures live under `packs/cisco_iosxe/testdata/hw/` and `packs/cisco_iosxe/testdata/lab/`;
  expected facts are `<alias>_<family>.facts.yml` with `version:`, `status:` and `rows:`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Check the read-only privilege-15 account on the Cat9kv and record every new command
form once, before templates and fixtures are built.

- [ ] T001 On the NetLab VM, deploy `test/lab-iosxe`, apply the lab-only configuration in quickstart section 2a as `admin`, verify the read-only privilege-15 CLI view checks in section 2b (`show privilege`, `configure terminal` refused, `show running-config | include ^aaa` visible), and record every command form in section 2c as `packs/cisco_iosxe/testdata/lab/cat1_<template base>.raw` (including filtered `include`/`count` forms and the `no ip http server` variant); grep the recordings for `nm-lab-secret-` and write any finding to `specs/014-iosxe-mgmt-routing/research.md`; stop and report to the maintainer if the view hides the lines the recipes need (R16, FR-006, FR-011).
- [ ] T002 [P] Update `test/lab-iosxe/cat1.cfg` with the lab-only configuration and the read-only privilege-15 CLI view account verified in T001 (replace the privilege-1 `username netmapper` line; do not configure `GigabitEthernet0/0`, `Mgmt-vrf`, vty lines or the `admin` account) (FR-006, FR-014).
- [ ] T003 [P] Update `test/lab-iosxe/README.md` so recording instructions use the `netmapper` account in the privilege-15 read-only view, and document the account checks from quickstart section 2b (FR-006, FR-014).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make the pack test harness understand recordings from several releases/devices and
add the two vendor-neutral schema changes, then bring the recordings into the pack.

**⚠️ CRITICAL**: No new recipe can be tested reliably until T004 and T006 are complete.

- [ ] T004 [P] Update `packs/packs_test.go`: make `TestFamiliesFromLab` glob `*/testdata/*/*.facts.yml`, read an optional per-file `version:` (fallback to `recordedOn`), and resolve step outputs as `<base>.raw`, `_empty.raw`, `_invalid_*.raw` or `_denied_*.raw`; reconcile `TestRecordedSetsAtTheirVersion` with per-device template-only or refused recording sets (skip absent outputs per R2, accept `parse_failed` only for named `_invalid_`/`_denied_` fixtures) without naming a vendor or device; confirm the existing Arista and IOS-XE tests still pass (R4, R2, constitution V).
- [ ] T005 [P] Add the two vendor-neutral schema/parser changes: add an `ASN` field rule in `internal/fact/fact.go` for `bgp_peers.peer_as` and `bgp_peers.local_as`, apply asdot-to-asplain conversion (`X.Y` becomes `X*65536+Y`, reject invalid such as `1.65536`) in `internal/parse/parse.go`, add `http` and `restconf` to the `management_apis.api` enum in `internal/fact/fact.go`, update the fact-families contract in `specs/001-crawl-loop/contracts/fact-families.md`, and add unit tests in `internal/fact/fact_test.go` and `internal/parse/parse_test.go` covering `64512.1` -> `4227858433`, `65000` unchanged, `1.65536` refused, and both new `api` values (R9, R12).
- [ ] T006 [P] Copy and rebuild the hardware recordings in `packs/cisco_iosxe/testdata/hw/`: copy each recipe step's output and every required status output (`_empty`, `_invalid_empty`, `_denied_empty`) as `<alias>_<template base>.raw`, copy each recorded device's `show version` as `<alias>_show_version.txt`, omit `c9500-01` running-config outputs and the two `config-backup` key-bearing files (R1, R2), and rebuild narrower `aaa_servers`, `management_apis` and `ospf_*` fixtures by applying the contract's `| include` patterns to the recorded full configuration while preserving line order; record the copied/rebuilt/omitted lists for the README, and run `TestNoSecretInRecordedOutput` with zero hits (R1, R2, R3, R5, FR-008).

**Checkpoint**: Foundation ready — the test harness, schema changes and recordings are in place.

---

## Phase 3: User Story 1 - Management facts of a Catalyst (Priority: P1) 🎯 MVP

**Goal**: Collect `snmp`, `aaa_servers`, `aaa_methods`, `management_apis` and `management_servers`
on a Catalyst with the existing row shapes.

**Independent Test**: `go test ./packs/` replays the management fixtures for each recorded device
and every family is `collected` or `empty` with the expected rows in the same shape as Arista,
and the legacy AAA host-line test gives `parse_failed` for a non-zero count.

### Tests for User Story 1

- [ ] T007 [P] [US1] Add management expected-facts fixtures: create `packs/cisco_iosxe/testdata/lab/cat1_<family>.facts.yml` for `snmp`, `aaa_servers`, `aaa_methods`, `management_apis` and `management_servers`, and `packs/cisco_iosxe/testdata/hw/<alias>_<family>.facts.yml` for every recorded device with a step output, each with `version:`, `status:` and `rows:` covering collected and empty cases; verify `TestFamiliesFromLab` fails before the recipes exist (FR-005, FR-008, R15).
- [ ] T008 [P] [US1] Add the data-driven legacy AAA host-line test in `packs/packs_test.go` with its fixture under `packs/cisco_iosxe/testdata/` (no device name): a `show running-config | count` output of `0` gives `empty`, any non-zero count gives `parse_failed` for `aaa_servers` step 2 (R8).

### Implementation for User Story 1

- [ ] T009 [P] [US1] Implement `snmp` in `packs/cisco_iosxe/templates/show_snmp_user.textfsm` and `packs/cisco_iosxe/recipes/snmp.yaml`: `versions: '>=17.6'`, `transport: ssh`, one `show snmp user` step, SNMPv3-only rows (`version: '=v3'`), user/group/auth/priv mapping with SHA-256/AES spellings from R7, blank/timestamp-only output `empty`; make T007 `snmp` fixtures pass.
- [ ] T010 [P] [US1] Implement `aaa_servers` in `packs/cisco_iosxe/templates/show_running_config_include_aaa_servers.textfsm`, `packs/cisco_iosxe/templates/show_running_config_count_server_host.textfsm` and `packs/cisco_iosxe/recipes/aaa_servers.yaml`: both steps from the contract, contextual server/group/VRF parsing, protocol (`tacacs+` -> `tacacs`), address, port (RADIUS `auth-port`, TACACS+ default 49), group, `merge_on: [protocol, address, port, vrf]`, count 0 empty and non-zero `parse_failed`; make T007/T008 tests pass.
- [ ] T011 [P] [US1] Implement `aaa_methods` in `packs/cisco_iosxe/templates/show_running_config_include_aaa.textfsm` and `packs/cisco_iosxe/recipes/aaa_methods.yaml`: one `show running-config | include ^aaa` step, one row per method-list line with type/service/list/level/record/methods, `group X` kept as one method item, skip other `aaa` lines; make T007 `aaa_methods` fixtures pass.
- [ ] T012 [P] [US1] Implement `management_apis` in `packs/cisco_iosxe/templates/show_running_config_include_management_apis.textfsm` and `packs/cisco_iosxe/recipes/management_apis.yaml`: `ssh`/`telnet` from each `line vty` `transport input`, `netconf` (`ssh`, 830), `http`/`https` from `ip http server`/`ip http secure-server`/`no ip http ...`, `restconf` (`https`), `merge_on: [api, transport]` with `yes` winning, no row for an unconfigured API and no `snmp` row; make T007 `management_apis` fixtures pass.
- [ ] T013 [P] [US1] Implement `management_servers` in `packs/cisco_iosxe/templates/show_running_config_include_management_servers.textfsm` and `packs/cisco_iosxe/recipes/management_servers.yaml`: map `ntp server`, `logging host` and `ip name-server` to service/address/port/vrf, split multiple `ip name-server` addresses, default VRF `default`, skip other `logging` lines; make T007 `management_servers` fixtures pass.

**Checkpoint**: User Story 1 is fully functional and testable independently; all five management families pass their recorded fixtures.

---

## Phase 4: User Story 2 - Routing facts of a Catalyst (Priority: P2)

**Goal**: Collect `bgp_peers`, `ospf_interfaces` and `ospf_neighbours` on a Catalyst, including
the empty, not-active and refused cases.

**Independent Test**: Replay the routing fixtures for a device running BGP/OSPF and check the rows,
then replay a device running neither and check all three families are `empty`; replay a device
that refuses `show bgp all` and check `parse_failed`.

### Tests for User Story 2

- [ ] T014 [P] [US2] Add routing expected-facts fixtures: create `packs/cisco_iosxe/testdata/lab/cat1_bgp_peers.facts.yml`, `packs/cisco_iosxe/testdata/lab/cat1_ospf_interfaces.facts.yml`, `packs/cisco_iosxe/testdata/lab/cat1_ospf_neighbours.facts.yml` and `packs/cisco_iosxe/testdata/hw/<alias>_<family>.facts.yml` for every recorded device with `version:`; include established/not-established BGP peers, `% BGP not active` as `empty`, `% Invalid input detected` as `parse_failed`, OSPF collected and empty cases; verify `TestFamiliesFromLab` fails before recipes exist (R13, R14, FR-005).

### Implementation for User Story 2

- [ ] T015 [P] [US2] Implement `bgp_peers` in `packs/cisco_iosxe/templates/show_bgp_all_summary.textfsm`, `packs/cisco_iosxe/templates/show_bgp_all_neighbors.textfsm` and `packs/cisco_iosxe/recipes/bgp_peers.yaml`: two steps from the contract, `empty_lines: ['^% BGP not active$']`, `merge_on: [vrf, peer_address]`, ASN rule for `peer_as`/`local_as`, state/type/address-family/peer-group/description mapping, VRF neighbour error and `% Invalid input` as `parse_failed`; make T014 BGP fixtures pass.
- [ ] T016 [P] [US2] Implement `ospf_interfaces` in `packs/cisco_iosxe/templates/show_ip_ospf_interface.textfsm`, `packs/cisco_iosxe/templates/show_running_config_include_router_ospf.textfsm` and `packs/cisco_iosxe/recipes/ospf_interfaces.yaml`: parse `show ip ospf interface`, join VRF per instance and area type from `router ospf`/`area ... stub|nssa`, defaults `default`/`normal`, `auth_type` missing -> `unknown`; make T014 OSPF interface fixtures pass.
- [ ] T017 [US2] Implement `ospf_neighbours` in `packs/cisco_iosxe/templates/show_ip_ospf_neighbor_detail.textfsm` and `packs/cisco_iosxe/recipes/ospf_neighbours.yaml`: parse neighbour detail, reuse the T016 `show_ip_ospf_interface.textfsm` and `show_running_config_include_router_ospf.textfsm` templates for instance/router ID/VRF, join without creating neighbour rows, map state values; make T014 OSPF neighbour fixtures pass (depends on T016).

**Checkpoint**: User Stories 1 and 2 both work independently offline.

---

## Phase 5: User Story 3 - Recordings kept as pack data (Priority: P2)

**Goal**: Every recipe is verified from committed pack data, with no lab and no original
recordings folder, and the pack README tells which fixtures are rebuilt.

**Independent Test**: Move the original recordings folder away, run `go test -count=1 ./...`,
and confirm all fixtures still replay; `TestNoSecretInRecordedOutput` finds nothing.

### Verification for User Story 3

- [ ] T018 [P] [US3] Audit `packs/cisco_iosxe/testdata/` and the recipes: ensure every new recipe step has raw output for each recorded device, only R3 sources are present (no R1 key files, no R2 blank C9500-01 config outputs), no recipe or test references the original recordings folder, and run `go test -count=1 ./...` with that folder moved away and `TestNoSecretInRecordedOutput` with zero hits (FR-008, FR-010, SC-002, SC-003).
- [ ] T019 [P] [US3] Update `packs/cisco_iosxe/README.md` in the style of the Arista README: list releases/models per family (R15), distinguish typed and rebuilt fixtures (SC-006), record the C9200 and C9300LM decisions, list known gaps (no v2c, `snmp` `empty` means no SNMPv3 user, no `snmp` API row, no `local_users` recipe and why, legacy AAA host lines `parse_failed`, BGP VRF neighbours/17.15.4-only BGP rows), and replace the privilege-1/no-recipe statements with the privilege-15 read-only view account (FR-007, FR-013, FR-014, FR-015).

---

## Phase 6: User Story 4 - The C9200 gets its management families (Priority: P3)

**Goal**: The C9200 on its recorded release gets management families through the normal
release-matched recipes, with OSPF `empty` and BGP `parse_failed`.

**Independent Test**: Replay the C9200 (17.9.3) recordings and check the management families are
`collected` or `empty`, OSPF families are `empty`, and BGP is `parse_failed`; no model rule is
present in the recipes.

### Verification for User Story 4

- [ ] T020 [P] [US4] Verify the C9200 (17.9.3) recordings in `packs/cisco_iosxe/testdata/hw/`: ensure every management family has its expected `*.facts.yml` fixture, `ospf_interfaces` and `ospf_neighbours` are `empty`, `bgp_peers` is `parse_failed` with refused step fixtures named `_invalid_empty.raw`, all new recipes claim `>=17.6` with no model rule, and `TestFamiliesFromLab` passes for the C9200 fixtures; add any missing fixture or fact (FR-007, R15).

**Checkpoint**: All four user stories are independently testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, pack versioning, full validation and the live crawl.

- [ ] T021 [P] Update `docs/how-to/deploy.md`: replace the IOS-XE "privilege 1 is enough" paragraph with the privilege-15 read-only CLI view account next to the Arista account instructions, including the refusal behavior and `lldp run` note (FR-006, FR-014).
- [ ] T022 [P] Update `docs/how-to/write-a-pack.md`: document IOS-XE's lack of sanitized configuration (filter configuration by anchored `| include`, never `| section`/secret-bearing lines) and the optional `version:` field in `.facts.yml` (FR-008, FR-011, R4, R5).
- [ ] T023 [P] Bump `packs/cisco_iosxe/pack.yaml` `version` from 2 to 3 for the new templates and recipes.
- [ ] T024 [P] Audit `packs/cisco_iosxe/NOTICE` and record any template adapted from ntc-templates; if none were adapted, state that the new templates were written for this pack (plan Technical Context).
- [ ] T025 Run final offline validation: `gofmt -l .`, `go vet ./...`, `go test -count=1 ./...` with the original recordings folder absent; verify quickstart section 1 (`TestPacks`, `TestFamiliesFromLab`, `TestNoSecretInRecordedOutput`, ASN and legacy AAA tests), run the secret-pattern audit `grep -hE '^\s+- command:' packs/cisco_iosxe/recipes/*.yaml` and confirm no `section`, `username`, `community`, `key` or `password`, every new command starts with `show`, and no `local_users` recipe exists (FR-003, FR-015, SC-001, SC-002, SC-003).
- [ ] T026 On the NetLab VM, run the live crawl of `test/lab-iosxe` as in quickstart section 3: deploy the updated lab, run `netmapper run --config test/lab-iosxe/netmapper.yaml --perimeter lab-iosxe --seed-set iosxe-seeds`, verify the eight new families are `collected` or `empty` (none `unsupported`/`no_recipe`), `local_users` stays `unsupported`/`no_recipe`, the 013 families are unchanged at privilege 15, stored raw output contains no lab secret (`grep -rE 'nm-lab-secret-|key 7 [0-9A-F]{6,}|secret [589] '` over the object-store export), replay matches stored rows, then destroy the lab; record the result in `specs/014-iosxe-mgmt-routing/quickstart.md` and any deviation in `specs/014-iosxe-mgmt-routing/research.md` (SC-001, SC-003, SC-005, R17).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No code dependency; T002 and T003 depend on the T001 lab gate.
- **Phase 2 (Foundational)**: Depends on Setup; T004, T005 and T006 are independent files and can run in parallel. T006 needs T001's lab recordings only for completeness, not for hardware fixture copying.
- **Phase 3 (US1)**: Depends on Phase 2. T007/T008 write the expected fixtures and tests first; T009–T013 implement the five recipes in parallel.
- **Phase 4 (US2)**: Depends on Phase 2 (and the T005 ASN change). T014 writes the expected routing fixtures first; T015 and T016 are parallel; T017 depends on T016 because it reuses the OSPF templates.
- **Phase 5 (US3)**: Depends on US1 and US2 implementation and fixtures; T018/T019 are parallel.
- **Phase 6 (US4)**: Depends on US1 and US2 (C9200 fixtures and recipes).
- **Phase 7 (Polish)**: T021–T024 after the stories; T025 after T021–T024; T026 after T025 and after the updated lab config from T002.

### User Story Dependencies

- **US1 (P1)**: Independent after Foundational; delivers the MVP.
- **US2 (P2)**: Independent after Foundational; shares only the ASN rule from T005.
- **US3 (P2)**: Uses the fixtures from US1 and US2; no extra recipe logic.
- **US4 (P3)**: Replays the C9200 subset of US1/US2 fixtures; no new recipe logic.

### Within Each User Story

- Tests and `.facts.yml` fixtures are written first and must fail before the template/recipe is added.
- Templates and recipes for one family live in `packs/cisco_iosxe/templates/` and
  `packs/cisco_iosxe/recipes/`; expected rows live beside the recordings.
- Every new command is read-only and starts with `show `.

### Parallel Opportunities

- Setup: T002 and T003 after T001.
- Foundational: T004, T005 and T006 touch different files (`packs/packs_test.go`, `internal/`,
  and `packs/cisco_iosxe/testdata/`).
- US1: T007 and T008 first; then T009–T013 together, one family per worker.
- US2: T015 (`bgp_peers`) and T016 (`ospf_interfaces`) together after T014; T017 waits for T016.
- US3/US4: T018, T019 and T020 are parallel.
- Polish: T021–T024 are parallel; T026 is the last lab-dependent task.

---

## Parallel Example: User Story 1

```bash
# After the Phase 2 checkpoint, launch the fixtures and tests first:
Task: "Add management expected-facts fixtures in packs/cisco_iosxe/testdata/{lab,hw}/"
Task: "Add legacy AAA host-line test in packs/packs_test.go"

# Then launch the five recipes in parallel:
Task: "Implement snmp in packs/cisco_iosxe/templates/show_snmp_user.textfsm and packs/cisco_iosxe/recipes/snmp.yaml"
Task: "Implement aaa_servers in packs/cisco_iosxe/{templates,recipes}/..."
Task: "Implement aaa_methods in packs/cisco_iosxe/{templates,recipes}/..."
Task: "Implement management_apis in packs/cisco_iosxe/{templates,recipes}/..."
Task: "Implement management_servers in packs/cisco_iosxe/{templates,recipes}/..."
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: T001 lab gate and the updated lab config/docs.
2. Complete Phase 2: T004 test harness, T005 schema/parser changes, T006 recordings.
3. Complete Phase 3: management fixtures/tests and the five management recipes.
4. **STOP and VALIDATE**: run `go test ./packs/` with the management fixtures; all five
   management families are collected/empty and the legacy AAA test passes.

### Incremental Delivery

1. Setup + Foundational -> recordings, harness and schema ready.
2. US1 -> five management families -> offline replay and pack tests pass (MVP).
3. US2 -> BGP and OSPF families -> offline replay covers routing rows and statuses.
4. US3 -> self-contained fixture audit and README.
5. US4 -> C9200 replay check.
6. Polish -> docs, version bump, full offline checks and live crawl.

### Parallel Team Strategy

With several implementers:

1. One worker completes T001/T002/T003 while another handles T004/T005 and another handles T006.
2. After Phase 2, Developer A takes US1 management families, Developer B takes US2 BGP/OSPF
   families, and a third can prepare T018/T019 documentation.
3. T020 and T026 are done once all recipe tasks and the lab config are complete.

---

## Notes

- [P] tasks touch different files and have no dependency on an incomplete task.
- [Story] labels map every story task to US1–US4 for traceability.
- A fixture that is refused is named with `_invalid_empty.raw` or `_denied_empty.raw`; a fixture
  with nothing to report is `_empty.raw`.
- No test code names a vendor, device or site; test data lives in the pack's `testdata/`.
- Verified tasks: T018, T020, T025 and T026 are gates; do not report the feature complete until
  T025 and T026 pass.
