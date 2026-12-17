# Hardening a Cacti Installation

Start with one collector, two test users and two graphs. When the installation
is ready, a viewer should be able to open their own graph, a second team's
graph should be inaccessible to them, and the poller should still produce
fresh data. Run the checks again after changing authentication, a plugin,
the web server or the collector topology.

## Why These Controls Matter

Cacti holds device credentials, network inventory, and years of measurements.
Before you change a live system, record the public URL and proxy path, the
accounts, the database and RRD locations, and the remote collectors, and know
who can restore access if a change blocks sign-in or polling.

## Secure sign-in and graph access

1. Serve the console and graphs over HTTPS with a certificate that clients
   trust. If a reverse proxy handles TLS or authentication, restrict the
   application listener to the proxy and have the proxy replace any
   client-supplied identity headers.
2. Replace the initial administrator credentials, and use named accounts for
   routine work. Keep a tested recovery method and a working administrator
   session while you change the login provider. On shared workstations,
   review **Support Authentication Cookies**: it is on by default, a cookie
   lasts 90 days without use, and it works only over HTTPS.
3. With [Login Providers](Login-Providers.md), set the public HTTPS base URL
   and check that identity and group mappings give the expected role.
   Enforce MFA at the identity provider, and use LDAPS or StartTLS for LDAP.
4. For a private installation, set **Guest User** to **No User** under
   [Authentication](Settings-Auth.md). For intentional public graphs, give a
   dedicated guest identity access only to those graphs.
5. Grant realms for the actions a person needs, and review the effective
   graph, device, and template grants under
   [User Management](User-Management.md). With the permissive graph policy, a
   grant on a shared template can expose graphs from several devices.

Test with these identities. Each result is for a private installation:

- **Signed-out browser:** a saved private graph URL discloses no image or
  data.
- **Team A viewer:** an A graph renders and a B graph, by its saved URL, is
  denied. Repeat as a B viewer. User management and plugin administration
  are unavailable; check plugin dashboards separately.
- **Administrator:** a second browser session can sign in and administer
  before you close the first.

## Protect collector and database connections

- **Cacti and Spine to the database:** use dedicated accounts scoped to the
  Cacti database and the expected source hosts, and protect the Cacti and
  Spine configuration files. Verify with a sign-in and a completed poll. For
  a remote TLS connection, check the negotiated cipher and the server
  identity against the configured CA.
- **Main server and remote collectors:** limit firewall access to the actual
  peers. Remote pollers connect to the primary database, and the primary
  connects back for synchronization, so use TLS or a protected management
  network both ways. Compare a remote test device's last local poll time with
  the latest sample shown centrally. Follow the [remote poller
  instructions][remote].
- **Collector to devices:** use a read-only SNMPv3 account with
  authentication and privacy where supported, and limit the permitted
  collector addresses and SNMP view. Scope any legacy community to its devices
  and management network. From the assigned collector, read one counter and
  check that its graph advances over two polls. Select algorithms that both
  sides support under [SNMP Options](SNMP-Options.md).

Keep credentials out of graph titles, command histories, exported examples,
and support attachments. Rotate a credential on one pilot device and verify
polling before you roll it out.

<a id="1-file-permissions"></a>
## File permissions

### Separate runtime data from application files

Identify the process that writes each runtime path. The deployment account
owns PHP source, plugins, scripts, and configuration. The web handler and the
poller get read access where needed and write access only to their runtime
directories. Package layouts can put RRDs and logs outside the web root, and
plugins can have more output directories.

| Item | Access to establish |
| --- | --- |
| `include/config.php`, Spine configuration, private keys, external secrets | Readable by the services that need them and by administrators. Check parent directories too. |
| RRDs, logs, cache, plugin output | Writable by the designated producer; give a separate reader only what it needs. |
| Application, plugin, and script code | Writable only during controlled deployment. Remove temporary installation or import access. |
| SQL dumps, archived configurations, backups | Outside the web root, with restricted readers and separately protected encryption keys. |

