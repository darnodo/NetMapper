---
description: "Task list for the Cisco IOS-XE management and routing families"
---

# Tasks: Cisco IOS-XE management and routing families

**Input**: Design documents from `/specs/014-iosxe-mgmt-routing/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md,
contracts/cisco-iosxe-families.md, quickstart.md

**Tests**: Included. The specification requires replayable pack fixtures, the fact-harness
changes (R4), the ASN unit test (R12) and the legacy AAA host-line fixture (R8); the pack's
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

**Purpose**: Bring in the lab recordings before templates and fixtures are built. The account and the
command forms were checked on the NetLab Cat9kv `core3` and `campus-access2` on 2026-12-30 (R19).

- [ ] T001 Copy the lab recordings from NetLab to `specs/014-iosxe-mgmt-routing/recordings/` as in quickstart section 2a (`.raw` and `_show_version.txt` files, never the `.log` files, which hold lab secrets); run its secret `grep` and, on any hit, stop, do not commit the file and fix the filter; check that every step of every recipe in the contract has an output for `core3` and for `campusaccess2`. The recording itself and the account checks are done (R16, R19, FR-006, FR-011).
- [X] T002 [P] In `test/lab-iosxe/cat1.cfg`, replace the privilege-1 `username netmapper` line with `username netmapper privilege 15 secret admin` and correct the comment above it; correct the comments that say privilege 1 in `test/lab-iosxe/iosxe.clab.yaml` and `packs/cisco_iosxe/scrapli.yaml`; change nothing else (FR-006, FR-014). This lab is not deployed for this feature, so say in the pull request that the line was not run there.
- [ ] T003 [P] Update `test/lab-iosxe/README.md`: recording instructions use the `netmapper` account at privilege 15 (prompt `cat1#`), with `show privilege` as the check, and one line saying that BGP and OSPF outputs come from the NetLab fabric, not from this lab (FR-006, FR-014).

- [ ] T032 Receive the new hardware recordings (R20), kept outside the repository: check `MANIFEST.json` (at least one device on 17.6 with every output), run the secret `grep` of quickstart section 2a on them, check that every IPv4 address is in `198.18.0.0/15` or is a well-known one, write the device list (alias, model, release) in research R15, and set the claim of every recipe to the lowest release that has every output. Needed by the `hw` part of T030, T031, T007, T014 and T020 only; the rest does not wait for it.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make the pack test harness understand recordings from several releases/devices and
add the vendor-neutral schema and pack-format changes. Recordings come in with their story.

**⚠️ CRITICAL**: Nothing in this phase starts before T001 is done (spec clarification 2026-11-29). No new recipe can be tested reliably until T004, T027 and T029 are
complete.

- [ ] T004 [P] Update `packs/packs_test.go`: make `TestFamiliesFromLab` glob `*/testdata/*/*.facts.yml`, read an optional per-file `version:` (fallback to `recordedOn`), and resolve step outputs as `<base>.raw`, `_empty.raw`, `_invalid_*.raw`, `_denied_*.raw` or `_rejected_*.raw`; make `parseRecorded` accept a template error on `_rejected_` recordings as it does on refused ones (R8); replace `TestIOSXERefusedIsNotEmpty` with `TestRefusedIsNotEmpty`: for every pack and every `.facts.yml` not expecting `parse_failed`, put each refused output of that pack (`_refused.txt`, `_invalid_empty.raw`, `_denied_empty.raw`) in place of each step in turn and require `parse_failed`, and report any existing pack that fails it; make `TestRecordedSetsAtTheirVersion` check a family only when the set has every step's output (from the recipe's step templates, looked up before the release is matched), so it still fails when those outputs exist and no implementation fits the release (accept `parse_failed` only for named `_invalid_`/`_denied_`/`_rejected_` fixtures) without naming a vendor or device; confirm the existing Arista and IOS-XE tests still pass (R4, R2, constitution V).
- [ ] T005 [P] Add the two vendor-neutral schema/parser changes: add an `ASN` field rule in `internal/fact/fact.go` for `bgp_peers.peer_as` and `bgp_peers.local_as`, apply asdot-to-asplain conversion (`X.Y` becomes `X*65536+Y`, reject invalid such as `1.65536`) in `internal/parse/parse.go`, add `http` and `restconf` to the `management_apis.api` enum in `internal/fact/fact.go`, update the fact-families contract in `specs/001-crawl-loop/contracts/fact-families.md`, and add unit tests in `internal/fact/fact_test.go` and `internal/parse/parse_test.go` covering `64512.1` -> `4227858433`, `65000` unchanged, `1.65536` refused, and both new `api` values (R9, R12).
- [ ] T027 [P] Widen `TestNoSecretInRecordedOutput` in `packs/packs_test.go` for IOS-XE forms: type 8 and 9 hashes, `snmp-server community` and `snmp-server host` lines with a community, clear, type 0 and type 6 keys, `ip http client password` lines, and `password`/`secret` values, with `<redacted>` accepted; scan `.txt` and `.facts.yml` as well as `.raw`; confirm the existing recordings still pass (FR-010, SC-003; same file as T004, so not at the same time).
- [ ] T029 [P] Add the temporary join key in `pack_schema: 4` (R18): accept a step map target starting with `_` and its use in `join_on` in `internal/pack/registry.go`, refuse it in older formats, in `merge_on`, in `defaults` and when no earlier row-creating step maps it; remove it from every row in `internal/parse/parse.go` before the schema rules and validation; add tests in `internal/pack/registry_test.go` and `internal/parse/parse_test.go` (FR-001).

