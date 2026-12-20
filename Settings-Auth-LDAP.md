# LDAP Authentication

On Cacti 1.3 (`develop`), LDAP and Active Directory authentication are
configured under **Configuration > Login Providers** rather than global
Settings tabs. See [Login Providers](Login-Providers.md) for bind settings,
group mapping, and user sync.

For Cacti 1.2 installations, see the
[1.2.x LDAP Authentication guide](https://github.com/Cacti/documentation/blob/1.2.x/Settings-Auth-LDAP.md)
and [Multiple Domains (1.2)](Settings-Domains.md).

## Upgrading from Cacti 1.2

When upgrading from Cacti 1.2, `install/upgrades/1_3_0.php` migrates existing
global `ldap_*` settings and `user_domains_ldap` rows into Login Providers.
Review the migrated provider under **Configuration > Login Providers** and test
sign-in in a private browser session before retiring legacy settings.

---
Copyright (c) 2004-2026 The Cacti Group
