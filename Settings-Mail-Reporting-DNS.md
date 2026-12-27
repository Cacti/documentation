# Mail/Reporting/DNS Settings

This area of Cacti is where you configure core notification settings as well as
settings for using alternate DNS servers associated with certain Cacti plugins.

## URL Linking

The URL Linking settings provide the Cacti administrator a URL prefix that will
point properly to the main Cacti site for both core Cacti functions and Plugins
to create URLs for their use. Generally this URL should include the full DNS
name of the Cacti server, and the correct protocol, for example HTTPS. The image
below shows an example of how this might be set up.

![PHP Mail Function](images/settings-mrd-urls.png)

The setting is **Server Base URL**. This is the server location that will be
used for links to the Cacti site. This should include the subdirectory if Cacti
does not run from the root folder. The default is `http://` followed by the host
name of the server and the Cacti URL path.

## Mail Settings

Not only Cacti, but several plugins today are still leveraging Email for end
user and administrative notification. Cacti uses the very popular PHP-Mailer 3rd
party component to facilitate Email notification service. In this section, you
will pick the method that you wish to provide Email notification and its
settings. Cacti actually provides three methods. They include:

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

- **Mail Services** - This is where you pick one of the three options above for
  providing Mail Services.  The drop-down lists them as `PHP Mail() Function`,
  `Sendmail` and `SMTP`.  `Sendmail` is not offered when Cacti runs on Windows.

- **Ping Mail Server** - When using the SMTP Mail Services provider, Cacti can
  first ping the Email Server to ensure that it's operational before sending
  the test Email. If the Email Server does not respond, Cacti does not send the
  test Email.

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
Microsoft, etc. are all supported. This is primarily due to the use of the 3rd
Party PHP-Mailer plugin within Cacti. The image below shows the various settings
for the **Simple Mail Transfer Protocol (SMTP)** option.

![SMTP Mail](images/settings-mrd-smtp.png)

Those options include:

- **SMTP Hostname** - The hostname or DNS name of the SMTP Server
- **SMTP Port** - The TCP Port to use to communicate with the SMTP Server
- **SMTP Username** - The username to use for SMTP communications if your SMTP
  Server requires authentication.
- **SMTP Password** - The password to use for SMTP communications if your SMTP
  Server requires authentication.
- **SMTP Security** - The security protocol to use for SMTP communications. The
  options include: None, SSL, and TLS. The most popular being TLS today due to
  all the security issues with the other protocols.
- **SMTP Timeout** - How long to wait before abandoning connection attempts to
  the SMTP Server.
- **Sendmail Path** - Path to the local `sendmail` binary when **Mail Services**
  is set to `Sendmail`.

## Reporting Presets

Cacti Reporting can generate very large Email attachments. Therefore, the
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
- **Enable Lotus Notes (R) tweak** - Format inline images for Lotus Notes
  compatibility.

## DNS Options

The DNS Options allow you to specify a primary and secondary DNS to use for
Plugin DNS operations. Many plugins allow you to even use their own DNS Options.
For plugins that require Alternate/Non-System DNS settings, see their
documentation as to how DNS is set up and used.

The settings are **Primary DNS IP Address**, **Secondary DNS IP Address** and
**DNS Timeout**, which is in milliseconds and defaults to 500.

![DNS Options](images/settings-mrd-dns-options.png)

[Test message delivery](Test-Alert-Delivery.md) before enabling a report
for a distribution list.

---

Copyright (c) 2004-2026 The Cacti Group
