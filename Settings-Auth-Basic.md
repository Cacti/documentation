# Basic Authentication

Use **Web Basic Authentication** when your web server, or a reverse proxy in
front of it, already authenticates users and you want Cacti to trust that
identity. This page explains the settings, the account mapping, and which
server values Cacti trusts as the user name. The web server modules that do
the authentication, for example for Apache or NGINX, are not covered in this
manual. Test your configuration on a development server before you use it in
production.

> **Warning**: Before you select **Web Basic Authentication**, confirm that
> the browser asks for a password before it shows the normal Cacti sign-in
> page. Confirm also that a Cacti account with administrator rights exists
> whose name matches your web server account. Otherwise you can lock
> yourself out of Cacti.

## How Cacti finds the user name

Cacti takes the user name from the web server. It checks these values in
order and uses the first one that is not empty:

1. `REMOTE_USER`
2. `REDIRECT_REMOTE_USER`
3. If the request comes from a trusted proxy, `HTTP_X_FORWARDED_USER`,
   `HTTP_PHP_AUTH_USER`, `HTTP_REMOTE_USER`, and
   `HTTP_REDIRECT_REMOTE_USER`.
4. If you enabled it, `PHP_AUTH_USER`.

If none of them has a value, Cacti shows an error that no user name was
passed from the web server and does not sign anyone in.

Cacti then removes the first `@` and everything after it. A web server user
named `joe.schmoe@example.com` becomes `joe.schmoe`. Basic accounts use the
**Web Basic** realm, which is a separate realm from local accounts.

### Reverse proxies and header trust

Headers that a client can send are not proof of identity. Cacti therefore
accepts the forwarded headers in step 3 only when the address that connects to
Cacti is listed in `$trusted_proxies` in `include/config.php`. An empty list,
which is the default, trusts no proxy. Entries are single addresses or CIDR
ranges such as `10.0.0.0/8`.

```php
$trusted_proxies = ['10.0.0.5'];
```

> **Warning**: List only proxies that you control, and configure each one to
> replace any identity header that a client sends. If a trusted proxy
> forwards a header that a client set, that client can sign in as any user.

PHP can fill `PHP_AUTH_USER` from an `Authorization` header that the client
sends, without checking the password. Cacti therefore ignores it unless you
set the following line in `include/config.php`.

```php
$auth_basic_allow_php_auth_user = true;
```

Set it only if the web server verifies the password before it passes every
request to PHP. When the web server provides only `PHP_AUTH_USER` and the
option is off, Cacti writes a line to the Cacti log that explains the option.

## Settings

![Basic Auth Settings](images/settings-auth-basic.png)

Open **Console > Configuration > Settings > Authentication**. The
**Special Users** section and the **Basic Authentication Settings** section
hold the settings for this method.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Primary Admin** | User ID 1 | The account that receives Cacti notifications. Only local accounts are listed. Cacti does not let you delete this account. |
| **Guest User** | No User | The account that people who have no Cacti account of their own sign in as. Select **No User** to turn the feature off. |
| **User Template** | No User | The account that Cacti copies to create the account of a new user on first sign-in. The template account itself is disabled for sign-in. |
| **Basic Auth Login Failure Message** | Empty | The text or HTML that Cacti shows to users who cannot sign in through Basic Authentication. Use it to say how to get access. Maximum 512 characters. |
| **Basic Auth Mapfile** | Empty | The path of a CSV file that maps a web server user name to a different Cacti account. |
| **Enable Basic Authentication Logout** | Off | Shows **Logout** in the user menu. Logging out destroys the Cacti session and sends the browser to the Single Logout URL. |
| **Single Logout (SLO) URL** | Empty | The absolute `http` or `https` URL of the single logout endpoint of your identity provider. Maximum 2048 characters. |

When a user signs in for the first time and no account exists for the name,
Cacti creates one from the **User Template** if you selected a template.
Without a template, the user gets the **Guest User** permissions. Without
either, access is refused.

> **Warning**: With a **Guest User** and no template, every user that the web
> server signs in gets the guest account's permissions in Cacti. Check what
> that account can see before you allow it.

### Single logout

Select **Enable Basic Authentication Logout** and enter the **Single Logout
(SLO) URL**. After the user selects **Logout**, Cacti ends its own session
and redirects to that URL. Configure the identity provider to send the browser
back to `logout.php?action=slo` afterwards, so that Cacti can show its
logout message. Because a single logout also ends the identity provider
session, Cacti asks the user to confirm unless the request carries a valid
request token.

## Basic Auth Mapfile

The mapfile is for sites where the web server user name is not the name of the
Cacti account. For example, the web server user is `joe.schmoe@example.com`,
and the Cacti account that holds the plugin permissions is `jschmoe`.

The file is in CSV format. The first column is the web server user name
**without the `@` and everything after it**. The second column is the Cacti
account. Use the name that Cacti derives in the previous section, not the full
name. An entry that uses the full address never matches.

```text
joe.schmoe,jschmoe
```

Cacti trims spaces around the values and skips empty lines. If a backslash is
part of the web server user name, Cacti doubles it before the lookup, so write
it doubled in the first column.

If no row matches, Cacti keeps the shortened web server name and writes
`WARNING: Username joe.schmoe not found in basic mapfile.` to the Cacti log
when the user signs in. The Cacti administrator maintains the file.

## Verify

1. Sign in with a test account. The web server prompts for a password first,
   and Cacti then opens without a second sign-in page.
2. Open **Console > Utilities > User Log** and confirm that the sign-in is
   listed under the account that you expect.
3. If you use a mapfile, confirm that the log shows your Cacti account and
   not the web server name.

## Next steps

- [Authentication](Settings-Auth.md)
- [Login Providers](Login-Providers.md)
- [User Management](User-Management.md)

---
Copyright (c) 2004-2026 The Cacti Group
