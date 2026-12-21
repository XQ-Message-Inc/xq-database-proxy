# XQ Database Proxy — release notes

## 0.1.0-alpha.3 (December 2026)

The third alpha of the XQ Database Proxy: a MySQL proxy that encrypts the columns you choose with XQ keys,
and a web console that sets it up, built on Apache ShardingSphere 5.5.3. Its console is redesigned and checks
each application's health, and a view that passes an encrypted column through now returns its values. It
reads what 0.1.0-alpha.2 encrypted, so an install moves to it with its `conf/` folder (see Upgrading from
0.1.0-alpha.2, below).

### What is in it

| File | What it is |
|---|---|
| `xq-database-proxy-0.1.0-alpha.3.tar.gz` | The proxy and its console, for macOS, Linux and Windows (Windows not yet tested). Unpacks into `xq-database-proxy/`. Needs Java 21. |
| `xq-database-proxy-0.1.0-alpha.3-docker-amd64.tar.gz`, `xq-database-proxy-0.1.0-alpha.3-docker-arm64.tar.gz` | The proxy's Docker image, for `docker load`; it is tagged `xq-database-proxy:0.1.0-alpha.3-<arch>`. |
| `xq-dbschema-0.1.0-alpha.3-macos-arm64` | The schema tool the XQ portal's configuration uses, for macOS on Apple Silicon. |
| `xq-dbschema-0.1.0-alpha.3-linux-amd64`, `xq-dbschema-0.1.0-alpha.3-linux-arm64` | The schema tool for Linux on x86-64 and on ARM64. |
| `SHA256SUMS` | The SHA-256 of each file, for `shasum -a 256 -c SHA256SUMS --ignore-missing`. |

Start with the [console quickstart](docs/console-quickstart.md); the
[console guide](docs/console-guide.md) has the rest, including running the image
(section 12). Applications that should record who acted in XQ add a comment to their statements
([user attribution](docs/user-attribution.md)).

### What changed since 0.1.0-alpha.2

- **A redesigned console.** Overview shows the proxy, the XQ sign-in and each application, with a banner and
  what to do for each problem. Each application is a card with a page of its own and tabs. Adding a tested
  application, keeping an application's data, loading it from a dump and starting fresh take the same steps
  in the same layout, and the pages fit a phone. Every field has help beside its label, which opens on hover
  or a click; Tab passes it by.
- **Health checks.** Every 30 minutes and after each change, the console checks that the configuration in use
  would still start, and signs in to each application's database and, while the proxy runs, to the proxy as
  that application. The top bar says how it went, and each application's card shows its own result.
