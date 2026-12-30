# Feature Specification: Cisco IOS-XE management and routing families

**Feature Branch**: `014-iosxe-mgmt-routing`

**Created**: 2026-11-28

**Status**: Draft

**Input**: User description: "Cisco IOS-XE management and routing families. The IOS-XE pack
(feature 013) identifies a Catalyst and collects identity, neighbours, interfaces, vlans and
interface_vlans. The management families (snmp, aaa_servers, aaa_methods, local_users,
management_apis, management_servers) and the routing families (bgp_peers, ospf_interfaces,
ospf_neighbours) are `unsupported` with `no_recipe`. Add them, so a Catalyst is described as
completely as an Arista switch already is. Test data: anonymised outputs recorded on six Catalysts,
copied into the pack. Out of scope: CDP, stack-specific logic, any new transport, any write
command."

## Clarifications

### Session 2026-11-28

- Q: Which IOS-XE versions does each recipe cover? → A: Each recipe claims `>=17.6`, the lowest release with a recorded output for the family. A family with no recording on a release is not claimed there (see FR-004).
- Q: How is a device with nothing configured for a family reported? → A: `empty`, never `parse_failed` and never a row of defaults (FR-005).
- Q: Which privilege does the account have? → A: Privilege 15 with a read-only role, as on Arista (the pack how-to allows one level for a pack, never escalating, and Arista already uses 15 with `network-operator`). This replaces feature 013's privilege 1 for IOS-XE. A command the account is still refused stays `parse_failed`. The read-only role was dropped on 2026-12-30, see below.
- Q: Does the C9200 move from "no family claimed" to supported? → A: Yes, for the management families it has recorded output for. The routing recipes run on it like on any Catalyst, with no model rule: OSPF is `empty`, BGP is `parse_failed` because the device refuses the command (FR-007).

- Q: How is `local_users` handled on a Catalyst? → A: It gets no recipe and stays `unsupported` with `no_recipe`. The only IOS-XE source is the `username ... secret` line, which prints the hash on a real device, and the stored raw output is never edited. Arista has `show users accounts`, which prints no hash; IOS-XE has no equivalent. The gap is documented. This feature adds eight families, not nine.

### Session 2026-11-29

- Q: Which amendments from plan research are accepted? → A: All six (plan.md, "Spec amendments"): copy only what a recipe reads (FR-008); a vendor-neutral asdot rule in the parser (FR-001); `http` and `restconf` added to `management_apis` (FR-001, US1-4); `snmp` `empty` means no SNMPv3 user (FR-009); the C9300LM refuses BGP too (edge cases); legacy AAA host lines give `parse_failed` (edge cases).
- Q: When does implementation start? → A: Only after every new command form is checked on the `test/lab-iosxe` Cat9kv (plan step 1, research R16), which the maintainer deploys.

### Session 2026-12-29

- Q: A server group names its servers, but each address is in a separate block. How is `aaa_servers` linked? → A: With a temporary join key, a vendor-neutral addition to the pack format: it links the rows of two steps and is dropped before the rows are stored (FR-001).
- Q: The C9200 has no recorded output of the OSPF configuration filter. How is FR-007 tested? → A: A blank output is written in the expected shape and listed in the pack README as written, not recorded (FR-008).
- Q: May parsing cases use outputs beyond the two written ones? → A: They are recorded on the lab where it can produce them. A case it cannot produce may be written and is listed in the pack README. A copy of a recording under another alias is not a written output (FR-008).
- Q: How is a `server-private` line in a server group handled? → A: Like a legacy host line: counted, never read, and `aaa_servers` is `parse_failed` (edge cases).

### Session 2026-12-30