Before changing ownership or modes, record their current values. A
recursive permission change across the installation can expose credentials
or break the next polling cycle. As root, these read-only checks use the
actual service accounts and absolute paths from your inventory. `sudo` is
not installed on minimal images, so they use `runuser`:

```sh
# Use apache for both accounts on Enterprise Linux
WEB_USER=www-data
POLLER_USER=www-data
CACTI_ROOT=/var/www/html/cacti
RRD_DIR="$CACTI_ROOT/rra"
runuser -u "$WEB_USER" -- test -r "$CACTI_ROOT/include/config.php"
runuser -u "$POLLER_USER" -- test -w "$RRD_DIR"
runuser -u "$WEB_USER" -- test ! -w "$CACTI_ROOT/include/config.php"
```

Each command should exit zero. If an RRD cache daemon owns the files,
substitute its service account for the write check. Also open a graph and
watch the next completed poll.

<a id="2-web-server--block-direct-access-to-scripts-and-resources"></a>
## Web server: block direct access to private paths

The installation guides give a tested site configuration for each web
server, in their **Configure Apache** and **Configure nginx** sections (see
**See Also**). Use them for a new installation. This section lists what the
rules must cover, so that you can check an existing site or write rules for
another server.

The rules must cover everything listed in [Configure the web
server](General-Installing-Instructions.md#configure-the-web-server), and
`docs` must stay reachable because Help opens pages from it. A
`git clone` leaves `.git`, `build`, `changelog.d`, and `docker` in the web
directory.

### Apache

If you cannot allow overrides, put the following in the Apache 2.4 virtual
host. The directory expressions use the filesystem path, including when Cacti
is served through an alias. Replace `/var/www/html/cacti` with your path.

```apache
<DirectoryMatch "^/var/www/html/cacti/(bin|cli|contrib|log|mibs|rra|scripts|service|tests|build|changelog\.d|docker|(.*/)?\.[^/]+)(/|$)">
    Require all denied
</DirectoryMatch>
<DirectoryMatch "^/var/www/html/cacti/cache/(boost|mibcache|realtime|spikekill)(/|$)">
    Require all denied
</DirectoryMatch>
<Directory "/var/www/html/cacti">
    <FilesMatch "^\.">
        Require all denied
    </FilesMatch>
</Directory>
<Directory "/var/www/html/cacti/include">
    <FilesMatch "^config(_local)?\.php">
        Require all denied
    </FilesMatch>
</Directory>
<Directory "/var/www/html/cacti/include/vendor">
    <FilesMatch "(?i)\.php$">
        Require all denied
    </FilesMatch>
</Directory>
<Directory "/var/www/html/cacti/resource">
    <FilesMatch "(?i)\.php$">
        Require all denied
    </FilesMatch>
</Directory>
```

### nginx

Use the `location` rules of the nginx guides ([Enterprise
Linux](Install-Under-Enterprise-Linux-LEMP.md#configure-nginx),
[Ubuntu](Installing-Under-Ubuntu-LEMP.md#configure-nginx)). Place them in the
Cacti server block before the PHP location, add the same rule for `resource`
PHP files (`location ~* ^/cacti/resource/.*\.php(/|$) { return 403; }`), and
check existing prefix locations: a conflicting `^~` location can stop regular
expression locations from being evaluated. A deployment at the web root needs
patterns without the `/cacti` prefix. Do not deny all of `include/vendor`: the
interface needs its static files. Keep backup and editor copies of
configuration files outside the document root.

<a id="directories-that-cacti-denies-by-default"></a>
### Verify the web server configuration

Validate the configuration with `apachectl configtest` or `nginx -t`, then
request `/cacti/log/`, `/cacti/.git/config`, and `/cacti/include/config.php`
as in the installation guides. Each must return 403. A request for
`.htaccess` proves nothing, because Apache denies that file by default.
Neither does a 404 for a file that never existed. Afterward, open an
authorized graph and confirm that its images and styles load.

<a id="3-php-fpm-pool-hardening"></a>
## PHP-FPM pool hardening

Give Cacti a dedicated pool identity, restrict the pool socket to the front
end, keep production PHP errors in a restricted log, limit executable script
extensions to those Cacti uses, and review the environment variables passed
to the pool. Test graph rendering and plugin helpers after you restrict PHP
execution. The CLI poller can use a different PHP configuration from the web
handler.

<a id="4-selinux-rhel--almalinux--rocky-linux"></a>
## SELinux (RHEL, AlmaLinux, Rocky Linux)

Keep SELinux enforcing and start from the packaged policy. The Enterprise
Linux guides give the [file-context
commands](General-Installing-Instructions.md#set-selinux-contexts).

<a id="file-contexts"></a>
<a id="database-network-access"></a>
Inspect labels with `ls -Zd`, use persistent `semanage fcontext` mappings
for custom paths, and preview a relabel with `restorecon -nRv`. If web
requests cannot reach a remote database, compare the database listener, the
firewall, and the audit log, and check `getsebool
httpd_can_network_connect_db`.

<a id="poller-systemd-drop-in"></a>
The poller can run in a different domain from the web server, so a change to
an httpd boolean may not affect it. Inspect the account, domain, and recent
denials of the unit or cron entry that starts the poller, and confirm SNMP
collection and an RRD update from that context.

<a id="5-apparmor-debian--ubuntu"></a>
## AppArmor (Debian, Ubuntu)

<a id="attach-the-profile-to-the-php-fpm-service"></a>
Check `aa-status` for the profile on the running web or PHP service, and
record which other sites share it. On a staging host, exercise sign-in,
graphs, cache writes, and plugins, refine the profile from the denials, and
retest in enforce mode. Verify the scheduler under its own service identity.

## Update plugins and rehearse recovery

Inventory the core, Spine, and plugin versions. Use the [core security
advisories][advisories] and each plugin's release notes to find the fixed
version for your branch, apply it on a staging copy from a recoverable
backup, repeat the sign-in, graph, and polling checks, and confirm the
version on the main server and each remote collector. Install packages and
plugins only from a trusted source, review their scripts, restrict plugin
management and template import to designated maintainers, and disable unused
plugins.

Keep the database, RRDs, configuration, external keys, and plugin-owned files
together in the recovery plan, and encrypt backups that hold credentials.
Restore on an isolated host with mail and production polling disabled. See
[Upgrading Cacti][upgrade].

<a id="6-verification-checklist"></a>
## Verification checklist

After a change to the web server, proxy, authentication, group mapping,
collector network, credentials, or a plugin, repeat the matching checks
above: HTTPS sign-in and an authorized graph, a denied protected path, the
signed-out, authorized, and unauthorized graph tests, a real poll on the
assigned collector, and a viewer who cannot manage the plugin. After a
backup or restore drill, the copy must open historical graphs and collect a
fresh sample.

Review the [Cacti log](Cacti-Log.md), web and authentication logs, and
database or collector errors after each change. Set a retention period,
restrict who can read the logs, and assign someone to investigate repeated
login failures, unexpected administrator changes, and collectors that stop
reporting. If you suspect a compromise, preserve timestamps and logs, isolate
the service, and replace exposed credentials from a trusted system. Report a
vulnerability in Cacti or a plugin under the project's [security
policy][policy].

## See Also

- [Apache on Enterprise Linux](Install-Under-Enterprise-Linux-LAMP.md),
  [nginx on Enterprise Linux](Install-Under-Enterprise-Linux-LEMP.md),
  [Apache on Ubuntu and Debian](Installing-Under-Ubuntu-Debian.md), and
  [nginx on Ubuntu](Installing-Under-Ubuntu-LEMP.md)
- [Cacti SSL Configuration](Cacti-SSL-Configuration.md)
- [Security standards for contributors](Standards-Security.md)

[advisories]: <https://github.com/Cacti/cacti/security/advisories>
[policy]: <https://github.com/Cacti/cacti/security/policy>
[remote]: How-To-Setup-Remote-Pollers.md
[upgrade]: Upgrading-Cacti.md

---

Copyright (c) 2004-2026 The Cacti Group
