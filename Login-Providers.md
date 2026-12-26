# Login Providers

Login Providers are part of the **unreleased Cacti 1.3 development series**.
They replace the older User Domains management interface and support LDAP,
Active Directory, SAML2, and OpenID Connect. For Cacti 1.2, see
[User Domains](User-Domains.md) and [Multiple LDAP/AD
Domains](Settings-Domains.md).

## Upgrading from Cacti 1.2

The upgrade to 1.3 converts your User Domains, and a legacy single LDAP
configuration, into Login Providers and keeps their IDs. The realm of an
existing account, which is 1000 plus the ID, therefore still resolves to the
same provider, and users keep their accounts. Accounts from the old single
LDAP configuration, whose realm was 3, move to 1000 plus the ID of the provider
created for it. Review each converted provider and test it before you rely on
it.

## Create a provider

1. Keep a working local administrator account and an authenticated session
   available while testing.
2. Open **Console > Configuration > Login Providers** and add a provider.
3. Enter a name and choose the **Provider Type**. Select a **User Template**
   with the permissions intended for newly created accounts.
4. Fill in the connection or identity-provider settings for that type.
5. Enable the provider and save it.
6. Under **Console > Configuration > Settings > Authentication**, select
   **Login Providers** as the authentication method and save.
7. Test a permitted account and a denied account in a new private browser
   session. Confirm the resulting Cacti permissions before wider use.

LDAP and Active Directory providers use credentials entered on the login page.
SAML2 and OpenID Connect providers use redirect-based login buttons. The
**Login Button Label** customizes the button text for those redirect providers.
Local accounts remain available through the local login realm.

## The provider list and the login page

**Console > Configuration > Login Providers** lists your providers. Select
one or more, then choose **Delete**, **Disable**, **Enable**, or **Default**.
**Default** marks one provider as the default.

Only enabled LDAP and Active Directory providers appear in the **Login Realm**
drop-down on the sign-in page, with **Local**. The default provider is
preselected. If no enabled LDAP or Active Directory provider is the default,
**Local** is preselected. SAML2 and OpenID Connect providers do not appear in
the drop-down. They get their own buttons on the sign-in page.

## LDAP and Active Directory

Configure the server, ports, protocol version, network and bind timeouts,
encryption, TLS certificate requirements, referrals, search or bind mode,
group membership, and the full name and email attributes. Unlike in Cacti 1.2,
each provider has its own values. Use the [LDAP guide](Settings-Auth-LDAP.md)
for the meaning of each setting, DN, the search modes, and group membership
checks. On the development branch, configure these values on the provider
rather than in the older User Domains screen.