- Q: IOS-XE has no equivalent of EOS's `network-operator` role. How is the account made read-only? → A: It is not, on the device: the account is a plain privilege 15 account, with no CLI view and no command authorization. A user with less access sees only part of `show running-config`. NetMapper stays read-only because the pack holds only `show` commands, which the loader checks. The deploy guide says that the device itself does not stop this account from configuring (FR-006).
- Q: Which lab checks the command forms and the final crawl? → A: Two Cat9kv of the NetLab fabric, `core3` (OSPF and BGP) and `campus-access2` (layer 2), instead of `cat1` of `test/lab-iosxe`. The check was done on 2026-12-30 (research R19). `test/lab-iosxe` stays in the repository and only moves to the privilege 15 account (FR-014).
- Q: The recordings of the six Catalysts are lost. What replaces them? → A: New recordings of physical Catalysts, anonymised before they are copied (research R20). They are made with the exact commands of the contract, so none has to be rebuilt. The claim stays `>=17.6`, which needs a recording on 17.6. The devices and releases may differ from the first set; the pack README lists the ones it has.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Management facts of a Catalyst (Priority: P1)

An operator asks what a Catalyst is configured with for SNMP, AAA, management
interfaces and management servers (NTP, syslog, DNS), and gets the same rows, with the same
evidence, as for an Arista switch. Findings and intent checks that already read these families on
Arista work on a Catalyst with no change.

**Why this priority**: every Catalyst has management configuration, and the six recorded devices
all have data for it. It is the larger share of the gap left by feature 013.

**Independent Test**: replay the recorded outputs of each device through the pack and check that
each management family is `collected` where the device has data and `empty` where it has none,
with rows in the same shape as the Arista ones.

**Acceptance Scenarios**:

1. **Given** a Catalyst with SNMPv3 users and groups, **When** `snmp` is collected, **Then** each
   user appears with its security model, group, and authentication and privacy protocols.
2. **Given** a Catalyst with TACACS+ or RADIUS servers in a group, **When** `aaa_servers` is
   collected, **Then** each server appears once with protocol, address, port, VRF and group.
3. **Given** a Catalyst with AAA method lists for login, enable, exec, commands and accounting,
   **When** `aaa_methods` is collected, **Then** each list appears with its type, name and ordered
   methods.
4. **Given** a Catalyst with SSH, Telnet, HTTP, HTTPS, NETCONF or RESTCONF settings, **When**
   `management_apis` is collected, **Then** each service set in the configuration appears with
   whether it is enabled, its transport and its port. A service with no configuration line has
   no row.
5. **Given** a Catalyst with NTP servers, syslog hosts and DNS servers, **When**
   `management_servers` is collected, **Then** each appears with its service, address, port and
   VRF.

---

### User Story 2 - Routing facts of a Catalyst (Priority: P2)

An operator looks at the routing neighbours of a Catalyst distribution or core switch and sees its
BGP peers, its OSPF interfaces and its OSPF neighbours, as on an Arista.

**Why this priority**: only part of the recorded devices run a routing protocol, and access
switches run none. It matters for the distribution and core layers.

**Independent Test**: replay the recorded outputs of the devices that run BGP or OSPF and check
the rows, then replay a device that runs neither and check that all three families are `empty`.

**Acceptance Scenarios**:

1. **Given** a Catalyst with BGP peers, **When** `bgp_peers` is collected, **Then** each peer
   appears with its address, remote AS, state and address families, and a peer that is not
   established carries no negotiated values.
2. **Given** a Catalyst running OSPF, **When** `ospf_interfaces` is collected, **Then** each
   OSPF-enabled interface appears with its area, network type, cost and state.
3. **Given** a Catalyst with OSPF adjacencies, **When** `ospf_neighbours` is collected, **Then**
   each neighbour appears with its router ID, address, interface, area and state.
4. **Given** a Catalyst with no BGP or OSPF configured, **When** each routing family is
   collected, **Then** it is `empty`.

---

### User Story 3 - Recordings kept as pack data (Priority: P2)

The maintainer runs the whole test suite on a machine that has no lab and no copy of the
recorded files, and every recipe is still checked against real output.

