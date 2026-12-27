# How To Set Up SSH Tunnels to Graph a Remote Unix Server

<a id="how-to-setup-ssh-tunnels-to-graph-a-remote-unix-server"></a>

Use SSH local forwarding when the assigned collector can reach an SSH
gateway and that gateway can reach a Unix host running SNMP over **TCP**.
SSH local forwarding cannot carry ordinary UDP SNMP traffic. For UDP-only
devices, use a [remote collector](How-To-Setup-Remote-Pollers.md) or a VPN.

![Collector, gateway and monitored host](images/device-templates-ssh-tunnel.png)

This example adapts [fmangeant's original instructions](https://forums.cacti.net/viewtopic.php?t=24960).
The listener runs on the collector's loopback address. The gateway opens
the connection to the target. SSH protects the first leg of the route.
Use SNMPv3 with privacy to protect traffic beyond the gateway.

## Configuring the SSH tunnel

On the collector, use a dedicated account with SSH access to the gateway.
Verify the gateway host key and restrict forwarding on the gateway to the
required destination. Replace `gateway.example.org` and `192.168.1.2` with
your gateway and target. Run the command in the foreground for the first
test.

```sh
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:10000:192.168.1.2:161 cactiuser@gateway.example.org
```

Leave this session open while testing from a second terminal. A successful
SSH connection confirms the local listener can start. The SNMP test below
checks the remaining route.

### Making the tunnel persistent (systemd)

After testing, stop the foreground session. Confirm the service account can
connect without an interactive prompt. On a systemd host, create
`/etc/systemd/system/cacti-ssh-tunnel.service` with your own account and
addresses.

```ini
[Unit]
Description=SSH tunnel for Cacti SNMP polling
After=network-online.target
Wants=network-online.target

[Service]
User=cactiuser
ExecStart=/usr/bin/ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -L 127.0.0.1:10000:192.168.1.2:161 cactiuser@gateway.example.org
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

As an administrator, reload the unit files, start the service and check
its status.

```sh
systemctl daemon-reload
systemctl enable --now cacti-ssh-tunnel
systemctl status cacti-ssh-tunnel
```

<a id="configuring-net-snmp"></a>

## Configuring Net-SNMP on the target server

Configure `snmpd` to accept TCP connections on the target interface. Preserve
existing listeners that other clients need. For example, the TCP endpoint
for the target above is `tcp:192.168.1.2:161`. Restrict access to the gateway
and apply the agent's configuration changes. See the
[Net-SNMP configuration reference](https://www.net-snmp.org/docs/man/snmpd.conf.html).

<a id="testing-the-snmp-connectivity"></a>

### Testing SNMP connectivity

Use the Net-SNMP client configuration for the authorized SNMP account.
Read `sysName.0` directly from the gateway first.

```sh
snmpget tcp:192.168.1.2:161 .1.3.6.1.2.1.1.5.0
```

Repeat the request through the listener on the collector.

```sh
snmpget tcp:127.0.0.1:10000 .1.3.6.1.2.1.1.5.0
```

Both commands should return the same target name. If only the second fails,
check the SSH session, forwarding permissions and local port.

## Adding the device to Cacti

Assign the device to the collector running the tunnel. Enter
`tcp:127.0.0.1` as **Hostname** and `10000` as **SNMP Port**. Use the
target's SNMP settings and an SNMP availability check. A ping to loopback
tests the collector itself. The older screenshot shows different addresses.

![Device address and SNMP settings](images/device-templates-ssh-add-device.png)

Cacti's [PHP SNMP code](https://github.com/Cacti/cacti/blob/3233f58bdfe3b0f128c12e1cacb58c6bc0ca56f5/lib/snmp.php)
uses external Net-SNMP tools for TCP targets. Check their configured paths.
Verify the device information, then confirm that the configured poller
collects fresh values for a test graph.

---

Copyright (c) 2004-2026 The Cacti Group