**Checkpoint**: Foundation ready — the test harness and schema changes are in place.

---

## Phase 3: User Story 1 - Management facts of a Catalyst (Priority: P1) 🎯 MVP

**Goal**: Collect `snmp`, `aaa_servers`, `aaa_methods`, `management_apis` and `management_servers`
on a Catalyst with the existing row shapes.

**Independent Test**: `go test ./packs/` replays the management fixtures for each recorded device
and every family is `collected` or `empty` with the expected rows in the same shape as Arista,
and the legacy AAA host-line fixture gives `parse_failed` for a non-zero count.

### Recordings for User Story 1

- [ ] T030 [US1] Bring in the management recordings: move the management files of `specs/014-iosxe-mgmt-routing/recordings/` to `packs/cisco_iosxe/testdata/lab/`, except `core3legacy`, which shows nothing new (quickstart 2b); in `packs/cisco_iosxe/testdata/hw/`, copy each management step's output and every required status output (`_empty`, `_invalid_empty`, `_denied_empty`) as `<alias>_<template base>.raw` (one copy per template that reads it; `_empty` when it gives no row) and each recorded device's `show version` as `<alias>_show_version.txt`; leave out the outputs the manifest marks `not_visible` or `withheld`; record the copied/omitted lists for the README and run `TestNoSecretInRecordedOutput` with zero hits (R3, R20, FR-008). The source folder of the recordings is given by the maintainer and is not written into the repository (depends on T001, T027, and T032 for `hw`).

### Tests for User Story 1

- [ ] T007 [P] [US1] Add management expected-facts fixtures: create `packs/cisco_iosxe/testdata/lab/core3_<family>.facts.yml` and `campusaccess2_<family>.facts.yml` for `snmp`, `aaa_servers`, `aaa_methods`, `management_apis` and `management_servers`, and `packs/cisco_iosxe/testdata/hw/<alias>_<family>.facts.yml` for every device that has an output (recorded, rebuilt or written) for every step of the family, each with `version:`, `status:` and `rows:` covering collected and empty cases, plus `core3vty` (a closed vty block before an open one) and `core3http` for `management_apis`, and outputs with only lines that give no row (`aaa new-model`, `logging trap`, `line vty` without `transport input`), which are `empty`, written as `core3norow_<template base>_empty.raw` from lines seen on the lab and listed in the pack README, because the lab did not produce them (R19); `core3` already has an interface in a VRF after the server groups; verify `TestFamiliesFromLab` fails before the recipes exist (FR-005, FR-008, R15).
- [ ] T008 [P] [US1] Add the unreadable AAA server case as pack data, with no new Go test: `packs/cisco_iosxe/testdata/lab/core3private_aaa_servers.facts.yml` (`status: parse_failed`), the `_rejected_empty` count recording from T001, and a `core3private_` copy of each other `aaa_servers` step output. It covers legacy host lines too: the count line is the same, and 17.15.1 converts those lines so the lab cannot count one (R8, R19, constitution V).