**Why this priority**: it is how a later parser change is verified by replay, and the rule that a
recipe is claimed only for releases it was recorded on depends on it.

**Independent Test**: build a clean checkout and run the tests with the original recording folder
absent.

**Acceptance Scenarios**:

1. **Given** the recorded outputs, **When** the feature is committed, **Then** they sit in the pack
   with the rows expected from each, and the tests read nothing outside the repository.
2. **Given** an output that was rebuilt from a full configuration and not typed on a device,
   **When** the pack documentation lists its test data, **Then** it says which outputs are rebuilt.
3. **Given** the recorded outputs, **When** the repository is scanned for secrets, **Then** no
   community string, key or password hash is found in them.

---

### User Story 4 - The C9200 gets its management families (Priority: P3)

An operator crawling a C9200-24P sees its management families filled instead of left out.

**Why this priority**: one recorded device, no routing. It is a small gain, and it closes the
gap noted in feature 013.

**Independent Test**: replay the C9200 recordings and check the management families.

**Acceptance Scenarios**:

1. **Given** a C9200 on a recorded release, **When** a management family is collected, **Then** it
   is `collected` or `empty` like on any other Catalyst.
2. **Given** a C9200, **When** a routing family is collected, **Then** the pack documentation
   states that OSPF is `empty` and BGP is `parse_failed` (see FR-007).

### Edge Cases

- **Nothing configured**: a Catalyst with no BGP, no OSPF, no TACACS or no SNMP is `empty` for
  that family. Most recorded devices run neither BGP nor OSPF.
- **Command refused**: a command the account is not allowed to run prints
  `% Invalid input detected`. The family is `parse_failed`, and the device's answer is kept as the
  raw output.
- **BGP refused**: the C9200 (17.9.3), the C9300LM (17.9.10) and any Catalyst with the
  `network-essentials` license (seen on the lab, 17.15.1) refuse `show bgp all ...`. The
  family is `parse_failed` there, not `empty`, because the device did not answer "none".
- **BGP not running**: `% BGP not active` (both C9500 on 17.6.2) is `empty`.
- **AS numbers in asdot**: a device that prints `64512.1` gets the same AS number as one that
  prints `4227858433`.
- **Legacy AAA host lines**: `tacacs-server host ... key` and `radius-server host ... key` carry
  the key on the same line, so they are never read. A device that has them is `aaa_servers`
  `parse_failed`, not `empty`, and its raw output says why. A release that converts the line to a
  named server block (17.15.1) is read like any other.
- **Private servers in a group**: `server-private` lines can carry the key on the same line, so
  they are counted and never read. A device that has them is `aaa_servers` `parse_failed`.
- **SNMPv2c only**: the community string is the secret, so v2c is never listed. A Catalyst with
  communities and no SNMPv3 user is `snmp` `empty`, and `empty` on IOS-XE means "no SNMPv3 user".
- **A release with no recording**: a release below the lowest recorded one (17.6) is not claimed.
  The family is `unsupported` with `no_matching_version`, not wrong rows. A release between recorded
  ones, or above the highest, is covered by `>=17.6`; an output form the recipe does not know there
  is `parse_failed`.
- **Output rebuilt from a full configuration**: some `include` and `section` outputs were not typed
  on a device. They are tested like any other output, and the pack says which they are.
- **Long outputs**: `show bgp all neighbors` is about 1500 lines on the recorded C9606R, with each
  neighbour once per address family. Each peer gives one row, with none dropped or doubled.
- **Recordings that cannot be used**: the running-configuration outputs of one C9500 are blank
  because no configuration was available, not because nothing is configured; they are not copied.
  Two configuration-only files hold fake keys in clear form; they are not copied either.
- **Secrets on the device**: the device holds community strings, AAA keys and password hashes. None
  of them reaches a row, a stored raw output or a recorded fixture (FR-009).
