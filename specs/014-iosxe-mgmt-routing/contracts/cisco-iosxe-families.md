# Contract: IOS-XE recipes for the management and routing families

What `packs/cisco_iosxe` adds in this feature: one recipe per family, its commands, and how
output maps to the existing row shape (`internal/fact`, fact-families contract of features 007,
010 and 011). Field names and enums are those of the schema; this contract adds no stored field,
only the two `api` values of R9, the `ASN` rule of R12 and the temporary join key of R18.

Every recipe: `transport: ssh`, `versions: '>=17.6'` (research R15). Every command starts with
the `show` prefix (the pack's `read_only`). No `| section`, one `| include` or `| count` per command, no
pattern matching a secret-bearing line (R5).

Rules of the parser that every recipe follows:

- **No row is not `empty`.** A step whose output is not blank and gives no row is `parse_failed`.
  Each step's `empty_lines` therefore match every line its command can return that gives that step
  no row (for example `^aaa new-model$`, `^logging trap`, `^line vty`, timestamp lines), so such
  an output is skipped. An unknown wording matches none of them and still fails.
- **The first value wins.** Merge and join never overwrite a value already set. A step whose value
  must win runs first; a step giving a fallback value runs after.
- **A command may be repeated** across steps with different templates. Each template has its own
  recording (`<alias>_<template base>.raw`), so the files are copies of one output.

The steps below are the data each recipe needs. Where one template cannot produce it in one pass,
the recipe repeats the command; the template names then differ by suffix.

## snmp

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show snmp user` | `show_snmp_user.textfsm` |

Map: `version: '=v3'`, `user`, `group`, `auth_protocol`, `priv_protocol`. Values as R7, with both
spellings of the SHA-2 names (`SHA-256` and `SHA256`). The engine
ID is not kept. Blank output (timestamp lines only) is `empty`.

No v2c row (R7).

## aaa_servers

Steps 1 to 4 send the same command, written `<servers>` here:
`show running-config \| include ^aaa group server\|^ server name\|^ ip vrf forwarding\|^tacacs server\|^radius server\|^ address ipv\|^ port\|^interface \|^!`

| Step | Command | Template | Gives | Linked by |
| ---- | ------- | -------- | ----- | --------- |
| 1 | `<servers>` | `show_running_config_include_aaa_servers.textfsm` | one row per server block: `protocol`, `address`, `port` when printed, `_server` (block name) | creates rows |
| 2 | `<servers>` | `show_running_config_include_aaa_tacacs_port.textfsm` | `port: =49` for each TACACS+ block | `join_on: [protocol, _server]` |
| 3 | `<servers>` | `show_running_config_include_aaa_group_members.textfsm` | `group` for each `server name` | `join_on: [protocol, _server]` |
| 4 | `<servers>` | `show_running_config_include_aaa_group_vrf.textfsm` | `vrf` for each group with ` ip vrf forwarding` | `join_on: [protocol, group]` |
| 5 | `show running-config \| count ^(tacacs\|radius)-server host\|^ server-private` | `show_running_config_count_server_host.textfsm` | nothing when 0 | creates rows |

Map: `protocol` (`tacacs+`→`tacacs`, `radius`), `port` (RADIUS `auth-port`; TACACS+ ` port`, else
49 from step 2). `merge_on: [protocol, address, port]`, `unmatched: ignore` on steps 2 to 4,
`defaults: { vrf: default }`. `vrf` is not in `merge_on`: a default there would be set before step 4.
`_server` is the temporary key of R18 and is not stored.

An `interface` or `!` line ends the current block. A ` ip vrf forwarding` or ` port` line outside a
group or server block is skipped, so an interface's VRF is never given to a group. `empty_lines`
covers these lines, with `^!` and not `^!$`: `! Last configuration change at ...` is one of them (R19).
A server block with no address gives a row without one, so the family is `parse_failed`.

Step 5 counts the legacy host lines and the `server-private` lines of a group, which can carry the
key. A count of 0 is `empty_lines`; any other count makes the template raise an error (R8).

Known gaps, for the pack README: a server in two groups keeps the first group and that group's VRF;
two blocks with the same protocol, address and port give one row, with the first block's groups.

## aaa_methods

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show running-config \| include ^aaa` | `show_running_config_include_aaa.textfsm` |

One row per method-list line. Map: `type`, `service` (`login`, `enable`, `exec`, `commands`,
`network`, `dot1x`, `connection`, `system`, as printed), `list` (`default` or the name), `level`
(commands only), `record` (accounting only), `methods` (list, `group X` kept as one item).
`aaa accounting system default start-stop group X` gives `list: default`. Other `aaa` lines are
skipped (R11).

## management_apis

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show running-config \| include ^ip http server\|^ip http secure-server\|^ip http port\|^ip http secure-port\|^no ip http server\|^no ip http secure-server\|^netconf-yang\|^restconf\|^line vty\|transport input` | `show_running_config_include_management_apis.textfsm` |

Rows (R9):

| api | From | enabled | transport | port |
| --- | ---- | ------- | --------- | ---- |
| ssh | each `line vty` block's `transport input` | `yes` when `ssh` or `all` | | |
| telnet | the same | `yes` when `telnet` or `all` | | |
| netconf | `netconf-yang` | `yes` | `ssh` | 830 |
| http | `ip http server` / `ip http secure-server` / `no ip http ...` | `yes` / `no` | `http` / `https` | as printed (`ip http port`, `ip http secure-port`) |
| restconf | `restconf` | `yes` | `https` | |

`merge_on: [api, transport]`. `yes` must win over `no` across vty blocks, and the parser keeps the
first value: the steps giving `yes` rows for `ssh` and `telnet` run before the steps giving `no`
rows. Only a `transport input` under `line vty` is read; one under `line con` or `line aux` gives no
row. Only the bare `netconf-yang` line is read; its sub-commands (`netconf-yang ...`) are skipped, and
no recording has one. The port lines are read by a step of their own, after the server lines, with
`join_on: [api, transport]` and `unmatched: ignore`, so a port with no server line gives no row.
A fixture has a closed vty block before an open one. An API with no line has no row. `vrfs` is left absent: the configuration does not bind these services to a VRF in any
recording.

## management_servers

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show running-config \| include ^ntp server\|^logging host\|^ip name-server\|^logging` | `show_running_config_include_management_servers.textfsm` |

Map: `service` (`ntp`, `syslog`, `dns`), `address`, `port` (`logging host ... transport udp port N`
only), `vrf` (`vrf X` when printed, default `default`). `ip name-server` lists several addresses
on one line: one row each (`split`). Options after an NTP address (`prefer`, `key N`) are accepted and
not kept. Other `logging` lines are skipped (R10).

## bgp_peers

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show bgp all summary` | `show_bgp_all_summary.textfsm` |
| 2 | `show bgp all neighbors` | `show_bgp_all_neighbors.textfsm` |

Map (R13): `vrf` (`default`; a VRF neighbour is an error), `peer_address`, `peer_as` (`ASN` rule),
`type` (`internal link`→`ibgp`, `external link`→`ebgp`), `state` (step 2 only: lowercased `BGP state =`), `shutdown` (`Administratively shut down`→`yes`,
default `no`), `dynamic` (default `no`), `local_as` (summary `local AS number`, `ASN` rule),
`router_id` (summary `BGP router identifier`), `configured_address_families` (step 1 only: the
`For address family:` sections of the summary that list the peer), `negotiated_address_families` (step 2:
the `Address family X: advertised and received` lines), both sets normalised to the schema's words
(`IPv4 Unicast`→`ipv4 unicast`, `L2VPN E-VPN`→`l2vpn evpn`), `peer_router_id`
(`remote router ID`), `peer_group`, `description`. `merge_on: [vrf, peer_address]`.

Step 2 does not map the configured families: it repeats unicast neighbours under `Label-Unicast`
sections that are not configured (R13).

Step 1 does not map `state`: it runs first, so its value would win, and the summary prints a prefix
count or `Idle (Admin)`, which are not schema values.

The recipe declares no `covers`: the loader accepts it only for literal values, and the family names
are read from the output here. The summary lists every configured family, so an empty list means none
at all. The fact-families contract says so for `cisco_iosxe`.

`empty_lines: ['^% BGP not active$']` on both steps. `% Invalid input detected` is not covered, so
it is `parse_failed`.

## ospf_interfaces

Steps 2 and 3 send the same command, written `<router ospf>` here:
`show running-config \| include ^router ospf\|^ area [0-9.]+ (stub\|nssa)`

| Step | Command | Template | Linked by |
| ---- | ------- | -------- | --------- |
| 1 | `show ip ospf interface` | `show_ip_ospf_interface.textfsm` | creates rows |
| 2 | `<router ospf>` | `show_running_config_include_router_ospf.textfsm` (`vrf` per instance) | `join_on: [instance]` |
| 3 | `<router ospf>` | `show_running_config_include_router_ospf_area.textfsm` (`area_type` per area) | `join_on: [instance, area]` |

`merge_on: [interface]`, `unmatched: ignore` on steps 2 and 3,
`defaults: { vrf: default, area_type: normal, passive: 'no' }`.

Map (R14): `instance` (`Process ID`), `router_id`, `interface`, `area`, `network_type`
(`BROADCAST`→`broadcast`, `POINT_TO_POINT`→`point_to_point`, `LOOPBACK`→`loopback`, ...),
`cost`, `passive` (`No Hellos (Passive interface)`→`yes`, default `no`), `state` (`DR`→`dr`,
`BDR`→`bdr`, `DROTHER`→`drother`, `POINT_TO_POINT`, `LOOPBACK`, `WAITING`, `DOWN`), `dr_router_id`,
`bdr_router_id`, `auth_type`.

- A loopback has no `State` line (R19). Its `state` is `loopback`, read from
  `Loopback interface is treated as a stub Host`. `state` stays required: an interface with neither line
  makes the family `parse_failed`.
- `auth_type`: `Cryptographic authentication enabled` gives `message_digest`, since the line names no
  algorithm. Any other `... authentication enabled` line gives `other` until it is recorded. No line
  gives `unknown` (R14). The key ID line is skipped.

## ospf_neighbours

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show ip ospf neighbor detail` | `show_ip_ospf_neighbor_detail.textfsm` |
| 2 | `show ip ospf interface` | `show_ip_ospf_interface.textfsm` |
| 3 | `show running-config \| include ^router ospf\|^ area [0-9.]+ (stub\|nssa)` | `show_running_config_include_router_ospf.textfsm` |

`merge_on: [interface, neighbour_router_id]`; step 2 `join_on: [interface]`, step 3
`join_on: [instance]`, both `unmatched: ignore`; `defaults: { vrf: default }`.

Map: `neighbour_router_id` (`Neighbor X`), `neighbour_address` (`interface address`), `interface`
and `area` (`In the area N via interface X`), `state` (`FULL`→`full`, `2WAY`→`2way`, ...). Step 2
gives `instance` and `router_id` by `interface`. Step 3 gives `vrf` by `instance`. A step 2 or 3
row never creates a neighbour row.

## local_users

No recipe. `unsupported` with `no_recipe` (spec FR-015).

## Pack README additions

- The releases and models each family was recorded on (R15 table).
- Which fixtures are recorded and which are written by hand (spec FR-013, SC-006).
- Known gaps: no v2c communities, `snmp` `empty` means no v3 user, no `snmp` API row (R7); no
  `local_users` (FR-015); legacy `tacacs-server host` and
  `server-private` lines give `parse_failed` (R8); BGP VRF
  neighbours not recorded (R13); the releases BGP rows were recorded on (R15); the C9200 and C9300LM
  refuse `show bgp all` (R13); the two `aaa_servers` gaps above.
- The outputs written, not recorded: the lab outputs with only lines that give no row (R19).
- BGP needs the `network-advantage` license: with `network-essentials` the device refuses `show bgp all`
  and `bgp_peers` is `parse_failed` (R19).
- 17.15 converts `tacacs-server host` lines to server blocks, so they are read there (R19).
- The account: plain privilege 15, which the device does not stop from configuring (R16), replacing
  "every command runs at privilege 1".
