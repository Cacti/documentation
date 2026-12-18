# LDAP Authentication

Use this page to connect Cacti to an LDAP directory or to Microsoft Active
Directory, so that users sign in with their directory password. It explains
the terms, the settings, the secure connection, and three example setups.

On the Cacti 1.3 development branch, you create the connection as a **Login
Provider** of type LDAP or Active Directory. See
[Login Providers](Login-Providers.md) for the steps to create one. Cacti 1.2
instead has an **LDAP Authentication** method and **User Domains**. The
differences are listed in [Cacti 1.2](#cacti-12).

> **Note**: New authentication settings may not take effect immediately. Open
> a **new** private browser window to test every change, and keep a working
> local administrator session open while you do.

## Upgrading from Cacti 1.2

The 1.3 upgrade migrates global `ldap_*` settings and `user_domains_ldap`
rows into [Login Providers](Login-Providers.md#upgrading-from-cacti-12).
Review each provider under **Configuration > Login Providers** and test
sign-in before retiring the legacy settings.

For older installations, see the
[1.2.x LDAP guide](https://github.com/Cacti/documentation/blob/1.2.x/Settings-Auth-LDAP.md)
and [Multiple Domains](Settings-Domains.md).

<a id="defining-some-terms"></a>

## Terms

1. _LDAP_ - A protocol that defines how to ask questions of a directory and
   how the directory answers. LDAP is not a directory; it is a way to query
   one.

2. _Directory_ - A database of objects with attributes. The objects are
   usually user identities with passwords, and sometimes groups with a list
   of members. The objects are stored in a hierarchy.

3. _DN_ - Short for _distinguished name_, a string that identifies one object
   in the directory. No two objects have the same DN. In Microsoft Active
   Directory a DN looks like
   `CN=Joseph,OU=Accounting,OU=Users,DC=corp,DC=example,DC=com`.

4. _Search_ - An LDAP request in which the client sends criteria and the
   server returns the objects that match.

5. _Bind_ - An LDAP request in which the client sends a user name and a
   password to find out whether the password is correct.

6. _sAMAccountName_ - An Active Directory attribute that holds the short user
   name. It does not identify an object uniquely, whereas the DN does.

## Settings

<a id="configuring-ldap"></a>
<a id="ldap-general-settings"></a>
<a id="referrals"></a>
<a id="ldap-group-settings"></a>
<a id="specific-search-settings"></a>
<a id="ldap-cn-settings"></a>
<a id="mapping-an-ldap-user-to-a-cacti-user"></a>

![LDAP Settings Page](images/ldap-settings.png)

On the development branch, each LDAP or Active Directory provider has these
settings. The provider form also has the general fields **Name**,
**Description**, **Provider Type**, **User Template**, **Enabled**, and
**Allow "Remember Me" Cookies**. Select **Debug** when you test a connection
to write more detail to the Cacti log.

### Connection

| Setting | Default | What it changes |
| --- | --- | --- |
| **Server(s)** | Empty | A space-delimited list of DNS host names or IP addresses of LDAP servers. Cacti tries them from left to right. Do not list several servers for one-time passwords. See [One-Time Passwords](#one-time-passwords-otp--mfa). |
| **Port Standard** | 389 | The TCP port for unencrypted and **LDAP + TLS** connections. |
| **Port SSL** | 636 | The TCP port for **LDAPS** connections. |
| **Protocol Version** | Version 2 | The LDAP protocol version that the server supports. A new provider shows Version 2, so select Version 3 for most servers. Cacti uses version 3 only when no value is saved. **LDAP + TLS** needs version 3. |
| **Network Timeout** | 2 | The seconds to wait while connecting to the server. |
| **Bind Timeout** | 2 | The seconds to wait while binding to the server. |
| **Encryption** | None | **None**, **LDAPS**, or **LDAP + TLS**. See [Encryption](#encryption). |
| **TLS Certificate Requirements** | Demand | Whether Cacti verifies the certificate of the server. See [Certificate verification](#certificate-verification). |
| **Referrals** | Disabled | **Enable** or **Disabled**. Disabling referrals can speed up searches. |
| **Mode** | No Searching | How Cacti finds the user. See [Mode](#mode). |
| **Distinguished Name (DN)** | Empty | The DN pattern for **No Searching**. Cacti replaces `<username>` with the user name. |

### Group Membership

| Setting | What it changes |
| --- | --- |
| **Group Distinguished Name (DN)** | The DN of the group that a user must belong to. Leave it blank to allow any user who authenticates successfully. |
| **Group Member Attribute** | The attribute of the group that lists its members, for example `member`. |
| **Group Member Type** | Whether the attribute holds the full **Distinguished Name** or the **Username**. |

### Search Settings

| Setting | What it changes |
| --- | --- |
| **Search Base** | The part of the directory that Cacti searches, for example `ou=people,dc=example,dc=com`. A narrower base is faster and also limits who can sign in. |
| **Search Filter** | The criteria that find the user. Cacti replaces `<username>` with the user name. The filter must be valid LDAP syntax and must be in parentheses, for example `(sAMAccountName=<username>)`. |
| **Search Distinguished Name (DN)** | The service account that Cacti binds as for **Specific Searching**. |
| **Search Password** | The password of that service account. |

A filter can be more complex:

```text
(&(sAMAccountName=<username>)(memberOf=CN=cacti-admins,OU=Admin_Groups,OU=Groups,DC=corp,DC=company,DC=com))
```

### Claims

When Cacti creates a local account for a directory user, it can fill in two
fields from the directory. If the account already exists, Cacti does not
update it from the directory.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Full Name Attribute** | `displayName` for Active Directory, `cn` for LDAP | The attribute that holds the full name of the user. |
| **Email Attribute** | `mail` | The attribute that holds the email address of the user. |

Cacti keeps personal settings, such as the theme and language, in its own
database. The directory does not store them, so Cacti creates a local
identity for every directory user who signs in.

### Mode

Cacti has three ways to find the directory entry of a user.

1. _No Searching_ - Cacti binds to the server with the user name and password
   that the user typed. First it changes the user name with the pattern in
   **Distinguished Name (DN)**, for example to add a domain suffix or a
   NetBIOS prefix: `<username>@example.com` or `domain\<username>`.

2. _Anonymous Searching_ - Cacti connects without credentials and searches for
   the user name to get the DN. It then binds with that DN and the typed
   password. By default, Active Directory refuses anonymous searches.

3. _Specific Searching_ - Cacti binds with a service account, searches for the
   user name to get the DN, and then binds with that DN and the typed
   password.

### Encryption

1. _None_ - Plain text, normally on TCP port 389. Passwords cross the network
   in clear text between Cacti and the directory.

2. _LDAPS_ - LDAP inside TLS, normally on TCP port 636. Active Directory does
   not offer it by default, because it needs a certificate on the domain
   controllers.

3. _LDAP + TLS_ - Plain LDAP on port 389, where the client sends a STARTTLS
   command to start encryption.

Some directories answer only some request types when the connection is not
encrypted.

> **Warning**: Use **LDAPS** or **LDAP + TLS** with certificate verification
> in production. With **None**, anyone on the network path can read the
> passwords of your users.

### Group checks

Cacti can require that a user belongs to a directory group. It sends a
_compare_ request that asks the server whether the group has the attribute
**Group Member Attribute** with the user as its value. For example: does the
group `CN=cacti-admins,OU=Admin_Groups,OU=Groups,DC=corp,DC=company,DC=com`
have a `member` attribute with the value
`CN=Joseph,OU=Admins,DC=example,DC=com`? Naming a provider after an
administrative group does not restrict access.

<a id="controlling-certificate-verification-strictness"></a>

## Certificate verification

When you use **LDAPS** or **LDAP + TLS**, Cacti, as the LDAP client, must
trust the certificate that the directory server presents. Two things decide
this:

- **Which certificate authorities are trusted.** PHP uses the system OpenLDAP
  library, which reads `/etc/ldap/ldap.conf` (Debian and Ubuntu) or
  `/etc/openldap/ldap.conf` (RHEL, Rocky Linux, AlmaLinux).
- **How strict the check is.** This is the **TLS Certificate Requirements**
  setting of the provider. Whenever **Encryption** is **LDAPS** or
  **LDAP + TLS**, Cacti sets `TLS_REQCERT` in the environment and the PHP
  option `LDAP_OPT_X_TLS_REQUIRE_CERT` from that setting. It overrides any
  `TLS_REQCERT` line in `ldap.conf`, so editing that line alone has no effect.

| Choice | Behavior of the OpenLDAP client |
| --- | --- |
| **Demand** (default) | Requests a certificate and ends the connection if none is provided or if it is not valid. |
| **Hard** | The same as **Demand**. |
| **Try** | Ends the connection if the certificate is not valid, but continues if the server provides none. |
| **Allow** | Continues even if the certificate is not valid or missing. |
| **Never** | Does not request or check a certificate. |

> **Warning**: Keep **TLS Certificate Requirements** on **Demand** or
> **Hard** in production. **Allow**, **Try**, and **Never** let an attacker
> who can intercept the connection present a false certificate and capture
> the passwords of your users. Use them only for a short test.

### Adding a CA certificate on Linux

If the directory server uses a certificate signed by an internal CA or a
self-signed certificate, install the CA certificate on the Cacti server and
configure the OpenLDAP client library to trust it.

**Debian and Ubuntu:**

```shell
# Copy the CA certificate
cp /path/to/internal-ca.crt /usr/local/share/ca-certificates/internal-ca.crt

# Update the system trust store
update-ca-certificates

```

Add the following line to `/etc/ldap/ldap.conf` if not already present:

```console
TLS_CACERT /etc/ssl/certs/ca-certificates.crt
```

**RHEL, Rocky Linux, and AlmaLinux:**

```shell
# Copy the CA certificate
cp /path/to/internal-ca.crt /etc/pki/ca-trust/source/anchors/internal-ca.crt

# Update the system trust store
update-ca-trust extract

```

Add the following line to `/etc/openldap/ldap.conf` if not already present:

```console
TLS_CACERT /etc/pki/tls/cert.pem
```

### Verifying the configuration

Test the LDAP TLS connection from the Cacti server before enabling it in Cacti:

```shell
# Test LDAPS (port 636)
openssl s_client -connect ldap.example.com:636 -CAfile /path/to/ca.crt

# Test STARTTLS (port 389)
openssl s_client -connect ldap.example.com:389 -starttls ldap -CAfile /path/to/ca.crt
```

> **Note**: `openssl s_client` verifies the certificate chain but does not
> check the server hostname. Use `ldapsearch` or a dedicated TLS testing tool
> (for example `testssl.sh`) to confirm hostname validation.

```shell
# Full LDAP query over TLS using ldapsearch (-W prompts for password)
ldapsearch -H ldaps://ldap.example.com -b "dc=example,dc=com" \
  -D "cn=service,dc=example,dc=com" -W "(cn=testuser)"
```

A successful `CONNECTED` and `Verify return code: 0 (ok)` in the `openssl`
output confirms the Cacti server trusts the certificate.

### Adding a CA certificate on Windows (IIS)

On Windows, PHP's LDAP extension uses the Windows Certificate Store. Import the
CA certificate using the Microsoft Management Console:

1. Open `mmc.exe`, go to **File > Add/Remove Snap-in**, add
   **Certificates** for the **Computer account**.
2. Expand **Trusted Root Certification Authorities > Certificates**.
3. Right-click, select **All Tasks > Import**, and follow the wizard to import
   the CA certificate (`.crt` or `.cer` file).
4. Restart the IIS service (`net stop w3svc && net start w3svc`) for the
   change to take effect.

## One-Time Passwords (OTP / MFA)

Cacti supports directories where users authenticate with a One-Time Password
(OTP) or another Multi-Factor Authentication (MFA) token, but the LDAP _Mode_
must be chosen so that the user's single-use credential is presented to the
directory only once.

On a single-server authentication path, Cacti binds the user's password exactly
once, during the final authentication step.  The Distinguished Name (DN) lookup
that precedes it never uses the user's password (see the note on multi-server
failover below):

- _No Searching_ performs no bind during the lookup (the DN is built from the
  template), then binds once as the user.
- _Anonymous Searching_ binds anonymously to locate the DN, then binds once as
  the user.
- _Specific Searching_ binds with the service account to locate the DN, then
  binds once as the user.

Group membership checks, when enabled, reuse the connection that was already
bound with the user's credential and do not perform a second bind.

Because Active Directory refuses anonymous searches by default, an OTP/MFA
deployment on AD should use _Specific Searching_ with a dedicated service
account.  The service account performs the directory search so that the user's
one-time code is preserved for the single authentication bind.  _No Searching_
is also safe for OTP when the DN template alone identifies the user, since it
performs no directory lookup; choose _Specific_ or _Anonymous Searching_ only
when a lookup is actually required to resolve the DN.

Finally, for OTP/MFA do not use the _Server(s)_ space-delimited multi-server
list.  That field fails over from left to right, so if the first server consumes
the one-time password and then returns an error, Cacti re-attempts the bind
against the next server with an already-spent code, which will fail.  Instead,
point the _Server(s)_ field at a single, resilient DNS name fronted by a DNS
load balancer (VIP).  Treat that DNS/load-balancer layer as the resilient,
highly-available entry point: it handles backend failover transparently, so
Cacti only ever performs one authentication bind per login and the single-use
code is never replayed.

## Search Result Reference (Referrals)

In Active Directory, LDAP responses can contain a referral to other directory
servers. If you use LDAPS and installed a certificate on some directory
servers and not on others, lookups fail intermittently, because the TLS
negotiation succeeds with some servers and fails with others. If LDAP fails
intermittently, make sure that the Cacti server can reach all directory
servers and that all of them are configured correctly.

<a id="common-scenarios"></a>

## Example setups

### A small office where everyone has access to Cacti

A small directory holds only users who may use Cacti. Some are
administrators and others have read-only access.

1. Create a local Cacti user with read-only permissions and name it
   `MyLdapTemplate`.
2. Create a provider of type LDAP. Select `MyLdapTemplate` as the
   **User Template**.
3. Set **Mode** to **No Searching**.
4. Set **Distinguished Name (DN)** to `<username>@example.com`, where
   `example.com` is your domain.
5. Enable the provider and save it.

When a user signs in, Cacti checks the password against the directory and
creates a local account with the permissions of `MyLdapTemplate`. To make a
user an administrator, open **Console > Configuration > Users**, find the
account of that user, and grant more permissions.

### A large office where only some users may use Cacti

A large directory holds users who may use Cacti and users who may not. There
are two ways to handle it.

#### Authorize each user in Cacti

1. Create a provider with **User Template** set to **No User**.
2. Set **Mode** to **No Searching** and **Distinguished Name (DN)** to
   `<username>@example.com`.
3. Open **Console > Configuration > Users** and create a user whose name
   matches the directory user name. Select the realm of the provider.
4. Grant the permissions that the user needs.

When that user signs in, Cacti checks the password against the directory and
applies the permissions of the local account. Directory users that you did
not create cannot sign in.

#### Authorize through a directory group

1. In the directory, create a service account that Cacti uses to search. It
   needs no elevated rights.
2. Create a directory group that contains every user who may use Cacti.
3. In Cacti, create a local user `MyLdapTemplate` with the permissions that
   new users should have.
4. Create a provider with **User Template** set to `MyLdapTemplate` and
   **Mode** set to **Specific Searching**. Leave **Distinguished Name (DN)**
   blank.
5. Set **Group Distinguished Name (DN)** to the DN of the group,
   **Group Member Attribute** to `member`, and **Group Member Type** to
   **Distinguished Name**.
6. Set **Search Base** to the DN of the part of the directory that contains
   the users, for example `OU=Users,DC=example,DC=com`.
7. Set **Search Filter** to `(sAMAccountName=<username>)`. Keep the
   parentheses.
8. Set **Search Distinguished Name (DN)** and **Search Password** to the
   service account.
9. Optionally set **Full Name Attribute** to `cn` and **Email Attribute** to
   `mail`.

Verify the setup with a user in the group and a user outside it. The second
user must not sign in.

## Cacti 1.2

Cacti 1.2 has no Login Providers. You set LDAP in
**Console > Configuration > Settings > Authentication** after you select
**LDAP Authentication** as the **Authentication Method**, or you define
several directories under **User Domains**. See
[User Domains](User-Domains.md) and
[Multiple LDAP/AD Domains](Settings-Domains.md). The meaning of the fields
above is the same, with these differences:

- The settings are global, not per provider. The general section also has
  **LDAP Debug Mode** and **Require Group Membership**. Group checks apply
  only when **Require Group Membership** is on. Turning it on without correct
  group settings makes every sign-in fail.
- **Connect Timeout** replaces **Network Timeout**. The defaults are 2 seconds
  for **Connect Timeout** and 5 seconds for **Bind Timeout**.
- **Protocol Version** defaults to 3, **Encryption** to **None**, and
  **Referrals** to **Disabled**. The **Encryption** choices are **None**,
  **LDAPS**, and **LDAP + TLS**.
- **TLS Certificate Requirements** has the choices **Never**, **Hard**,
  **Demand**, **Allow**, and **Try**, and the default is **Demand**. Cacti
  overrides `TLS_REQCERT` in `ldap.conf` with this value. If the stored value
  is empty, Cacti uses **Never**, on both 1.2 and develop. Check that the
  field shows **Demand** or **Hard**.
- The search settings and the full name and email attributes are in the
  sections **LDAP Specific Search Settings** and **LDAP CN Settings**. Always
  enter the attribute names in lower case, for example `fullname` and not
  `fullName`.
- New accounts get the realm **LDAP**. In the example setups, create users
  with that realm.

When you upgrade to 1.3, Cacti converts the LDAP settings and the User
Domains into Login Providers and keeps their IDs, so existing accounts keep
working. Accounts from the old single LDAP configuration, whose realm was 3,
move to 1000 plus the ID of the provider created for it. Review each converted
provider and test it after the upgrade.

---
Copyright (c) 2004-2026 The Cacti Group
