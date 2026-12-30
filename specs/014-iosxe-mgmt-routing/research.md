# Research: Cisco IOS-XE management and routing families

Sources: the anonymised recordings of six Catalysts (one folder per device, with a `MANIFEST.json`
giving each command's status), the existing packs, `internal/fact`, `packs/packs_test.go`, and
`docs/how-to/write-a-pack.md`. No lab was used for this research. What only a device can show is
marked "to confirm on the lab". It was settled on 2026-12-30 on two Cat9kv (17.15.1); the results are
in R19.

**These recordings are lost and are being made again (R20).** What they showed is kept below; the device names
and the per-device cases of R1, R2 and R15 are those of the first set.

Device aliases below are the ones in the recordings: `c9606r-01` (C9606R, 17.15.4), `c9500-01` and
`c9500-02` (C9500-24Q, 17.6.2), `c9300lm-01` (C9300LM, 17.9.10), `dev-01` (C9200-24P, 17.9.3),
`config-backup` (configuration only, 17.9.4).

## R1. Two recordings hold fake keys in clear form

**Finding**: `config-backup` has six `key 7 <hex>` lines in the AAA server output and one
`username ... password 7 <value>` line in the username output. The other devices show
`<redacted>` in the same places. The maintainer confirmed on 2026-11-28 that the values are fake.

**Decision**: neither file is copied as it is. The values look real, and
`TestNoSecretInRecordedOutput` fails on `key 7 [0-9A-F]{6,}` and `password 7 \S+`. The scan
cannot tell a fake key from a real one, and it should not have to. The AAA server fixture for
`config-backup` is built from the lines the recipe's filter keeps (R5), and that filter drops the
`key` lines. No recipe reads the username output (spec FR-015).

## R2. `c9500-01` running-configuration outputs are blank because no configuration was available

**Finding**: on `c9500-01`, every `show running-config ...` output is a single blank line. The
manifest calls them `empty`. But the device runs OSPF: `show ip protocols` gives
`Routing Protocol is "ospf 100"` and `show ip ospf interface` has 181 lines, while
`section ^router ospf` is blank. The recordings README confirms that a full configuration exists
only for `c9500-02`.

**Decision**: none of the `c9500-01` running-configuration outputs is copied. Copying them as
`_empty` fixtures would teach the tests that a router running OSPF has no OSPF configuration. Its
typed OSPF outputs (`show ip ospf interface`, `show ip ospf neighbor detail`) are kept as
template-level fixtures (`.raw` and `.yml`), because the OSPF recipes have a configuration step. Its
`show bgp all ...` outputs are family-level fixtures, since `bgp_peers` has none. `show ntp
associations` and `show hosts` are not copied: no recipe runs them (R3).

## R3. Which outputs are copied

**Decision**: an output is copied when a recipe step reads it, or when it shows a status the spec
asks for (`empty`, refused). Each device's `show version` is also copied as
`<alias>_show_version.txt`, as evidence of model and release. `.txt` is not parsed by `TestPacks`.

These are not copied:

- outputs of commands no recipe runs (`show snmp community`, `show snmp group`, `show privilege`,
  `show ip protocols`, `show ip vrf`, `show aaa servers`, `show tacacs`, `show ip http server
  status` and the other `dev-01`-only show commands). An output with no step reading it is
  untested data. `show snmp community` also prints the community names, which on a real device
  are the secrets;
- the files of R1 and R2.

**Spec amendment needed**: FR-008 says "the recorded outputs of the six Catalysts MUST be copied".
This becomes "every recorded output a recipe step reads, every output that shows a status the
spec asks for, and each device's `show version`". The pack README lists what was left out and why.

**Alternatives considered**: copying everything under `testdata/hw/raw/` with no test. Rejected:
constitution V asks for outputs with the rows expected from them, and untested files only look
like coverage.

## R4. Where the recordings go, and how the facts test picks a release

**Finding**: `TestFamiliesFromLab` reads only `*/testdata/lab/*.facts.yml`. It asks every pack for
one release from `recordedOn` (`cisco_iosxe: 17.15.1`). The new recordings come from hardware on
four releases.

**Decision**:

- the recordings go to `packs/cisco_iosxe/testdata/hw/`, next to the 013 C9300LM files, named
  `<alias>_<template base>.raw` as today;
- the test reads `*/testdata/*/*.facts.yml`;
- a `.facts.yml` may carry `version: 17.6.2`. When it does, the test asks for that release; when
  it does not, it falls back to `recordedOn`. So a recipe whose bound does not cover a recorded
  release fails the test.

This is a test-code change. It names no vendor or device, and it removes the one-release
assumption rather than adding a pack-specific case (constitution V).

**Alternatives considered**: one directory per release (`testdata/hw-17.6/`). Rejected: the
release is a fact about the recording, so it belongs in the file next to the expected rows.

## R5. IOS-XE has no sanitized configuration: each configuration step is filtered by line

**Finding**: Arista reads `show running-config sanitized | include ...`. IOS-XE has no
`sanitized`. `show running-config | section X` prints the whole block, including
` key 7 ...` under `tacacs server` and `  password 7 ...` under `router bgp` neighbours.

**Decision**: a configuration step uses `| include` with anchored patterns that match only lines
that carry no secret. `| section` is never used. Patterns per family are in the
[contract](contracts/cisco-iosxe-families.md). Rules:

- no pattern may match a line that carries a community string, a key, a password or a hash on
  IOS-XE: `snmp-server community`, `snmp-server host ... <community>`, `username`, ` key`,
  `password`, `secret`, `authentication-key`, `message-digest-key`, `area-password`, `key-string`;
- one `include` per command. Whether IOS-XE accepts two chained filters is not checked, and the
  plan does not rely on it.

**Fixtures**: when the recipe's filter is the recorded one (`aaa_methods`,
`management_servers`), the recording is copied as it is. When it differs (`aaa_servers`,
`management_apis`, `ospf_*`), the fixture is the recorded lines that the recipe's pattern matches, in the same order.
The recorded `include` and `section` outputs were already rebuilt from a full configuration by the
owner; this is the same operation with another pattern. A line the recorded output never held (such as
`interface`, `!` or `no ip http`) can be added only from a full configuration, which exists for
`c9500-02` alone. The pack README lists every rebuilt
fixture (spec FR-013, SC-006). The Cat9kv lab recorded each new filter on 2026-12-30 (R19), so each
form has been seen on a device (FR-011).