### Implementation for User Story 1

- [ ] T009 [P] [US1] Implement `snmp` in `packs/cisco_iosxe/templates/show_snmp_user.textfsm` and `packs/cisco_iosxe/recipes/snmp.yaml`: `versions: '>=17.6'`, `transport: ssh`, one `show snmp user` step, SNMPv3-only rows (`version: '=v3'`), user/group/auth/priv mapping with the R7 spellings, `SHA-256` and `SHA256` included, blank/timestamp-only output `empty`; make T007 `snmp` fixtures pass.
- [ ] T010 [P] [US1] Implement `aaa_servers` in `packs/cisco_iosxe/recipes/aaa_servers.yaml` and the five templates of the contract (`..._include_aaa_servers`, `..._include_aaa_tacacs_port`, `..._include_aaa_group_members`, `..._include_aaa_group_vrf`, `..._count_server_host`): server rows with the `_server` key, TACACS+ default port 49, group and group VRF joined, `merge_on: [protocol, address, port]`, `defaults: {vrf: default}`, `empty_lines` per step (`^!`, not `^!$`), `interface` and `!` lines ending a block so an interface VRF is never given to a group, a count of legacy host and `server-private` lines where 0 is empty and non-zero `parse_failed`; make T007/T008 fixtures pass (depends on T029).
- [ ] T011 [P] [US1] Implement `aaa_methods` in `packs/cisco_iosxe/templates/show_running_config_include_aaa.textfsm` and `packs/cisco_iosxe/recipes/aaa_methods.yaml`: one `show running-config | include ^aaa` step, one row per method-list line with type/service/list/level/record/methods, `group X` kept as one method item, skip other `aaa` lines, with `empty_lines` covering them so that an output with no method list is `empty`; make T007 `aaa_methods` fixtures pass.
- [ ] T012 [P] [US1] Implement `management_apis` in `packs/cisco_iosxe/templates/show_running_config_include_management_apis.textfsm` and `packs/cisco_iosxe/recipes/management_apis.yaml`: `ssh`/`telnet` from each `line vty` `transport input`, `netconf` (`ssh`, 830), `http`/`https` from `ip http server`/`ip http secure-server`/`no ip http ...`, `restconf` (`https`), `merge_on: [api, transport]` with the `yes` steps before the `no` steps (the first value wins), only `transport input` under `line vty`, `empty_lines` per step (contract; extra templates with a suffix as needed), the port lines in a join step after the server lines, `netconf-yang` sub-commands skipped, no row for an unconfigured API and no `snmp` row; make T007 `management_apis` fixtures pass.
- [ ] T013 [P] [US1] Implement `management_servers` in `packs/cisco_iosxe/templates/show_running_config_include_management_servers.textfsm` and `packs/cisco_iosxe/recipes/management_servers.yaml`: map `ntp server`, `logging host` and `ip name-server` to service/address/port/vrf, split multiple `ip name-server` addresses, accept options after an NTP address (`prefer`), default VRF `default`, skip other `logging` lines, with `empty_lines` covering them so that an output with only those is `empty`; make T007 `management_servers` fixtures pass.

**Checkpoint**: User Story 1 is fully functional and testable independently; all five management families pass their recorded fixtures.

---

## Phase 4: User Story 2 - Routing facts of a Catalyst (Priority: P2)

**Goal**: Collect `bgp_peers`, `ospf_interfaces` and `ospf_neighbours` on a Catalyst, including
the empty, not-active and refused cases.

**Independent Test**: Replay the routing fixtures for a device running BGP/OSPF and check the rows,
then replay a device running neither and check all three families are `empty`; replay a device
that refuses `show bgp all` and check `parse_failed`.

### Recordings for User Story 2

- [ ] T031 [US2] Bring in the routing recordings as in T030: move the remaining routing files of `specs/014-iosxe-mgmt-routing/recordings/` to `packs/cisco_iosxe/testdata/lab/`, except `core3ess`, which shows nothing new (quickstart 2b), then delete that folder with what is left in it; copy the BGP and OSPF outputs and any missing `show version` to `packs/cisco_iosxe/testdata/hw/`, update the lists for the README and run `TestNoSecretInRecordedOutput` with zero hits (R3, R20, FR-008; depends on T001, T027, and T032 for `hw`).

