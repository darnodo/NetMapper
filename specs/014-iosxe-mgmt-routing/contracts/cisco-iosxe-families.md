# Contract: IOS-XE recipes for the management and routing families

What `packs/cisco_iosxe` adds in this feature: one recipe per family, its commands, and how
output maps to the existing row shape (`internal/fact`, fact-families contract of features 007,
010 and 011). Field names and enums are those of the schema; this contract adds no field except
the two `api` values of R9 and the `ASN` rule of R12, both pending approval.

Every recipe: `transport: ssh`, `versions: '>=17.6'` (research R15). Every command starts with
the `show` prefix (the pack's `read_only`). No `| section`, one `| include` or `| count` per command, no
pattern matching a secret-bearing line (R5).

## snmp

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show snmp user` | `show_snmp_user.textfsm` |

Map: `version: '=v3'`, `user`, `group`, `auth_protocol`, `priv_protocol`. Values as R7. The engine
ID is not kept. Blank output (timestamp lines only) is `empty`.

No v2c row (R7).

## aaa_servers

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show running-config \| include ^aaa group server\|^ server name\|^ ip vrf forwarding\|^tacacs server\|^radius server\|^ address ipv\|^ port` | `show_running_config_include_aaa_servers.textfsm` |
| 2 | `show running-config \| count ^(tacacs\|radius)-server host` | `show_running_config_count_server_host.textfsm` |

Map: `protocol` (`tacacs+`→`tacacs`, `radius`), `address`, `port` (RADIUS `auth-port`; TACACS+
` port` or default 49), `vrf` (group's ` ip vrf forwarding`, default `default`), `group`.
`merge_on: [protocol, address, port, vrf]`. Step 2: a count of 0 is `empty_lines`, any other
count is an error (R8).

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
| 1 | `show running-config \| include ^ip http\|^no ip http\|^netconf-yang\|^restconf\|^ip ssh\|^line vty\|transport input` | `show_running_config_include_management_apis.textfsm` |

Rows (R9):

| api | From | enabled | transport | port |
| --- | ---- | ------- | --------- | ---- |
| ssh | each `line vty` block's `transport input` | `yes` when `ssh` or `all` | | |
| telnet | the same | `yes` when `telnet` or `all` | | |
| netconf | `netconf-yang` | `yes` | `ssh` | 830 |
| http (if approved) | `ip http server` / `ip http secure-server` / `no ip http ...` | `yes` / `no` | `http` / `https` | as printed (`ip http port`, `ip http secure-port`) |
| restconf (if approved) | `restconf` | `yes` | `https` | |

`merge_on: [api, transport]`, with `yes` winning over `no` across vty blocks. An API with no line
has no row. `vrfs` is left absent: the configuration does not bind these services to a VRF in any
recording.

## management_servers

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show running-config \| include ^ntp server\|^logging host\|^ip name-server\|^logging` | `show_running_config_include_management_servers.textfsm` |

Map: `service` (`ntp`, `syslog`, `dns`), `address`, `port` (`logging host ... transport udp port N`
only), `vrf` (`vrf X` when printed, default `default`). `ip name-server` lists several addresses
on one line: one row each (`split`). Other `logging` lines are skipped (R10).

## bgp_peers

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show bgp all summary` | `show_bgp_all_summary.textfsm` |
| 2 | `show bgp all neighbors` | `show_bgp_all_neighbors.textfsm` |

Map (R13): `vrf` (`default`; a VRF neighbour is an error), `peer_address`, `peer_as` (`ASN` rule),
`type` (`internal link`→`ibgp`, `external link`→`ebgp`), `state` (lowercased `BGP state =`; a
prefix count in the summary means `established`), `shutdown` (`Administratively shut down`→`yes`,
default `no`), `dynamic` (default `no`), `local_as` (summary `local AS number`, `ASN` rule),
`router_id` (summary `BGP router identifier`), `configured_address_families` and
`negotiated_address_families` (sets, normalised to the schema's words), `peer_router_id`
(`remote router ID`), `peer_group`, `description`. `merge_on: [vrf, peer_address]`.

`empty_lines: ['^% BGP not active$']` on both steps. `% Invalid input detected` is not covered, so
it is `parse_failed`.

## ospf_interfaces

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show ip ospf interface` | `show_ip_ospf_interface.textfsm` |
| 2 | `show running-config \| include ^router ospf\|^ area [0-9.]+ (stub\|nssa)` | `show_running_config_include_router_ospf.textfsm` |

Map (R14): `instance` (`Process ID`), `router_id`, `interface`, `area`, `network_type`
(`BROADCAST`→`broadcast`, `POINT_TO_POINT`→`point_to_point`, `LOOPBACK`→`loopback`, ...),
`cost`, `passive` (`No Hellos (Passive interface)`→`yes`, default `no`), `state` (`DR`→`dr`,
`BDR`→`bdr`, `DROTHER`→`drother`, `POINT_TO_POINT`, `LOOPBACK`, `WAITING`, `DOWN`), `dr_router_id`,
`bdr_router_id`, `auth_type` (only when printed). From step 2: `vrf` per instance (default
`default`) and `area_type` per area (default `normal`), merged on `instance` and `area`.

## ospf_neighbours

| Step | Command | Template |
| ---- | ------- | -------- |
| 1 | `show ip ospf neighbor detail` | `show_ip_ospf_neighbor_detail.textfsm` |
| 2 | `show ip ospf interface` | `show_ip_ospf_interface.textfsm` |
| 3 | `show running-config \| include ^router ospf\|^ area [0-9.]+ (stub\|nssa)` | `show_running_config_include_router_ospf.textfsm` |

Map: `neighbour_router_id` (`Neighbor X`), `neighbour_address` (`interface address`), `interface`
and `area` (`In the area N via interface X`), `state` (`FULL`→`full`, `2WAY`→`2way`, ...). Step 2
gives `instance` and `router_id` by `interface`. Step 3 gives `vrf` by `instance`. A step 2 or 3
row never creates a neighbour row.

## local_users

No recipe. `unsupported` with `no_recipe` (spec FR-015).

## Pack README additions

- The releases and models each family was recorded on (R15 table).
- Which fixtures are rebuilt from a configuration and which were typed (spec FR-013, SC-006).
- Known gaps: no v2c communities, `snmp` `empty` means no v3 user, no `snmp` API row (R7); no
  `local_users` (FR-015); legacy `tacacs-server host` lines give `parse_failed` (R8); BGP VRF
  neighbours not recorded (R13); BGP rows recorded on 17.15.4 only (R15); the C9200 and C9300LM
  refuse `show bgp all` (R13); `http` and `restconf` if the amendment is not approved (R9).
- The account: privilege 15 in a read-only CLI view (R16), replacing "every command runs at
  privilege 1".
