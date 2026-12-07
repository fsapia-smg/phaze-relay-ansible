# Phaze relay – Ansible deployment

Deploys the [Phaze relay](https://help.phaze.app/articles/3819385495-phaze-relay-setup)
on a dual-homed Ubuntu server:

```
                 internet / Phaze clients
                          │  UDP 41000
                 ┌────────▼────────┐
   DMZ NIC  ─────┤  phaze-relay    ├───── LAN NIC
 (relay traffic, │  Ubuntu server  │  (management only:
  default gw,    └─────────────────┘   SSH 22/tcp, SNMP 161/udp)
  out TCP 443 → relay.phaze.app)
```

| Role             | What it does |
|------------------|--------------|
| `policy_routing` | Source-based routing so replies leave by the NIC the traffic came in on (see below). Loose `rp_filter` on the DMZ NIC. |
| `firewall`       | UFW: deny in / allow out. LAN NIC: SSH from `ssh_allowed_cidrs`, SNMP from `snmp_allowed_hosts`. DMZ NIC: UDP `phaze_relay_udp_port` from `phaze_relay_allowed_sources`. Nothing else inbound. |
| `snmp`           | `snmpd`, SNMPv2c read-only community, bound to the LAN IP only. |
| `phaze_relay`    | Installs the relay per the vendor readme's *Appendix A (manual install)*: system user, binary from the CDN (checked against the published `SHA256SUMS`), vendor updater as `phaze-relay-update`, 8 MiB UDP socket buffers, and the systemd unit with your key. Checks the service is up and listening. |

## Usage

```bash
ansible-galaxy collection install -r requirements.yml
cp group_vars/phaze_relay/vault.yml.example group_vars/phaze_relay/vault.yml
$EDITOR group_vars/phaze_relay/vault.yml          # relay key + SNMP community
ansible-vault encrypt group_vars/phaze_relay/vault.yml
$EDITOR inventory/hosts.yml group_vars/phaze_relay/vars.yml
ansible-playbook site.yml --ask-vault-pass --check --diff   # dry run
ansible-playbook site.yml --ask-vault-pass
```

Get the relay key from the Phaze admin panel (Relays › New Key). After the
first run, set the relay's **public address and port** in
<https://dashboard.phaze.app/relays>.

Tags let you run one part: `--tags firewall`, `snmp`, `relay`, `routing`.

### Variables you must set (`group_vars/phaze_relay/vars.yml`)

| Variable | Meaning |
|----------|---------|
| `lan_interface`, `dmz_interface` | NIC names, e.g. `ens18` / `ens19` |
| `dmz_gateway` | Gateway on the DMZ subnet |
| `lan_gateway` | Optional – only if SSH/SNMP comes from LAN subnets that aren't directly on the LAN NIC |
| `ssh_allowed_cidrs` | Networks allowed to SSH (LAN NIC) |
| `snmp_allowed_hosts` | Monitoring hosts allowed to poll SNMP (LAN NIC) |
| `snmp_location`, `snmp_contact` | SNMP system info |

Vault: `vault_phaze_relay_key`, `vault_snmp_community`.

## Day-2 operations

| Task | How |
|------|-----|
| Upgrade relay to latest | `ansible-playbook site.yml --ask-vault-pass --tags relay -e phaze_relay_update=true` (the old binary is kept as `/usr/local/bin/phaze-relay.prev`). Without the flag the playbook never upgrades. |
| Rotate the relay key | Update `vault_phaze_relay_key`, re-run with `--tags relay`. The service restarts. |
| Change UDP port | Change `phaze_relay_udp_port`, re-run (firewall + unit). Remove the old UFW rule by hand (`ufw status numbered`, `ufw delete N`). Update the dashboard. |
| Debug logging | `-e phaze_relay_log_level=debug`, then switch back. Logs: `journalctl -u phaze-relay -f` |

The vendor's `/usr/local/bin/phaze-relay-update` still works, but it upgrades
outside Ansible. Prefer the `phaze_relay_update` flag.

## Design notes

- **Manual install, not `install.sh`.** `install.sh` exits once a unit exists, so
  it can't rotate keys or change flags. Following Appendix A lets Ansible own
  the unit file. The unit template matches the vendor's apart from `ExecStart`,
  so the updater won't keep writing `phaze-relay.service.new`.
- **Policy routing.** LAN workstations reach the relay on its *DMZ* IP, so
  those packets arrive on the DMZ NIC. Without a rule, the replies (to a LAN
  address) would leave by the LAN NIC. That's asymmetric, and stateful
  firewalls drop it. A rule `from <dmz_ip> → table 100 (default via
  dmz_gateway)` fixes this. It's written as a systemd-networkd drop-in for
  netplan's generated file (`/etc/systemd/network/10-netplan-<if>.network.d/`).
  netplan doesn't reliably merge `routes`/`routing-policy` lists across YAML
  files, and networkd removes "foreign" routes it didn't create, so plain
  `ip rule` commands wouldn't survive. Your existing netplan files are not
  touched. Requires static IPs and netplan with the networkd renderer (the
  Ubuntu Server default). To disable: `policy_routing_enabled: false`.
- **Key exposure.** The relay only accepts its key as a CLI flag (`--key`).
  The unit file is `0600`, but the key is still visible to local users via
  `ps` / `systemctl show`. Keep shell access to this host limited to admins.
- **SNMP v2c** sends the community in cleartext, so it's only allowed on the
  LAN NIC, from the listed hosts, and is read-only.
- **Outbound** traffic is not filtered. The relay only needs TCP 443 to
  `relay.phaze.app` plus DNS; filter that upstream if required.
- **IPv4 only.** UFW rules and policy routing assume IPv4.