### Tests for User Story 2

- [ ] T014 [P] [US2] Add routing expected-facts fixtures: create `<alias>_bgp_peers.facts.yml`, `<alias>_ospf_interfaces.facts.yml` and `<alias>_ospf_neighbours.facts.yml` in `packs/cisco_iosxe/testdata/lab/` for `core3` (rows), `core3norouting` (`empty`) and `campusaccess2` (OSPF `empty`, BGP `parse_failed`), and `packs/cisco_iosxe/testdata/hw/<alias>_<family>.facts.yml`, with `version:`, for every device that has an output for every step of the family (R20); include established/not-established BGP peers, `% BGP not active` as `empty`, `% Invalid input detected` as `parse_failed`, OSPF collected and empty cases; check on every hardware output with BGP rows that the summary gives the configured address families, and stop and report if it does not (R13); verify `TestFamiliesFromLab` fails before recipes exist (R13, R14, FR-005).

### Implementation for User Story 2

- [ ] T015 [P] [US2] Implement `bgp_peers` in `packs/cisco_iosxe/templates/show_bgp_all_summary.textfsm`, `packs/cisco_iosxe/templates/show_bgp_all_neighbors.textfsm` and `packs/cisco_iosxe/recipes/bgp_peers.yaml`: two steps from the contract, `empty_lines: ['^% BGP not active$']`, `merge_on: [vrf, peer_address]`, ASN rule for `peer_as`/`local_as`, state from the neighbour view only, type/peer-group/description mapping, configured address families from the summary only and negotiated ones from the neighbour view (R13), no `covers` key, and one line in `specs/001-crawl-loop/contracts/fact-families.md` saying that the `cisco_iosxe` configured list has every configured family, so it declares no `covers`, VRF neighbour error and `% Invalid input` as `parse_failed`; make T014 BGP fixtures pass.
- [ ] T016 [P] [US2] Implement `ospf_interfaces` in `packs/cisco_iosxe/templates/show_ip_ospf_interface.textfsm`, `packs/cisco_iosxe/templates/show_running_config_include_router_ospf.textfsm`, `packs/cisco_iosxe/templates/show_running_config_include_router_ospf_area.textfsm` and `packs/cisco_iosxe/recipes/ospf_interfaces.yaml`: parse `show ip ospf interface`, join VRF on `instance` and area type on `instance`, `area` in two steps, `merge_on: [interface]`, `empty_lines` per step, defaults `default`/`normal`, `state` of a loopback from its `stub Host` line, `Cryptographic authentication enabled` -> `message_digest`, `auth_type` missing -> `unknown`; make T014 OSPF interface fixtures pass.
- [ ] T017 [US2] Implement `ospf_neighbours` in `packs/cisco_iosxe/templates/show_ip_ospf_neighbor_detail.textfsm` and `packs/cisco_iosxe/recipes/ospf_neighbours.yaml`: parse neighbour detail, reuse the T016 `show_ip_ospf_interface.textfsm` and `show_running_config_include_router_ospf.textfsm` templates for instance/router ID/VRF, join without creating neighbour rows (`join_on: [interface]`, then `[instance]`, `merge_on: [interface, neighbour_router_id]`), map state values; make T014 OSPF neighbour fixtures pass (depends on T016).

**Checkpoint**: User Stories 1 and 2 both work independently offline.

---

## Phase 5: User Story 3 - Recordings kept as pack data (Priority: P2)

**Goal**: Every recipe is verified from committed pack data, with no lab and no original
recordings folder, and the pack README tells which fixtures are rebuilt.

**Independent Test**: Move the original recordings folder away, run `go test -count=1 ./...`,
and confirm all fixtures still replay; `TestNoSecretInRecordedOutput` finds nothing.

### Verification for User Story 3