- **Stacks, CDP**: unchanged from feature 013. No stack-specific logic, no CDP.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The pack MUST provide a recipe for each of `snmp`, `aaa_servers`, `aaa_methods`,
  `management_apis`, `management_servers`, `bgp_peers`, `ospf_interfaces` and
  `ospf_neighbours`, with the row shape of the fact-family contract that Arista already follows.
  The projector, the API and the transports MUST need no change. Three vendor-neutral changes are
  allowed: the parser converts an AS number in asdot form (`X.Y`) to its integer form,
  `management_apis` accepts the `http` and `restconf` services, and the pack format gains a
  temporary join key, which links the rows of two steps and is never stored or returned.
- **FR-002**: Each recipe MUST claim IOS-XE `>=17.6`, and MUST NOT claim a release the family has
  no recorded output for. Where a family was recorded on some releases only, the claim starts at
  the lowest of them.
- **FR-003**: Every command in the new recipes MUST be read-only and MUST start with a prefix the
  pack already declares. No new write or configuration command is allowed.
- **FR-004**: A family with no recipe matching the device's release MUST be `unsupported` with
  `no_matching_version`.
- **FR-005**: A device with nothing configured for a family MUST get `empty`, with no row. An
  output that is blank, or a "not enabled" message, is `empty`. A refused or unrecognised command
  is `parse_failed`.
- **FR-006**: The collection account on a Catalyst MUST run at privilege 15, as on Arista:
  it can run every `show` command the recipes need, including the whole running configuration.
  IOS-XE has no read-only role at that level, so the device does not stop the account from entering
  configuration mode. NetMapper never does: the loader refuses a pack command outside its read-only
  prefixes (FR-003). The deploy guide MUST state this difference with Arista. This replaces the
  privilege 1 rule of feature 013 for IOS-XE. The pack still uses one privilege level and never
  escalates (no `enable`, no `configure terminal`). A command the account is refused MUST give
  `parse_failed`. The families of feature 013 keep working at the new level.
- **FR-007**: The C9200 MUST be claimed as supported for the management families it has recorded
  output for. The routing recipes match a C9200 by release like any Catalyst, with no
  model rule. On the recorded C9200, `ospf_interfaces` and `ospf_neighbours` are `empty` and
  `bgp_peers` is `parse_failed`, because the device refuses the BGP commands. The pack
  documentation says so.
- **FR-008**: The recorded outputs a recipe step reads, the outputs that show a required status
  (`empty`, refused), and each device's `show version` MUST be copied into the pack as pack data,
  with the rows expected from each, and committed with it. Outputs of commands no recipe runs, and
  the unusable recordings of the edge cases, are left out, and the pack README lists them. Two outputs
  no device recorded MAY be written in the shape seen on the lab: the legacy AAA host-line count, and
  the blank OSPF configuration output of the C9200. The pack README lists each as written, not
  recorded. A copy of a recorded
  output under another alias is not a written output. A case the lab cannot produce MAY be written,
  and the pack README lists it. Tests MUST run without a lab and
  without the original folder. The pack MUST NOT keep a reference to the folder it was copied from.
- **FR-009**: No secret MUST be stored, returned or committed: no SNMP community string, no AAA or
  NTP key, no password or hash. A row keeps only what Arista keeps (version, access and ACL of a
  community; a flag that a key exists; no key). SNMPv2c communities and secret-bearing lines are never listed. IOS-XE has no sanitized configuration, so each command that reads the configuration is filtered to skip lines that carry a community string, a key or a hash (for example `community`, `secret`, `password` and `key` lines). The hardware recordings are used as they were made, with their secrets already `<redacted>`. Each new filter form is recorded once on the lab before fixtures are rebuilt from it (FR-011). On IOS-XE, `snmp` holds SNMPv3 users only, and `management_apis` has no `snmp` row.
- **FR-010**: The recorded fixtures MUST hold no secret. They are scanned for community strings,
  keys and hashes, as the lab recordings of the Arista pack are, and a hit fails the build.
