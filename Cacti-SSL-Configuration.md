# Configuring SSL for Cacti

This page shows how to create a self-signed certificate for an internal
server or get a Let's Encrypt certificate for a public one, how to set the
TLS options in Apache, and which two Cacti settings to review afterward. You
need a working Cacti site from one of the installation guides and root
access. The commands use Apache; the nginx guides already show the
`ssl_certificate` and `ssl_protocols` lines.

> **Note**: If you use multiple Data Collectors, all must have HTTPS enabled
> for the remote polling feature to work correctly.

## Certificate paths

The installation guides use these paths. Use the same paths so that their
configuration files work without changes.

| System | Certificate | Private key |
| --- | --- | --- |
| RHEL, Rocky Linux, AlmaLinux | `/etc/pki/tls/certs/cacti.crt` | `/etc/pki/tls/private/cacti.key` |
| Debian, Ubuntu | `/etc/ssl/certs/cacti.crt` | `/etc/ssl/private/cacti.key` |

## Self-signed certificate (internal use)

Self-signed certificates suit internal networks where you control the
clients; browsers warn until you trust the certificate. Use ECDSA with the
P-384 curve, or RSA 4096 if your clients need RSA. RSA 2048 is below the NIST
SP 800-131A Rev 2 guidance for long-term use.

1. Set the paths for your system and your host name. This example uses the
   Debian paths; replace them from the table above on Enterprise Linux:

   ```sh
   CERT=/etc/ssl/certs/cacti.crt
   KEY=/etc/ssl/private/cacti.key
   HOST=cacti.example.com
   ```

2. Create the key and a certificate that is valid for three years. Choose
   ECDSA or RSA:

   ```sh
   # ECDSA (recommended)
   openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:P-384 \
     -keyout "$KEY" -out "$CERT" -days 1095 \
     -subj "/CN=$HOST" -addext "subjectAltName=DNS:$HOST"

   # RSA (alternative)
   openssl req -x509 -nodes -newkey rsa:4096 \
     -keyout "$KEY" -out "$CERT" -days 1095 \
     -subj "/CN=$HOST" -addext "subjectAltName=DNS:$HOST"
   ```

3. Restrict the key so that only root can read it:

   ```sh
   chmod 600 "$KEY"
   ```

On Enterprise Linux, install `mod_ssl` (`dnf install -y mod_ssl`) and run
`/usr/libexec/httpd-ssl-gencerts`, because the packaged TLS site needs
`localhost.crt` before `httpd -t` passes. On Debian and Ubuntu, run
`a2enmod ssl`.

<a id="ecdsa-recommended"></a>
<a id="rsa-alternative"></a>
<a id="apache-configuration"></a>
## TLS options for Apache

The installation guides already contain a complete HTTPS site. To restrict the
protocols and ciphers, add these lines inside the `<VirtualHost *:443>` block
after `SSLCertificateKeyFile`, not in a second virtual host.

```apache
# Require TLS 1.2 or 1.3; TLS 1.0 and 1.1 are prohibited (RFC 8996).
SSLProtocol           -all +TLSv1.2 +TLSv1.3

# TLS 1.2 cipher suites, without RC4, 3DES, or export ciphers.
SSLCipherSuite        ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:\
ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:\
ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
SSLHonorCipherOrder   on

# TLS 1.3 cipher suites. SSLCipherSuite does not apply to TLS 1.3.
SSLOpenSSLConfCmd     Ciphersuites TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

Check the configuration, then reload Apache:

```sh
apachectl configtest
systemctl reload httpd        # RHEL, Rocky Linux, AlmaLinux
systemctl reload apache2      # Debian, Ubuntu
```

`configtest` must print `Syntax OK`. The HTTP-to-HTTPS redirect is the
`<VirtualHost *:80>` block of the installation guide.

<a id="lets-encrypt-public-facing-servers"></a>
<a id="rhelrockyalmalinux"></a>
<a id="debianubuntu"></a>
## Let's Encrypt (public servers)

For a server that is reachable from the internet, Let's Encrypt gives a
browser-trusted certificate at no cost. Certbot changes the Apache
configuration and sets up renewal. On RHEL, Rocky Linux, and AlmaLinux, run
`dnf install -y epel-release` first, because Certbot is in EPEL. Then install
and run it, and test renewal:

```sh
dnf install -y certbot python3-certbot-apache    # Enterprise Linux
apt-get install -y certbot python3-certbot-apache # Debian, Ubuntu
certbot --apache -d cacti.example.com
certbot renew --dry-run
```

## Cacti settings

Under **Console > Configuration > Settings**, review **Force Connections over
HTTPS** (**General** tab), which redirects every request to HTTPS, and
**Server Base URL** (**Mail/Reporting/DNS/Proxy** tab, **URL Linking**), the
location that Cacti uses for links to the site. Include the subdirectory if
Cacti does not run from the root of the server.

<a id="verifying-the-configuration"></a>
## Verify the configuration

1. Check the two supported protocol versions. Each command prints the
   negotiated protocol and cipher; a self-signed certificate also prints a
   verification error, which is expected:

   ```sh
   openssl s_client -connect cacti.example.com:443 -tls1_2 < /dev/null
   openssl s_client -connect cacti.example.com:443 -tls1_3 < /dev/null
   ```

2. Check that older protocols are refused. Do not use `openssl s_client
   -tls1`: current OpenSSL builds reject that option locally whatever the
   server does. Scan with `nmap --script ssl-enum-ciphers -p 443
   cacti.example.com`; the list must show nothing older than TLSv1.2. For a
   full report, use [SSL Labs](https://www.ssllabs.com/ssltest/) for public
   servers or [testssl.sh](https://testssl.sh/) for internal ones.

## Next steps

- [Hardening a Cacti installation](Hardening-Cacti-Installation.md)

---

Copyright (c) 2004-2026 The Cacti Group
