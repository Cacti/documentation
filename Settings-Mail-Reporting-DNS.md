# Mail/Reporting/DNS Settings/Proxy

This area of Cacti is where you configure core notification settings as well as
settings for using alternate DNS servers associated with certain Cacti plugins.
In the development source, this settings tab is labeled
**Mail/Reporting/DNS/Proxy**.

## URL Linking

The URL Linking settings provide the Cacti administrator a URL prefix that will
point properly to the main Cacti site for both core Cacti functions and Plugins
to create URLs for their use. Generally this URL should include the full DNS
name of the Cacti server, and the correct protocol, for example HTTPS. The image
below shows an example of how this might be set up.

![PHP Mail Function](images/settings-mrd-urls.png)

## Mail Settings

Cacti and its plugins use these settings for notifications and reports. The
development branch uses Symfony Mailer through Cacti's mail helpers; older
releases use PHPMailer. The available delivery methods include:

- **PHP Mail Function** - PHP has a built-in mail facility where PHP will
  communicate with the localhost mail facilities to send mail. This is useful if
  your Cacti system is set up as an anonymous forwarder to a corporate mail
  system.

- **Sendmail Binary** - This method relies on the `sendmail` binary to properly
  communicate with your corporate mail systems. Like the **PHP Mail Function**,
  it requires that your localhost be properly set up to send mail through a
  forwarding setup.

- **Simple Mail Transfer Protocol (SMTP)** - This is the most configurable
  option where Cacti can send Emails directly to the Email server.

- **SMTP with OAuth2** - For emailing you can use a mail provider
  (Google, Microsoft, ...) that requires OAuth2 authentication.

In the sections below, we will document each of these options in more detail.

## Emailing Options

In this section, you specify some general settings around Emailing in general as
shown in the image below.

![PHP Mail Function](images/settings-mrd-php-mail.png)

Those settings include:

- **Notify Primary Admin of Issues** - When certain anomalous Cacti events take
  place that justify the notification of the Cacti administrator, by checking
  this option, you will receive those notifications.

- **Test Email** - When setting up Cacti for the first time, or when your Email
  settings change, you can send out a test Email to confirm that the Email setup
  is working. The Email that you put on this line will receive the test Email.

- **Mail Services** - This is where you pick one of the delivery methods above
  for providing Mail Services.

- **Ping Mail Server** - When using the SMTP Mail Services provider, Cacti can
  first ping the Email Server to ensure that it's operational before sending
  Emails. If the Email Server does not respond, Cacti will issue a warning and
  continue operations.

- **From Email Address** - This is the Default From Email address that will be
  used by Cacti and its plugins, unless the plugin allows overriding the
  option. The common entry would be something of the form `noreply@mydomain.com`
  unless you have a desire to receive responses from recipients.

- **From Name** - This setting allows you to provide a name to the given Email
  address. Something of the form `Cacti Administrator` would be common practice
  here.

- **Word Wrap** - If not using HTML based Emailing, this will force a word wrap
  on text data at the length specified.

The next sections will document the various **Mail Services**.

### PHP Mail Function

There are no settings for this function. It leverages the Cacti server's mail
configuration to send mail notification.

### Sendmail Binary

The **Sendmail Binary** is similar to the **PHP Mail Function** with the
exception that you can specify the `sendmail` binary path. Cacti actually
requires that you include this path.

![Sendmail Binary](images/settings-mrd-sendmail.png)

### Simple Mail Transfer Protocol (SMTP)

As mentioned before, the SMTP Mail Services provider provides the most options
and will be very familiar and easy to use for Cacti Administrators that may not
be as familiar with how to configure the Operating System to properly forward
mail to their internal Email servers. Popular mail services like Google,
Microsoft, etc. are all supported. Use the authentication and TLS settings
required by your provider. The image
below shows the **Simple Mail Transfer Protocol (SMTP)** options.

![SMTP Mail](images/settings-mrd-smtp.png)

Those options include:

