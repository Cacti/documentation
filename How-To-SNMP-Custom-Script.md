# How To Extend snmpd with custom script/data

Some SNMP agents can run custom scripts or programs. You can read the output of
the script through an OID and graph it in Cacti. An example is the thermometer
on a USB port. This page shows how to expose the output with Net-SNMP and with
the FreeBSD BSNMPD. Then follow [Graph a Single SNMP
OID](Graph-a-Single-SNMP-OID.md) to graph the OID. Use the data source type
`GAUGE` for a value that goes up and down, and `COUNTER` for a value that only
increases.

The SNMP agent runs the command that you configure, so use only a trusted
command with a full path. Check the access rules of the agent, because the
user that runs the agent must be able to run the command.

## Linux Net-SNMP

Add a line to `/etc/snmpd.conf` and restart snmpd:

```console
extend test /bin/echo hello
```

The result will be here:

```console
snmpwalk -v2c -c testing 127.0.0.1 nsExtendOutput1
NET-SNMP-EXTEND-MIB::nsExtendOutput1Line."test" = STRING: hello
NET-SNMP-EXTEND-MIB::nsExtendOutputFull."test" = STRING: hello
NET-SNMP-EXTEND-MIB::nsExtendOutNumLines."test" = INTEGER: 1
NET-SNMP-EXTEND-MIB::nsExtendResult."test" = INTEGER: 0
```

For Cacti you need a numeric OID. Use snmptranslate:

```console
snmptranslate -On NET-SNMP-EXTEND-MIB::nsExtendOutput1Line."test"
```

The result is the numeric OID that you can use in Cacti:

```console
.1.3.6.1.4.1.8072.1.3.2.3.1.1.4.116.101.115.116
```

## FreeBSD BSNMPD

Install bsnmp-ucd:

```console
pkg install bsnmp-ucd
```

Add these lines to `/etc/snmpd.config` and restart bsnmpd:

```console
begemotSnmpdModulePath."ucd" = "/usr/local/lib/snmp_ucd.so"
%ucd
extNames.0 = "first command"
extCommand.0 = "/path/to/script.sh"
extNames.1 = "second command"
extCommand.1 = "/path/to/script.sh param1"
```

The name and result of the first command share the same index:

```console
snmpwalk -v2c -c testing 127.0.0.1 .1.3.6.1.4.1.2021.8.1.2.0
.1.3.6.1.4.1.2021.8.1.2.0 = STRING: first command

snmpwalk -v2c -c testing 127.0.0.1 .1.3.6.1.4.1.2021.8.1.101.0
.1.3.6.1.4.1.2021.8.1.101.0 = STRING: 15
```

---

Copyright (c) 2004-2026 The Cacti Group