- [ ] T018 [P] [US3] Audit `packs/cisco_iosxe/testdata/` and the recipes: ensure every `*.facts.yml` has an output for each step of its family, only R3 sources and the written outputs the README lists, as FR-008 allows, are present (no R1 key files, no R2 blank C9500-01 config outputs), no recipe or test references the original recordings folder, and run `go test -count=1 ./...` with that folder moved away and `TestNoSecretInRecordedOutput` with zero hits (FR-008, FR-010, SC-002, SC-003).
- [ ] T019 [P] [US3] Update `packs/cisco_iosxe/README.md` in the style of the Arista README: list releases/models per family (R15), distinguish recorded and written fixtures (SC-006, FR-008), list the two `aaa_servers` gaps of the contract, record the C9200 and C9300LM decisions, list known gaps (no v2c, `snmp` `empty` means no SNMPv3 user, no `snmp` API row, no `local_users` recipe and why, legacy AAA host and `server-private` lines `parse_failed`, BGP VRF neighbours not recorded, the releases BGP rows were recorded on, BGP refused with the `network-essentials` license), and replace the privilege-1/no-recipe statements with the privilege-15 account, which the device does not stop from configuring (FR-007, FR-013, FR-014, FR-015).

---

## Phase 6: User Story 4 - The C9200 gets its management families (Priority: P3)

**Goal**: The C9200 on its recorded release gets management families through the normal
release-matched recipes, with OSPF `empty` and BGP `parse_failed`.

**Independent Test**: Replay the C9200 (17.9.3) recordings and check the management families are
`collected` or `empty`, OSPF families are `empty`, and BGP is `parse_failed`; no model rule is
present in the recipes.

### Verification for User Story 4

- [ ] T020 [P] [US4] If the new set has no C9200, withdraw user story 4 in the spec and stop here (R20). Otherwise verify the C9200 recordings in `packs/cisco_iosxe/testdata/hw/`: ensure every management family has its expected `*.facts.yml` fixture, `ospf_interfaces` and `ospf_neighbours` are `empty` if it runs no OSPF, `bgp_peers` is `parse_failed` if it refuses the commands, with refused step fixtures named `_invalid_empty.raw`, all new recipes claim `>=17.6` with no model rule, and `TestFamiliesFromLab` passes for the C9200 fixtures; add any missing fixture or fact (FR-007, R15).

**Checkpoint**: All four user stories are independently testable.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, pack versioning, full validation and the live crawl.

- [ ] T021 [P] Update `docs/how-to/deploy.md`: replace the IOS-XE "privilege 1 is enough" paragraph with the privilege-15 account next to the Arista account instructions, including `aaa authorization exec default local`, the statement that the device does not stop this account from configuring (unlike `network-operator` on Arista), the refusal behavior and `lldp run` note (FR-006, FR-014).
- [ ] T022 [P] Update `docs/how-to/write-a-pack.md`: document IOS-XE's lack of sanitized configuration (filter configuration by anchored `| include`, never `| section`/secret-bearing lines) the optional `version:` field in `.facts.yml`, the `_rejected_` recording name, and `pack_schema: 4` with its temporary join key (FR-008, FR-011, R4, R5, R18).
- [ ] T023 [P] Bump `packs/cisco_iosxe/pack.yaml` `version` from 2 to 3 for the new templates and recipes, and set `pack_schema: 4` (T010 needs it to load, so do that line with T010).
- [ ] T024 [P] Audit `packs/cisco_iosxe/NOTICE` and record any template adapted from ntc-templates; if none were adapted, state that the new templates were written for this pack (plan Technical Context).
- [ ] T028 [P] Update the root `README.md`: the management and routing families now collected on Cisco IOS-XE (`local_users` excepted), and the Catalyst 9200 (management) and 9600 in the supported platforms, matching what the pack's fingerprint and recordings support (FR-013, constitution workflow).
- [ ] T025 Run final offline validation: `gofmt -l .`, `go vet ./...`, `go test -count=1 ./...` with the original recordings folder absent; verify quickstart section 1 (`TestPacks`, `TestFamiliesFromLab`, `TestNoSecretInRecordedOutput`, ASN and join key tests, legacy AAA fixture), run the secret-pattern audit `grep -hE '^\s+- command:' packs/cisco_iosxe/recipes/*.yaml` and confirm no `section`, `username`, `community`, `key` or `password`, every new command starts with `show`, and no `local_users` recipe exists (FR-003, FR-015, SC-001, SC-002, SC-003).
- [ ] T026 Run the live crawl of `core3` and `campus-access2` as in quickstart section 3, with a build of this branch and a configuration limited to these two devices: verify the status table of that section, that stored raw output contains no lab secret, and that replay matches the stored rows; leave the fabric running; record the result in `specs/014-iosxe-mgmt-routing/quickstart.md` and any deviation in `specs/014-iosxe-mgmt-routing/research.md` (SC-001, SC-003, SC-005, R17, R19).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No code dependency; T001, T002 and T003 are independent.
- **Phase 2 (Foundational)**: Depends on T001. T004, T005 and T029 can run in parallel (T005 and T029 both touch `internal/parse`, so coordinate them). T027 follows or precedes T004 (same file).
- **Phase 3 (US1)**: Depends on Phase 2. T030 brings in the recordings (after T001 and T027: no fixture is rebuilt before its filter form is recorded on the lab, FR-009); T007/T008 then write the expected fixtures; T009–T013 implement the five recipes in parallel.
- **Phase 4 (US2)**: Depends on Phase 2 (and the T005 ASN change). T031 brings in the recordings, then T014 writes the expected routing fixtures; T015 and T016 are parallel; T017 depends on T016 because it reuses the OSPF templates.
- **Phase 5 (US3)**: Depends on US1 and US2 implementation and fixtures; T018/T019 are parallel.
- **Phase 6 (US4)**: Depends on US1 and US2 (C9200 fixtures and recipes).
- **Phase 7 (Polish)**: T021–T024 and T028 after the stories; T025 after them; T026 after T025.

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