## R6. `local_users`: no recipe

Settled in the spec (clarification 2026-11-28, FR-015). Recorded here only because R5 confirms
it: the account name and the hash are on one line, and no single-line filter keeps one without
the other.

## R7. `snmp`: SNMPv3 users only

**Finding**: the v2c community string is the secret itself. It is printed by
`snmp-server community`, by `snmp-server host <addr> <community>`, by `show snmp community`, and
by `show snmp group`, where IOS-XE names a v2c group after its community. No command shows that a
community exists without showing its string. `show snmp user` prints user, group,
authentication and privacy protocols, and the engine ID. It prints no key.

**Decision**: one step, `show snmp user`, version `=v3`. Values: `SHA`→`sha`, `MD5`→`md5`,
`SHA-256` and `SHA256`→`sha256` (and so on; the Cat9kv on 17.15.1 prints `SHA256`), `AES128`→`aes`, `AES192`, `AES256`, `DES`, `3DES`, `None`→empty.
Recorded with rows on 17.9.3 and 17.9.10, and empty on 17.6.2 and 17.15.4.

**Consequence, to state in the pack README**: on IOS-XE, `snmp` `empty` means "no SNMPv3 user". A
Catalyst with v2c communities only is `empty`. `management_apis` has no `snmp` row on IOS-XE for
the same reason (R9).

**Spec amendment needed**: add this consequence to the edge cases and to FR-009.

