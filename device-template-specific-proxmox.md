# Graph Proxmox storage usage via SNMP extend

<a id="proxmox---external-storage-usage"></a>

Cacti ships no Proxmox device template. You can use the Linux device template
for a Proxmox host to create disk usage graphs, but it cannot read the usage of
external storage.

This page shows how to expose the usage of Proxmox volumes, which the
`pvesm status` command reports, through SNMP and how to graph it in Cacti. It
uses Net-SNMP on the Proxmox host, so the setup is the same as in [How To
Extend snmpd with custom script/data](How-To-SNMP-Custom-Script.md). You need
root access to the Proxmox host.

The examples use the volumes `alletra-lvm` and `local`:

```console
pvesm status
Name               Type     Status           Total            Used       Available        %
alletra-lvm         lvm     active     10737401856      1927315456      8810086400   17.95%
local               dir     active        98497780        23395264        70052968   23.75%
```

```console
apt-get install sudo
```

Run `visudo` and add a line:

```console
Debian-snmp ALL=(ALL) NOPASSWD: /usr/sbin/pvesm status
```

Test the setup first (see the checks after the `snmpd.conf` step below). Create
the following systemd drop-in file only if the check returns no value and the
`pvesm` command works only with access to `/tmp`. Use a drop-in rather than
editing the service file directly, so package updates do not overwrite your
changes:

```console
mkdir -p /etc/systemd/system/snmpd.service.d
cat > /etc/systemd/system/snmpd.service.d/proxmox-monitoring.conf << 'EOF'
[Service]
# PrivateTmp is disabled because some Proxmox storage backends access
# /tmp during status queries. Remove this drop-in if your storage
# backends do not require /tmp access.
PrivateTmp=false
EOF
systemctl daemon-reload
```

> **NOTE**: `PrivateTmp=false` weakens the sandbox of the snmpd service. Avoid
> setting `ProtectSystem=off` or `ProtectHome=off` unless
> you have confirmed that pvesm requires broader filesystem access on your
> specific Proxmox version. The sudoers entry above restricts the account to a
> single command, which limits the damage from a compromised snmpd process.

Create a new shell script `/usr/local/bin/monitoring.sh`:

```bash
#!/bin/bash

STORAGE="$1"

/usr/bin/sudo /usr/sbin/pvesm status | /usr/bin/awk -v lv="$STORAGE" '$1==lv {gsub("%","",$NF); print $NF}'
```

Make it executable:
`chmod 755 /usr/local/bin/monitoring.sh`

Add these lines to `/etc/snmp/snmpd.conf`. `alletra-lvm` and `local` are volume
names from `pvesm status`:

```console
extend-sh alletra-lvm /usr/local/bin/monitoring.sh alletra-lvm
extend-sh local /usr/local/bin/monitoring.sh local
```

Restart snmpd:

```console
systemctl daemon-reload
systemctl restart snmpd
```

Check that the data is in SNMP:

```console
snmpwalk -v2c -c your_community -On localhost .1.3.6.1.4.1.8072.1.3
.1.3.6.1.4.1.8072.1.3.2.1.0 = INTEGER: 2
.1.3.6.1.4.1.8072.1.3.2.2.1.2.5.108.111.99.97.108 = STRING: "/usr/local/bin/monitoring.sh"
.1.3.6.1.4.1.8072.1.3.2.2.1.2.11.97.108.108.101.116.114.97.45.108.118.109 = STRING: "/usr/local/bin/monitoring.sh"
.1.3.6.1.4.1.8072.1.3.2.2.1.3.5.108.111.99.97.108 = STRING: "local"
.1.3.6.1.4.1.8072.1.3.2.2.1.3.11.97.108.108.101.116.114.97.45.108.118.109 = STRING: "alletra-lvm"
.1.3.6.1.4.1.8072.1.3.2.2.1.4.5.108.111.99.97.108 = ""
.1.3.6.1.4.1.8072.1.3.2.2.1.4.11.97.108.108.101.116.114.97.45.108.118.109 = ""
.1.3.6.1.4.1.8072.1.3.2.2.1.5.5.108.111.99.97.108 = INTEGER: 5
.1.3.6.1.4.1.8072.1.3.2.2.1.5.11.97.108.108.101.116.114.97.45.108.118.109 = INTEGER: 5
.1.3.6.1.4.1.8072.1.3.2.2.1.6.5.108.111.99.97.108 = INTEGER: 2
.1.3.6.1.4.1.8072.1.3.2.2.1.6.11.97.108.108.101.116.114.97.45.108.118.109 = INTEGER: 2
.1.3.6.1.4.1.8072.1.3.2.2.1.7.5.108.111.99.97.108 = INTEGER: 1
.1.3.6.1.4.1.8072.1.3.2.2.1.7.11.97.108.108.101.116.114.97.45.108.118.109 = INTEGER: 1
.1.3.6.1.4.1.8072.1.3.2.2.1.20.5.108.111.99.97.108 = INTEGER: 4
.1.3.6.1.4.1.8072.1.3.2.2.1.20.11.97.108.108.101.116.114.97.45.108.118.109 = INTEGER: 4
.1.3.6.1.4.1.8072.1.3.2.2.1.21.5.108.111.99.97.108 = INTEGER: 1
.1.3.6.1.4.1.8072.1.3.2.2.1.21.11.97.108.108.101.116.114.97.45.108.118.109 = INTEGER: 1
.1.3.6.1.4.1.8072.1.3.2.3.1.1.5.108.111.99.97.108 = STRING: "23.75"
.1.3.6.1.4.1.8072.1.3.2.3.1.1.11.97.108.108.101.116.114.97.45.108.118.109 = STRING: "17.95"
.1.3.6.1.4.1.8072.1.3.2.3.1.2.5.108.111.99.97.108 = STRING: "23.75"
.1.3.6.1.4.1.8072.1.3.2.3.1.2.11.97.108.108.101.116.114.97.45.108.118.109 = STRING: "17.95"
.1.3.6.1.4.1.8072.1.3.2.3.1.3.5.108.111.99.97.108 = INTEGER: 1
```

These OIDs contain the requested information. The OID depends on the names
used in `snmpd.conf`:

```console
.1.3.6.1.4.1.8072.1.3.2.3.1.1.5.108.111.99.97.108 = STRING: "23.75"
.1.3.6.1.4.1.8072.1.3.2.3.1.1.11.97.108.108.101.116.114.97.45.108.118.109 = STRING: "17.95"
```

Graph these OIDs with the [SNMP - Generic OID
Template](Graph-a-Single-SNMP-OID.md).

---

Copyright (c) 2004-2026 The Cacti Group