- **SMTP Hostname** - The hostname or DNS name of the SMTP Server
- **SMTP Port** - The TCP Port to use to communicate with the SMTP Server
- **SMTP Username** - The username to use for SMTP communications if your SMTP
  Server requires authentication.
- **SMTP Password** - The password to use for SMTP communications if your SMTP
  Server requires authentication.
- **SMTP Security** - The security protocol to use for SMTP communications. The
  labels distinguish no configured encryption, implicit TLS (**SSL**), and
  STARTTLS (**TLS**). Choose the mode and port required by the mail server;
  the **SSL** label does not mean that obsolete SSL protocols should be used.
- **SMTP Timeout** - How long to wait before abandoning connection attempts to
  the SMTP Server.
- **Sendmail Path** - Path to the local `sendmail` binary when **Mail Services**
  is set to `Sendmail`.

### SMTP with OAuth2

You can use your email service provider that uses OAuth2. There are ready-made
profiles for Google, Microsoft, Yahoo, Azure. Configuration (create
an application with offline parameter) may also be required on the email service
provider side.

![SMTP OAuth2](images/settings-mrd-oauth2.png)

Those options include:

- **OAuth2 Provider** - Select your email provider
- **Email Address** - Email address connected with your OAuth2
- **OAuth2 Client ID** - Client ID of your OAuth2 application
- **OAuth2 Client Secret** - Password for your Client ID
- **Azure Tenant ID** - Used only with Azure
- **OAuth2 Redirect URI** - Register this exact callback URI with the mail
  provider. The browser returns to it after authorization; Cacti then exchanges
  the authorization code for tokens. The browser must be able to reach it.
- **OAuth2 Refresh Token** - If you know it from your OAuth2 provider, paste it
  here. If not, you can use the wizard here to get the token. After successful
  authorization and the server-side code exchange, Cacti stores the token.

- **SMTP Hostname** - The hostname or DNS name of the SMTP Server
- **SMTP Port** - The TCP Port to use to communicate with the SMTP Server
- **SMTP Security** - The security protocol to use for SMTP communications. The
  labels distinguish no configured encryption, implicit TLS (**SSL**), and
  STARTTLS (**TLS**). Choose the mode and port required by the mail server;
  the **SSL** label does not mean that obsolete SSL protocols should be used.
- **SMTP Timeout** - How long to wait before abandoning connection attempts to
  the SMTP Server.
- **Sendmail Path** - Path to the local `sendmail` binary when **Mail Services**
  is set to `Sendmail`.

## Reporting Presets

Cacti Reporting can generate very large Email attachments. Therefore the
**Reporting Presets** allow you to control the traffic associated with
reporting. From here, you can also set presets for the image type and logging.
You can see the settings from the image below.

![Reporting Presets](images/settings-mrd-report-presets.png)

Those settings include:

- **Default Graph Image Format** - Image format used for report graphs (default
  `PNG`).
- **Maximum E-Mail Size** - Maximum attachment/email size before splitting
  reports.
- **Poller Logging Level for Cacti Reporting** - Logging verbosity for Cacti
  reporting runs.

## DNS Options

The DNS Options allow you to specify a primary and secondary DNS to use for
Plugin DNS operations. Many plugins allow you to even use their own DNS Options.
For plugins that require Alternate/Non-System DNS settings, see their
documentation as to how DNS is set up and used.

The settings are **Primary DNS IP Address**, **Secondary DNS IP Address**, and
**DNS Timeout** (in milliseconds, default `500`).

![DNS Options](images/settings-mrd-dns-options.png)

## Internet Proxy Settings

For core Cacti services or Plugins that require Internet access, you can
configure a proxy server. The settings include:

- **Internet Proxy Address** - The proxy server and port, in the format
  `IP:PORT`, for example `192.168.1.1:8080`.
- **Internet Proxy User** - If your Internet Proxy requires a username, enter it
  here.
- **Internet Proxy Password** - If your Internet Proxy requires a password,
  enter it here.

---

Copyright (c) 2004-2026 The Cacti Group