**Alternatives considered**: `show running-config | count ^snmp-server community` to say that
communities exist. Rejected for now: the row needs access and ACL, which a count cannot give, and
a row with only `version: v2c` says less than the gap note does.

## R8. `aaa_servers`: modern server blocks, with a check for legacy host lines

**Finding**: the recordings use `aaa group server` with `server name` members, and named
`tacacs server` / `radius server` blocks with ` address ipv4 ...` and ` key 7 ...`. The legacy form
`tacacs-server host <addr> key 7 <key>` carries the key on the same line, so it cannot be read.
If it were silently skipped, a device that uses it would be reported `empty`, which an auditor
reads as "no AAA server".

**Decision**: two steps.

1. `show running-config | include ^aaa group server|^ server name|^ ip vrf forwarding|^tacacs server|^radius server|^ address ipv|^ port`.
   The template keeps the context: ` address` and ` port` lines belong to the last `tacacs server`
   or `radius server` header. A line in any other place is an error, so the family is
   `parse_failed`, never wrong. Group membership comes from `server name` under `aaa group server
   tacacs+|radius <name>`. The group's VRF comes from ` ip vrf forwarding`, `default` otherwise.
   A server's address and port come from its block: `auth-port` for RADIUS, ` port` or 49 for
   TACACS+.
2. `show running-config | count ^(tacacs|radius)-server host`. A count of 0 is `empty_lines`. Any
   other count is an error, so a device with legacy host lines is `parse_failed`, and the raw
   output says why. The output form (`Number of lines which match regexp = N`) is to confirm on
   the lab.

Revised 2026-12-29 after analysis: the step 1 filter also keeps `^interface ` and `^!`, which end
a block, so an interface's ` ip vrf forwarding` is not given to a server group. The count also
matches `^ server-private`, whose lines can carry the key. Both are to confirm on the lab.

Revised 2026-12-29: step 1 is split in four steps over the same command, linked by the temporary
key of R18, because a group names its servers and the address is in another block. `merge_on` is
`[protocol, address, port]`; `vrf` is joined from the group and defaults afterwards. A server in two
groups keeps the first, as on Arista. See the [contract](contracts/cisco-iosxe-families.md).

Confirmed 2026-12-30 (R19): the `interface` and `!` lines, the count wording and the count of 1 for a
`server-private` line. 17.15.1 converts a `tacacs-server host` line to a `tacacs server <address>`
block, so its count stays 0 there and the server is read like any other. The count still protects
older releases that keep the line.

## R9. `management_apis`: from the configuration, with two schema values missing

