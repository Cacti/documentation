# Single Sign-On

Single sign-on in the **unreleased Cacti 1.3 development series** works in one
of three ways:

- the **OpenID Connect** [Login Provider](Login-Providers.md#openid-connect),
  the preferred choice for any identity provider that supports OpenID Connect
- a SAML module in the web server that passes the user name to Cacti's
  [Web Basic Authentication](Settings-Auth-Basic.md)
- the built-in **SAML2** [Login Provider](Login-Providers.md#saml2)

This page gives OpenID Connect settings for common identity providers and
describes the options for identity providers that only speak SAML. Keep a
working local administrator account and session open while testing any of
them.

## OpenID Connect examples

Each example registers Cacti as a confidential web client. Use the redirect
URI shown on the provider's edit page,
`BASE_URL/login_sso.php?action=callback&realm=REALM`, and the scopes
`openid profile email` unless the example says otherwise. Upper-case names
such as `TENANT_ID` stand for your own values.

The identity provider must be reachable from the Cacti web server over HTTPS
with a trusted certificate, at a public address unless **Allow a Private
Network Address** is on. See the
[requirements](Login-Providers.md#openid-connect) on the Login Providers page.

### Microsoft Entra ID

1. In the Microsoft Entra admin center, open **App registrations** and create a
   registration. Add a **Web** platform with the Cacti redirect URI.
2. Under **Certificates & secrets**, create a client secret and copy its value.
3. Enter the **Application (client) ID** and the secret in Cacti, and set the
   **Issuer URL** to `https://login.microsoftonline.com/TENANT_ID/v2.0`.

Use the directory (tenant) ID in the issuer. The shared `common` and
`organizations` endpoints do not have an issuer that matches their URL, so
Cacti rejects them.

`preferred_username` is normally the user principal name. Microsoft documents
it as mutable. Cacti uses it to name a new account and follows the issuer and
subject afterwards, but with **Link Existing Accounts** or **Link Accounts
Created Before Identity Linking** on it also adopts an unlinked account of the
same name, so keep both off or turn them on only for a one-time migration. Do not set the **Username Claim** to `email`:
Entra ID does not send `email_verified`, so Cacti refuses that claim.

By default every user in the tenant, guests included, can sign in to a new
app registration. Set **Assignment required** to **Yes** on the enterprise
application and assign the users or groups allowed to use Cacti, or configure
a **Required Group** in Cacti.

To restrict access by group, add a groups claim under **Token configuration**.
Entra ID sends group object IDs unless it is configured otherwise, so enter
the object ID as the **Required Group** or in automatic assignment rules. When
a user belongs to more groups than fit in a token, Entra ID leaves the group
list out of the token and Cacti sees no groups. Limiting the claim to groups
assigned to the application reduces the chance of this.

This provider is separate from the Entra ID OAuth2 setting used to send mail,
which is unaffected.

### Okta

1. In the Okta Admin Console, create an app integration of type **OIDC - OpenID
   Connect** and **Web Application**, with the Cacti redirect URI as a sign-in
   redirect URI.
2. Enter the client ID and client secret in Cacti.
3. Set the **Issuer URL** to the authorization server's issuer:
   `https://OKTA_DOMAIN/oauth2/default` for the default custom authorization
   server, or `https://OKTA_DOMAIN` for the org authorization server.

Assign the app only to the people or groups who should use Cacti. For group
restrictions in Cacti, add a `groups` claim to the ID token on the
authorization server or the app, with a filter for the groups Cacti should see.

### Google

1. In the Google Cloud console, configure the OAuth consent screen. Choose the
   **Internal** user type so that only accounts in your Google Workspace
   organization can sign in.
2. Under **Credentials**, create an **OAuth client ID** of type **Web
   application** with the Cacti redirect URI.
3. Enter the client ID and secret in Cacti and set the **Issuer URL** to
   `https://accounts.google.com`. Google documents that a token's `iss` may
   also be `accounts.google.com` without the scheme; Cacti requires the exact
   issuer from the discovery document, so check the provider debug log if
   sign-in fails.

Google ID tokens carry `email` and `email_verified` but no
`preferred_username`, so set the **Username Claim** to `email`. Google sends
no group claim, so the required group and automatic assignment cannot be used;
grant access through the User Template or by creating accounts in advance.

With the **External** user type, any Google account can complete sign-in.
Combined with a User Template, that creates a Cacti account for anyone with a
Google account. Cacti does not check the `hd` domain claim.

### Keycloak

1. In the realm, create a client with **Client authentication** on and the
   **Standard flow** enabled. Add the Cacti redirect URI to **Valid redirect
   URIs**.
2. Copy the client secret from the **Credentials** tab into Cacti.
3. Set the **Issuer URL** to `https://KEYCLOAK_HOST/realms/REALM`. The older
   WildFly-based distribution, the only one before Keycloak 17, adds `/auth`
   before `/realms`.

For groups, add a **Group Membership** mapper to the client's dedicated scope
with the token claim name `groups`. Turn off **Full group path** to send plain
group names.

Any user of the realm can use the client by default, and the realm may allow
self-registration. Turn off **User registration** if Cacti creates accounts
from a User Template, and restrict access with a **Required Group**. If the
realm lets users edit their own username, keep **Link Existing Accounts** and
**Link Accounts Created Before Identity Linking** off in Cacti. For a Keycloak
server on your own network, turn on **Allow a Private Network Address**.

### authentik

1. Create an **OAuth2/OpenID Provider** with the client type **Confidential**,
   the Cacti redirect URI, and a **Signing Key**. Without a signing key,
   authentik signs tokens with the client secret using HS256, which Cacti
   refuses.
2. Create an application that uses the provider, and note its slug.
3. Enter the client ID and secret in Cacti and set the **Issuer URL** to
   `https://AUTHENTIK_HOST/application/o/APPLICATION_SLUG/`.

An application without policy bindings is open to every authentik user, and
an enrollment flow may allow self-signup. Bind a group or policy to the
application to limit who can sign in.

authentik's default `profile` scope mapping includes a `groups` claim with the
user's group names. Cacti reads it from the ID token or from UserInfo, so
**Include claims in id_token** may stay at its default.

## SAML through the web server

Under **Web Basic Authentication**, Cacti trusts the user name that the web
server places in `REMOTE_USER`. An Apache SAML module can authenticate the
browser against a SAML identity provider and set that variable. The same
approach works with `mod_auth_openidc` for an OpenID Connect identity provider
that Cacti cannot reach directly.

Understand the limits before choosing it:

- The modules below are for Apache httpd. Other web servers need their own
  integration, which this manual does not cover.
- The web server administrator configures and maintains the SAML exchange.
  Cacti does not see the assertion and cannot check it; it accepts whatever
  user name the web server provides.
- Web Basic Authentication is a global authentication method. It replaces the
  Cacti login page for every user, so Login Providers are not used.
- Cacti removes everything from the first `@` in the user name before it
  applies the **Basic Auth Mapfile**, so `alice@example.com` and
  `alice@other.example` reach the same account. Do not use a scoped value
  such as `eppn` or an email address as the user name unless only one trusted
  identity provider can assert it; use an unscoped attribute instead.
- Trust only your own identity provider. Load its metadata alone rather than
  a federation's, or restrict the accepted identity providers in the web
  server, so another organization cannot assert one of your user names.
- Group membership is not passed to Cacti. New accounts copy the **User
  Template**, and permissions are assigned in Cacti.
- Signing out of Cacti does not end the web server or identity-provider
  session.
- Do not pass the user name in a request header. For requests from a proxy
  listed in `$trusted_proxies`, Cacti also accepts the `X-Forwarded-User`,
  `PHP-Auth-User`, `Remote-User` and `Redirect-Remote-User` headers. Such a
  proxy must remove or overwrite those headers on every request, or any
  browser can choose its own user name.

Protect the whole Cacti path, test that a fresh browser is sent to the
identity provider, and create an administrator account that matches your own
user name before switching the authentication method, as described in
[Web Basic Authentication](Settings-Auth-Basic.md).

### mod_auth_mellon

Generate the service-provider metadata, certificate, and key, exchange
metadata with the identity provider, and protect the Cacti path:

```apache
<Location /cacti>
    MellonEnable "auth"
    MellonEndpointPath "/cacti/mellon"
    MellonSPMetadataFile /etc/apache2/mellon/cacti.xml
    MellonSPPrivateKeyFile /etc/apache2/mellon/cacti.key
    MellonSPCertFile /etc/apache2/mellon/cacti.cert
    MellonIdPMetadataFile /etc/apache2/mellon/idp-metadata.xml
    MellonUser "NAME_ID"
    AuthType Mellon
    Require valid-user
</Location>
```

`MellonUser` names the attribute that becomes the user name. Set it to the
attribute your identity provider uses for a stable account name. A transient
NameID changes on every sign-in and would create a new account each time, so
use a persistent NameID or a named attribute.

### Shibboleth Service Provider

Install the Shibboleth SP and its Apache module, register the SP with the
identity provider, and list the attributes that may become `REMOTE_USER` in
the `REMOTE_USER` setting of `ApplicationDefaults` in `shibboleth2.xml`.
`Require shib-session` accepts a session from any identity provider in the
SP's metadata, so load only your own identity provider's metadata or add an
attribute or entity ID restriction. Then protect the Cacti path:

```apache
<Location /cacti>
    AuthType shibboleth
    ShibRequestSetting requireSession 1
    Require shib-session
</Location>
```

Leave `ShibUseHeaders` off, its default, so attributes are not exposed as
request headers.

## Brokers for SAML-only identity providers

An identity broker accepts SAML from the identity provider and offers OpenID
Connect to Cacti. Keycloak identity brokering and an authentik SAML source can
both do this. Configure the broker as a Cacti client with the Keycloak or
authentik example above.

A broker keeps the OpenID Connect provider's account linking and token checks,
and it can map a SAML group attribute to a `groups` claim, which the
web-server approach cannot pass to Cacti. The broker must meet the same
requirements as any other OpenID Connect identity provider: HTTPS with a
trusted certificate at a public address.

## The built-in SAML2 provider

The SAML2 Login Provider remains available and supported. Because OpenID
Connect, the web-server modules, and brokers cover SAML identity providers,
it may be retired in a later release. It is not removed or deprecated in this
release.

---

Copyright (c) 2004-2026 The Cacti Group
