# REST API

The REST API plugin (`restapi`) lets scripts, dashboards, and other programs
read Cacti data over HTTPS, and, if you allow it, change some of it. Every
request runs as a Cacti user and is limited to what that user may see in the
Cacti interface. Clients sign in with an API key, not with a password or a
session.

The API follows Google's [API Improvement Proposals](https://google.aip.dev/)
(AIP) in their HTTP and JSON form: collections are listed, read, filtered,
sorted, and paged the same way, and errors use the `google.rpc.Status` format.
The plugin describes itself with an OpenAPI 3.1 document and a proto3 file that
list only what the calling user may use. It adds an **API** tab to Cacti with
interactive documentation, key management, and usage pages.

Use this page to install the plugin, create a key, send requests, set limits,
and read the usage pages. It describes plugin version 1.3.2.

## Requirements

- Cacti 1.2.32 or later. This is the `compat` value in the plugin's `INFO`
  file.
- MySQL or MariaDB with InnoDB.
- PHP 8.1 or later, according to the plugin README. The plugin code does not
  check the PHP version, so use the PHP version that your Cacti release
  requires.
- A web server that passes the `PATH_INFO` and `Authorization` request
  information to PHP. See [Web Server Settings](#web-server-settings).
- HTTPS. The plugin refuses plain HTTP unless you turn off **Require HTTPS**.

## Before You Install

- **Changes through the API are on by default.** **Allow Changes Through the
  API** is checked after installation. Only users who hold the **REST API
  Edit** permission can change anything, and only the admin account holds it
  after installation. Clear the setting if you want a read-only API.
- **Built-in plugin support is on by default.** Data of the supported plugins
  that are enabled on your system becomes available to API users who hold the
  plugin's permission. See [Data from Other Plugins](#data-from-other-plugins).
- **Browsers cannot call the API from other sites.** The list of allowed web
  origins is empty.

## Installation

1. Copy or clone the plugin to `plugins/restapi` in the Cacti directory. The
   directory must be named `restapi`.
2. Follow [Plugin Management](Plugins.md) to install and enable **REST API**.
   You can also run this command from the Cacti directory:

   ```sh
   php cli/plugin_manage.php --plugin=restapi --install --enable
   ```

3. Installation creates `plugins/restapi/config.php` from `config.php.dist` with
   a random secret value, called the pepper. If the web server cannot write the
   file, create it as described in [The Pepper File](#the-pepper-file).
4. Open **Console > Configuration > Users**, edit a user or group, and
   grant **REST API User**, listed under **Normal User**, to everyone who
   should use the API. Grant **REST API Admin**, listed under **System
   Administration**, to the administrators of the API. Installation grants both
   to the admin account.
5. Review **Console > Configuration > Settings > REST API**.

To upgrade, replace the plugin files and keep `config.php`. The file is not part
of a release. If you lose it, every existing key stops working. The plugin
applies schema changes by itself when the version in `INFO` changes.

## The Pepper File

The plugin does not store API keys. It stores a keyed hash (HMAC-SHA256) of
each key's secret. The key for that hash, the pepper, is in
`plugins/restapi/config.php` and not in the database. A database backup alone
cannot be used to test guessed keys.

The file returns a PHP array and prints nothing:

```php
<?php
return [
    'current' => 1,
    'peppers' => [
        1 => 'base64 of 32 random bytes',
    ],
];
```

If the web server cannot write to the plugin directory, create the file from
the Cacti directory as a user who can write there:

```sh
cd plugins/restapi
cp config.php.dist config.php
sed -i "s|__RESTAPI_PEPPER__|$(openssl rand -base64 32)|" config.php
chown root:apache config.php
chmod 0640 config.php
```

Use the web server account of your system in place of `apache`, such as
`www-data` on Debian and Ubuntu. The **Status** page also shows ready-made
content to paste into the file.

- Back up the file separately from the database.
- When several web servers share one Cacti database, every web server needs the
  same file.
- To rotate the pepper, add a new numbered entry and set `current` to it. New
  and renewed keys use the new pepper. Existing keys keep using the pepper they
  were created with, so do not remove an entry while keys that were created
  with it can still be in use.
- Until a pepper exists, every request fails with `503 API_NOT_CONFIGURED`.

## Web Server Settings

The API address is `/cacti/plugins/restapi/api.php/v1/...`, with the Cacti
directory in place of `/cacti` if yours differs. It relies on `PATH_INFO`. If
your web server does not provide it, use `api.php?route=/v1/...` instead.

- **Apache with PHP-FPM** does not pass the `Authorization` header to PHP by
  default. Add one of these lines to the web server configuration:

  ```apache
  CGIPassAuth On
  # or
  SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
  ```

- **nginx** needs `PATH_INFO` and the header passed to PHP-FPM, and should deny
  access to the plugin's private directories:

  ```nginx
  location ~ ^(?<script>.+\.php)(?<pathinfo>/.*)?$ {
      fastcgi_split_path_info ^(.+\.php)(/.*)$;
      fastcgi_param PATH_INFO $fastcgi_path_info;
      fastcgi_param HTTP_AUTHORIZATION $http_authorization;
      include fastcgi_params;
      fastcgi_pass php-fpm;
  }
  location ~ ^/cacti/plugins/restapi/(config\.php|config\.php\.dist|includes/|cli/|docs/|scripts/|examples/|contrib/|tests/) { deny all; }
  ```

- **Behind a proxy that ends TLS**, enable `$proxy_headers` in Cacti's
  `include/config.php`. Without it the **Require HTTPS** check does not trust
  `X-Forwarded-Proto`, and every request fails with `HTTPS_REQUIRED`.

### Short Addresses

You can publish a shorter address such as `/cacti/api/v1/devices`, or a
dedicated host name such as `https://api.example.com/v1/devices`, with a web
server rewrite. The plugin does not need a symbolic link, and the long address
keeps working. Complete, commented examples are in the `contrib` directory of
the [plugin repository][contrib], as `apache-restapi.conf` and
`nginx-restapi.conf`. For Apache 2.4 with `mod_rewrite`, put this in the
`<VirtualHost>` that serves Cacti, not in `.htaccess`:

```apache
RewriteEngine On
RewriteRule ^/cacti/api(/.*)?$ /cacti/plugins/restapi/api.php$1 [PT,L]

# PHP-FPM only: pass the Authorization header to PHP.
<Location "/cacti/plugins/restapi/api.php">
    CGIPassAuth On
</Location>
```

For nginx with PHP-FPM, put this in the `server` block that serves Cacti, before
the generic `location ~ \.php$` block. Adjust the Cacti directory and the
PHP-FPM socket:

```nginx
location ~ ^/cacti/api(?<restapi_path>/.*)?$ {
    include       fastcgi_params;
    fastcgi_param SCRIPT_FILENAME    /var/www/html/cacti/plugins/restapi/api.php;
    fastcgi_param SCRIPT_NAME        /cacti/plugins/restapi/api.php;
    fastcgi_param PATH_INFO          $restapi_path;
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;
    fastcgi_pass  unix:/run/php-fpm/www.sock;
}

# The long address keeps working; it needs PATH_INFO as well.
location ~ ^/cacti/plugins/restapi/api\.php(?<restapi_long>/.*)?$ {
    include       fastcgi_params;
    fastcgi_param SCRIPT_FILENAME    /var/www/html/cacti/plugins/restapi/api.php;
    fastcgi_param SCRIPT_NAME        /cacti/plugins/restapi/api.php;
    fastcgi_param PATH_INFO          $restapi_long;
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;
    fastcgi_pass  unix:/run/php-fpm/www.sock;
}

location ~ ^/cacti/plugins/restapi/(config\.php|config\.php\.dist|includes/|cli/|docs/|scripts/|examples/|contrib/|tests/) {
    deny all;
}
```

Test the result:

```sh
curl -H "Authorization: Bearer $KEY" https://cacti.example.com/cacti/api/v1/version
```

Responses use whichever path the client called. Set **Short API Path** under
**Settings > REST API** to `/cacti/api` (or `/` for a dedicated host name) so
that key examples and the documentation pages show the short address.

## Permissions

The API never grants more than the Cacti interface does. Each request passes
these checks in order. The last column shows what the client receives when a
check fails.

| Check | Result when it fails |
| --- | --- |
| The key is valid, not expired, not revoked, and used from an allowed address. | `401` |
| The key owner is enabled, is not blocked in **API > Limits**, and holds **REST API User**. | `401` |
| The user holds one of the realms that the resource needs. | `404` |
| The key's scopes include the resource. | `404` |
| Row permissions for devices, graphs, trees, and sites. | The row is not returned and not counted. |
| The realm that a field needs, such as the Devices realm for the device `notes` field. | `400 Unknown field` |
| For changes: **Allow Changes Through the API** is checked. | `403 API_WRITES_DISABLED` |
| For changes: the user holds **REST API Edit**, listed under **General Administration**. | `403 API_EDIT_REALM_MISSING` |
| For changes: the user holds Cacti's edit permission for the object (Devices, Sites, Trees, or Graphs) and, for trees, passes the per-tree authorization. | `403 EDIT_PERMISSION_MISSING` |

An object that the caller may not see answers `404`, not `403`, so the API does
not reveal that the object exists. The interactive documentation and
`/v1/openapi.json` apply the same checks, so each user sees only the endpoints
that user can call.

## API Keys

A key looks like `cacti_<8 hex characters>_<43 characters>` and is sent as a
bearer token:

```sh
curl -H "Authorization: Bearer cacti_1a2b3c4d_..." \
  https://cacti.example.com/cacti/plugins/restapi/api.php/v1/me
```

Open **API > My API Keys**, or the **API Keys** tab of your profile, to manage
your own keys.

![The key list and the Create an API Key form with lifetime, scopes, and allowed
networks][restapi-my-keys]

**Create** a key with:

- A **name**, up to 64 characters.
- A **lifetime**, up to the **Maximum Key Lifetime** setting.
- Optional **scopes**. Leave **All resources I can see** checked for a key that
  follows your Cacti permissions. Otherwise choose resources, such as `graphs`
  and `trees`, or one plugin as `plugin:apcupsd`. The `trees` scope also
  covers tree items, and `dataSources` also covers data source items.
- An optional **network allowlist** of IP addresses or CIDR ranges.

Cacti shows the key once, with **Copy** and **Download** buttons and a
ready-to-run example. **Download** saves a file named `cacti-api-key-<name>.env`
that holds `CACTI_API_URL` and `CACTI_API_KEY`. The browser builds the file, so
the key is not sent to the server a second time. Cacti keeps only a hash and
cannot show the key again. Store it in a password manager or secret store. If
you lose it, renew the key.

![A new API key, shown once, with Copy and Download buttons and a curl
example][restapi-new-key]

**Renew** issues a replacement with the same name, scopes, and networks. The old
key keeps working for the **Renewal Grace Period** (7 days by default) and is
then revoked. **Revoke** ends a key at once. Cacti asks for confirmation before
either action.

Cacti emails the owner **Expiry Reminder** days before a key expires (14 by
default), if the user's account has an email address. Administrators can revoke
any key on **API > All Keys**. Hourly maintenance also deletes keys that were
revoked or expired more than 90 days ago.

You can also manage keys from the command line. See [Command
Line](#command-line).

## Settings

Open **Console > Configuration > Settings > REST API**.

| Setting | Default | Use it to |
| --- | --- | --- |
| **Enable the REST API** | On | Turn the API off. When cleared, every request returns `503`. Keys and settings are kept. |
| **Require HTTPS** | On | Refuse requests that did not arrive over HTTPS. Clear it only for testing. |
| **Allow Changes Through the API** | On | Allow users who hold **REST API Edit** to create, change, and delete objects. When cleared, the API is read-only. |
| **Allowed Web Origins (CORS)** | Empty | List the web sites whose pages may call the API from a browser. See [Calling from Web Pages](#calling-from-web-pages). |
| **Short API Path** | Empty | Show a short address in key examples and the documentation. See [Short Addresses](#short-addresses). |
| **Default Page Size** | 50 | Set the rows returned when a request sets no `pageSize`, or sets it to `0`. |
| **Maximum Page Size** | 500 | Set the largest `pageSize` that clients receive. |
| **Default Key Lifetime** | 90 days | Set the lifetime of new and renewed keys. |
| **Maximum Key Lifetime** | 365 days | Stop users from choosing a longer lifetime. |
| **Maximum Keys per User** | 5 | Limit the active keys of one user. |
| **Renewal Grace Period (Days)** | 7 | Set how long a renewed key keeps working. `0` revokes it at once. |
| **Expiry Reminder (Days)** | 14 | Set how many days before expiry Cacti emails the owner. `0` turns reminders off. |
| **Per User Requests per Minute** | 600 | Set the sustained request rate for each user. |
| **Per User Burst** | 120 | Set how many requests a user can make back to back. |
| **System Requests per Minute** | 6000 | Set the sustained rate for all users together. |
| **System Burst** | 1000 | Set how many requests all users together can make back to back. |
| **Failed Authentications per IP (5 Minutes)** | 20 | Set how many failed sign-ins one address may make in 5 minutes. |
| **Usage History (Days)** | 14 | Set how long per-minute usage statistics are kept. |
| **Automatically Approve Plugin Resources** | Off | Serve resources that other plugins publish without administrator approval. |
| **Built-in Plugin Support** | On | Serve the data of the supported plugins. |

## Send Requests

All paths below are relative to `/cacti/plugins/restapi/api.php/v1`, or to
`/cacti/api/v1` if you set up a [short address](#short-addresses).

### Methods

| Method | Path | Meaning |
| --- | --- | --- |
| List | `GET /devices`, `GET /plugins/thold/thresholds` | A page of a collection. |
| Get | `GET /devices/12` | One object. |
| Nested list | `GET /devices/12/graphs` | The children of one object. The parent must be visible to the caller. |
| Nested get | `GET /devices/12/graphs/40` | A child through its parent. Its `name` stays `graphs/40`. |
| Custom method | `GET /graphs/6:render`, `GET /graphs/6:export` | An action on one object. |

Every JSON `200` response has an `ETag`. A `GET` on a collection or on most
single objects answers a matching `If-None-Match` with a short `304`. Graph
images and CSV exports have no `ETag`, and a `GET` on a device or an API key
never returns `304`. `HEAD` returns the headers only. Add `pretty=1` for
indented JSON.

### List Parameters

| Parameter | Example | Meaning |
| --- | --- | --- |
| `filter` | `filter=status = 3 AND description:core` | A filter expression. See [Filters](#filters). |
| `orderBy` | `orderBy=availability desc, description` | A comma list of fields, each optionally followed by `desc`. The object id is always the last sort key. |
| `pageSize` | `pageSize=100` | The rows per page. `0` means the default. A value above the maximum is reduced to it. |
| `pageToken` | `pageToken=eyJvIjo1MCwi...` | The `nextPageToken` of the previous response. Send the same `filter`, `orderBy`, and `readMask`. |
| `skip` | `skip=200` | The rows to skip from the `pageToken` position, or from the start. |
| `readMask` | `readMask=id,description,status` | The fields to return. `readMask=*` returns every field you may see. `name` and `id` are always included. |
| `pretty` | `pretty=1` | Indented JSON. |

The plugin accepts the protobuf names too. `page_size` works like `pageSize`,
and `host_template_id` works like `hostTemplateId` in `filter`, `orderBy`, and
`readMask`. Sending both spellings of one parameter fails with
`DUPLICATE_PARAMETER`.

A List response holds the rows under the collection name, the token of the next
page, and the number of matching rows. Every row has its resource name:

```json
{
  "devices": [ { "name": "devices/12", "id": 12, "description": "core-sw1", "statusText": "up" } ],
  "nextPageToken": "",
  "totalSize": 1
}
```

JSON member names use lowerCamelCase, such as `hostTemplateId`. Because `name`
is reserved for the resource name, a column that Cacti calls `name` (for sites,
templates, trees, and plugins) is published as `displayName`.

### Filters

Filters follow AIP-160.

- Comparators are `=`, `!=`, `<`, `<=`, `>`, `>=`, and `:`. The `:` comparator
  matches a case-insensitive part of a text field, or equals a value of another
  type. `field:*` selects a non-empty value. `field = null` and `field != null`
  test for a missing value; `"null"` in quotes is the text.
- `=` on a text field accepts `*` as a wildcard: `description = "core-*"`.
- Combine restrictions with `AND`, `OR`, `NOT` (or a leading `-`) and
  parentheses. A space between restrictions means `AND`. `OR` binds tighter than
  `AND`, as AIP-160 specifies.
- A bare word without a field, such as `filter=core`, matches any searchable
  field of the resource.
- Quote values that contain spaces, parentheses, or colons, such as dates:
  `lastUpdated >= "2026-12-01T08:00:00Z"`. Booleans are `true` and `false`.
  Dates also accept Unix time.
- A filter can have up to 2048 characters and 50 restrictions, nested up to 8
  levels.

```sh
curl -G -H "Authorization: Bearer $KEY" \
  "https://cacti.example.com/cacti/plugins/restapi/api.php/v1/devices" \
  --data-urlencode 'readMask=id,description,site,location,statusText' \
  --data-urlencode 'filter=siteId = 3 AND location = "NYC*" AND (status = 1 OR status = 2)' \
  --data-urlencode 'orderBy=description'
```

### Paging and Row Limits

Every List response is capped. A request without `pageSize`, or with `0`, gets
the **Default Page Size**. A larger value is reduced to the **Maximum Page
Size**. `totalSize` tells the client how many rows match.

To read the next page, send the `nextPageToken` of the response as `pageToken`
with the same `filter`, `orderBy`, and `readMask`. The last page has an empty
`nextPageToken`. The token is signed, so an altered token fails with
`INVALID_PAGE_TOKEN`, and a token used with a different query fails with
`PAGE_TOKEN_MISMATCH`.

To reach a row range directly, use `skip`: `skip=200&pageSize=200` returns rows
201 to 400. With a `pageToken`, `skip` counts from the token's position.

Administrators set both limits under **API > Limits**, in **Rows per Request**.
These are the same values as the two page size settings. Each can be 1 to
10,000, and the default cannot be larger than the maximum. A save that breaks
these rules is refused and nothing changes. A valid save applies to the next
request without a restart, and it is written to the Cacti log.

![API > Limits, with the Rows per Request form and the Paging and Row Limits
help][restapi-limits]

### Graph Data Export

`GET /graphs/{id}:export` runs the same RRDtool export as the **Export Graph
CSV** action of Cacti and returns the content as JSON. Add `format=csv` for the
same CSV that Cacti returns.

Choose the time range with one of these:

| Parameters | Meaning |
| --- | --- |
| `timespan=last_day` (or `timespan=7`) | A Cacti time span, as in the time selector of the graph page. `GET /timespans` lists the ids, names, and current windows. Like Cacti, the window ends at the last poller run. Add `anchor=now` to end it now. |
| `start=...&end=...` | Unix time, a relative time (`-1d`, `-6h`, `-30m`, `-2w`), `now`, or an ISO 8601 date such as `2026-12-01T08:00:00Z`. `end` defaults to now. |
| Neither | The user's default time span from the graph settings. |

Each exported graph item (area, stack, and line items without a VDEF, in graph
order) becomes a column named `col1`, `col2`, and so on. Ask for some of them
with `columns=col1,col3`. Call `/graphs/{id}:listColumns` to see the columns of
one graph, or `/graphTemplates/{id}:listColumns` to see the columns that every
graph of a template returns. The **API > Graph Export** page shows the same
information for a graph template you choose, with example requests and the
available time spans.

```sh
curl -g -H "Authorization: Bearer $KEY" \
  "https://cacti.example.com/cacti/api/v1/graphs/6:export?timespan=last_day&columns=col1,col2"
```

The response has the summary members that the CSV has in its header lines
(title, vertical label, dates, step, row counts, graph and device ids,
percentile and summation values), a `columns` list, and the `rows`. `date` is in
the server time zone, `timestamp` is Unix time, and an unknown value is `null`.

`GET /graphs/{id}:render` returns the graph as an image. It takes `format=png`
or `format=svg`, the time parameters above, `width`, `height`, `legend=false`,
and `rraId`.

## Errors

An error is a `google.rpc.Status` object. It always has an `ErrorInfo` detail
with a `reason` that does not change between releases, so programs can rely on
it. `BadRequest` names the field at fault, `ResourceInfo` names a resource that
was not found, and `RetryInfo` says when to try again after a `429`:

```json
{
  "error": {
    "code": 400,
    "message": "filter: cannot filter on \"snmp_community\"",
    "status": "INVALID_ARGUMENT",
    "details": [
      { "@type": "type.googleapis.com/google.rpc.ErrorInfo", "reason": "UNKNOWN_FIELD", "domain": "restapi.cacti.net",
        "metadata": { "field": "snmp_community", "valid_fields": "id,description,hostname,hostTemplateId,..." } }
    ]
  }
}
```

| HTTP | `status` | Typical `reason` |
| --- | --- | --- |
| 400 | `INVALID_ARGUMENT` | `INVALID_FILTER`, `UNKNOWN_FIELD`, `UNSUPPORTED_OPERATOR`, `INVALID_VALUE`, `FILTER_TOO_COMPLEX`, `INVALID_ORDER_BY`, `INVALID_PAGE_SIZE`, `INVALID_PAGE_TOKEN`, `PAGE_TOKEN_MISMATCH`, `INVALID_SKIP`, `INVALID_READ_MASK`, `UNKNOWN_PARAMETER`, `DUPLICATE_PARAMETER` |
| 401 | `UNAUTHENTICATED` | `API_KEY_MISSING`, `API_KEY_INVALID`, `API_KEY_EXPIRED`, `API_KEY_REVOKED`, `API_KEY_ADDRESS_DENIED`, `ACCOUNT_DISABLED`, `ACCOUNT_BLOCKED`, `API_REALM_MISSING` |
| 403 | `PERMISSION_DENIED` | `HTTPS_REQUIRED`, `API_WRITES_DISABLED`, `API_EDIT_REALM_MISSING`, `EDIT_PERMISSION_MISSING`, `SCOPE_ESCALATION` |
| 404 | `NOT_FOUND` | `UNKNOWN_COLLECTION`, `RESOURCE_NOT_FOUND`, `UNKNOWN_METHOD`, `UNKNOWN_PATH`, `UNKNOWN_API_VERSION` |
| 405 | `UNIMPLEMENTED` | `METHOD_NOT_ALLOWED`. The `Allow` header lists the methods that the path supports. |
| 409 | `ABORTED`, `ALREADY_EXISTS` | `ETAG_MISMATCH` (etag in the body), `REQUEST_ID_REUSED`, `REQUEST_IN_PROGRESS`, `CONCURRENT_UPDATE` |
| 412 | `FAILED_PRECONDITION` | `ETAG_MISMATCH` (`If-Match` header) |
| 429 | `RESOURCE_EXHAUSTED` | `RATE_LIMIT_EXCEEDED`, `AUTH_FAILURES_EXCEEDED`, `KEY_LIMIT_REACHED` |
| 500 | `INTERNAL` | `INTERNAL_ERROR`, `QUERY_FAILED`, `RENDER_FAILED`, `EXPORT_FAILED` |
| 501, 503 | `UNIMPLEMENTED`, `UNAVAILABLE` | `RENDERING_UNAVAILABLE`, `API_DISABLED`, `API_NOT_CONFIGURED` |

The `/v1/openapi.json` document lists the complete set for your installation.

## Special Endpoints

| Path | Purpose |
| --- | --- |
| `/` | The collections that the caller can use. |
| `/me` | The caller, the key, its scopes, and the rate limits. |
| `/keys`, `/keys/{id}` | The caller's own keys: prefix, status, expiry, and last use. Never the secret. |
| `/plugins`, `/plugins/{plugin}` | The plugins that Cacti knows, with status and version. Needs the Plugin Management permission. |
| `/version` | The API, plugin, and Cacti versions. |
| `/health` | API and database health. Users with the Data Collectors realm also get the poller status. |
| `/resources`, `/resources/{name}` | The column reference as JSON. |
| `/openapi.json` | The OpenAPI 3.1 document for the caller. |
| `/restapi.proto` | A proto3 description of the same API, for gRPC gateways and generated clients. |
| `/timespans` | Cacti's predefined time spans with their current start and end. |
| `/graphs/{id}:render`, `/graphs/{id}:export` | A graph image and its data. See above. |
| `/graphs/{id}:listColumns`, `/graphTemplates/{id}:listColumns` | The export columns of a graph or of a graph template. |
| `/operations`, `/operations/{id}` | Long-running operations. See [Make Changes](#make-changes). |

Nested collections follow `/{collection}/{id}/{child}`, such as
`/devices/12/graphs`, `/sites/3/devices`, `/trees/1/items`, and
`/dataSources/40/items`.

## Make Changes

A user who holds **REST API Edit**, and Cacti's own edit permission for an
object, can change Cacti through the API when **Allow Changes Through the API**
is checked. Changes go through the same Cacti functions as the interface, and
each change is written to the Cacti log with the user and key.

| Collection | Create (`POST`) | Update (`PATCH`) | Delete | Actions (`POST`) | Cacti permission |
| --- | --- | --- | --- | --- | --- |
| `devices` | Yes, also `/sites/{id}/devices` | Yes | Yes. A device with graphs needs `force=true`. | `:enable`, `:disable`, `:reindex`, `:poll` | Devices |
| `sites` | Yes | Yes | Yes. Its devices are left without a site. | | Sites |
| `trees` | Yes | Yes | Yes, with its items | | Trees, and the per-tree authorization |
| `treeItems` | Yes, usually as `/trees/{id}/items` | Title, sorting, grouping | Yes. A branch goes with its contents. | | Trees |
| `graphs` | Yes, also `/devices/{id}/graphs` | | Yes. `keepDataSources=true` keeps its data sources. | | Graphs |
| `keys` | Yes, for yourself | Name | Revokes the key | `:revoke` | REST API User |
| `operations` | | | Yes, once done | `:cancel` | REST API User |

A key you create through the API cannot have more scopes or networks than the
key that creates it, and cannot outlive it. The secret is returned once.

```sh
# Create a device. The body takes JSON names or snake_case names.
curl -X POST -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: 6f1c2b0e-7c55-4a3e-9d2a-1e8f0b6c9a10' \
  -d '{"description": "core-sw2", "hostname": "192.0.2.2", "hostTemplateId": 3, "snmpVersion": 2, "snmpCommunity": "COMMUNITY"}' \
  https://cacti.example.com/cacti/plugins/restapi/api.php/v1/devices

# Change a device only if nobody changed it since you read it.
curl -X PATCH -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -H 'If-Match: "<etag>"' -d '{"location": "Rack 4"}' \
  https://cacti.example.com/cacti/plugins/restapi/api.php/v1/devices/31
```

- **Create** returns the new object. The OpenAPI document lists the required
  fields. A value that Cacti refuses comes back as `INVALID_VALUE` with the
  field name.
- **Update** changes the fields in the body. With `updateMask=location,notes` it
  changes exactly those fields, and resets a masked field that the body leaves
  out (or sends as `null`) to its default. A field with no default, such as
  `snmpVersion`, is refused with `INVALID_VALUE` and must be sent with a value.
  Members that cannot change, such as `name`, `id`, and `etag`, are ignored, so
  a client can send back what it read. A field fixed at creation, such as the
  `parentId` of a tree item, refuses a different value with `IMMUTABLE_FIELD`.
- **Delete** returns `{}`.
- **Guard an update with the etag.** Every changeable object has an `etag`, also
  sent as the `ETag` header of a Get. Send it as `If-Match` (a mismatch is
  `412`) or as the `etag` member of the body (a mismatch is `409`), and the
  change happens only if the object is unchanged. Changes to one object run one
  at a time. A change that waits more than 5 seconds for another one gets `409
  CONCURRENT_UPDATE` with `Retry-After`. The lock covers changes made through
  the API, not edits made in the Cacti interface at the same moment.
- **Retry safely with an idempotency key.** Send `Idempotency-Key` (or
  `requestId=`) with a change. A retry with the same key and the same request
  returns the first answer, marked `Idempotent-Replayed: true`, and changes
  nothing. The same key with a different request fails with `REQUEST_ID_REUSED`.
  Keys are kept for one day. The secret of a key that `POST /v1/keys` created is
  in the first answer only.
- **Long-running operations.** `:reindex` and `:poll` answer at once with an
  operation such as `operations/7`. Poll `GET /v1/operations/7` until `done` is
  true. It then holds the device in `response`, or an `error`. A reindex starts
  in a background worker. A poll finishes when a poller cycle that started after
  the request has polled the device. It fails if the device is disabled or
  deleted first, or if no cycle polls it within an hour. `POST
  /v1/operations/7:cancel` stops one, and `GET /v1/operations` lists yours
  (administrators see all). The Cacti poller also runs queued operations, and
  finished operations are kept for a week.

## Data from Other Plugins

The plugin ships definitions for the data of 27 other Cacti plugins. When one of
them is installed and enabled, its data appears under
`/v1/plugins/<plugin>/...`, in the OpenAPI document, and in the column
reference. The other plugin does not need to change.

| Plugin | Resources under `/v1/plugins/<plugin>/` |
| --- | --- |
| `alarmmanager` | `events`, `states`, `episodes` |
| `apcupsd` | `ups` |
| `audit` | `events` (metadata only) |
| `backup` | `backups` |
| `evidence` | `snmpInfo`, `entities`, `macs`, `ips`, `vendorSpecific` |
| `flowview` | `listeners` (with `streams`), `queries`, `schedules` |
| `gexport` | `exports` |
| `gpsmap` | `devices` |
| `hmib` | `systems` with `processes`, `storage`, `hardware`, `software`, `processors` |
| `intropage` | `trends` |
| `mactrack` | `sites`, `devices`, `macs`, `ips` |
| `maint` | `schedules` with `members` |
| `mikrotik` | `systems` with `interfaces`, `queues`, `users`, `wirelessAps`, `wirelessRegistrations`, `dhcpLeases`, `healthSensors` |
| `monitor` | `devices` with `notifications`, `reboots` |
| `npc` | `hosts` with `services`, `stateHistory` |
| `reportit` | `reports`, `templates` |
| `routerconfigs` | `devices` with `backups` (metadata only) |
| `servcheck` | `tests` with `results` |
| `slowlog` | `logs` with `queries` |
| `stream` | `providers`, `receivers`, `hosts`, `metrics`, `collectorEvents` |
| `syslog` | `messages`, `hosts`, `alertLog`, `alertRules`, `removalRules` |
| `tags` | `events` |
| `thold` | `thresholds` with `log`, `templates`, `notificationLists` |
| `topx` | `sources`, `rankings` |
| `weathermap` | `maps` |
| `webseer` | `urls` with `log` |
| `wmi` | `queries` |

- **Version aware.** On each request the plugin checks the definitions against
  the live database schema. It skips a resource whose tables are missing and
  leaves out columns that the installed plugin version does not have.
- **Same permissions as the plugin's pages.** Each resource needs the plugin's
  realm. Rows follow Cacti device or graph permissions where the data belongs to
  a device or graph.
- **No secrets.** The API never publishes credentials, SNMP and NUT secrets,
  login accounts, notification commands, email addresses, trigger commands, raw
  payloads, or configuration contents. Webseer URLs have any `user:password@`
  part removed.
- **Several rows per device.** A resource such as `hmib/processes` has no Get
  method. List it through its parent, `/plugins/hmib/systems/12/processes`, or
  filter the collection, `/plugins/hmib/processes?filter=host_id=12`.
- **Not included.** Plugins whose data is in tables that are not part of
  standard Cacti.

Administrators can turn the feature off with **Built-in Plugin Support**, or
hide single resources on **API > Plugin Resources**. A plugin can also publish
its own resources with the `restapi_resources` hook. Those stay hidden until an
administrator approves them, unless **Automatically Approve Plugin Resources**
is checked. Plugin authors can read the developer guide
(`docs/PLUGIN_DEVELOPERS.md`) and the example plugin
(`examples/restapiexample`), both in the [plugin repository][repo].

![API > Plugin Resources, with the built-in resources, their fields, and their
status][restapi-plugin-resources]

The **Publisher** column shows **API** for built-in definitions, which you can
hide or show, and **Plugin** for resources that a plugin publishes itself, which
you approve, hide, or check for the reason they were rejected. The **Fields**
column lists the columns that the API exposes, under the names that clients use.

## Rate Limits

Every request takes tokens from two buckets, one after the other:

1. **Per user.** The sustained rate is **Per User Requests per Minute** (600 by
   default) with a burst of **Per User Burst** (120). On **API > Limits**,
   administrators can override both for one user, or block a user's API access.
2. **System wide.** The sustained rate is **System Requests per Minute** (6000)
   with a burst of **System Burst** (1000). All users share this bucket. It
   protects Cacti when many clients are busy at the same time.

A user who uses up their own bucket does not drain the system bucket. Buckets
are stored in the database with atomic updates, so several web servers share
them.

Requests cost tokens by kind:

| Request | Tokens |
| --- | --- |
| Graph image (`:render`) | 10 |
| Graph data (`:export`) | 5 |
| Create, update, and delete | 5 |
| Custom method that starts a long-running operation (`:reindex`, `:poll`) | 10 |
| `:listColumns` | 1 |
| Other custom methods | 5 |
| Everything else | 1 |

A plugin resource can set a higher cost.

Each client address may also send **Failed Authentications per IP** failed
sign-ins (20 by default) in 5 minutes. After that, requests from the address get
`429 AUTH_FAILURES_EXCEEDED` and `Retry-After: 300` until the allowance refills.

Every authenticated response carries `RateLimit-Policy`, `RateLimit-Limit`,
`RateLimit-Remaining`, and `RateLimit-Reset`. A `429` adds `Retry-After` and a
`RetryInfo` detail. For `RATE_LIMIT_EXCEEDED`, the `limit` value in the
`ErrorInfo` metadata is `user` or `system`.

## Calling from Web Pages

A browser lets a page on one site read API responses only when the API allows
that site. List the sites under **Settings > REST API > Allowed Web Origins
(CORS)**, one origin per line, such as `https://grafana.example.com`, or enter
`*` for any site. The list is empty by default.

For a listed origin, every response, including errors, carries
`Access-Control-Allow-Origin`, and exposes the `ETag`, `Idempotent-Replayed`,
`Retry-After`, `RateLimit-*`, and `Content-Disposition` headers. The plugin
answers a preflight `OPTIONS` request with `204`. It allows the methods `GET`,
`HEAD`, `POST`, `PATCH`, `DELETE`, and `OPTIONS`, and the request headers
`Authorization`, `Content-Type`, `If-Match`, `If-None-Match`, and
`Idempotency-Key`. The API never allows cookies. A page must send an API key, so
`*` is safe to offer.

## The API Tab

Users who hold **REST API User** see an **API** tab. Administrators open on
**Status**, and other users open on **Endpoints**.

| Page | Who | Shows |
| --- | --- | --- |
| **Status** | Administrators | Cards for the configuration (pepper, HTTPS requirement, base URL), keys by status, the last hour of traffic, rate limits, plugin resources, and maintenance, with a **Run Now** button. |
| **Usage** | Administrators | Request rates, throttled requests, errors, active users, and token levels for a window of 5 minutes to 1 week, broken down by user, endpoint, and client address. |
| **Limits** | Administrators | Rows per request, per-user rate overrides, and blocking. |
| **All Keys** | Administrators | Every key with its owner, scopes, networks, last use, and status. Revoke any key. |
| **Plugin Resources** | Administrators | Every plugin resource, filtered by plugin and publisher. |
| **Endpoints** | Everyone | The caller's OpenAPI document, the base URL, and a download of the OpenAPI JSON. |
| **Graph Export** | Everyone | Export columns for a graph template, examples, and time spans. |
| **My API Keys** | Everyone | Create, renew, and revoke your own keys. |
| **Column Reference** | Everyone | Every resource and column the caller may query. |

Administrators are the users who hold **REST API Admin**. The older page names
`docs.php`, `restapi_keys.php`, and `restapi_admin.php` redirect to the matching
page.

### Status

**Status** shows whether the API can be used. It shows if the API is enabled, if
HTTPS is required, if the pepper file is present, and the base URL for clients.
It also counts the active and expiring keys, the last hour of traffic, the rate
limits in force, the plugin resources that are served or wait for approval, and
the time of the last maintenance run. You can refresh, open, remove, or drag
each card to a new position, and **Add Card** brings back a removed card.

![API > Status, with the configuration, API keys, last hour, rate limits, plugin
resources, and maintenance cards][restapi-status]

Maintenance runs every hour from the poller. It deletes old usage records, ends
grace periods, deletes keys that were revoked or expired more than 90 days ago,
and sends the expiry reminders. Use **Run Now** or `php
plugins/restapi/cli/restapi.php --maintenance` to run it at once.

### Usage

**Usage** answers who calls the API and how often. Choose a window of the last 5
minutes, 15 minutes, hour, 6 hours, day, or week. The cards compare the peak and
average request rates with the system limit and show the burst tokens that are
left. The **Throttling and Errors** card turns red when requests fail. A client
that keeps sending a bad key counts as errors under `(unauthenticated)`, and
once its address uses up the failed authentication allowance, the rest of its
requests are throttled.

![API > Usage, with the system summary, the request rates against the limit, the
burst tokens, throttling and errors, and requests per minute][restapi-usage]

Below the cards, the same window is shown three ways. **Who Is Querying** lists
each user's requests, average and peak rate against that user's limit, throttled
requests, errors, latency, data sent, and last request. Select a user to see
that user's keys. **By Endpoint** shows which resources are busiest and slowest.
**By Client Address** shows where the traffic comes from, with unauthenticated
requests highlighted.

![API > Usage tables, with who is querying, requests by endpoint, and requests
by client address][restapi-usage-tables]

Usage is stored per minute and kept for **Usage History (Days)**.

### Endpoints

**API > Endpoints** shows the caller's OpenAPI document with the RapiDoc viewer.
The viewer is part of the plugin and loads nothing from the internet. Its colors
and fonts follow the active Cacti theme. To try a request, select
**Authenticate** and paste a key. The page never sends the Cacti session cookie
to the API, and the API ignores it. The key is kept only while the page is open.

![API > Endpoints, with List Devices and the help for readMask
open][restapi-endpoints]

Each request parameter has a caret that opens its help: the description, the
allowed values, and the limits. Your browser remembers which help you opened.

### Column Reference

**Column Reference** describes one object at a time, limited to what you may
see: its URL, related collections, default sort, scope, and request cost. Each
column shows its type, whether it is returned by default, the comparators that a
filter accepts, and whether it can be sorted and searched. Keep this page open
while you write `readMask`, `filter`, and `orderBy` values.

![API > Column Reference, with the Devices object and each field's type,
default, filters, sort, search, and description][restapi-columns]

The same reference is available as JSON at `/v1/resources`. The plugin's
`docs/RESOURCES.md` file lists every core and built-in plugin
resource with each column's type, default, comparators, sorting, search, and
realm.

## Graph the API in Cacti

Cacti can graph the API's own traffic. The script server function
`scripts/ss_restapi_stats.php` reports, for the last full poller interval, the
requests, errors, throttled requests, and kilobytes sent per minute, the average
response time, the number of keys used, and the number of keys that are valid
and about to expire.

1. Import `templates/cacti_graph_template_rest_api_usage.xml` under **Console >
   Import/Export > Import Templates**, or run this command from the Cacti
   directory:

   ```sh
   php cli/import_template.php --filename=plugins/restapi/templates/cacti_graph_template_rest_api_usage.xml
   ```

   It adds the *Cacti REST API - Usage* data input method and data template, and
   four graph templates: **Cacti REST API - Requests**, **Cacti REST API -
   Response Time**, **Cacti REST API - Traffic**, and **Cacti REST API - Keys**.
2. Add the graph templates to the device of the Cacti server, or any device, and
   create the graphs. The values are global.

Run `php plugins/restapi/scripts/ss_restapi_stats.php` to see the current
values.

## Intropage Panels

When the [Intropage](Plugin-Intropage.md) plugin is installed, each card of the
**Status** and **Usage** pages is also available as an Intropage panel. Users
add the panels to their dashboards like any other panel. Each panel shows its
card only to users who hold **REST API Admin**. Other users see a short notice.
The panels have the ids `restapi_status_config`, `restapi_status_keys`,
`restapi_status_traffic`, `restapi_status_limits`, `restapi_status_resources`,
`restapi_status_maintenance`, `restapi_usage_summary`, `restapi_usage_peak`,
`restapi_usage_average`, `restapi_usage_tokens`, `restapi_usage_health`,
`restapi_usage_trend`, and `restapi_usage_users`. The Usage panels cover the
last 15 minutes for all users, and the panels refresh every 5 minutes. Without
Intropage, the plugin registers nothing.

## Command Line

Run these commands from the Cacti directory as the web server account:

```text
php plugins/restapi/cli/restapi.php --create-key --user=<name|id> [--name=<label>] [--days=<n>] [--scopes=<a,b|*>] [--cidrs=<list>]
php plugins/restapi/cli/restapi.php --list-keys [--user=<name|id>]
php plugins/restapi/cli/restapi.php --revoke-key=<id> [--reason=<text>]
php plugins/restapi/cli/restapi.php --validate
php plugins/restapi/cli/restapi.php --maintenance
php plugins/restapi/cli/restapi.php --docs
php plugins/restapi/cli/restapi.php --run-operations
```

- `--create-key` is useful for service accounts. The user still needs the **REST
  API User** realm. The command warns if the user lacks it.
- `--validate` checks the plugin resources, both the built-in ones and those
  that plugins publish.
- `--maintenance` runs the hourly housekeeping now.
- `--docs` prints the column reference as Markdown.
- `--run-operations` runs queued long-running operations now.

## Security Notes

- API requests never use a Cacti session or cookie. A session cookie alone is
  rejected, so a request from another site cannot use a logged-in browser.
- Each resource lists its columns explicitly. SNMP credentials can be set when
  you create or update a device but are never returned. A last check removes any
  member whose name looks like a password, community, token, or secret.
- Clients cannot send SQL. Field, operator, and sort names are checked against
  the resource definition, and values are bound as parameters.
- Keys are compared in constant time. The plugin hashes a key even when its
  prefix is unknown.
- Responses have `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`,
  and `Referrer-Policy: no-referrer`. Most responses also have `Cache-Control:
  private, no-cache`.
- Changes, key creation, renewal, and revocation, limit changes, and approvals
  are written to the Cacti log with the acting user.

## Troubleshooting

- **Every request fails with `API_NOT_CONFIGURED`:** `config.php` is missing or
  has no pepper. See [The Pepper File](#the-pepper-file).
- **Every request fails with `HTTPS_REQUIRED`:** the request arrived over HTTP,
  or the proxy in front of Cacti does not tell Cacti that it used HTTPS. See
  [Web Server Settings](#web-server-settings).
- **Requests fail with `API_KEY_MISSING` although you send a key:** with
  PHP-FPM, the web server does not pass the `Authorization` header to PHP. See
  [Web Server Settings](#web-server-settings).
- **Requests fail with `API_REALM_MISSING`:** the key owner lacks **REST API
  User**.
- **A resource that exists answers `404`:** the user lacks the realm or the row
  permission for it, or the key's scopes do not include it.
- **A change fails with `API_WRITES_DISABLED`, `API_EDIT_REALM_MISSING`, or
  `EDIT_PERMISSION_MISSING`:** see the checks under [Permissions](#permissions).
- **A browser reports a CORS error:** add the origin of the page under **Allowed
  Web Origins (CORS)**.
- **Requests fail with `429`:** read `Retry-After`, and check **API > Usage**
  for the user and the client address that cause it.
- **Keys stopped working after a restore or a move:** the `config.php` file that
  was current when the keys were created is missing.

## More Information

- [Resource and column reference][docs-dir], in `docs/RESOURCES.md`
- [Guide for plugin authors][docs-dir], in `docs/PLUGIN_DEVELOPERS.md`
- [Roadmap][roadmap], in `ROADMAP.md`
- [REST API plugin repository](https://github.com/Cacti/plugin_restapi)

[restapi-status]: images/plugin-restapi-status.png
[restapi-usage]: images/plugin-restapi-usage.png
[restapi-usage-tables]: images/plugin-restapi-usage-tables.png
[restapi-limits]: images/plugin-restapi-limits.png
[restapi-plugin-resources]: images/plugin-restapi-plugin-resources.png
[restapi-my-keys]: images/plugin-restapi-my-api-keys.png
[restapi-new-key]: images/plugin-restapi-new-key.png
[restapi-columns]: images/plugin-restapi-column-reference.png
[restapi-endpoints]: images/plugin-restapi-endpoints.png
[repo]: https://github.com/Cacti/plugin_restapi/tree/main
[contrib]: https://github.com/Cacti/plugin_restapi/tree/main/contrib
[roadmap]: https://github.com/Cacti/plugin_restapi/blob/main/ROADMAP.md
[docs-dir]: https://github.com/Cacti/plugin_restapi/tree/main/docs

---

Copyright (c) 2004-2026 The Cacti Group