Use TLS with a trusted server certificate, and keep **TLS Certificate
Requirements** on **Demand** or **Hard**. See
[Certificate verification](Settings-Auth-LDAP.md#certificate-verification).
If access should be restricted to
a directory group, configure and test that membership requirement; merely
naming a provider after an administrative group does not restrict access.

For one-time-password authentication, follow the server field's guidance: a
space-delimited list can retry a consumed code against another server. Use a
single resilient endpoint where directory failover happens below Cacti.

## SAML2

Register Cacti with the identity provider, using the two URLs that the
provider form shows. `REALM` is 1000 plus the saved provider ID, and the base
URL is Cacti's **Server Base URL**:

- **Assertion Consumer Service (ACS) URL**:
  `<Server Base URL>/login_sso.php?action=acs&realm=REALM`
- **Metadata URL**:
  `<Server Base URL>/login_sso.php?action=metadata&realm=REALM`

The provider form has these settings:

- **Service Provider (SP)**: **SP Entity ID** (blank means the metadata URL),
  **NameID Format** (default
  `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress`),
  **Sign AuthnRequests** (off by default), **Require Signed Assertions** (on
  by default), **SP Certificate (PEM)**, and **SP Private Key (PEM)**. The
  certificate and key are needed only to sign requests or to support encrypted
  assertions. Cacti stores the key encrypted. Leave the field blank to keep the
  saved key.
- **Identity Provider (IDP)**: **IDP Entity ID**, **IDP Single Sign-On URL**,
  **IDP Single Logout URL** (optional), and **IDP Certificate (PEM)**, the
  signing certificate that validates SAML responses.
- **Claims**: **Username Attribute** (blank means the NameID),
  **Full Name Attribute**, and **Email Attribute**.
- **Group Membership**: **Group Claim Attribute** and **Required Group**.

Map the username, full-name, and email attributes to those actually sent by
the identity provider. Configure the group attribute and required group when
restricting membership. Leave **Require Signed Assertions** on unless your
identity provider administrator tells you otherwise. Treat certificates,
private keys, and identity claims as configuration that must be verified with
the identity-provider administrator.

Prefer OpenID Connect when the identity provider supports it. For identity
providers that only speak SAML, [Single Sign-On](Single-Sign-On.md) describes
two alternatives: a SAML module in the web server, and an OpenID Connect
broker. The built-in SAML2 provider may be retired in a later release; it is
not removed or deprecated in this one.

## OpenID Connect

Register Cacti as a confidential web client with the identity provider, then
enter the following on the provider:

- **Issuer URL** - the identity provider's issuer, such as
  `https://keycloak.example.com/realms/example`. Cacti appends
  `/.well-known/openid-configuration` to find the discovery document. The full
  discovery URL is also accepted. The `issuer` in the discovery document must
  match this URL, ignoring a trailing slash.
- **Client ID** and **Client Secret** - issued by the identity provider. The
  form never shows a saved secret again; leave it blank to keep it.
- **Scopes** - normally `openid profile email`. Add the scope that carries
  group membership if the identity provider needs one.

Set Cacti's **Server Base URL** to its externally reachable URL, including its
installation path. The redirect URI is that base URL followed by
`/login_sso.php?action=callback&realm=REALM`, where `REALM` is 1000 plus the
saved provider ID. Register that exact URI with the identity provider.

Cacti uses the authorization-code flow with PKCE (S256), a `state` value bound
to the browser session, and a `nonce` bound to the ID token. It rejects an ID
token unless all of the following hold:

- the signature verifies against a key in the identity provider's JWKS with
  an RSA, RSA-PSS, ECDSA, or EdDSA algorithm; `none` and HMAC algorithms are
  refused
- `iss` equals the discovery document's issuer, `aud` contains the client ID,
  and `azp`, when present or when there are several audiences, is the client
  ID
- `exp` is no more than 60 seconds in the past, and `iat` and any `nbf` are
  no more than 60 seconds in the future
- `nonce` matches the value sent with the sign-in request

Cacti downloads the JWKS on every sign-in, so a signing key that the identity
provider rotates in or withdraws takes effect at once.

Cacti makes every request to the identity provider from the web server: the
discovery document, the token exchange, the JWKS, and UserInfo. Each request
must use HTTPS with a certificate the server trusts, and Cacti does not follow
redirects. Cacti also refuses an identity provider whose host name resolves to
a private, loopback, link-local, or reserved address.

To use an identity provider on your own network, turn on **Allow a Private
Network Address**. It is off by default and only administrators who can edit
Login Providers can change it; each change is written to the Cacti log with
the administrator's name, as are changes to the two account linking settings
below. With it on, the **Issuer URL**'s host may resolve to
a private (RFC 1918 or IPv6 unique local) or loopback address, but only at the
Issuer URL's scheme, host, and port. Every other host the discovery document
names, such as a token or JWKS endpoint elsewhere, must still resolve to a
public address. Link-local addresses, which include cloud metadata services,
stay refused, as does the IPv6 instance metadata range `fd00:ec2::/32`, and
redirects are still not followed. Cacti connects to the
addresses it checked, so a DNS answer that changes between the check and the
connection is not used.

> **Caution:** This setting lets the provider send requests into your network
> from the web server. Turn it on only for an identity provider you operate,
> and only when its Issuer URL points at that identity provider.

### Accounts and claims

The first sign-in links the Cacti account to the ID token's issuer (`iss`)
and subject (`sub`). Later sign-ins find the account through that link, not
through the username claim, so renaming the user at the identity provider or
in Cacti does not move the sign-in to another account.

The **Username Claim**, `preferred_username` by default, names the account
created at the first sign-in. When the identity provider does not send that
claim, Cacti uses the `email` claim if `email_verified` is true, and then the
subject. A configured `email` claim is accepted only when `email_verified`
is true. At the first sign-in, a username longer than 50 characters, or with
surrounding spaces or control characters, is refused; this includes a subject
used as the fallback. A **User Template** is required to create accounts;
without one, only existing accounts can sign in.

Only accounts in the provider's own realm are ever linked. A local, LDAP, or
other provider's account with the same name is never adopted: the sign-in
creates a separate account from the User Template, or is refused without
one. When the username claim matches more than one account in the realm,
the sign-in is refused and logged. An account is adopted only when its name
matches the claim exactly: a claim that differs only in case, accents, width,
or invisible characters, which the database would otherwise treat as equal,
is refused and logged. If an account's stored name differs from the claim
only in this way, for example `Alice` against `alice`, rename the account to
match the claim exactly. An account the provider creates is linked to the
identity it was created for straight away, even when that first sign-in is
then refused, so it never waits unlinked. If that link cannot be written, the
new account is removed, unless a concurrent sign-in has linked it first. If
another sign-in creates an account of the same name at the same moment, this
sign-in is refused and changes no account.

**Link Accounts Created Before Identity Linking** covers accounts that this
provider created before Cacti linked accounts by issuer and subject. Such an
account has no link, so it would otherwise be locked out. With the setting on,
an account in the provider's realm that has never been linked to any identity
is linked at the first sign-in whose username claim matches it, after the
usual enabled, locked, and access checks, but only when all of these hold:

- the account already existed when the setting was turned on. Turning the
  setting on records the exact accounts in the provider's realm at that
  moment, and only those can be linked automatically. An account created
  later, by the provider or by hand, never can, even when it reuses the id of
  a deleted account, as MySQL before 8.0 and older MariaDB releases can after
  a restart. Deleting an account or the provider removes its record.
- fewer than 90 days have passed since the setting was turned on; the
  provider's settings page shows the date automatic linking stops
- every permission the account holds, directly or through any User Group
  (disabled groups included), is one of View Graphs, Realtime Graphs, Update
  Profile, External Links, Show Graph Action Icons, or Show User Help Links;
  any other permission, including Console Access and every plugin
  permission, means the account is not linked automatically

This list covers graph viewing only, and is deliberately stricter than the
**Normal User** role in [Permission Model](Permission-Model.md). An account
that holds anything else, including Log Viewing or Reports Creation, needs a
one-time sign-in with **Link Existing Accounts** on.

Any other account needs **Link Existing Accounts**. The upgrade to 1.3 turns
the setting on for providers that already exist, starts the 90 days, and
writes a `SECURITY` line to the Cacti log for each provider. A new provider
starts with it off, and the setting can be turned on only after the provider
has been saved once, so accounts left behind by a deleted provider whose id
is reused are never covered. Turning the setting off and on again starts a new
window that covers only the accounts that exist at that moment.

A development-branch install that ran the 1.3 upgrade before this setting
existed must run that upgrade again to create the table of recorded accounts
and turn the setting on for its existing providers. Installs from
`cacti.sql` and upgrades from 1.2 get both without further steps. To re-run
the upgrade from the command line, start it from the last 1.2 release that
the development branch knows, so that only the 1.3 step runs:

```bash
php cli/upgrade_database.php --forcever=1.2.32
```

Running the step again keeps each provider's saved choice and window, and
does not record accounts created since the window started.

> **Warning:** This setting trusts the username claim once for each unlinked
> account. If users can change that claim, as many identity providers allow
> for `preferred_username`, a user could rename themselves to match another
> person's unlinked account and take it over. Turn the setting off once the
> existing users have signed in, or as soon as the upgrade completes if users
> can change the username claim.

**Link Existing Accounts** lets the first sign-in adopt any existing account
in the provider's realm whose name matches the username claim, including one
linked under a different issuer. When it is off, the default, such an account
is refused rather than adopted, because its username alone does not prove who
the person is. Turn it on only when the identity provider's administrators
assign the username claim and users cannot change it, for example to adopt
accounts created by hand or to move accounts after the **Issuer URL**
changes, and turn it off again once those accounts have signed in. An
account already linked to another subject at the same issuer is always
refused. Links are kept per issuer: changing the **Issuer URL** leaves every
account unlinked for the new issuer.

Cacti logs every new link with the account, the issuer, the subject, and the
setting that allowed it. A refused sign-in to a never-linked account is
logged with the setting to turn on.

Map the full-name and email claims used for new accounts. Configure the group
claim and required group if access must be limited to particular users. The
identity provider grants no Cacti permission by itself: new accounts copy the
User Template, and group claims only take effect through the required group
and [automatic User Group assignment](User-Group-Management.md) rules an
administrator configures. A disabled or locked Cacti account stays unable to
sign in.

Deleting a user or a provider also deletes its identity links and its record
for **Link Accounts Created Before Identity Linking**.

## Permissions, cookies, and troubleshooting

A successful identity-provider login does not grant unrestricted Cacti access.
Review the template user, Cacti user groups, and resulting object permissions.
Where automatic group assignment is configured, test both membership and
removal cases. SAML2 and OpenID Connect assignment requires the corresponding
group attribute or claim.

Persistent login requires HTTPS, the global **Support Authentication Cookies**
setting, and the provider's **Allow "Remember Me" Cookies** option. Disable the
provider option where every new session must return to the identity provider.

Use provider debug logging temporarily while diagnosing failures, then disable
it. Check the [Cacti log](Cacti-Log.md), callback URL, clock synchronization,
certificate trust, claim mappings, and group restrictions. Remove sensitive
information before sharing logs.

---

Copyright (c) 2004-2026 The Cacti Group