- Setup: T001, T002 and T003.
- Foundational, after T001: T004 (`packs/packs_test.go`), then T027; T005 and T029 (`internal/`).
- US1: T030, then T007 and T008; then T009–T013 together, one family per worker.
- US2: T015 (`bgp_peers`) and T016 (`ospf_interfaces`) together after T031 and T014; T017 waits for T016.
- US3/US4: T018, T019 and T020 are parallel.
- Polish: T021–T024 and T028 are parallel; T026 is the last lab-dependent task.

---

## Parallel Example: User Story 1

```bash
# After the Phase 2 checkpoint and T030, launch the fixtures and tests:
Task: "Add management expected-facts fixtures in packs/cisco_iosxe/testdata/{lab,hw}/"
Task: "Add the legacy AAA host-line fixture in packs/cisco_iosxe/testdata/lab/"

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

1. Complete Phase 1: T001 lab recordings and the updated lab config/docs.
2. Complete Phase 2: T004 test harness, T027 secret scan, T005 and T029 schema/parser changes.
3. Complete Phase 3: T030 recordings, management fixtures/tests and the five management recipes.
4. **STOP and VALIDATE**: run `go test ./packs/` with the management fixtures; all five
   management families are collected/empty and the legacy AAA fixture passes.

### Incremental Delivery

1. Setup + Foundational -> harness and schema ready.
2. US1 -> five management families -> offline replay and pack tests pass (MVP).
3. US2 -> BGP and OSPF families -> offline replay covers routing rows and statuses.
4. US3 -> self-contained fixture audit and README.
5. US4 -> C9200 replay check.
6. Polish -> docs, version bump, full offline checks and live crawl.

### Parallel Team Strategy

With several implementers:

1. T001 first. Then one worker takes T002/T003, another T004/T027, another T005/T029.
2. After Phase 2, Developer A takes US1 management families, Developer B takes US2 BGP/OSPF
   families, and a third can prepare T018/T019 documentation.
3. T020 and T026 are done once all recipe tasks are complete.

---

## Notes

- [P] tasks touch different files and have no dependency on an incomplete task.
- [Story] labels map every story task to US1–US4 for traceability.
- A fixture that is refused is named with `_invalid_empty.raw` or `_denied_empty.raw`; a fixture
  with nothing to report is `_empty.raw`.
- No test code names a vendor, device or site; test data lives in the pack's `testdata/`.
- T027 to T029 were added after `/speckit.analyze`; existing IDs were kept.
- T001 to T003, T007, T008, T014, T015 and T026 were updated on 2026-12-30 after the lab check (R19).
- T002, T007, T012 to T016, T030 and T031 were updated on 2026-12-30 after `/speckit-analyze`.
- T032 was added, and T014, T019, T020, T030 and T031 were adapted on 2026-12-30: the hardware recordings are
  made again (R20).
- T006 was split into T030 (US1) and T031 (US2), so recordings arrive with their templates.
- Verified tasks: T018, T020, T025 and T026 are gates; do not report the feature complete until
  T025 and T026 pass.
