# Login Providers

Login Providers are part of the **unreleased Cacti 1.3 development series**.
They replace the older User Domains management interface and support LDAP,
Active Directory, SAML2, and OpenID Connect. For Cacti 1.2, see
[User Domains](User-Domains.md) and [Multiple LDAP/AD
Domains](Settings-Domains.md).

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

## LDAP and Active Directory

Configure the server, ports, protocol version, encryption, and search or bind
settings. Use the [LDAP guide](Settings-Auth-LDAP.md) for the meaning of DN,
search modes, and group membership checks. On the development branch, configure
these values on the provider rather than in the older User Domains screen.

Use TLS with a trusted server certificate. If access should be restricted to
a directory group, configure and test that membership requirement; merely
naming a provider after an administrative group does not restrict access.

For one-time-password authentication, follow the server field's guidance: a
space-delimited list can retry a consumed code against another server. Use a
single resilient endpoint where directory failover happens below Cacti.

## SAML2

Configure the service-provider entity ID and the identity provider's entity
ID, single sign-on URL, and signing certificate. Configure signing options and
service-provider certificate and private key as required by your identity
provider. Exchange the Cacti service-provider metadata with the identity
provider and register its assertion-consumer endpoint.

Map the username, full-name, and email attributes to those actually sent by
the identity provider. Configure the group attribute and required group when
restricting membership. Treat certificates, private keys, and identity claims
as configuration that must be verified with the identity-provider administrator.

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
a private, loopback, link-local, or reserved address, so an identity provider
reachable only on an internal network cannot be used directly. See
[Single Sign-On](Single-Sign-On.md) for alternatives.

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

**Link Existing Accounts** controls an existing Cacti account in the
provider's realm that has never signed in through OpenID Connect. When it is
off, the default, such an account is refused rather than adopted, because
its username alone does not prove who the person is. Turn it on only when the
identity provider's administrators assign the username claim and users cannot
change it, for example to adopt accounts created before an upgrade or by
hand, and turn it off again once those accounts have signed in. An account
already linked to another subject at the same issuer is always refused.
Links are kept per issuer: changing the **Issuer URL** leaves every account
unlinked for the new issuer.

Map the full-name and email claims used for new accounts. Configure the group
claim and required group if access must be limited to particular users. The
identity provider grants no Cacti permission by itself: new accounts copy the
User Template, and group claims only take effect through the required group
and [automatic User Group assignment](User-Group-Management.md) rules an
administrator configures. A disabled or locked Cacti account stays unable to
sign in.

Deleting a user or a provider also deletes its identity links.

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
