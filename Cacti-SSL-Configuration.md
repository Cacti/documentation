# Configuring SSL for Cacti

Configure HTTPS at the web server before requiring it in Cacti. Start with
the URL users will open, including any subdirectory. The examples use
`cacti.example.com`. Replace it with the name on your certificate.

## Certificate paths

Use the paths in your virtual host configuration. Keep private keys
outside the document root. The examples use these locations.

| Platform | Certificate | Private key |
| --- | --- | --- |
| Enterprise Linux | `/etc/pki/tls/certs/cacti.crt` | `/etc/pki/tls/private/cacti.key` |
| Debian or Ubuntu | `/etc/ssl/certs/cacti.crt` | `/etc/ssl/private/cacti.key` |

## Self-signed certificate (internal use)

For a lab where you control the clients, create a short-lived test
certificate. For a shared service, use your organization's certificate
authority or a publicly trusted certificate. Each client and collector
must be able to verify the certificate for the name it uses.

Run the example in a new, empty directory with OpenSSL 3 or later. It
creates an unencrypted private key. Restrict file access from the start.

```sh
umask 077
HOST=cacti.example.com
openssl req -x509 -noenc -newkey ec -pkeyopt ec_paramgen_curve:P-384 \
  -keyout cacti.key -out cacti.crt -days 30 \
  -subj "/CN=$HOST" -addext "subjectAltName=DNS:$HOST"
openssl x509 -in cacti.crt -noout -dates -ext subjectAltName
```

Check the hostname and expiry, then install the files at the configured
paths. Keep the key readable only by the account that loads it. Distribute
only the public certificate to test clients. See [OpenSSL req][req] for
certificate options.

<a id="ecdsa-recommended"></a>
<a id="rsa-alternative"></a>
<a id="apache-configuration"></a>
## TLS options for Apache

Use the HTTPS virtual host in the [Enterprise Linux](Install-Under-Enterprise-Linux-LAMP.md)
or [Debian and Ubuntu](Installing-Under-Ubuntu-Debian.md) guide.
With Apache's SSL module enabled, check the certificate directives
inside that virtual host. For example, on Debian or Ubuntu use the following
paths for the lab certificate.

```apache
SSLEngine on
SSLCertificateFile /etc/ssl/certs/cacti.crt
SSLCertificateKeyFile /etc/ssl/private/cacti.key
```

Run `apachectl configtest` and resolve errors before reloading the service.
Use `systemctl reload apache2` on Debian or Ubuntu, or
`systemctl reload httpd` on Enterprise Linux. See the
[Apache TLS guide][apache] for certificate configuration.

<a id="lets-encrypt-public-facing-servers"></a>
<a id="rhelrockyalmalinux"></a>
<a id="debianubuntu"></a>
## Let's Encrypt (public servers)

If your site uses [Certbot][certbot], check that the hostname points to
the intended virtual host. With the Apache plugin installed, request the
certificate with `certbot --apache -d cacti.example.com`. Review the changes
to the virtual host, confirm a renewal schedule is active and run
`certbot renew --dry-run`.

## Cacti settings

1. Verify that the HTTPS address opens the sign-in page before enforcing
   redirects. Keep the previous configuration available for recovery.
2. Under **Console > Configuration > Settings > Mail/Reporting/DNS/Proxy**,
   set **Server Base URL** to the address users need, including the path.
   For example, use `https://cacti.example.com/cacti/` for a site under
   `/cacti/`.
3. Check the HTTPS connection from each [collector](Data-Collectors.md).
   Enable **Force Connections over HTTPS** under **General** only after
   those checks pass.

<a id="verifying-the-configuration"></a>
## Verify the configuration

Open the site in a fresh browser session. Check the hostname, certificate
chain, expiry and redirects. For the lab certificate, use its trusted
public copy with [curl's certificate verification][curl].

```sh
curl --cacert cacti.crt --head https://cacti.example.com/cacti/
```

If verification fails, check the name, certificate chain and client trust
store. Confirm that links in a test report open the correct site and that
remote collectors still report after their next scheduled run.

## Next steps

[Review installation hardening](Hardening-Cacti-Installation.md) and record
who monitors renewal and expiry.

[req]: https://docs.openssl.org/3.0/man1/openssl-req/
[apache]: https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html
[certbot]: https://eff-certbot.readthedocs.io/en/stable/using.html
[curl]: https://curl.se/docs/sslcerts.html

---

Copyright (c) 2004-2026 The Cacti Group
