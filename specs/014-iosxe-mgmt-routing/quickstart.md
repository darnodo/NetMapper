# Quickstart: validating the IOS-XE management and routing families

Run guide. What each recipe sends and fills is in
[contracts/cisco-iosxe-families.md](contracts/cisco-iosxe-families.md), the decisions in
[research.md](research.md).

Section 1 needs no lab. Sections 2 and 3 need the `NetLab` VM and `test/lab-iosxe` (feature 013's
quickstart section 3 for deploy and readiness; the Cat9kv boots in 12 to 16 minutes).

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

## 2. Check the commands on the lab (plan step 1, before any implementation)

Deploy `test/lab-iosxe` and wait for `cat1` as in 013's quickstart section 3.

### 2a. Lab-only configuration on `cat1`

Applied by hand as `admin`, for this check only. Every secret is a distinctive lab value, so
`TestNoSecretInRecordedOutput` can catch it if a command prints it. If the check passes, the same
lines go into `test/lab-iosxe/cat1.cfg` during implementation.

```text
aaa new-model
tacacs server nm-tac-1
 address ipv4 172.20.22.250
 key nm-lab-secret-tacacs
radius server nm-rad-1
 address ipv4 172.20.22.251 auth-port 1812 acct-port 1813
 key nm-lab-secret-radius
aaa group server tacacs+ NM-TAC
 server name nm-tac-1
aaa group server radius NM-RAD
 server name nm-rad-1
aaa authentication login default local
aaa authorization exec default local
aaa accounting exec default start-stop group NM-TAC
snmp-server group nm-v3 v3 priv
snmp-server user nm-v3user nm-v3 v3 auth sha nm-lab-secret-auth priv aes 128 nm-lab-secret-priv
snmp-server community nm-lab-secret-community RO
ntp server 172.20.22.252
logging host 172.20.22.253
ip name-server 172.20.22.254
ip http server
ip http secure-server
ip http client password nm-lab-secret-httpc
ip vrf nm-test
interface Loopback99
 ip vrf forwarding nm-test
netconf-yang
restconf
parser view netmapper-ro
 secret nm-lab-secret-view
 commands exec include all show
username netmapper view netmapper-ro secret nm-lab-secret-netmapper
```

`aaa authorization exec default local` makes the session land at the view, not at privilege 1.
IOS-XE creates a `parser view` only from the root view: run `enable view` first, which needs an
enable secret on `cat1` (to check when applying).
The addresses are unused ones of the lab management subnet; nothing needs to answer.

### 2b. Account checks (research R16)

Logged in as `netmapper`:

| Command | Expected | If not |
| ------- | -------- | ------ |
| `show privilege` | the view, or level 15 | stop |
| `configure terminal` | refused | stop |
| `show running-config \| include ^aaa` | the `aaa` lines of 2a | stop: the view hides configuration |

### 2c. Command forms (research R5, R7 to R14)

Each output is saved as `specs/014-iosxe-mgmt-routing/recordings/cat1_<template base>.raw`, with `_empty`
before `.raw` when it gives no row, once per template that reads it (contract). The count of 1 is
saved as `cat1legacy_show_running_config_count_server_host_rejected_empty.raw`. Then each is grepped
for `nm-lab-secret-`. Any hit means the pattern is wrong: stop, do not commit the file, and fix the
filter. The files move to `packs/cisco_iosxe/testdata/lab/` with the story that reads them.

Before applying 2a, record as `admin` each output that holds only lines giving no row, with just
those lines configured, as `cat1norow_<template base>_empty.raw`.

| Family | Command | Look for |
| ------ | ------- | -------- |
| snmp | `show snmp user` | `nm-v3user`, SHA, AES128; no key, no community |
| aaa_servers | `show running-config \| include ^aaa group server\|^ server name\|^ ip vrf forwarding\|^tacacs server\|^radius server\|^ address ipv\|^ port\|^interface \|^!` | both servers and groups; no `key` line |
| aaa_servers | `show running-config \| count ^(tacacs\|radius)-server host\|^ server-private` | the exact wording of the count line, with 0 |
| aaa_servers | the same after adding `tacacs-server host 172.20.22.249 key nm-lab-secret-legacy`, then removing it | a count of 1 |
| aaa_methods | `show running-config \| include ^aaa` | the method lists |
| management_apis | `show running-config \| include ^ip http server\|^ip http secure-server\|^ip http port\|^ip http secure-port\|^no ip http server\|^no ip http secure-server\|^netconf-yang\|^restconf\|^line vty\|transport input` | `ip http server`, `netconf-yang`, `restconf`, vty lines |
| aaa_servers | the count after adding a `server-private 172.20.22.248 key nm-lab-secret-private` line to `NM-TAC`, then removing it; saved as `cat1private_show_running_config_count_server_host_rejected_empty.raw` | a count of 1 |
| management_apis | with `line vty 0 4` at `transport input none` and `line vty 5 15` at `transport input ssh`, set from the console and restored after; saved with alias `cat1vty` | the closed block first |
| management_apis | the same after `no ip http server` | whether `no ip http server` is printed |
| management_servers | `show running-config \| include ^ntp server\|^logging host\|^ip name-server\|^logging` | one NTP, one syslog, one DNS line |
| bgp_peers | `show bgp all summary`, `show bgp all neighbors` | `% BGP not active` on 17.15.1 |
| ospf_* | `show ip ospf interface`, `show ip ospf neighbor detail`, `show running-config \| include ^router ospf\|^ area [0-9.]+ (stub\|nssa)` | blank outputs; the wording when OSPF is off |

Also: the 013 commands (`show version`, `show lldp neighbors detail`, `show interfaces`, `show vlan
brief`, `show interfaces switchport`, `show interfaces trunk`) through the view, to confirm R17.

If a check fails, the finding goes back into research before tasks.

## 3. Crawl the lab

Same setup as [013's quickstart](../013-cisco-iosxe-pack/quickstart.md) section 4.

```sh
netmapper run --config test/lab-iosxe/netmapper.yaml --perimeter lab-iosxe --seed-set iosxe-seeds
curl -s -H "Authorization: Bearer $TOKEN" localhost:8080/v1/devices/cat1/facts/aaa_methods | jq
```

Expected on `cat1`:

- the eight families `collected` or `empty`, none `unsupported` with `no_recipe` (spec SC-001);
- `local_users` `unsupported` with `no_recipe` (FR-015);
- `ospf_*` and `bgp_peers` `empty` unless the lab configures them;
- the 013 families unchanged at privilege 15 (research R17);
- the stored raw output of every new command holds no lab secret (SC-003):

```sh
grep -rE 'nm-lab-secret-|key 7 [0-9A-F]{6,}|secret [589] ' <object store export of the snapshot>
```

Replay check: replaying the snapshot's stored outputs through the pack gives the same rows.

Destroy the lab after use, as in 013.