- **FR-011**: An output form first seen on a device, and not shown by a recording, MUST be added
  to the pack as an output written in the shape it was seen in, with its expected rows, and seen
  failing before the recipe is fixed.
- **FR-012**: Test code over packs MUST name no vendor, device or site, and MUST NOT assert a value
  or a count tied to one recorded device. What a recipe must read is shown by pack data.
- **FR-013**: The pack documentation MUST list the releases and models the new recordings come
  from, which outputs were rebuilt from a full configuration, the C9200 decision, and the known
  gaps. The README and the how-to guides MUST be updated in the same change.
- **FR-014**: In the same change as the recipes, the pack README MUST drop the "no recipe yet" gap
  and the "every command runs at privilege 1" statement, and `docs/how-to/deploy.md` MUST replace
  its IOS-XE "privilege 1 is enough" paragraph with the privilege 15 account (FR-006),
  next to the Arista one. The lab configuration and the recording instructions in
  `test/lab-iosxe/` MUST move to the same account.
- **FR-015**: `local_users` MUST get no recipe on IOS-XE and stays `unsupported` with `no_recipe`.
  The pack README MUST state the reason: the only source lists the password hash on the same line
  as the account name, and no IOS-XE command lists accounts without it. A recipe is added when one
  exists, with an output recorded from it.

### Key Entities

- **Fact family**: one of the eight families added here. Each has a row shape fixed by the existing
  contract, and a status per device: `collected`, `empty`, `unsupported` or `parse_failed`.
- **Recipe**: for one family and one range of releases, the read-only commands to run and how
  their output maps to rows. It is pack data.
- **Recording**: an anonymised output of one command on one device, with its release and model,
  kept in the pack with the rows expected from it.
- **Rebuilt output**: a recording of an `include` or `section` command that was made from a full
  configuration and not typed on a device. The documentation lists them.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On a Catalyst, none of the eight families is `unsupported` with `no_recipe`, and `local_users` stays so (FR-015). Each is
  `collected` or `empty` on every recorded release, or `parse_failed` in the cases this spec names:
  a refused command, whether by the account, the license or the platform, and legacy AAA host or
  `server-private` lines.
- **SC-002**: Every recorded output replays to its expected rows with no difference, on a machine
  with no lab and without the original folder.
- **SC-003**: Zero secrets (community strings, keys, hashes) are found by the scan in the stored
  fixtures, in the rows, or in the stored raw output of a collection.
- **SC-004**: On the recorded devices that run neither BGP nor OSPF, all three routing families are
  `empty`, and a snapshot of them has no finding raised by the missing rows.
- **SC-005**: Adding the recipes needs no change to the projector, the API or the transports, and
  the existing Arista tests still pass unchanged.
- **SC-006**: A reader of the pack documentation can tell, for each recorded output, whether it
  was typed on a device or rebuilt, without opening the file.

## Assumptions

- The eight families and their row shapes are those of features 007, 008, 010 and 011, already used
  by the Arista pack. No field is added to a family.
- The recorded releases are 17.6.2, 17.9.3, 17.9.4 (configuration only), 17.9.10 and 17.15.4 on
  hardware, and 17.15.1 on the lab. A release between them is covered by the claim from the lowest recording, the same way feature 013
  claimed `>=17.9` from 17.9.10 and 17.15.1.
- The configuration-only backup (17.9.4) has no device behind it. It is test data for the recipes
  that read the running configuration, and no release is claimed from it alone.
- Anonymisation replaced names, addresses, AS numbers and secrets in the recordings. The recipes
  are tested against that data, and its being anonymised does not change what the commands print
  on a real device.
- The stored raw output of a collection is evidence served by the API, so the secret rule applies
  to what a command prints on a live device, not only to the fixtures.
- CDP, stack-specific logic, a new transport and any write command stay out of scope.
