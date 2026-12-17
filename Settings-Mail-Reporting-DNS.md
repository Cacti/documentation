# Mail/Reporting/DNS/Proxy Settings

Use these settings to tell Cacti how to send email, how to link back to
itself, how to resolve names, and how to reach the Internet through a proxy.
Complete them before you create reports or enable notifications. You find them
under **Console > Configuration > Settings** on the
**Mail/Reporting/DNS/Proxy** tab.

## Set up email

1. Open the **Mail/Reporting/DNS/Proxy** tab.
2. Under **URL Linking**, enter the **Server Base URL**.
3. Under **Emailing Options**, select a **Mail Services** method and enter
   the **From Email Address**.
4. Fill in the section for that method, described below.
5. Enter an address in **Test Email** and select **Save**.
6. Select **Send a Test Email** in the **Emailing Options** header. A
   **Test Email Results** window shows the method, the ping result when you
   use SMTP, and the outcome of the send.

Verify the setup by confirming that the test message arrives.

## URL Linking

![URL Linking settings](images/settings-mrd-urls.png)

**Server Base URL** is the address that Cacti and its plugins put in links
that leave the web interface, such as links in emails and reports. The default
is `http://<hostname><Cacti URL path>`. Enter the full DNS name of the Cacti
server with the correct protocol, for example HTTPS. If Cacti does not run
from the root of the web server, include the subdirectory.

## Emailing Options

![Emailing Options](images/settings-mrd-php-mail.png)

Cacti and its plugins use these settings for notifications and reports. The
development branch sends mail with Symfony Mailer through Cacti's mail
helpers. Cacti 1.2 uses PHPMailer.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Notify Primary Admin of Issues** | Off | Sends an email to the Primary Admin when the Cacti server has problems. The Primary Admin is set on the **Authentication** tab. |
| **Test Email** | Empty | The address that receives the test message. |
| **Mail Services** | `PHP Mail() Function` | The delivery method. Choices: **PHP Mail() Function**, **Sendmail**, **SMTP**, and **OAuth 2**. **Sendmail** is not offered on Windows. |
| **Ping Mail Server** | Yes | Applies only to the test message. When **Mail Services** is **SMTP**, the test pings the mail server first and shows the result. Normal notifications and reports are not preceded by a ping. |
| **From Email Address** | Empty | The sender address for Cacti and for plugins that do not set their own. A common value is `noreply@example.com`. |
| **From Name** | Empty | The name shown with the address, for example `Cacti Administrator`. Cacti does not use it with **OAuth 2**. |
| **Word Wrap** | 120 | The line length at which Cacti wraps text in plain-text email. `0` disables wrapping. |

### PHP Mail() Function

This method has no settings. It uses the mail configuration of the Cacti
server, so the server must be able to forward mail, for example as an
anonymous forwarder to a corporate mail system.

### Sendmail

![Sendmail Options](images/settings-mrd-sendmail.png)

**Sendmail Path** is the path to the `sendmail` binary. Cacti requires it when
you select **Sendmail**. Like **PHP Mail() Function**, this method needs a
mail setup on the server that forwards mail.

### SMTP

![SMTP Options](images/settings-mrd-smtp.png)

SMTP is the most configurable method. Cacti sends the email directly to your
mail server, so the Cacti server needs no local mail setup.

| Setting | Default | What it changes |
| --- | --- | --- |
| **SMTP Hostname** | `localhost` | The host name or IP address of the SMTP server. To fail over, list several hosts and separate them with a semicolon. |
| **SMTP Port** | 25 | The TCP port of the SMTP server. Accepted values: 1 to 65535. |
| **SMTP Username** | Empty | The account for authentication. Leave it blank if the server needs none. |
| **SMTP Password** | Empty | The password for that account. Leave it blank if the server needs none. |
| **SMTP Security** | None | The encryption method: **None**, **SSL** (implicit TLS), or **TLS** (STARTTLS). Select the mode and port that your mail server requires. The **SSL** label does not mean that Cacti uses obsolete SSL protocols. |
| **SMTP Timeout** | 10 | The seconds to wait before Cacti abandons a connection attempt. |