- **Views that pass an encrypted column through.** A view that only selects an encrypted column unchanged,
  such as `v_shipping_labels` over `orders.shipping_city`, now returns its values through the proxy instead of
  cipher text, and needs no review. The console finds these views and lists them in the configuration
  (`viewColumns`). The proxy checks each one against its view at every start, and refuses writes through it
  ([limitations, section 2.1](docs/limitations.md#21-refused-unless-reviewed)).
- **An application's own data.** The column picker marks a column that something inside MySQL reads, such as a
  view or a trigger, before it is ticked, and only when that object names the column whole. The review checks
  the chosen tables for anything MySQL would refuse, such as their triggers while binary logging is on, before
  the change starts, with the statements an administrator can run.
- **Fixed.**
  - The console said to connect to the proxy at `localhost:<port>`. MySQL's client takes `localhost` to mean
    MySQL's own socket and ignores the port, so what was written that way went to MySQL unencrypted. The
    console now gives `127.0.0.1`.
  - Reading a dump refused the grant the console asked for, such as ``GRANT ALL PRIVILEGES ON `dump\_demo`.*``,
    as too little. The console, `xq-dbschema` and the proxy's REST server now read a grant on a database as
    MySQL does, with `_`, `%` and `\_`.
  - After encrypting an application's own tables, the proxy refused the database's views as tables that do not
    exist until it was restarted. The change now restarts it once more.
  - Encrypting an application's own tables could stop at a trigger check the review had not run, and going
    back to the review forgot the passphrase.

### Upgrading from 0.1.0-alpha.2

This release reads the values 0.1.0-alpha.2 encrypted, with the configuration its console wrote. Everything
the console set up is in the release folder's `conf/`. To move an install:

1. Stop it: `bin/stop.sh` in its folder.
2. Unpack this release into a new folder.
3. Replace the new folder's `conf/` with a copy of the old one's.
4. Start the new folder's console as before.

With the Docker image, run `xq-database-proxy:0.1.0-alpha.3-<arch>` with the same `conf/` mounted.

### The XQ server it needs

The proxy works with XQ's version 3 API. Some features need an XQ server from December 2026 or later:

- **ML-DSA-87 (CNSA 2.0) certificates.** An older XQ refuses to issue them; the console's email sign-in
  chooses ML-KEM-768 by default, which every XQ issues.
- **Keys registered ahead of their rows are hidden until used.** An older XQ lists them in the dashboard
  as `… - not used yet` until a row takes them.
- **512 characters of labels and tags per key.** An older XQ takes 200; a key whose labels and user
  attribution tags come to more fails its write there.

XQ's servers did not take a post-quantum TLS key exchange in December 2026: leave `xq-post-quantum-tls`
off for them.

### What was checked

On a build of this release's code from a clean clone; the release's own commit adds only these notes:

- **The full build:** all 419 modules and their unit tests pass, on Java 21.
- **The regression suites**, run against the release tarball, encrypting in the proxy: every case ended as
  expected. At row grain: correct 1,044, incorrect 2, error 84 of which 9 are known, data-too-long 24; at
  `COLUMN` grain, 7.
- **The application tests**, functional checks only, against the release tarball, at the versions
  0.1.0-alpha.2 was checked with: Grafana 13.3.1 (37 checks), Gitea 28.4.0 (39), WordPress 7.2 with
  WooCommerce 11.3.2 (35), Matomo 6.0.0 (35), Keycloak 26.8.3 (25), Nextcloud 35.0.4 (45), Magento 2.4.8-p5
  on Mage-OS 2.3.0 (41) and Apache OFBiz 24.09.09 (31) pass, with no statement failing in the proxy.
- **The move from 0.1.0-alpha.2:** Gitea's encrypted table, written through 0.1.0-alpha.2's proxy with the
  configuration its console wrote, reads back unchanged through this release's proxy on that configuration.
  This release's console starts on the `conf/` that 0.1.0-alpha.2's console wrote on its first start.
- **The Docker images** run Java 25.0.5.1.
- **A first start of the release console:** it serves its page on `127.0.0.1`, locks the proxy until an
  application is set up, and keeps its key cache to itself beside another proxy running on the same host.

### Known limits

- What the proxy answers differently from MySQL, and what it refuses, is in the
  [limitations](docs/limitations.md).
- Windows is built but has not been run.

## 0.1.0-alpha.2 (December 2026)

The second alpha of the XQ Database Proxy: a MySQL proxy that encrypts the columns you choose with XQ keys,
and a web console that sets it up, built on Apache ShardingSphere 5.5.3. It encrypts with AES-256, and so
reads nothing 0.1.0-alpha.1 wrote (see Upgrading from 0.1.0-alpha.1, below). The proxy and the console log
the release and the commit they were built from when they start, and the console shows the release in its
sidebar.

### What is in it

| File | What it is |
|---|---|
| `xq-database-proxy-0.1.0-alpha.2.tar.gz` | The proxy and its console, for macOS, Linux and Windows (Windows not yet tested). Unpacks into `xq-database-proxy/`. Needs Java 21. |
| `xq-database-proxy-0.1.0-alpha.2-docker-amd64.tar.gz`, `xq-database-proxy-0.1.0-alpha.2-docker-arm64.tar.gz` | The proxy's Docker image, for `docker load`; it is tagged `xq-database-proxy:0.1.0-alpha.2-<arch>`. |
| `xq-dbschema-0.1.0-alpha.2-macos-arm64` | The schema tool the XQ portal's configuration uses, for macOS on Apple Silicon. |
| `xq-dbschema-0.1.0-alpha.2-linux-amd64`, `xq-dbschema-0.1.0-alpha.2-linux-arm64` | The schema tool for Linux on x86-64 and on ARM64. |
| `SHA256SUMS` | The SHA-256 of each file, for `shasum -a 256 -c SHA256SUMS --ignore-missing`. |

Start with the [console quickstart](docs/console-quickstart.md); the
[console guide](docs/console-guide.md) has the rest, including running the image
(section 12). Applications that should record who acted in XQ add a comment to their statements
([user attribution](docs/user-attribution.md)).

### What changed since 0.1.0-alpha.1

- **AES-256.** Column values were encrypted with AES-128 in ECB mode. They are now encrypted with
  AES-256: GCM in the proxy, GCM-SIV at `COLUMN` grain, whose conditions MySQL compares on the cipher
  text, and CBC inside MySQL under `ENCRYPT_IN_DATABASE`. There the console sets each connection's
  `block_encryption_mode`, and the proxy refuses to start without it. Cipher columns are longer, such as
  `VARCHAR(1508)` in place of 1476 for a `VARCHAR(255)` in `utf8mb4`.
- **Certificates.** The console records the kind of certificate it set up (ML-KEM-768, RSA or ML-DSA-87),
  and a sign-in with an ML-KEM-768 certificate that XQ answers under RSA alone is refused. Replacing the
  console's certificate now moves the proxy to it too, and the XQ connection page shows a proxy left on
  another certificate and can move it. The certificate form asks for the team ID at the step that needs it,
  and offers a certificate already in `conf/cert` on its own Installed tab.
- **Key labels.** The console's Key titles and labels page gives an application's keys labels, such as
  `pii`: per table with a key per row, per column with a key per value. The proxy sends them to XQ with
  each key ([console guide, section 6](docs/console-guide.md#title-and-label-the-keys)).
- **Post-quantum TLS to XQ, if you turn it on.** With `xq-post-quantum-tls`, every call to XQ offers TLS 1.3
  with post-quantum key exchanges only (X25519MLKEM768), and fails rather than fall back to a classical
  one. It needs Java 25.0.5 or later, such as the Docker image's, and is off by default (see below).
- **Results as MySQL gives them.** Result columns are described as MySQL describes them: lengths, flags, a
  `TINYINT(1)` that drivers read as a boolean, and an encrypted column as the column the application
  declared. In a statement the proxy works out itself, integers are computed in 64 bits and an overflow is
  refused with MySQL's error 1690 instead of wrapping around. Dates and times keep their fractional
  seconds, written with the trailing zeros MySQL writes. What still differs is in the
  [limitations](docs/limitations.md), section 11 (#54, #61 and #62).
- **Fixed.**
  - A statement naming its table with its database, such as `select … from shop.customers`, on a
    connection opened without a database, returned encrypted columns as cipher text. It now runs in that
    database.
  - Every `UPDATE` of an encrypted column failed under `ENCRYPT_IN_DATABASE`.
  - At `COLUMN` grain, an `IN` list on an encrypted column in a join could fail with `Unknown column`.
  - With a key per value, the proxy refused to start again once its tables existed.
- **Apache OFBiz** joins the console's presets, with a Docker install.

### Upgrading from 0.1.0-alpha.1

This release reads no value 0.1.0-alpha.1 encrypted, and refuses the cipher columns it created, which are
too short for AES-256. Unpack it into a new folder, set up each application again in its console against a
new database, and load the data again through the proxy. A value it cannot read is reported as
`its stored cipher text does not decrypt with its key`.

### The XQ server it needs

The proxy works with XQ's version 3 API. Some features need an XQ server from December 2026 or later:

- **ML-DSA-87 (CNSA 2.0) certificates.** An older XQ refuses to issue them; the console's email sign-in
  chooses ML-KEM-768 by default, which every XQ issues.
- **Keys registered ahead of their rows are hidden until used.** An older XQ lists them in the dashboard
  as `… - not used yet` until a row takes them.
- **512 characters of labels and tags per key.** An older XQ takes 200; a key whose labels and user
  attribution tags come to more fails its write there.

XQ's servers did not take a post-quantum TLS key exchange in December 2026: leave `xq-post-quantum-tls`
off for them.

### What was checked

On a build of this release's code from a clean clone; the release's own commit adds only these notes:

- **The full build:** all 419 modules and their unit tests pass, on Java 21.
- **The regression suites**, run against the release tarball, encrypting in the proxy: every case ended as
  expected. At row grain: correct 1,044, incorrect 2, error 84 of which 9 are known, data-too-long 24; at
  `COLUMN` grain, 7.
- **The application tests**, functional checks only, against the release tarball: Grafana (37 checks), Gitea
  (39), WordPress with WooCommerce (35), Matomo 6.0.0 (35), Keycloak (25), Nextcloud (45), Magento 2.4.8-p5
  on Mage-OS 2.3.0 (41) and Apache OFBiz 24.09.09 (31) pass, with no statement failing in the proxy.
- **The Docker images** run Java 25.0.5.1, which has the post-quantum key exchange.
- **A first start of the release console:** it serves its page on `127.0.0.1` without a certificate warning,
  locks the proxy until an application is set up, and keeps its key cache to itself beside another proxy
  running on the same host.

### Known limits

- What the proxy answers differently from MySQL, and what it refuses, is in the
  [limitations](docs/limitations.md).
- Windows is built but has not been run.

## 0.1.0-alpha.1 (December 2026)

The first alpha of the XQ Database Proxy: a MySQL proxy that encrypts the columns you choose with XQ keys,
and a web console that sets it up. It is built on Apache ShardingSphere 5.5.3. The proxy and the console
log the release and the commit they were built from when they start, and the console shows the release
in its sidebar.

### What is in it

| File | What it is |
|---|---|
| `xq-database-proxy-0.1.0-alpha.1.tar.gz` | The proxy and its console, for macOS, Linux and Windows (Windows not yet tested). Unpacks into `xq-database-proxy/`. Needs Java 21. |
| `native-cli-mac/xq-dbschema` | The schema tool the XQ portal's configuration uses, for macOS on Apple Silicon. |
| `native-cli-linux-amd64/xq-dbschema`, `native-cli-linux-arm64/xq-dbschema` | The same tool for Linux. |
| `xq-database-proxy-0.1.0-alpha.1-docker-amd64.tar.gz`, `-docker-arm64.tar.gz` | The proxy's Docker image, for `docker load`; it is tagged `xq-database-proxy:0.1.0-alpha.1-<arch>`. |

Start with the [console quickstart](docs/console-quickstart.md); the
[console guide](docs/console-guide.md) has the rest, including running the image
(section 12). Applications that should record who acted in XQ add a comment to their statements
([user attribution](docs/user-attribution.md)).

### The XQ server it needs

The proxy works with XQ's version 3 API. Some features need an XQ server from December 2026 or later:

- **ML-DSA-87 (CNSA 2.0) certificates.** An older XQ refuses to issue them; the console's email sign-in
  chooses ML-KEM-768 by default, which every XQ issues.
- **Keys registered ahead of their rows are hidden until used.** An older XQ lists them in the dashboard
  as `… - not used yet` until a row takes them.
- **512 characters of labels and tags per key.** An older XQ takes 200; a key whose labels and user
  attribution tags come to more fails its write there.

### What was checked

On the commit the release was built from:

- **The full build:** all 419 modules and their unit tests pass.
- **The regression suites**, run against the release tarball, encrypting in the proxy at row grain: every case
  ended as expected (correct 1,044, incorrect 2, error 67 of which 9 are known, data-too-long 24).
- **The application tests**, functional checks only, against the release tarball: Grafana (37 checks), Gitea
  (39), WordPress with WooCommerce (35), Matomo (35), Keycloak (25), Nextcloud (45) and Magento 2.4.8-p5
  on Mage-OS 2.3.0 (41) pass, with no statement failing in the proxy.
- **A first start of the release console:** it serves `http://127.0.0.1:33080` without a certificate
  warning, locks the proxy until an application is set up, and keeps its key cache to itself.

### Known limits

- What the proxy answers differently from MySQL, and what it refuses, is in the
  [limitations](docs/limitations.md).
- Windows is built but has not been run.