**Finding**: the recorded command `show running-config | include ^ip http|^netconf-yang|^restconf|^ip ssh|^line vty|transport input`
is the only one recorded on every release. It is not used as it is: `^ip http` alone would print
`ip http client password`, so the recipe names each `ip http` form it reads, and drops `^ip ssh`,
which gives no row. The `management_apis` schema
enum is `gnmi, eapi, netconf, ssh, telnet, snmp`. IOS-XE serves HTTP and HTTPS (`ip http server`,
`ip http secure-server`, on `c9300lm-01` and `dev-01`) and RESTCONF (`restconf`). These are
exactly the cleartext and API services an audit looks for (Arista issue #25), and they have no
enum value.

**Decision**:

- `ssh`: one row per `line vty` block; `enabled: yes` when `transport input` lists `ssh` or
  `all`, `no` otherwise;
- `telnet`: the same rule with `telnet` or `all`. Rows from several vty blocks merge on `api`, and
  `yes` wins, since one open block is enough to log in. The parser keeps the first value, so the
  steps giving `yes` run first (contract);
- `netconf`: `netconf-yang` line → `enabled: yes`, `transport: ssh`, `port: 830`;
- an API with no line has no row. The configuration shows what is set, and IOS-XE defaults
  differ by release.

**Spec amendment needed (recommended)**: add `http` and `restconf` to the `management_apis` `api`
enum, in `internal/fact` and in the fact-families contract. This is a vendor-neutral word and the
only Go change of this family. Then:

- `http`: `ip http server` → `transport: http, enabled: yes`; `ip http secure-server` →
  `transport: https, enabled: yes`; `no ip http ...` → `enabled: no`;
- `restconf`: `restconf` → `enabled: yes, transport: https`.

To get the `no ip http` lines, the filter names `^no ip http server` and
`^no ip http secure-server`. The command differs from the recorded one, so these fixtures are
rebuilt (R5). Each form is spelled out because a `?` typed at the CLI opens the help. IOS-XE prints `no ip http server` when it is
disabled (confirmed on the lab, R19).

Without the amendment, HTTP, HTTPS and RESTCONF are a known gap in the pack README, and the spec
acceptance scenario US1-4 drops them.

**`snmp` row**: none on IOS-XE (R7).

## R10. `management_servers`: one configuration step

**Decision**: the recorded command
`show running-config | include ^ntp server|^logging host|^ip name-server|^logging`, copied as it
is. The template reads `ntp server [vrf X] <addr>`, `logging host <addr> [vrf X] [transport udp port N]`
and `ip name-server [vrf X] <addr>...`, and skips every other `logging` line. `vrf` defaults to
`default`. The port is left absent unless printed, as on Arista.

`show ntp associations` does not print the VRF, and `show hosts` prints the resolver, not where
it is configured. Neither is used. DNS servers are not configured on any recorded hardware; the `dns`
rows come from the lab recordings, which have two servers on one line in a VRF.

No secret: `ntp server X key N` prints a key number, not the key; `ntp authentication-key` does
not match `^ntp server`.

## R11. `aaa_methods`: one configuration step

**Decision**: the recorded `show running-config | include ^aaa`, copied as it is. It prints no
secret. One row per `aaa authentication|authorization|accounting <service> [<level>] <list> [start-stop|stop-only] <methods>`
line:

- `level` only for `commands N`, as printed;
- `record` only for accounting;
- `methods` split on spaces, with `group X` kept as one item (`group AUTH`, `local`,
  `if-authenticated`), as Arista's rows show them;
- other `aaa` lines (`aaa new-model`, `aaa session-id`, `aaa accounting update`,
  `aaa group server`) are skipped.

`show aaa method-lists` is recorded on `dev-01` only (17.9.3). Using it would limit the claim to
one release.

## R12. `bgp_peers`: AS numbers are in asdot notation

**Finding**: `c9606r-01` prints `local AS number 64512.1` and `remote AS 64512.2`. The recordings
README says the notation is kept from the device. `peer_as` and `local_as` are `Int` fields, so
`64512.1` fails schema validation and the family is `parse_failed` on every device that uses
asdot.

**Decision (Go change)**: a field rule `ASN` in `internal/fact`, applied by the parser to
`peer_as` and `local_as`. It converts asdot `X.Y` to asplain `X*65536+Y` (RFC 5396) and accepts a
plain integer as it is. It is vendor-neutral, like `DottedID` for OSPF areas. One unit test in
`internal/fact` or `internal/parse` with inputs on both sides of 65535.

**Spec amendment needed**: FR-001 says the projector, the API and the transports need no change.
That still holds; this is a parser rule, and the spec should say it explicitly.

## R13. `bgp_peers`: commands and statuses

**Decision**: two steps, no configuration step, because the BGP block holds `password 7` lines:

1. `show bgp all summary`: per address family, `BGP router identifier <id>, local AS number <as>`,
   then the neighbour table (address, AS, state or prefix count). The state is not read here: the
   column holds a prefix count or `Idle (Admin)`, and step 2 gives it. The `For address family:` sections that list a neighbour are its configured
   families;
2. `show bgp all neighbors`: per neighbour, address, remote AS, `internal|external link`,
   `BGP state = X`, `Administratively shut down`, `Member of peer-group X`, `Description: X`,
   `remote router ID`, and the address families under `Neighbor capabilities` (negotiated).

Rows merge on `[vrf, peer_address]`. A neighbour appears once per address family; the address
families are collected as a set.

Revised 2026-12-30 (R19): the configured families come from the summary only. On 17.15.1,
`show bgp all neighbors` prints every IPv4 and IPv6 unicast neighbour a second time under
`IPv4 Label-Unicast` and `IPv6 Label-Unicast`, which are not configured. The summary lists the
configured families and no other, so the recipe declares no `covers`; the loader would refuse it, since
it accepts only literal values. To check on the `c9606r-01` recordings (17.15.4) when their expected
rows are written.

Statuses:

- `% BGP not active` (both C9500 on 17.6.2) is `empty_lines`, so the family is `empty`;
- `% Invalid input detected` (refused on the C9200 17.9.3 and on the C9300LM 17.9.10) is
  `parse_failed`, as in 013.

**Finding**: the refusal is not specific to the C9200. The C9300LM on 17.9.10 refuses
`show bgp all neighbors` too. The spec edge case "BGP on a platform without it" should name both.

VRF neighbours (`vrf X` after the address) are not in any recording, so they are not claimed. A
template that meets one raises an error, and the family is `parse_failed`.

## R14. OSPF: instance, VRF and area type

**Finding**: `show ip ospf interface` gives per interface the area, `Process ID`, `Router ID`,
`Network Type`, `Cost`, `State`, DR and BDR, passive (`No Hellos (Passive interface)`) and the
authentication line when set. It does not give the VRF or the area type. `show ip ospf` gives
both, but it is recorded on 17.6.2 only (`c9500-02`, and empty on `dev-01`). `exec prompt
timestamp` lines (`Load for five secs`, `Time source is`) appear in the C9300LM outputs; 013's
templates already skip them.

**Decision**:

- `ospf_interfaces`: `show ip ospf interface` plus
  `show running-config | include ^router ospf|^ area [0-9.]+ (stub|nssa)`.
  `router ospf <pid> [vrf <name>]` gives the VRF of each instance, and `area N stub|nssa` gives
  the area type; an area with no such line is `normal`. VRF is joined on `instance` and area type
  on `instance` and `area`, in two steps, since a step has one join key;
  `auth_type` is `unknown` (the schema's `Missing` value) when nothing is printed: IOS-XE prints
  nothing for "no authentication", and the pack does not turn "not printed" into "none".
  `Cryptographic authentication enabled` is `message_digest`: the line names no algorithm, and the
  configuration line that does also holds the key (R5);
- the `state` of a loopback comes from `Loopback interface is treated as a stub Host`, because IOS-XE
  prints no `State` line for it (R19);
- `ospf_neighbours`: `show ip ospf neighbor detail` (neighbour router ID, address, interface,
  area, state) merged on `interface` with `show ip ospf interface` (instance, router ID), plus the
  same configuration step for the VRF;
- the pattern does not match `area-password`, `virtual-link ... authentication-key` or
  `message-digest-key` lines (R5).

Fixtures: `c9606r-01` (17.15.4) and `c9500-02` (17.6.2) with rows; `c9300lm-01` (17.9.10) empty.
`c9500-01` is template-level only (R2). `dev-01` has no configuration output for OSPF: a blank one
is written for it, so its OSPF families are tested as `empty` (FR-007, FR-008, decided 2026-12-29).

## R15. Release claims (spec FR-002)

**Decision**: a recipe claims the lowest release on which every one of its steps has a typed or
rebuilt output, rows or not. An `empty`, `not active` or refused output counts, because it is what
the device prints there. Outputs excluded by R1 and R2 do not count.

| Family | Lowest release | Releases with rows | Claim |
| ------ | -------------- | ------------------ | ----- |
| snmp | 17.6.2 (empty) | 17.9.3, 17.9.10 | `>=17.6` |
| aaa_servers | 17.6.2 | 17.6.2, 17.9.3, 17.9.10, 17.15.4 | `>=17.6` |
| aaa_methods | 17.6.2 | 17.6.2, 17.9.3, 17.9.10, 17.15.4 | `>=17.6` |
| management_apis | 17.6.2 | 17.6.2, 17.9.3, 17.9.10, 17.15.4 | `>=17.6` |
| management_servers | 17.6.2 | 17.6.2, 17.9.3, 17.9.10, 17.15.4 | `>=17.6` |
| bgp_peers | 17.6.2 (not active) | 17.15.1 (lab), 17.15.4 | `>=17.6` |
| ospf_interfaces | 17.6.2 | 17.6.2, 17.15.4 | `>=17.6` |
| ospf_neighbours | 17.6.2 | 17.6.2, 17.15.4 | `>=17.6` |

The `aaa_servers` count step and the `management_apis` `no ip http` pattern are recorded on the lab
(17.15.1) before their fixtures are rebuilt for the other releases (R5). No hardware recorded the
count: for each device with an `aaa_servers` fixture it is written with 0, in the lab's shape, only
if the device's recorded AAA output shows no legacy host line. It is listed as written, and no
release claim rests on it. The 013 recipes keep
`>=17.9`; moving them is out of scope.

BGP rows are seen on 17.15 only (17.15.1 on the lab, 17.15.4 on hardware). The claim from 17.6 rests on the "not active" output and on
IOS-XE's BGP output being stable. The pack README says so.

The releases of this table are those of the first set. It is filled again from the new recordings (R20).

## R16. A privilege 15 account on IOS-XE

**Finding**: the configuration steps need the whole running configuration. On IOS-XE,
`show running-config` prints only what the user may modify (Cisco document 212149), so an account
below privilege 15, or in a CLI view with `show` commands only, gets part of it or nothing. At
privilege 15 it is complete, but the account can also run `configure terminal`: IOS-XE has no
equivalent of EOS's `network-operator` role.

**Decision** (maintainer, 2026-12-30): a plain privilege 15 account,
`username netmapper privilege 15 secret ...`, with `aaa authorization exec default local` when
`aaa new-model` is on, so that the session starts at that level. NetMapper stays read-only by its
own rules: the loader refuses a pack command that does not start with a `read_only` prefix, and
`scrapli.yaml` never sends `enable` or `configure terminal`.

**Consequence, to state in the pack README and the deploy guide**: unlike on Arista, the device does
not stop this account from configuring, so its password gives more than read access.

**Alternatives considered**:

- a CLI view (`parser view` with `commands exec include all show`), the first decision of this plan.
  Rejected: the view would probably hide the configuration lines the recipes read;
- privilege 15 with command authorization that refuses `configure`. Not required, because it needs a
  TACACS+ server. A site that has one can do it with no change to the pack: the lab account of R19
  works this way.

## R18. A temporary join key in the pack format

**Finding**: `join_on` accepts only fields of the family (`internal/pack/registry.go`). `aaa_servers`
has no server name, which is the only thing linking `server name X` under a group to the block that
holds the address.

**Decision** (2026-12-29): in `pack_schema: 4`, a step map target starting with `_` is a temporary
key. It may be used in `join_on`; the parser removes it from every row before the schema rules and
validation, so it is never stored or returned. The loader refuses it in an older format, in
`merge_on` and `defaults`, and in a `join_on` when no earlier row-creating step maps it. It is
vendor-neutral.

**Alternative considered**: no `aaa_servers` recipe. Rejected by the maintainer.

**Cost**: the same command is sent once per step that reads it.

## R17. Privilege and the 013 families

**Decision**: the 013 families run unchanged at privilege 15. `TestFamiliesFromLab` keeps its
`cat1` fixtures, which were recorded at privilege 1. The commands are the same, and at a higher
level they only gain access, so nothing is re-recorded. `cat1_show_running_config_refused.txt` stays as
the record of 013. A new refused fixture is not needed: the C9200 and C9300LM BGP refusals are
real ones.

## R19. Lab check of 2026-12-30

**Where**: two Cat9kv on 17.15.1 in the fabric of the NetLab VM, not `cat1` of `test/lab-iosxe`, which
has no routing neighbour on a Catalyst. `core3` (`172.16.0.12`, `network-advantage`) runs OSPF and iBGP
with two Arista core routers. `campus-access2` (`172.16.0.62`, `network-essentials`) is a layer 2 access
switch. Both have the management configuration. The outputs were recorded as `netmapper`, then recorded
a second time on both devices: only timers, counters and the last change date differed.

**Account** (R16): `show privilege` gives 15 with no `enable`, and `show running-config | include ^aaa`
is the same for `netmapper` and `admin` on both. The account comes from TACACS+, which allows it `show`
and `terminal` commands only. The local account of R16 has the same level but was not used to log in.

**The 013 commands** (R17) answer at privilege 15 on `core3`.

| Subject | Seen on 17.15.1 | Effect |
| ------- | --------------- | ------ |
| BGP license | `network-essentials` refuses `show bgp all ...` with `% Invalid input detected`. `license boot level network-advantage addon dna-advantage`, `write memory` and `reload` make it available | `parse_failed`, as on the C9200 and the C9300LM (R13) |
| BGP and OSPF off | `% BGP not active`; blank OSPF outputs | `empty` (R13, R14) |
| BGP address families | neighbours repeated under `Label-Unicast` sections | configured families from the summary (R13) |
| BGP state | the summary prints `Idle (Admin)` for a peer that is shut down | state from the neighbour view only (R13) |
| OSPF loopback | no `State` line, on 4 of the 7 interfaces | state from the `stub Host` line (R14) |
| OSPF authentication | `Cryptographic authentication enabled`, no algorithm | `message_digest` (R14) |
| NTP | `prefer` after the address | accepted, not kept (R10) |
| asdot | `64512.2` in both BGP outputs with `bgp asnotation dot` | R12 |
| SNMP | `SHA256`, not `SHA-256`; `Privacy Protocol: None` | R7 |
| `!` lines | about 100 bare `!` lines, and `! Last configuration change at ...` | `empty_lines` needs `^!`, not `^!$` |
| HTTP | `no ip http server` is printed when it is off | R9 |
| `tacacs-server host` | converted to a `tacacs server` block | count 0 (R8) |
| `server-private` | count of 1 | `parse_failed` (R8) |
| Shared address | a second TACACS+ server given an address already in use is kept with no ` address` line | the row has no address, which the schema requires: `parse_failed` |

**Not produced on the lab**, to write by hand (spec FR-008): the outputs with only lines that give no
row. OSPF `2way` and `drother` and an established eBGP peer are not on the lab either; no fixture is
written for them.

**Lab limits**: `core3` crashed on its first boot, reloaded itself and took 46 minutes. A new deploy
loses the license and the routing configuration. NetMapper does not find `core3` through LLDP, because it
advertises `10.0.200.133`, outside the management perimeter, so a crawl needs it as a seed.

## R20. The hardware recordings are made again

**Finding** (2026-12-30): the recordings of the six Catalysts are lost.

**Decision** (maintainer): record physical Catalysts again and keep the claim `>=17.6`.

- They are made with the exact commands of the [contract](contracts/cisco-iosxe-families.md), in one session per
  device, at privilege 15. So nothing is rebuilt from a full configuration, and the legacy-host count and
  the OSPF configuration are recorded, not written (this replaces the fixture part of R5 and R15).
- They are anonymised by a script before they are copied: same lines, same layout, and one replacement per
  original value across all files, so that joins still work. A secret is `<redacted>`, never a fake key (R1).
- A `MANIFEST.json` gives the status of each output: `output`, `blank`, `refused`, `not_visible` or
  `withheld`. `not_visible` means that the account could not read the configuration; it is not `blank`, and
  the output is not copied (R2).
- At least one device on 17.6 must have every output. Without it, the claim starts at the lowest release
  that has them all: the constitution does not allow a release with no output stored in the pack.
- User story 4 needs a C9200 in the new set. Without one, it is withdrawn.

**Until they arrive**, the recipes are built on the lab recordings (R19). The feature is not finished before
the hardware fixtures are in the pack.