### OAuth 2

![SMTP OAuth2](images/settings-mrd-oauth2.png)

Use this method with a mail provider that requires OAuth 2 sign-in. Cacti has
profiles for Google, Yahoo, Microsoft, and Azure. Create an application with
the offline access option on the provider side first.

| Setting | Default | What it changes |
| --- | --- | --- |
| **OAuth2 Provider** | Google | The mail provider. Choices: **Google**, **Yahoo**, **Microsoft**, and **Azure**. |
| **Email Address** | Empty | The email address that is connected to your OAuth 2 application. |
| **OAuth2 Client ID** | Empty | The client ID of your application. |
| **OAuth2 Client Secret** | Empty | The client secret of your application. |
| **Azure Tenant ID** | Empty | Used only with Azure. |
| **OAuth2 Redirect URI** | `<scheme>://<hostname><Cacti URL path>oauth2.php` | Register this exact URI with the mail provider. The provider sends the browser back to it after authorization. Your browser must be able to reach it. |
| **OAuth2 refresh token** | Empty | The token that Cacti uses to get access tokens. Paste it here if you already have one. |
| **SMTP Hostname** | `localhost` | The SMTP server host. Separate several hosts with a semicolon to fail over. |
| **SMTP Port** | 25 | The TCP port of the SMTP server. |
| **SMTP Security** | None | **None**, **SSL**, or **TLS**, as for SMTP. |
| **SMTP Timeout** | 10 | The seconds to wait before Cacti abandons a connection attempt. |

To get a refresh token with the wizard:

1. Enter the provider, client ID, client secret, redirect URI, and, for Azure,
   the tenant ID.
2. Select **Save**.
3. Select **Generate OAuth2 Refresh Token in new window** in the
   **OAuth 2 Options** header. Cacti sends you to the provider to authorize
   access.
4. After you authorize, Cacti shows the refresh token on the page.
5. Copy the token into **OAuth2 refresh token** and select **Save**.

If the page shows an empty token, the provider did not send a new one and the
token you already have stays valid.

> **Warning**: The refresh token and client secret give access to the mailbox
> account. Keep them private and do not paste them into tickets or chats.

## Reporting Presets

![Reporting Presets](images/settings-mrd-report-presets.png)

Reports can create very large email attachments. These presets control the
size and the logging of reports.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Default Graph Image Format** | Inline PNG Image | The image type that a new report uses for inline graphs. JPEG and GIF appear when the PHP `gd` extension is loaded. |
| **Maximum E-Mail Size** | 10 Megabytes | The largest size of a report email including all attachments. Choices run from 1 to 100 megabytes. |
| **Poller Logging Level for Cacti Reporting** | LOW | How much detail the reporting code writes to the Cacti log. Leaving it above **NONE** or **LOW** can fill the disk quickly. |

## DNS Options

![DNS Options](images/settings-mrd-dns-options.png)

| Setting | Default | What it changes |
| --- | --- | --- |
| **Primary DNS IP Address** | Empty | The first DNS server for reverse lookups. |
| **Secondary DNS IP Address** | Empty | The DNS server to use when the primary does not answer. |
| **DNS Timeout** | 500 | The time in milliseconds to wait for a DNS answer. Cacti uses a PHP-based DNS resolver. |

Plugins that need alternate DNS servers can use these values. Many plugins
also have their own DNS options. See the documentation of the plugin.

## Internet Proxy Settings

Core services and plugins that need Internet access use this proxy.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Internet Proxy Address** | Empty | The proxy server and port in the format `IP:PORT`, for example `192.168.1.1:8080`. |
| **Internet Proxy User** | Empty | The user name, if the proxy requires one. |
| **Internet Proxy Password** | Empty | The password, if the proxy requires one. |

## Next steps

- [Admin Notifications](Admin-Notifications.md)
- [General settings](Settings-General.md)
- [Authentication settings](Settings-Auth.md)

---

Copyright (c) 2004-2026 The Cacti Group
