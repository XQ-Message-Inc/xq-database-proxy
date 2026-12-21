# XQ Database Proxy — Console Guide

The console is a small web application that runs on the proxy's host, beside the proxy. It starts
the proxy and keeps it running, connects it to your XQ team, sets up the applications whose data it
encrypts, and shows what the proxy and the console write to their logs. It replaces configuring the
proxy through the XQ management portal: no schema to pull, no configuration to download and copy in.

This guide is for whoever runs the proxy host. It covers getting the console, starting it, signing
in to it, and using every page. To go from the release archive to a first application step by step,
follow the [Quickstart](console-quickstart.md).

> **Status.** The console sets up the applications the
> proxy is tested with, each on a **new MySQL 8 database**, and **your own applications on the
> databases they already use**, encrypting the rows already there, or **on a new database loaded
> from a mysqldump**. Several share a proxy. It takes over a configuration the management portal
> generated; others it did not write are left alone. See [Limits](#15-limits).

---

## Contents

1. [What you will need](#1-what-you-will-need)
2. [Get the release](#2-get-the-release)
3. [Start the console](#3-start-the-console)
4. [Let your browser in](#4-let-your-browser-in)
5. [Connect the console to XQ](#5-connect-the-console-to-xq)
6. [Set up an application](#6-set-up-an-application)
7. [The Overview page](#7-the-overview-page)
8. [The History page](#8-the-history-page)
9. [The Logs page](#9-the-logs-page)
10. [Browser access](#10-browser-access)
11. [Stop the console](#11-stop-the-console)
12. [Run it in a container](#12-run-it-in-a-container)
13. [Commands on the host](#13-commands-on-the-host)
14. [Where the console keeps things](#14-where-the-console-keeps-things)
15. [Limits](#15-limits)
16. [Things that can go wrong](#16-things-that-can-go-wrong)

---

## 1. What you will need

| What | Example | Notes |
|---|---|---|
| **The release archive** | `xq-database-proxy-<release>.tar.gz`, such as `xq-database-proxy-0.1.0-alpha.3.tar.gz` | Provided by XQ, or built from source (section 2). It holds the proxy and the console, and unpacks into `xq-database-proxy/`. |
| **Java 21 or newer** | | On the proxy host. Nothing else needs installing there. |
| **The XQ server's address** | `xq.example.com` | The XQ installation your team uses. The console adds `https://` and `/v3`. |
| **A way to sign in to XQ** | | Either a certificate zip from the management portal with a General API key and your team's ID, or an email address of a team member who may create certificates. Section 5. |
| **A MySQL 8 server** | `db.example.com:3306` | Where the application's data will live, reachable from the proxy host. |
| **A MySQL account** | `gitea_app` / its password | The account the proxy uses for the application's database. The console checks its privileges and says what is missing. |
| **A browser** | | On the proxy host, or on a machine that can reach the console's port (section 3). |

---

## 2. Get the release

If XQ gave you the archive, expand it wherever the proxy will live:

```bash
tar -xzvf <path-to-release>/xq-database-proxy-<release>.tar.gz
cd xq-database-proxy
```

Everything from here is run from inside that directory.

| Directory | Holds |
|---|---|
| `bin/` | `start.sh`, `stop.sh`, `console.sh`, `check-configuration.sh` |
| `conf/` | The proxy's configuration, and the console's own files under `conf/console/` |
| `lib/` | The proxy and the console |
| `logs/` | `stdout.log`, everything the console and the proxy write; `proxyError.log` |

---

## 3. Start the console

Set `JAVA_HOME`, then start the console in the proxy's place:

```bash
export JAVA_HOME=<path-to-java-home>
PROXY_CONSOLE=true bin/start.sh --with-claim-code
```

Or double-click `runconsole.command` (macOS) or `runconsole.sh` (Linux, where the file manager offers
to run it in a terminal) in the release's top folder. Either runs the same command in a terminal
window, finds a Java 21 on macOS when `JAVA_HOME` is not set, and waits for Enter before the window
closes; the console keeps running after it does. `JAVA_HOME` can also be set in `conf/.env`, which
`start.sh` reads. Where macOS says it cannot check the file, as it does for files unpacked from a
downloaded archive, Control-click it and choose **Open**.

`start.sh` starts the console in the background, and the console starts the proxy as its own child,
with every option the proxy gets when started by hand. From then on the console keeps the proxy
running: a proxy that exits is started again after 1 second, then 2, 4 and so on up to a minute.
Everything both write goes to `logs/stdout.log`.

Until an application is set up, the proxy lets nobody in. The `server.yaml` it is shipped with
takes its user and password from `PROXY_USER` and `PROXY_PASSWORD`, and without them lets an empty
user name in with no password; so when the proxy serves no application and `conf` holds no
configuration to take over (section 6), the console puts a `server.yaml` in place before it starts the
proxy, whose one user, `xq-console-locked`, has a random password kept nowhere. The file it replaces
is in the history (section 8), and the log says so. The proxy itself refuses to start with a user
that has no name or no password, as it would be without the console and without `PROXY_USER` and
`PROXY_PASSWORD`.

With `--with-claim-code`, `start.sh` waits until the console listens, up to a minute, and prints what
your browser needs on the first start:

```text
Console:     http://127.0.0.1:33080/
Claim code:  ABCD-EFGH-JKLM (it lets the first browser in, once)
```

When a browser is already let in there is no claim code, and it says so. When the console stops
before it listens, or is not listening after a minute, it says that instead and exits with 1. The same
lines are in `logs/stdout.log`, for a console started without the flag:

```bash
grep -E "listening on|fingerprint|claim code" logs/stdout.log
```

- **Plain HTTP on the proxy host.** Listening on `127.0.0.1`, as it does unless told otherwise, the
  console serves its page over plain HTTP, so the browser opens it without a warning: browsers treat a
  loopback address as secure, and nothing sent to it leaves the host, or it leaves inside the SSH
  tunnel that forwards the port (below). It answers only a request that names it by a loopback name,
  such as `127.0.0.1` or `localhost`, so a page on another site that points its own name at
  `127.0.0.1` cannot call it. Until December 2026 it served HTTPS here too, with a certificate it made
  itself, which every browser warned about on its first visit; a browser let in then may need letting
  in again (`bin/console.sh access-code`).
- **HTTPS on the network.** Listening on another address (below), or with `tls: always`, it serves
  HTTPS. On its first start it then makes a self-signed certificate for `localhost`, the loopback
  addresses and the address it listens on, logs its SHA-256 fingerprint, and `--with-claim-code`
  prints it as `Certificate:`. Compare it with the one your browser shows before you accept the
  certificate.
- **The claim code.** It lets the first browser in (section 4). Anyone who can read the log, or the
  terminal `--with-claim-code` printed it in, can use it, so claim the console soon after starting it.

Then open **http://127.0.0.1:33080** on the proxy host.

The release you run shows under the console's name in the page's sidebar, such as `Console ·
0.1.0-alpha.3` (its commit in the tooltip), and the first lines the console and the proxy write when
they start name it with the commit it was built from:

```bash
grep "is starting" logs/stdout.log
```

### On Windows

> **Not yet tested on Windows.** The Windows scripts and the console's Windows paths are built and
> unit-tested on Linux and macOS only. Until a run on Windows confirms them, treat this section as a
> preview.

```bat
set JAVA_HOME=<path-to-java-home>
set PROXY_CONSOLE=true
bin\start.bat --with-claim-code
```

Or double-click `runconsole.bat` in the release's top folder, which runs the same in a new window and
waits for a key once the console stops.

`start.bat` runs the console in that window, not in the background: it runs until you press Ctrl+C
there or run `bin\stop.bat`, and stops the proxy before it exits. Its output, with the claim code, goes
to `logs\stdout.log` as on Linux. With `--with-claim-code`, `bin\print-claim-code.ps1` runs beside it in
Windows PowerShell and prints the console's address, its certificate's fingerprint when it serves
HTTPS, and the claim code in that window once the console listens, as `start.sh` does. `start.bat` reads `conf\.env` as `start.sh`
does (`export NAME=value` or `NAME=value`, a value in double or single quotes or none; a value holding
a double quote is not read). The proxy listens on `server.yaml`'s `proxy-default-port`; a port given
to `start.bat` is ignored, where `start.sh` takes one with `-p`.

The console keeps its secrets on Windows by giving each file and folder it writes an access list that
lets its owner, and no one else, in. A console run as an administrator makes its files owned by the
Administrators group, which is then who can read them.

### Settings

The console reads `conf/console.yaml` if there is one; an environment variable overrides each setting.
None is needed for a start on the proxy host.

| `conf/console.yaml` | Environment | Default | |
|---|---|---|---|
| `address` | `PROXY_CONSOLE_ADDRESS` | `127.0.0.1` | The address the page is served on. |
| `port` | `PROXY_CONSOLE_PORT` | `33080` | The port. |
| `tls` | `PROXY_CONSOLE_TLS` | `auto` | `auto`: plain HTTP on a loopback address, HTTPS on any other. `always`: HTTPS on a loopback address too. |
| `tls-certificate` | | `console/tls/console.crt` | PEM, relative to `conf`, when the page is served over HTTPS. |
| `tls-private-key` | | `console/tls/console.key` | PEM in PKCS #8, relative to `conf`. |
| | `PROXY_CONSOLE_MAX_HEAP` | `256m` | The console's own heap. The proxy's is set as before. |
| `xq-post-quantum-tls` | `PROXY_XQ_POST_QUANTUM_TLS` | `false` | `true`: the console's and the proxy's calls to XQ offer TLS 1.3 only, with post-quantum key exchanges only (X25519MLKEM768), so a call to an XQ server that does not take one fails rather than using a classical exchange. Needs Java 25.0.5 or later, as the proxy's image has: on an older Java the console and the proxy refuse to start. `true` or `false` only. |

The proxy itself still reads `conf/server.yaml`; its port is `proxy-default-port` there (3307 unless
set).

### Reaching the console from another machine

The console listens on `127.0.0.1` unless told otherwise, so only the proxy host can reach it. Either:

- **Forward the port over SSH**, which keeps the console off the network:

  ```bash
  ssh -L 33080:127.0.0.1:33080 <proxy-host>
  ```

  and open http://127.0.0.1:33080 on your own machine, without a certificate warning: the browser
  reaches a loopback address, and SSH carries the traffic encrypted; or
- **Listen on the network**: set `PROXY_CONSOLE_ADDRESS=0.0.0.0` (or one of the host's addresses)
  and open `https://<proxy-host>:33080`. The page is then HTTPS, with a certificate the console makes
  unless you give it your own (below), so each browser warns on its first visit; every browser still
  has to be let in (section 4), and the port is open to whatever reaches the host.

### Using your own certificate

Where the console serves HTTPS, put a PEM certificate and its PKCS #8 private key at
`conf/console/tls/console.crt` and `conf/console/tls/console.key`, or name other files in
`conf/console.yaml`, and start the console again. The console makes its own pair only when neither file
exists.

---

## 4. Let your browser in

Every page and every call to the console's API needs a browser the console has let in. Until then the
page shows a sign-in card. A browser gets in once, with one of:

| | Where it comes from | Works |
|---|---|---|
| **Claim code** | Printed in `logs/stdout.log` (or `docker logs`) while no browser is let in, and by `bin/start.sh --with-claim-code` when the console starts. `start.sh` keeps that file readable by its owner only. | Once, for the first browser. A new one is printed when the last browser is revoked or its 30 days run out. |
| **Access code** | *Create access code* on the Browser access page, from a browser already in; or `bin/console.sh access-code` on the host (section 13). | Once, within 15 minutes. |
| **Email code** | *Email code* on the sign-in card, once the console is connected to XQ. XQ emails a code to the address given. | For a member of the console's XQ team who may create certificates. |

While no browser is let in, the card is **Claim console**: enter the claim code and choose **Claim
console**. Otherwise enter the access code, or the email code on the card's **Email code** tab, and
choose **Let this browser in**. The browser is then remembered for 30 days after it was last used, by
a cookie that is HTTPS-only and out of scripts' reach.

Claim and access codes cannot be guessed, so wrong ones lock no one out. Email codes have six digits,
so sign-ins by email are limited: ten from one address, or fifty from all addresses, within 15
minutes, counting each code asked for and each wrong one entered. A claim or access code still works
meanwhile.

---

## 5. Connect the console to XQ

The first page after letting a browser in is **Connect the proxy to your XQ team**. The console signs
in to XQ with a certificate, remembers it in `conf/console/xq` (readable by its owner only), and signs
in with it again on every start. The proxy signs in with the same certificate once an application is
set up. There are two ways in. Beside the form (above it on a narrow window), **What you need from
the portal** lists what to collect there first, with links to the portal's pages: a General API key,
your team's ID, and permission to create certificates.

XQ's address has to start with `https://` (or have none, which means the same): the console sends XQ
its API key and receives the certificate's keys. Plain `http://` is taken only for an XQ on the
console's own host (`localhost`, `127.0.0.1`, `[::1]`).

If `conf` already holds a configuration the management portal generated, the page says so: choose
**Take over configuration** instead, which keeps that configuration's own certificate (section 6,
*Take over a configuration the management portal generated*).

### With a certificate

![The certificate form](images/console-06-certificate-form.jpg)

1. In the management portal, on the **Trusted Certificates** page, create a certificate and download
   its zip. Each algorithm the portal offers works:
   - **RSA**: the zip's `client.crt`, `client.key` and `transport.key` are all it needs.
   - **ML-KEM-768**: an RSA certificate whose sign-in carries a post-quantum session key, through the
     ML-KEM-768 key XQ hands out once, when the certificate is created. The portal's download holds
     it as `kem.key`, beside `client.key`. The proxy refuses a sign-in XQ seals with RSA alone for
     a certificate set up as ML-KEM-768, which XQ does when it holds the certificate as RSA.
   - **ML-DSA-87 (CNSA 2.0)**: its private keys are made on the proxy's host and never leave it, so
     the console makes its enrolment request first (*With an ML-DSA-87 certificate*, below).

   An ML-DSA-65 certificate made before the portal stopped offering it still works, with its
   `kem.key`.
2. On the **Certificate** tab, fill in:
   - **Certificate type**: **ML-KEM-768** or **RSA**, as it was created on the portal. The console
     keeps it beside the certificate, in `cert.algorithm`.
   - **XQ server**: the address of your XQ installation, such as `xq.example.com`.
   - **API key**: a **General** API key of your team, from the portal's **Applications** page.
   - **Team ID**: the number of the team the certificate was created in.
   - **Certificate zip**: the zip from step 1. Its name carries the certificate's ID
     (`<tag>-<id>.zip`); if you renamed it, enter the ID from the Trusted Certificates page in
     **Certificate ID**.
3. Choose **Sign in with this certificate**. Until it can be chosen, the line under it says what is
   still needed (*Still needed: …*), as under every button of the form.

When the proxy's `conf/cert` holds a certificate the console does not have yet, such as one
`bin/console.sh install-certificate` put there, the form has an **Installed** tab too, and opens on
it (*With an ML-DSA-87 certificate*, below).

### With an ML-DSA-87 certificate

An ML-DSA-87 certificate is issued from keys the console makes: an ML-DSA-87 key, the certificate's
own, and an ML-KEM-1024 key XQ seals the sign-in to. They stay on the proxy's host; the portal sees only
their public halves, in an enrolment request.

On the **Certificate** tab, choose the **Certificate type** **ML-DSA-87 (CNSA 2.0)**, and fill in the
XQ server and API key. Under **Create the certificate**, the form then shows three steps, in the order
you take them:

1. **Make the enrolment request**: enter the **Team ID** the portal is to create the certificate in,
   and choose **Create enrolment request**. The console makes the keys, keeps them in
   `conf/console/xq/enrolment`, and downloads `enrol.json`.
2. **Create the certificate in the portal**: in the management portal, on the **Trusted Certificates**
   page, create a certificate with the algorithm **ML-DSA-87 (CNSA 2.0)**, and choose that `enrol.json`
   as its enrolment request. The portal downloads a zip with `client.crt`, `transport.key` and `ca.crt`,
   and no private key.
3. **Choose the certificate zip** the portal downloads, then **Sign in with this certificate**. The
   console takes the keys it made, checks the certificate was issued on them and that `ca.crt` signed
   it, signs in for the team the request was made for, and forgets the request once it is signed in.

Steps 2 and 3 open once a request exists. While a request waits, the form starts on ML-DSA-87 and
offers **Download enrol.json again** and **Discard keys**. A certificate issued from keys you
discarded can no longer be used; make a new request. Where your XQ server issues ML-DSA-87
certificates, the **Email code** tab does all three steps at once.

The same can be done on the proxy's host from the command line, while the console has no
certificate yet:

1. `bin/console.sh enrol --team <team ID>` makes the keys in `conf/cert` and writes
   `conf/cert/enrol.json`.
2. In the portal, create the ML-DSA-87 certificate from that `enrol.json` (the **Database proxy**
   tab), and download its zip.
3. `bin/console.sh install-certificate <the zip>` checks it and puts the certificate beside the keys.
   For an RSA or ML-KEM-768 certificate's zip, `--algorithm RSA` or `--algorithm ML-KEM-768` says which
   it is; without it, a zip holding `kem.key` is set up as ML-KEM-768.
4. The console's certificate form opens on its **Installed** tab, which shows the certificate, with the
   team filled in from `enrol.json`. Give the XQ server and API key and choose **Sign in with
   certificate …**: it becomes the console's certificate.

A proxy run without the console signs in with the certificate in `conf/cert` at its next start, and
needs no step 4. Once the console has a certificate, both commands refuse `conf/cert`, which the
console keeps its own certificate in: replace it on **Settings → XQ connection** instead.

### With an email code

1. Choose **Email code**, give the XQ server, a General API key, and your email address, and choose
   **Email me a code**. An API key made for one team also needs that team's ID in **Team ID**, which
   the console sends with every call (`X-Team-ID`); leave it empty for a global API key.
2. Enter the code XQ emails you, and choose **Continue**.
3. Choose the **Certificate type**: **ML-DSA-87 (CNSA 2.0)**, unless you choose **ML-KEM-768** or
   **RSA**. Then pick the **Team**, and choose **Create certificate and sign in**. The console creates
   a certificate in it and signs in with that; for ML-DSA-87 it makes the keys and the enrolment
   request itself. This needs permission to create certificates in the team. Only an XQ server from
   December 2026 or later issues ML-DSA-87 certificates; an older one refuses it, and the console says
   to choose ML-KEM-768.

### If your XQ server uses a private certificate authority

When the XQ server's certificate was issued by an authority of your own, the sign-in fails with
"XQ's TLS certificate is not trusted here". Open **Advanced: private certificate authority
(self-hosted XQ only)** under the form, and give the authority's certificate (PEM) in its
**Certificate authority** field, with **Private certificate authority**. The console trusts it beside
the authorities Java trusts, for its own calls and for the proxy and the configuration check it
starts.

### Later

![The XQ connection page](images/console-05-xq-connection.jpg)

**Settings → XQ connection** shows the certificate in use, when it expires, and whether the console is
signed in.

- **Replace** signs in with another certificate; the console keeps the one it has until the new one
  works. Then, when the proxy serves applications, the console switches it to the new certificate:
  it writes the configuration again, keeps a copy of the one in use in the history, and restarts the
  proxy, putting the copy back if the proxy does not start. The page shows each step. A certificate
  is not taken while another change of the configuration is under way.
- When the proxy signs in with another certificate than the console's, because the switch failed or
  was refused, or the certificate was replaced before the console switched the proxy, the page says
  which, and **Switch proxy to certificate …** runs the switch again. The Applications page warns of
  it too, with the same button. Any change of an application also writes the console's certificate
  for the proxy.
- The kind of certificate it was set up as shows beside the certificate's number, such as
  *ML-DSA-87 (CNSA 2.0)*, and **Sign-in protected by** says how XQ sealed the last sign-in:
  ML-KEM-1024 or ML-KEM-768, marked *Post-quantum*, or RSA, marked *Not post-quantum*. A certificate
  set up before the console asked for the kind is held to what its keys say, which **Kind** explains
  for it: an RSA one to ML-KEM-768 when it has a `kem.key`, as XQ hands one out beside every
  certificate, and to RSA when it does not. If XQ then refuses it, because it was created as RSA,
  **Replace** it with its zip and choose RSA.
- **TLS to XQ** says whether the calls to XQ offer post-quantum TLS only (`xq-post-quantum-tls`,
  section 3). *Post-quantum not required* means Java's default: Java 25.0.5 and later offer
  X25519MLKEM768 first, and take a classical exchange without a word when the XQ server does not
  agree to it, as XQ's hosted server did not in December 2026.
- **Forget certificate…** removes the remembered certificate, once you confirm with **Forget
  certificate**. The certificate the proxy runs with, in `conf/cert`, stays.
- **Certificate authority**: replace or remove the private authority.

The console signs in again every 6 hours, so a certificate XQ stops accepting (disabled, deleted)
shows as an error. When XQ cannot be reached or answers with a server error, it tries again every 30
seconds until XQ answers.

---

## 6. Set up an application

![The Applications page](images/console-02-applications.jpg)

**Applications** lists what the console set up, each on a card: its health as the last health check
found it (section 7), where the application connects (**Connect to**), its MySQL server and account,
what it encrypts, and when it was added. **Open** opens the application's own page, with the tabs
**Overview** (its health, with **Check now**, its connection and what it encrypts),
**Titles and labels**, **User attribution** and, for a preset, **Setup instructions**. The card has
**Titles and labels** and **Setup instructions** buttons too, and its ••• menu holds
**User attribution** and **Take off the proxy…**.

**Add an application** sets up one of the applications the proxy is tested with on a new MySQL
database; the application's own installer then creates its tables through the proxy. Your own
application, on the database it uses, on a new database its installer fills, or on one loaded from a
dump, is set up as described further on.

A proxy can serve several applications, each with a database and a proxy user of its own. Once there
is more than one, each proxy user reaches only its own application's database (and MySQL's system
schemas): another application's database is unknown to it, in `SHOW DATABASES`, in
`information_schema` and when it connects.

The wizard has four steps.

**1. Application.** Under **Tested applications**, choose the preset: Gitea, Grafana, Keycloak,
Magento (Mage-OS), Matomo, Nextcloud, Apache OFBiz, or WordPress with WooCommerce. Each says which
version it was tested with. Then **Next**. (Above them, **Your own application** offers **Keep its
data**, **Start fresh** and **Load from a dump**, described further on.)

![Choosing the application](images/console-03-add-application.jpg)

**2. Database.** Where the proxy keeps the application's data, and the MySQL account it uses:

![The database step](images/console-04-add-application-database.jpg)

- **MySQL host** and **Port**, as the proxy's host reaches them.
- **Database**: it has to be new, missing or empty, and not one the proxy already serves.
- **MySQL user** and **Password**: the account the proxy uses.

**Check the database** connects as that account and checks that MySQL is version 8, the database is
missing or empty, and the account holds every privilege on it and, on MySQL 8.0.20 or later,
`SHOW_ROUTINE`. For an application
that creates triggers, as Magento does, MySQL also has to allow that with binary logging on.
Anything missing comes with the statements a MySQL administrator can run; copy them, have them run,
and check again. Checking changes nothing. When the database is missing, the check offers to create
it with the character set and collation the application needs (ticked by default).

**3. Proxy user.** The user the application signs in to the proxy as. By default it is the MySQL user
and password, so only the host and port change in the application's settings. It has to be a user no
other application of the proxy signs in as; the page says so when it is. For the proxy's first
application, also choose how it encrypts:

| Encryption | |
|---|---|
| In the proxy, one key per row | Tested with every preset; the default. |
| In the proxy, one key per value | |
| In the proxy, one key per column | |
| In MySQL, one key per table | |

The first application's choice holds for every application the proxy serves.

**4. Review.** What the application needs to connect, what gets encrypted, and what happens next.
**Set up** and the preset's name, such as **Set up Gitea**, starts the change, which the page follows
step by step:

1. Check the database again, and create it if you asked.
2. Write the whole configuration to `conf/console/staging`, and run every check the proxy runs when
   it starts against it. **Nothing in `conf` changes until that passes.**
3. Copy the configuration in use to the history (section 8), put the new one in place, and
   restart the proxy. The proxy signs in to XQ with the console's certificate, which replaces any
   other in `conf/cert`.
4. Wait for the proxy to accept connections. If it does not within three minutes, the copy is put
   back and the proxy restarted with it.

The configuration registers each XQ key for a hundred years. XQ requires every key to expire, has no
way to extend one, and deletes a key once it has expired, which makes every value encrypted with it
unreadable.

### Point the application at the proxy

When the change is done, **View setup instructions** opens the application's setup page; later,
**Setup instructions** on its card on the Applications page, or the **Setup instructions** tab of its
page, opens it. The page offers two ways to set the application up, and asks where it runs, which
decides the proxy's address it is given: from a container on the proxy's computer,
`host.docker.internal`; from the proxy's computer outside Docker, `127.0.0.1`; from another computer,
the proxy's address as that computer reaches it.

**Install it for me.** A script installs the application in Docker, already connected to the proxy.

1. Download it: **For macOS or Linux** gives `install-<database>.sh`, **For Windows**
   `install-<database>.ps1`. Neither holds a password.
2. Run it on the computer the application is to run on, which needs Docker Desktop (Docker Engine on
   Linux) running: on macOS or Linux, `bash ~/Downloads/install-<database>.sh` in Terminal; on
   Windows, right-click the file and choose **Run with PowerShell**.
3. It asks for the proxy user's password, and for Nextcloud, Grafana, Keycloak and OFBiz, which create
   their administrator `admin` as they start, a password for that administrator, twice.
4. It gets the image the proxy was tested with, unless Docker has it already, and starts it as the
   container `xq-<database>`, keeping its files in the volume `xq-<database>-data`. The container
   answers on port 8080 of that computer, or the next one free, and on that computer only
   (`127.0.0.1`). The script waits until the application answers, runs any step the application
   needs once it is up, and opens it in the browser.
5. WordPress, Matomo and Gitea then finish their setup in the browser, with the database settings
   filled in; Nextcloud, Grafana, Keycloak and OFBiz have set themselves up, and you sign in as
   `admin`. OFBiz opens at its party manager (`/partymgr`), with OFBiz's seed data and no demo data.

OFBiz takes longest: before it answers, it creates its 852 tables through the proxy and loads its seed
data, a few minutes on a fast machine. Apache publishes its image for `linux/amd64` only, so on a Mac
with Apple silicon Docker Desktop runs it under emulation, which is slower; the script asks Docker for
that platform. Its container gets MySQL Connector/J from Maven Central the first time it starts, as
OFBiz ships no MySQL driver, so that computer needs to reach `repo1.maven.org`.

The script stops before it changes anything when Docker is missing or not running, or a container
`xq-<database>` exists already, and says how to remove it to start over. `XQ_PORT` and `XQ_IMAGE`
choose another port or image. On Linux, the container reaches the proxy's computer through
`--add-host=host.docker.internal:host-gateway`, which the script adds. Under **Or run the Docker
commands yourself** the page shows the commands it runs, with `<password>` where a password goes.

Magento is not offered this way: it runs with OpenSearch, a web server and PHP, and needs the
proxy's module `Xq_EncryptedGrids` in place before it is installed.

**I have it installed.** For an installation not set up yet, or one set up anew: the host, port,
database and user to give it, the steps of its own setup, and the lines to put in its settings where
it takes the database from a file: Grafana's `grafana.ini`, Gitea's `app.ini`, Keycloak's
`keycloak.conf`, Matomo's `config.ini.php`, OFBiz's `entityengine.xml`, WordPress's `wp-config.php`,
and the options of Magento's `setup:install`. The database is new, so nothing an earlier setup kept is in it; to bring
an application's data along, load a dump of it instead (*Load a mysqldump into a new database*).

Both ways include what each application needs beyond the connection: `interpolateParams=true` for
Gitea and Grafana, whose MySQL drivers otherwise prepare statements on the server, which the proxy
refuses; the collation `utf8mb4_bin` for Gitea; `archiving_ranking_query_row_limit = 0` for
Matomo, which the script writes into Matomo's `config/common.config.ini.php`; and for OFBiz, MySQL
Connector/J and a datasource in `utf8mb4` with the collation `utf8mb4_general_ci`, where OFBiz's own
MySQL settings use `utf8`, which MySQL takes as its three-byte `utf8mb3`.

**When it is installed**, restart the proxy, with **Restart the proxy** at the bottom of the page or
**Restart** on the Overview page, so it checks the tables the installer created.

### Your own application, on its existing database

**Add an application → Keep its data** sets the proxy up for an application of your own, on the
MySQL 8 database it already uses, and encrypts the rows already there. It takes five steps.

**1. Database.** The host, port, database, MySQL user and password, as for a preset. **Read the
database** checks the account (it needs every privilege on the database, and `SHOW_ROUTINE` on MySQL
8.0.20 or later) and
reads every table, its keys and the objects that read each column. Nothing changes.

**2. Columns.** Choose how the proxy encrypts (for its first application), then, in each table, the
columns to encrypt and the key the proxy finds each row by (its primary key, or a unique key of one
column).

![Choosing the columns](images/console-11-custom-columns.jpg)

A column that cannot be encrypted says why: it is not `CHAR`, `VARCHAR` or `TEXT`; it is in a
primary, unique, full-text or prefix key, or a foreign key; it is generated, `INVISIBLE`, or has a
default; or, when the proxy encrypts, its collation is not one the proxy compares as MySQL does. A
table that is not InnoDB, or has no key of one column, cannot be encrypted at all. A column that a
view, trigger, routine, event, check constraint, functional index or generated column reads inside
MySQL is marked with a warning that names them: they will get cipher text once it is encrypted, so
check each before you tick the column. A view that only shows the column unchanged, perhaps under
another name, gets no warning. The proxy decrypts the column there too when the application reads
the view through it, and the line beneath the column names the view. The application cannot write
through such a view, only through its table.

**3. Proxy user.** As for a preset.

**4. Existing data.** Under **Before you start**, beside the steps the console will take: a
**Recovery passphrase** of at least 12 characters, again in **Confirm passphrase**, and a tick that
the application is stopped: nothing may write to the database until the console is done.

![The existing data step](images/console-12-custom-existing-data.jpg)

**5. Review.** The page checks the chosen tables first. Their triggers are dropped and created
again, so it checks that MySQL lets the account create them: with binary logging on, only once
`log_bin_trust_function_creators` is set (or with `SUPER`). A trigger that runs as another account
also takes `SET_ANY_DEFINER` (below). Anything missing is shown with the statements a MySQL
administrator can run, and **Encrypt and set it up** stays greyed out until **Check again** passes.
A run that fails keeps the recovery passphrase, so **Back to the review** can start it again.
**Encrypt and set it up** runs these steps, which the page follows:

1. Check the database, and read each table: its `SHOW CREATE TABLE`, its triggers, its next
   auto-increment value and its rows.
2. **Back the values to encrypt up** to `conf/console/backups/<database>-<time>.xqbackup`, with the
   key of each row, encrypted with your passphrase (Argon2id and AES-256-GCM). The console does not
   keep the passphrase; without it the backup cannot be opened. `bin/console.sh read-backup` reads it
   (section 13).
3. Copy each table, as it is, to a table beside it named `xqplain_` and its name.
4. Write the configuration, drop the tables (their copies stay), and run every check the proxy runs
   when it starts. If one fails, the tables are put back from their copies and the proxy is not
   changed.
5. Keep a copy of the configuration in use, put the new one in place, and restart the proxy.
6. Create each table again through the proxy, from its own `SHOW CREATE TABLE`, which makes each
   encrypted column a cipher column; insert every row again through the proxy, from its copy, which
   encrypts it; then put back each table's next auto-increment value and its triggers (after the
   rows, so the triggers do not fire on them).
7. **Compare every row**, read through the proxy, with its copy, and the columns not encrypted
   directly in MySQL; check that MySQL holds cipher text.
8. If the database has views, restart the proxy once more. The proxy learns the database's tables and
   views when it starts, and it started while the tables were dropped, when MySQL could not give it
   the columns of a view that reads them. Only then drop the copies.

If any step after the restart fails, the previous configuration is put back, the proxy restarted
with it, and each table put back from its copy, as it was. The backup is kept either way.

![Encrypting in place](images/console-13-custom-progress.jpg)

Then point the application at the proxy, as the last screen shows, and start it again. Each trigger
is created again as the account it ran as (its `DEFINER`). For a trigger that runs as another account
than the console's, that takes `SET_ANY_DEFINER` (`SET_USER_ID` before MySQL 8.2); without it the review
refuses, with the statement that grants it, rather than make the trigger run as the console's account.
The same holds when decrypting. Before each table is dropped, its rows are counted again: if anything
wrote to it since it was copied, the change stops there and puts everything back.

On the proxy's computer, give the application `127.0.0.1` as the proxy's host, not `localhost`.
MySQL's client, and the drivers built on its library, take `localhost` to mean MySQL's own socket and
ignore the port, so they reach MySQL itself, which stores what they write unencrypted. Nothing says so
when the proxy user has its default name and password, which are MySQL's: `mysql -h localhost -P 3307`
signs in to MySQL. In the `mysql` client, `status` names the connection: *127.0.0.1 via TCP/IP* is the
proxy, *Localhost via UNIX socket* is MySQL.

### Your own application, on a new database

**Add an application → Start fresh** sets the proxy up for an application of your own as a preset is
set up: on a new MySQL database, which the application's installer (or its migrations) then fills
through the proxy. The console has no preset for it, so you describe its tables. It takes five
steps.

**1. Database.** The host, port, database, MySQL user and password, and **Check the database**, as
for a preset. MySQL's `sql_mode` also has to be strict (`STRICT_TRANS_TABLES`), as for your own
application on its database.

**2. Tables.** Where the tables the installer creates are described, one of three ways:

- **Read from an existing copy**: a database the application runs on, such as a staging or
  development copy, by its name (**Database to read**), on the same MySQL server as the same user, or
  on another server as another user. The console only reads it, as the schema tool does (the account
  needs to read its tables, views, triggers, routines and events), and changes nothing there. It has
  to be a database the proxy does not encrypt: read straight from MySQL, an encrypted one shows its
  cipher columns, not the types the installer declares.
- **Use an xq-dbschema file**: the schema file that `xq-dbschema` writes with `GetDatabaseObjects` or
  `ConvertDatabaseObjects`, the one the dashboard takes. The page reads it in the browser and sends
  the console its tables and columns, without the text of its views, triggers and routines, which
  keeps it within the console's 1 MB request limit; a file still larger is refused, and the tables are
  then read from the database instead.
- **Enter them manually**: each table with columns to encrypt, the key it finds a row by
  (**Row key**: its primary key, or a unique key of one column), and each column to encrypt, with the
  type and length the installer declares it with (`VARCHAR`, `CHAR` or a `TEXT` type). Columns not
  typed in stay plain.

Then the **Character set** and **Collation** the console creates the database with, which typed-in
columns get too: `utf8mb4` and `utf8mb4_0900_ai_ci` unless reading the tables suggests others (a
database's own, or those most of a file's columns have). For a database that exists already, empty,
they are its own. **Read the tables** checks the database again (with triggers, routines or events
among the tables, MySQL has to allow the installer to create them with binary logging on) and lists
the tables.

**3. Columns**, **4. Proxy user** and **5. Review**: as for your own application on its database.
Typed-in columns are chosen already. **Set it up** runs the steps a preset's setup runs: check the
database and create it, write the configuration and check it, keep a copy of the configuration in
use, put the new one in place, and restart the proxy.

Then point the installer at the proxy, as the last screen shows: at `127.0.0.1`, not `localhost`, as
[above](#your-own-application-on-its-existing-database). It has to declare each encrypted
column with the type the tables were described with: the proxy works out each cipher column from that
type, and refuses a `CREATE TABLE` that declares the column otherwise, naming it (*Encrypted column …
would be created as …*). Take the application off and set it up again with the right type, or change
the installer. A view, trigger or routine that reads an encrypted column reads cipher text, as on
the application's own database: the page marks each column such an object reads. A view that only
shows the column unchanged is decrypted by the proxy instead, and the page names it beside the
column.

### Take over a configuration the management portal generated

A proxy set up from the management portal's download has a `conf` the console did not write:
`database-<name>.yaml`, `server.yaml`, `cert/`, `.env` with the users and passwords, and the portal's
`configuration.json`. The console leaves such a configuration alone until it is taken over: the
Applications page says so, and **Add an application** stays greyed out. On a console not yet connected
to XQ, the Connect page offers **Take over configuration** too.

![Reviewing a take-over](images/console-15-take-over.jpg)

Choose **Review** on the banner. The console reads the configuration and shows what taking it over
would do, changing nothing yet. **Current configuration** shows what it found, and **Needed from you**
what you have to give and what changes:

- **XQ**: the server, team, certificate and device the configuration signs in with. The console keeps
  them all. The keys the proxy has made belong to that device (XQ names it after the device name and
  the certificate), so rows encrypted before stay readable only with both unchanged.
- **Each database**: the MySQL server and user, the proxy user, where each password comes from
  (`conf/.env`, the console's environment, or the file), and the tables and columns encrypted, rebuilt
  from `configuration.json`. A user or password the configuration does not give gets a field to fill
  in.
- **What changes**: what the console writes differently, none of which changes a row already stored.
  New keys live 100 years; each column's plain type is declared; the proxy stops logging statements
  (`sql-show`) and stops serving the portal's REST API, since the console now changes the
  configuration; the users and passwords are written into the configuration, readable by its owner
  only, in place of the `.env` placeholders.
- **Problems**, if any: what stops it. The console takes over only what the portal generated, with the
  `configuration.json` saved beside it, and only when it would write every encryption rule the same,
  encryptor by encryptor and column by column. The key labels the portal gave a table (with a key per
  row) or each column (with a key per value) are taken over, and the **Titles and labels** tab shows
  them. Templates, a row key of several columns, rules other than single-table and encrypt, a proxy
  user shared by several databases, and another certificate than the one the console already serves
  applications with are refused, naming why.

Choose **Take over** and the database's name, such as **Take over petclinic**. **Check again**
reads the configuration again. The page follows the steps:

1. Sign in to XQ with the configuration's certificate.
2. Read the encrypted rows through the proxy as it is (the first 1,000 of each table, in row key order),
   if the proxy is running.
3. Write the console's configuration, and check it with every check the proxy runs when it starts.
4. Keep a copy of the configuration in use, put the console's in place, sign the console in with the
   certificate, and restart the proxy.
5. Read the same rows again, and compare them with the first read, value for value.

If the check fails, nothing changes. If the proxy does not start, or reads any value differently, the
portal's configuration is put back. A proxy that was not running before, such as one whose portal
configuration does not declare the plain types the proxy now requires, is read only after the change,
which then fails if XQ refuses the device any key (`(forbidden)`).

The application keeps its connection settings: the proxy listens on the same port with the same proxy
user and password. From then on the database is one of the console's applications, set up as your own
(the page says *Taken over from the management portal's configuration*), and is changed and taken off
like one. The portal's files are in the history (section 8).

### Load a mysqldump into a new database

**Add an application → Load from a dump** sets the proxy up for a database made from a dump, which
the console loads through the proxy, so that no value it encrypts reaches MySQL plain. Use it to move
an application's data behind the proxy from another server, or to start from a copy.

Make the dump of one database with `mysqldump`, with whatever it holds besides the tables (a dump
made with `--databases` of that one database loads too, under the new name):

```bash
mysqldump --single-transaction --routines --triggers --events -h <host> -u <user> -p shop > shop.sql
```

Copy it, as it is or gzipped (`.sql.gz`), into `conf/console/dumps/`, which the console makes the first
time the page opens. The page takes four steps.

**1. Database and dump.** The MySQL host, port and account, the name of the new database, and the
dump. **Read the dump** reads it through and checks MySQL: the database must not exist yet, and the
account must be able to create it and hold every privilege on it, and `SHOW_ROUTINE` on MySQL 8.0.20
or later; with triggers,
routines or events in the dump, it must be able to create them too. A missing privilege comes with
the statement that grants it. Then it creates the database, runs the dump's definitions (no rows) in
it, with its events turned off so that none runs, reads its tables back as for your own application,
and drops it again. The page shows what the dump holds, and anything that stops it from being loaded
(see *Limits*). A dump that names another database with a table or object (`other.t`), or whose views
read another database's tables, is refused: everything it creates has to stay in the new database,
which is dropped again if the load fails.

**2. Columns**, **3. Proxy user** and **4. Review**: as for your own application. No passphrase or
backup is needed: the dump is the copy, and nothing is left in MySQL until you choose **Load it**.

![Loading a dump](images/console-16-dump-load.jpg)

**Load it** runs these steps, which the page follows:

1. Read the dump and check MySQL again, and read the tables as in step 1.
2. Create the database.
3. Write the configuration, and run every check the proxy runs when it starts.
4. Keep a copy of the configuration in use, put the new one in place, and restart the proxy.
5. Create each table through the proxy (without its foreign keys), which gives each encrypted column
   the type its cipher text needs.
6. Insert the dump's rows through the proxy, statement by statement, in the time zone the dump was
   written in, and keeping a 0 in an auto-increment column when the dump does.
7. Add the foreign keys in MySQL, which checks every row against them; create the views through the
   proxy; and create the triggers, routines and events in MySQL, as the console's account (each
   `DEFINER` is dropped, since the dump's accounts are another server's). They run with that
   account's privileges, so give the console an account limited to the new database, as the
   statements step 1 gives do, rather than an administrator's. A view the proxy refuses is created in
   MySQL, and the proxy restarted once more, for it to see it.
8. **Check the rows**: each table holds as many rows as the dump inserts, and the first 1,000 rows
   of each encrypted table, read through the proxy, are not stored in MySQL as they read.

If any step fails, the previous configuration is put back, the proxy restarted with it, and the new
database dropped. The dump stays in `conf/console/dumps/`, with every value in it plain: remove it once
the application runs on the new database. Point the application at `127.0.0.1`, not `localhost`, as
[above](#your-own-application-on-its-existing-database).

### Title and label the keys

Each value the proxy encrypts is encrypted with an XQ key, and the key's title is what XQ shows for it:
in its dashboard, and in the events of the key's use (`store_key` when it is registered,
`update_communication` when it is retitled). The console titles a table's keys `<table> - {row}`, such
as `customer - id=2`, unless you write another title. With a key per value, the console's title also
names the column, `customer - {column} - {row}`, as the proxy requires there.

**Titles and labels**, a tab of an application's page (and a button on its card on the Applications
page), shows each of its encrypted tables with its title and labels, which you can change:

- **Resource title**: the text, with any of these in it. The buttons under it insert them where the
  cursor is.

  | Write | For |
  | --- | --- |
  | `{table}` | The table's name. |
  | `{column}` | The encrypted column's name. With a key per value, each encrypted value of a row has its own key; with a key per row, the row's values share one, which names the column it was made for. |
  | `{database}` | The application's database name. |
  | `{row}` | The row: the value of the column chosen below. Once, and in every title. |

- **{row} uses**: the table's primary key, or a unique key of one column, that is not
  encrypted. The proxy refuses a title that names any other column.
- **Column and value** (`id=2`) or **Value alone** (`2`): how `{row}` reads.

Under each table, the page shows the titles that come of it: for a row, for a row whose statement
does not give the column `{row}` names (`new row`), and for a key registered ahead of its row
(`not used yet`, limitations §4), which the XQ dashboard does not list until a row takes it. A row whose id MySQL generates gets `new row` first and is retitled
with its id once the `INSERT` has run.

A title is at most 150 characters, on one line, without `%`, double quotes or `$${`, which the proxy
would read otherwise; the page says what keeps a title from being used as you write it. **Reset to
default** puts a table's title back.

**Labels** classify a key in XQ: the dashboard shows them on the key's communication and filters its
list by them, and XQ's policies can act on them, such as an access policy with a condition on a label.
With a key per row, a table's labels go on each row's key (**Labels of each row's key**); with a key
per value, each encrypted column has labels of its own (**Labels of the keys of `<column>`'s values**),
so that `email` can be labelled `pii` and `notes` left without. Type a label and press Enter, a space
or a comma: a label is one word, since the proxy writes a key's labels separated by commas, and a
key's labels come to at most 512 characters, joined by commas. Where the proxy also tags each row's
key with who its statement acts for ([Record who acted](#record-who-acted)), the labels and the tags
share those 512 characters: a key whose tags would take it past them keeps its labels and is made
without the tags.

**Save and restart the proxy** checks the configuration with the new titles and labels as the proxy
does when it starts, keeps a copy of the one in use in the history, puts it in place and restarts the
proxy, so applications connected through it lose their connections for a few seconds. Keys made from
then on get the new titles and labels; keys made before keep theirs, since XQ takes a key's labels only
as it makes the key.

The value `{row}` names is sent to XQ in plain text, in the title. Name rows by a column that does not
hold what the table encrypts, such as a numeric id, rather than a user's login or email address.

Titles and labels apply where each row or value has a key of its own. With a key per column, or with
encryption in the database, the proxy encrypts each table with one key, made when it first starts and
titled with its name, `<database>-<table>`: **Titles and labels** shows those names, and has nothing
to change, since XQ takes a key's title and labels as it makes the key.

### Record who acted

The proxy reaches XQ as its own device, so XQ shows the proxy behind every key and every read. Where
the application names the person it acts for, in a comment on each statement such as
`/*xq_user='alice%40example.com',xq_client_ip='203.0.113.5'*/`, the proxy can record them in XQ.
**User attribution**, a tab of an application's page (and in the ••• menu on its card on the
Applications page), chooses:

- **The user (xq_user)**, **The user's IP address (xq_client_ip)**, or both. Each key the proxy makes
  for a new row is tagged with them, such as `user:alice@example.com`, which the XQ dashboard shows on
  the key's communication.
- **Store them as keyed hashes**: XQ holds a pseudonym that it cannot turn back into the user, and the
  same user always gets the same one.
- **Send a summary to XQ's event log every minute**: a summary of the values read and written for each
  person, as event `user_database_access`.

**Save and restart the proxy** works as it does for key titles and labels. A statement without the comment
records no one, and the proxy never reads the person from a session variable or carries them over from
one statement to the next. [Recording who acted](user-attribution.md) explains the comment, how
WordPress (with the plugin in the release's `attribution/wordpress`), Rails, Django, Spring, Node.js
and Go applications add it, and what XQ then shows.

### Take an application off

**Take off the proxy…**, in the ••• menu on the application's card on the Applications page, removes
the application from the proxy's configuration, a preset or your own, in one of two ways, which the
dialog **Take `<name>` off the proxy?** offers; **Take `<name>` off** starts it:

![Taking an application off](images/console-14-take-off.jpg)

- **Decrypt its rows first** (the default) makes its tables plain again in MySQL, as they would be had
  they never been encrypted, so the application can go back to reading MySQL directly. It needs the
  application stopped: tick that it is. The page follows the steps:
  1. Check the database, and read each encrypted table.
  2. Copy each table as it is, still encrypted, to `xqcipher_<table>`: the copy it can be put back
     from.
  3. Read every row through the proxy, which decrypts it, into a plain copy, `xqplain_<table>`, made
     from the table's own definition with each column's plain type, character set and collation;
     and compare every row with what the proxy reads.
  4. Keep a copy of the configuration in use, put the configuration without the application in place,
     and restart the proxy.
  5. Make each table plain again from the plain copy, with its keys, foreign keys, triggers and next
     auto-increment value, and compare it with the copy; then drop the copies.

  A failure before the restart changes nothing. A failure after it puts the previous configuration
  back and each table back from its encrypted copy, as it was. Point the application at MySQL
  directly once it is done.
- **Leave its rows encrypted** only takes the application out of the configuration, checked first, the
  configuration in use copied to the history, the proxy restarted. Its MySQL database stays as it is,
  encrypted, and can only be read through a proxy configured for it.

The XQ keys its rows were encrypted with stay registered in XQ either way.

When the last application is taken off, the application's proxy user goes with it: `server.yaml` is
left with one user, `xq-console-locked`, whose password is random and kept nowhere, so nobody signs
in to the proxy until an application is set up again, as on the console's first start (section 3). (A `server.yaml` without an `authority`
section would let `root` in with the password `root`.)

---

## 7. The Overview page

![The Overview page](images/console-01-overview.jpg)

Four tiles at the top sum up the console's health: **Proxy** (its state, how long it has been up and
how often it was restarted), **XQ sign-in** (the certificate, and when it last signed in),
**Post-quantum** (how XQ sealed the last sign-in), and **Configuration check** (whether the last health
check passed, when it ran and when the next is due). Above them, a banner says what is wrong and
offers what to do about it: a proxy that failed or is stopped, a sign-in XQ refused or does not
answer, an application or a configuration the health check found a problem with.

**Proxy** shows the proxy's state, its process, when it started, how often the console has restarted
it, and how the proxy encrypts, which holds for every application.

| State | Means |
|---|---|
| Running | The proxy accepts connections. |
| Starting | The proxy is checking its configuration and connecting to its databases. |
| Restarting | The proxy exited on its own, and the console is about to start it again. |
| Stopping | The proxy is finishing its work and closing its connections. |
| Stopped | The proxy is not running, and will not start until it is started here. |
| Failed | The proxy exited soon after starting five times in a row, so the console stopped restarting it. |

**Restart** and **Stop…** ask first: applications connected through the proxy lose their connections.
**Start the proxy** appears when the proxy is stopped or failed. After the proxy exits, **Last exit**
gives its exit code and when; once it has failed, **View logs** on the banner opens the warnings and
errors on the Logs page, which say why.

**XQ** shows whether the console is signed in to XQ, its server, team and certificate, when the
certificate expires, what protected the last sign-in, and whether the calls to XQ require post-quantum
TLS (section 5, *Later*). **Manage** opens the XQ connection page.

**Configuration check** is the console's health check. It runs every 30 minutes once there is an
application, after each change of the configuration, and when you choose **Check now**; it waits while
a change is under way or the proxy is starting. It runs every check the proxy runs when it starts,
against the configuration in `conf`, without stopping the proxy: reading the configuration, the
encrypt policy, the XQ keys a start would create (not created), every database and its tables, and the
REST server's and TLS settings. Then it signs in to each application's database as the application's
MySQL account and, while the proxy runs, to the proxy as the application's proxy user. It lists each
application as passed or failed, with why; each application's card on the Applications page shows
the same, with **Check again** under a failure. It connects to each database, so it takes a few
seconds. The log notes when a check finds problems, and when it passes again.

The pill in the top bar sums it up on every page, beside the team the console signs in to: *Healthy*,
the number of problems (those the last check found, a proxy stopped or failed, a sign-in XQ refused),
or *Sign-in retrying*, such as *Healthy · Team 1042*. It opens the Overview.

---

## 8. The History page

![The History page](images/console-09-history.jpg)

Before every change to the proxy's configuration (setting an application up, taking one off, putting
a copy back), the console keeps a copy of the configuration in use. **History** lists them, newest
first, under the **Current configuration** (*In use*): when each was made, the change it was made
before, and the applications it held.

- **Compare** shows what putting the copy back would change in the configuration in use, file by
  file: what comes back, what goes, and each changed line. Passwords and keys are hidden, and long
  unchanged stretches are folded.

  ![Comparing a copy](images/console-10-history-compare.jpg)

- **Put back…** (or **Put this copy back…** in the comparison) undoes the changes made since the copy,
  once you confirm with **Restore configuration**, the same way any change runs: the copy is
  checked first with every check the proxy runs when it starts, and the proxy is left alone if it
  fails one (a database it names may be gone, for example). Otherwise the configuration in use is kept
  as a copy of its own, the copy is put in place, and the proxy restarts. If the proxy does not accept
  connections within three minutes, the configuration in use is put back.

Putting a copy back changes the proxy's configuration only. The MySQL databases, and the data in them,
are as they were: an application taken off and put back finds its data as it left it, encrypted.

---

## 9. The Logs page

![The Logs page](images/console-08-logs.jpg)

**Logs** shows what the proxy, the configuration checks and the console itself write, newest at the
bottom, as it is written.

- **One entry per message.** Each shows its time, its level, where it came from (**Proxy**, **Check**
  or **Console**) and the logger that wrote it. A stack trace is folded under its message: the
  exception and the cause it ends with stay visible, and **Show stack trace** opens the rest, with
  **Copy entry** to copy the whole entry.
- **Filters.** Search matches the messages and their stack traces. The level buttons show **All
  levels** or **Warnings and errors**; the source filter shows one source. The counts of errors and
  warnings above the list switch the level filter too, the count of errors to errors only. The level
  and source are kept in the page's address, so a link such as `/logs?level=error` opens on errors.
- **Follow** keeps the newest entry in view, and reads **Following** while it does. Scrolling up
  stops following; a button then counts the entries written since and jumps back to the newest.
- **Clear** hides what was written so far, to watch what happens next. It changes only this view:
  the console keeps the lines, and **Show them again** brings them back.
- **Download** saves the entries that match the filters, stack traces included, as a text file.

The console keeps the latest 10,000 lines. On the proxy's host, `logs/stdout.log` keeps everything,
and `logs/proxyError.log` keeps the statements the proxy logs as failures. The console's own entries
include the proxy starting, exiting and being restarted, and the console's sign-ins to XQ.

---

## 10. Browser access

![The Browser access page](images/console-07-browser-access.jpg)

**Settings → Browser access** lists the browsers let in, under **Browsers with access**: what they
are, how they were let in, when they were last used, and until when they are remembered. The one you
are using is marked *This browser*.

- **Create access code** lets one more browser in, once, within 15 minutes. Give it to the person
  who needs in.
- **Revoke…** forgets a browser at once, once you confirm with **Revoke access**.
- **Sign out this browser** forgets this one.

The console's sign-in to XQ is separate, and does not change when browsers come and go. When the last
browser is revoked, or its 30 days run out, the console prints a new claim code in its log.

---

## 11. Stop the console

```bash
bin/stop.sh
```

stops the console, which stops the proxy and waits up to 30 seconds for it. Starting it again
(`PROXY_CONSOLE=true bin/start.sh`) needs nothing else: the console signs in to XQ again with its
remembered certificate, browsers stay let in, and the proxy starts with the configuration in `conf`.

A proxy stopped from outside the console (`kill`, exit code 143) is left stopped; start it from the
Overview page.

The proxy stops by itself when the console that started it is gone, even if the console could not
stop it (killed, crashed, or its release directory moved away while it ran). And before the console
starts its proxy, it stops any proxy left running from this same directory that no console runs, such
as one an older release left behind when it was replaced in place, and says so in the log. A proxy of
another directory is never touched. `bin/stop.sh` stops such a proxy too, after the console. The
console reads other processes' command lines from the system (with `ps` on macOS); on Windows it
finds none, so stop a leftover proxy there with `bin\stop.bat` or the Task Manager.

On Windows, `bin\stop.bat` asks the console to stop by writing `logs\console.stop`, which it looks for
every second; it then stops the proxy and exits, as on Linux. If it has not exited within 60 seconds,
`stop.bat` stops it and the proxy by force. Without a console running, `stop.bat` stops a proxy
started from this release directory.

---

## 12. Run it in a container

The proxy's image runs `bin/start.sh`; with `PROXY_CONSOLE=true` the console runs as the container's
process 1 and forwards the container's stop to the proxy. Name an address so the published port
reaches it, and publish it on the host's loopback address unless the console should be on the network:

```bash
docker run -e PROXY_CONSOLE=true -e PROXY_CONSOLE_ADDRESS=0.0.0.0 \
    -p 127.0.0.1:33080:33080 -p 3307:3307 \
    -v <host-conf-directory>:/opt/shardingsphere-proxy/conf \
    <proxy-image>
```

Keep `conf` on a volume: the console's certificate, its browsers and its configuration history live
there. The claim code is in `docker logs <container>`, and an access code comes from
`docker exec <container> bin/console.sh access-code`.

In a container the proxy takes 70% of the container's memory instead of 80%, leaving room for the
console, unless `CGROUP_MEM_OPTS` is set.

The image's Java (25.0.5 or later) has the post-quantum key exchange, so `-e PROXY_XQ_POST_QUANTUM_TLS=true`
holds the calls to XQ to it (section 3). The console passes the setting to the proxy it starts, and
writes it into `server.yaml` with the next change of the configuration.

---

## 13. Commands on the host

Run these from the release directory, as the user the console runs as.

| Command | Does |
|---|---|
| `runconsole.command`, `runconsole.sh`, `runconsole.bat` | Double-click to run `PROXY_CONSOLE=true bin/start.sh --with-claim-code` (or `start.bat`) in a terminal window (section 3). |
| `PROXY_CONSOLE=true bin/start.sh [--with-claim-code]` | Starts the console, which starts the proxy. With `--with-claim-code`, waits until the console listens and prints its address, its certificate's fingerprint when it serves HTTPS, and the claim code. |
| `bin/stop.sh` | Stops the console and the proxy, and a proxy left running from this release directory that no console runs. |
| `bin/console.sh access-code` | Prints a code that lets one more browser in, within 15 minutes. |
| `bin/check-configuration.sh [conf directory]` | Runs the proxy's startup checks against a configuration, without starting it, and prints a JSON report. Exits 0 when it passed, 1 when a check failed, 2 when it could not check. |
| `bin\start.bat`, `bin\stop.bat`, `bin\console.bat …` | The same on Windows (section 3, *On Windows*). |
| `bin/console.sh read-backup FILE` | Writes a backup the console made before encrypting a database's rows out as JSON lines: what it holds, then one line a row. It asks for the recovery passphrase, or reads it from `CONSOLE_BACKUP_PASSPHRASE`. |
| `bin/console.sh enrol --team ID [--dir FOLDER]` | Makes the keys of an ML-DSA-87 certificate, `client.key` and `kem.key` (readable by their owner only), and its enrolment request, `enrol.json`, in `conf/cert` or the folder named, as `xq-gateway enrol` does. Refuses a folder that holds either key, and `conf/cert` once the console has a certificate. Create the certificate from `enrol.json` on the portal's Trusted Certificates page (section 5, *With an ML-DSA-87 certificate*). |
| `bin/console.sh install-certificate ZIP [--id ID] [--algorithm ML-KEM-768\|RSA] [--dir FOLDER]` | Checks the zip the portal downloaded, as the console does, and writes `client.crt`, `transport.key`, `cert.id` and `cert.algorithm` into `conf/cert` or the folder named, beside the keys `enrol` made, or with the zip's own keys for RSA and ML-KEM-768. The console offers it on its certificate form's **Installed** tab while it has no certificate of its own; a proxy run without the console signs in with it at its next start. Refuses a folder that holds a certificate, and `conf/cert` once the console has one. |

---

## 14. Where the console keeps things

Everything is under `conf/console/`. Files that hold passwords or keys are readable by their owner
only.

| Path | Holds |
|---|---|
| `conf/console.yaml` | The console's settings, if you made one (section 3). |
| `conf/console/tls/` | The page's TLS certificate and key, where the console serves HTTPS. |
| `conf/console/access/` | Hashes of the browsers' cookies and of unused codes. |
| `conf/console/xq/` | The remembered XQ certificate (with `kem.key`, the ML-KEM key it signs in with, when it has one), the keys and `enrol.json` of an ML-DSA-87 enrolment request waiting for its certificate (`enrolment/`), the API key and team, the device name of a configuration taken over, and a private certificate authority with the trust store made from it. |
| `conf/console/applications.json` | What the console set up, with the key each application's choices of who acted are hashed under (section 6, *Record who acted*). |
| `conf/console/staging/` | A configuration being checked before it is put in place. |
| `conf/console/backups/` | The backups made before a database's rows were encrypted in place, each readable only with its recovery passphrase. |
| `conf/console/dumps/` | The dumps to load into a new database (section 6), which you copy there. They hold their rows plain. |
| `conf/console/history/<time>/` | The configuration that was in use before each change, and which change it was (`change.json`). The History page lists them. They keep every password and certificate the configuration held, readable by their owner only, until you delete them. |
| `conf/console/run/` | The file the proxy writes once it has bound its port, which the console waits for before it counts the proxy as running. |
| `logs/stdout.log` | Everything the console and the proxy write, readable by its owner only: it holds the claim code and, with `sql-show`, the statements the proxy runs. |
| `logs/console.pid` | The console's process, for `stop.sh`. |

To go back to an earlier configuration, use the History page (section 8). By hand: stop the console,
copy the files from a `conf/console/history/<time>/` directory back into `conf`, and start it again.

---

## 15. Limits

- **One encryption mode per proxy.** The first application's choice holds for every application the
  proxy serves.
- **Taking over covers what the management portal generates.** A configuration written by hand, or
  using what the console does not manage (templates, several-column row keys, other rules), is
  refused, and the console leaves it alone.
- **Encrypting or decrypting in place needs the application stopped**, for as long as the rows take,
  and the proxy restarts once.
- **A dump is loaded only as `mysqldump` writes one**, of one database, in `utf8mb4`, with its rows in
  `INSERT … VALUES` statements, into a database that does not exist yet. A dump with accounts, grants
  or other statements the console does not load (`GRANT`, `CREATE USER`, `CREATE TEMPORARY TABLE`…)
  is refused, naming the lines; take them out, or make the dump without them.
- **MySQL only, XQ v3 only.**
- **A host of its own.** Run the proxy and the console on a host, or in a container, without accounts
  you do not trust. Such an account cannot read the files that hold secrets, but while the proxy
  restarts it could take the proxy's port: the console then refuses to go on (it waits for the proxy's own word
  that it has bound the port), but applications would connect to whatever holds it.
- **MySQL on a network you trust.** The console's own connections to MySQL use TLS when the server
  offers it, without checking the server's certificate; the proxy's connections to MySQL use none.
  Keep MySQL on the same host or a private network.
- **The console's cookie reaches other pages on the same host name.** Browsers keep cookies apart by
  host name, not by port, so a web application you open at `http://localhost:8080` gets the
  console's cookie for `localhost`. Open the console at a name of its own (an `/etc/hosts` entry such
  as `console.localhost`, or `127.0.0.1` while other applications use `localhost`).
- **Windows is not yet tested.** `start.bat`, `stop.bat` and `console.bat` start, stop and run
  commands for the console on Windows, but have not been run there yet (section 3).
  `print-claim-code.ps1`, which `start.bat --with-claim-code` runs, was checked with PowerShell 7 on
  macOS against sample logs only, not with Windows PowerShell beside a running console. There, `conf\` and
  `logs\` take the access list of the folder the release is in: install it in a folder only the
  console's account can change, not one under `C:\ProgramData` that every user can write to.

---

## 16. Things that can go wrong

| What you see | Why, and what to do |
|---|---|
| The browser warns that the connection is not private | The console serves HTTPS, as it does on a network address or with `tls: always`, with a certificate it made. Compare the fingerprint the browser shows with the one in `logs/stdout.log`, then accept it; or use your own certificate (section 3). On the proxy host, or through an SSH tunnel, open `http://127.0.0.1:33080` instead. |
| "The console answers only at a loopback address, such as 127.0.0.1 or localhost." | The page was opened under another name, such as an alias in `/etc/hosts`, while the console serves plain HTTP on a loopback address. Open it at `http://127.0.0.1:33080` or `http://localhost:33080`, or set `tls: always` (section 3). |
| The page cannot be reached from another machine | The console listens on `127.0.0.1`. Forward the port over SSH, or set `PROXY_CONSOLE_ADDRESS` (section 3). |
| No claim code in the log, or `--with-claim-code` prints "none" | A browser is already let in. Make an access code with `bin/console.sh access-code`. |
| "Too many sign-ins by email; try again in … minutes, or use a code." | Ten sign-ins by email from one address, or fifty from all, within 15 minutes. Wait as long as it says, or use an access code (`bin/console.sh access-code`). |
| "Give XQ's address with https://: …" | The address starts with `http://`. Give it with `https://`; plain HTTP is taken only for an XQ on the console's own host. |
| "XQ's TLS certificate does not name the address the console reached it at." | The address names XQ another way than its certificate does (an IP address for a certificate made out to a name, say). Give the address the certificate names. |
| "The console is busy; try again in a moment." | More requests are waiting than the console takes at once. Try again; if it persists, something is sending the console requests in a loop. |
| "XQ answered 502 to the certificate's sign-in; it may be down or restarting." | XQ could not answer when the console signed in. The console tries again every 30 seconds and shows *Signed in* once XQ is back. |
| "XQ refused the certificate's sign-in (…)" | The certificate was disabled or deleted, or the API key or team is wrong. Replace the certificate on the XQ connection page. |
| "XQ's server did not complete a post-quantum TLS handshake (TLS 1.3 with X25519MLKEM768), which xq-post-quantum-tls requires: …" | `xq-post-quantum-tls` is on and the XQ server does not take TLS 1.3 with a post-quantum key exchange. Have whoever runs it turn X25519MLKEM768 on, or set `xq-post-quantum-tls: false` (section 3) and accept a classical exchange. The proxy's statements fail with the same words. |
| "xq-post-quantum-tls is on, but this Java (…) has none of the post-quantum TLS key exchanges …" when the console or the proxy starts | Their Java is older than 25.0.5. Run them on Java 25.0.5 or later, such as the proxy's image, or turn the setting off. |
| "xq-post-quantum-tls must be true or false, not `…`." | A value other than `true` or `false` in `conf/console.yaml`, `server.yaml` or `PROXY_XQ_POST_QUANTUM_TLS`. It is refused rather than read as `false`. |
| "XQ's TLS certificate is not trusted here: …" | The XQ server's certificate comes from an authority of its own. Give the authority's certificate in the connect form or on the XQ connection page (section 5). |
| "Encrypted column … has no valid `plainDataType` and `plainSize` …" when the proxy starts | A configuration the management portal generated before it declared each column's plain type. Take it over (section 6): the console declares them. |
| "Encrypted column '…' of table '…' would be created as '…', but the encrypt configuration records it as '…'" when an application's installer runs | The installer declares the column with another type, length or character set than its tables were described with when the application was set up on a new database (section 6). Take the application off and set it up again with the type the installer declares, or change the installer. |
| "Proxy user 1 of server.yaml has no name, …" or "… has no password, …" when the proxy starts | `server.yaml` names a user whose name or password is empty, which would let a client in without one: usually `PROXY_USER` or `PROXY_PASSWORD` is not set for the shipped `server.yaml`. Set both in `conf/.env`, or start the console, which locks a proxy that serves no application (section 3). |
| "The schema file is not one xq-dbschema writes: …" | The file is not the JSON `xq-dbschema` writes with `GetDatabaseObjects` or `ConvertDatabaseObjects`. Write it again with one of those, or read the tables from the database. |
| "The console cannot take it over as it is: …" | The review names each reason. A configuration without the portal's `configuration.json`, or with rules the console would write differently, stays as it is; set its applications up again from the console, or keep running it without the console's Applications page. |
| "The certificate is ML-DSA-65, which signs in only with the ML-KEM-768 key …" | The zip has no `kem.key`: it came from a portal that predates it. XQ hands the key out only when the certificate is created, so create an ML-KEM-768 or ML-DSA-87 certificate instead (section 5). |
| "The certificate is ML-DSA-87, whose private keys are made on the proxy's host …" | The zip is an ML-DSA-87 certificate's download, and the console holds no enrolment request. Make one on the certificate form and issue a certificate from its `enrol.json` (section 5, *With an ML-DSA-87 certificate*). |
| "The certificate was not issued from the console's enrolment request: …" | The certificate was issued from another `enrol.json`, such as one made before **Discard keys** or on another host. Issue a certificate from the request the form shows. |
| "The console signs this proxy in with its own certificate (…), and keeps it in the cert folder. …" from `console.sh enrol` or `install-certificate` | The console has a certificate already, and would overwrite one put in `conf/cert`. Replace it on **Settings → XQ connection**, or name another folder with `--dir`. |
| "The proxy's conf/cert holds a certificate the console can't use: …" on the certificate form | `conf/cert` holds a certificate that is incomplete, expired, or not the one its keys were made for, such as one `install-certificate` did not finish. The reason says which. |
| "… An XQ that does not issue ML-DSA-87 certificates yet refuses this; choose ML-KEM-768 instead." | The XQ server predates ML-DSA-87 certificates. Sign in by email code again and choose ML-KEM-768. |
| "The certificate is ML-DSA-87, which signs in only with its ML-KEM-1024 key, and there is no `kem.key` …" when the proxy starts | `conf/cert` holds an ML-DSA-87 certificate without the `kem.key` made beside its key. Install the certificate beside the keys `console.sh enrol` made, or set it up from the console again. |
| "Failed to authorize XQ access token. Reason: … reads the certificate's ML-KEM-768 private key from `kem.key` beside `client.key`; that file is missing." in the proxy's log | `conf/cert` holds an ML-DSA-65 certificate without its `kem.key`. XQ signs one in only with ML-KEM-768, as it has no RSA key to fall back to. Put the `kem.key` from the zip the portal downloaded beside `client.key`, or replace the certificate on the XQ connection page; if the zip has none, create an ML-KEM-768 or ML-DSA-87 certificate (section 5). The console never writes `conf/cert` without the key: it refuses such a zip. |
| "XQ sealed the sign-in with RSA, and certificate … is set up as ML-KEM-768, so the proxy refuses it. …" | XQ holds the certificate as RSA, or has no ML-KEM-768 key for it. Create an ML-KEM-768 certificate on the portal; or, if it was created as RSA, set it up again choosing RSA. |
| "XQ sealed the sign-in with RSA, and certificate … has an ML-KEM-768 key (`kem.key`) and was set up before its kind was recorded, so the proxy holds it to ML-KEM-768 and refuses it. …" | The certificate was set up before the console asked for the kind, and has a `kem.key`, so it is held to ML-KEM-768. If it was created as RSA, replace it on **Settings → XQ connection** with its zip, choosing RSA; that switches the proxy too. A proxy run without the console signs in once `RSA` is written in `conf/cert/cert.algorithm`. If it was created as ML-KEM-768, XQ has no ML-KEM-768 key for it: create a new certificate. |
| "The certificate is set up as ML-KEM-768, which signs in only with the ML-KEM-768 key …, and there is no `kem.key`." | The zip has no `kem.key`. Upload the zip the portal downloaded when the certificate was created, or choose RSA if it was created as RSA. |
| "A change of the proxy's configuration is under way. Replace the certificate once it is finished, …" | An application is being set up, changed or taken off. Wait for it on the Applications page, then replace the certificate. |
| "The console signs in with certificate … now, and another change of the proxy's configuration began meanwhile, …" | The console took the new certificate, but an application change started before the proxy could be switched. Once it is finished, choose **Switch proxy to certificate …** on **Settings → XQ connection**. |
| "The proxy still uses certificate …, not …" on the XQ connection page | The proxy was not switched when the certificate was replaced. **Switch proxy to certificate …** restarts it with the console's. If the switch fails, its steps say why; the proxy keeps the certificate it had. |
| "The dump holds … statements the console does not load: line …" | The dump has statements other than the database's tables, rows, views, triggers, routines and events, such as grants. Make it again with `mysqldump` of one database, or take those lines out. |
| "The dump was written in character set …" | The dump was made with `--default-character-set` other than `utf8mb4`. Make it again without it. |
| "Database … exists. A dump is loaded into a new database, …" | Choose a name not in use; the console creates the database, and drops it again if the load fails. |
| "The dump names a database with … at line …" | A table, row or object in the dump is named with a database (`other.t`). Make the dump with `mysqldump` of one database, which names none, or take the database out of those names. |
| "The dump's views read tables of other databases (…)" | A view in the dump reads another database. Load that database's data into the dump's own, or leave the view out of the dump. |
| Loading a dump ended "Put back" at **Add the foreign keys …** | A row refers to a row the dump does not hold, which MySQL checks once the rows are in. Fix the source and make the dump again. The new database was dropped. |
| **Add an application** is greyed out | A change is under way, the console is not signed in to XQ, or `conf` holds databases the console did not set up; the page says which. |
| Adding a second application fails the check with `DATABASE_PERMITTED` | The release's `lib` lacks `shardingsphere-authority-database`, which keeps each proxy user to its own database. Releases built from this branch include it; nothing changed. |
| The database check lists missing privileges | Have a MySQL administrator run the statements it gives, then check again. |
| "Give the MySQL server's host as a name or an IP address, without a port, path or options." | The host field holds more than a host, such as `db:3307` or `db/shop`. Give the port in its own field; options cannot be added. |
| "The triggers of these tables are dropped and created again (…). While binary logging is on, MySQL lets … create triggers only once log_bin_trust_function_creators is set." | A table to encrypt or decrypt has triggers, and the account lacks `SUPER`. Have an administrator run the statement given (`SET PERSIST log_bin_trust_function_creators = 1;`), then check again. |
| "Triggers that run as another account are created again as that account, which takes SET_ANY_DEFINER; …" | A table to encrypt or decrypt has a trigger defined by another MySQL account. Have an administrator run the statement given, or create the trigger again as the console's account yourself, then check again. |
| "Table … has … rows now, not the … copied; something still writes to it, so it was not dropped." | The application was still running. Stop it, and everything it reaches the database through, then try again; the tables were put back. |
| The proxy is **Restarting**, then **Failed** | The proxy cannot start, most often because a database it uses cannot be reached. Open the Logs page on errors (**View logs** on the Overview page), fix the cause, then **Start the proxy** on the Overview page. |
| A change stopped at the check | The new configuration failed a startup check, and nothing in `conf` changed. The step says which check and why. |
| "A copy of `<table>`, `xqplain_<table>` (or `xqcipher_<table>`), is left from an earlier change" | Encrypting or decrypting was interrupted (the console stopped, say) and left the copy. Check it against the table, put it back by hand or drop it, then try again. Nothing was changed. |
| Decrypting ended *Not applied*: "… didn't work, so the console put the previous configuration back" | A step after the restart failed, often the restart itself, when another application's database cannot be reached. The configuration and the encrypted tables are as they were. |
| Reading a view through the proxy fails with "Table '…' doesn't exist", though MySQL has the view | The proxy learns the database's tables and views when it starts, so it does not know a view created straight in MySQL since then, or one whose tables were missing when it started. **Restart** the proxy on the Overview page. Encrypting in place restarts it at the end when the database has views; a change made by an earlier release did not. |
| Encrypting in place ended "Put back" | A step failed after the restart (the step says which); the configuration and the tables are as they were. A column `INVISIBLE` or with an attribute the proxy refuses is the usual cause. |
| A read fails with "its key was not found" | XQ answered that the value's key does not exist: it expired, or this proxy's XQ team does not hold it. Keys the console's configurations register last a hundred years; keys registered by an older configuration keep the lifetime they were given. |

