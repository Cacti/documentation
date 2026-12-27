# How To Extend snmpd with custom script/data

Expose a numeric script result through your SNMP agent, then
[graph the resulting OID](Graph-a-Single-SNMP-OID.md). Use `GAUGE` for
a reading such as temperature and `COUNTER` for a cumulative event count.

Run a trusted script by its full path. Check that the agent's service
account can execute it and that the collector can read the result. These
examples use the local Net-SNMP client configuration for authentication.

## Linux Net-SNMP

Add this test to your active `snmpd.conf` and restart the agent.

```console
extend test /bin/echo 15
```

Check that the first output line contains the number `15`.

```console
snmpwalk 127.0.0.1 nsExtendOutput1
NET-SNMP-EXTEND-MIB::nsExtendOutput1Line."test" = STRING: 15
NET-SNMP-EXTEND-MIB::nsExtendOutputFull."test" = STRING: 15
NET-SNMP-EXTEND-MIB::nsExtendOutNumLines."test" = INTEGER: 1
NET-SNMP-EXTEND-MIB::nsExtendResult."test" = INTEGER: 0
```

Translate the instance name to a numeric OID. Keep the inner quotes.

```console
snmptranslate -On 'NET-SNMP-EXTEND-MIB::nsExtendOutput1Line."test"'
```

The final bytes encode the name `test`. Translate the OID again if you
change the name. Replace the test command with your script and verify
that it returns just the number on the first line.

```console
.1.3.6.1.4.1.8072.1.3.2.3.1.1.4.116.101.115.116
```

<a id="freebsd-bnsmpd"></a>

## FreeBSD BSNMPD

Install the `bsnmp-ucd` module.

```console
pkg install bsnmp-ucd
```

Add these lines to `/etc/snmpd.config` and restart `bsnmpd`.

```console
begemotSnmpdModulePath."ucd" = "/usr/local/lib/snmp_ucd.so"
%ucd
extNames.0 = "first command"
extCommand.0 = "/path/to/script.sh"
extNames.1 = "second command"
extCommand.1 = "/path/to/script.sh param1"
```

The first command uses index `0`. Graph the result under `.101.0`. The
name under `.2.0` helps identify the command.

```console
snmpwalk 127.0.0.1 .1.3.6.1.4.1.2021.8.1.2.0
.1.3.6.1.4.1.2021.8.1.2.0 = STRING: first command

snmpwalk 127.0.0.1 .1.3.6.1.4.1.2021.8.1.101.0
.1.3.6.1.4.1.2021.8.1.101.0 = STRING: 15
```

---

Copyright (c) 2004-2026 The Cacti Group
