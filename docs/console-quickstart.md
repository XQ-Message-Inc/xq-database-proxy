# XQ Database Proxy — From the Release to a First Application

Step by step, from the release archive to an application whose columns the proxy encrypts: get the
release, start the console, let your browser in, connect to XQ, and set up a first application on a
new MySQL database, then use it as the application would and check what MySQL holds.

Each step says what you should see. The [Console Guide](console-guide.md) explains every page in full;
this is the shortest path through it. It takes under an hour.

---

## 0. Before you start

You need, on one Mac or Linux machine:

| What | Check | Notes |
|---|---|---|
| The release archive, `xq-database-proxy-<release>.tar.gz` | | Step 1. |
| Java 21 or newer | `java -version` | |
| A `mysql` client | `mysql --version` | Any 8.x client. |
| Docker | `docker --version` | Only to run MySQL in a container (step 6). |
| A MySQL 8 server | | Or the container from step 6. |
| XQ: the server's address, a **General** API key and your team's ID | | From the management portal. |
| A way to sign in to XQ | | A certificate zip from the portal's **Trusted Certificates** page (ML-KEM-768 or RSA, or ML-DSA-87 issued from the console's enrolment request), or the email address of a team member who may create certificates. |

The proxy listens on port **3307** and the console on **33080**. Check that nothing else holds them:

```bash
lsof -nP -iTCP:3307 -sTCP:LISTEN
```

```bash
lsof -nP -iTCP:33080 -sTCP:LISTEN
```

Both should print nothing. If another proxy runs on 3307 (a deployment, say), stop it for the trial,
or give this one another port in step 2.

---

## 1. Get the release

From the release page, download `xq-database-proxy-<release>.tar.gz` and `SHA256SUMS` into one
folder, and check the archive there:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

**You should see** `xq-database-proxy-<release>.tar.gz: OK`. (On Linux, `sha256sum -c SHA256SUMS
--ignore-missing` does the same.) If XQ handed you the archive instead, use that.

---

## 2. Unpack it into a folder of its own

```bash
mkdir -p ~/xq-proxy-trial
```

```bash
tar -xzf <folder-of-the-archive>/xq-database-proxy-<release>.tar.gz -C ~/xq-proxy-trial
```

```bash
cd ~/xq-proxy-trial/xq-database-proxy
```

Everything from here runs in that folder. **You should see** (`ls`) `bin`, `conf`, `lib`, `agent`,
`licenses`, `LICENSE`, `NOTICE` and `README.txt`; `logs` appears on the first start. `ls -a conf`
shows `docker-compose.yml`, `logback.xml` and `server.yaml`, and no `.env`.

Leave `conf` as it is: no `conf/.env`, and no `PROXY_USER` or `PROXY_PASSWORD` in your shell. The
console writes the proxy's users itself.

To give the proxy another port than 3307, add a line under `props:` at the end of `conf/server.yaml`
before the first start, indented like the lines above it:

```yaml
  proxy-default-port: 3317
```

and use that port wherever this page says 3307. For another console port, start it with
`PROXY_CONSOLE_PORT=33090` in step 3 and open that port in step 4.

---

## 3. Start the console

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

```bash
PROXY_CONSOLE=true bin/start.sh --with-claim-code
```

(Or double-click `runconsole.command` in the release folder, which runs the same command in a Terminal
window.)

**You should see** `Starting the XQ-Database-Proxy console ... PID: ...`, then, once the console
listens, a few seconds later:

```text
Console:     http://127.0.0.1:33080/
Claim code:  ABCD-EFGH-JKLM (it lets the first browser in, once)
```

with your console's own code. You need it in step 4; it works once.

The console runs in the background and starts the proxy as its child. Give the proxy ten seconds,
then:

```bash
grep -E "serves no application|accepts connections" logs/stdout.log
```

**You should see** two lines:

1. `The proxy serves no application, so the console put a server.yaml in place that nobody signs in
   with; ...`: until you set up an application, the proxy lets nobody in.
2. `The proxy (pid ...) accepts connections, ... ms after it started.`

Optionally, check that the proxy lets nobody in yet:

```bash
mysql -h 127.0.0.1 -P 3307 -u root -proot -e "SELECT 1"
```

**You should see** `ERROR 1045 (28000): Access denied for user 'root'...`.

---

## 4. Let your browser in

Open **http://127.0.0.1:33080**. The console serves plain HTTP on the proxy host, so the browser opens
it without a certificate warning (console guide, section 3).

1. Enter the `Claim code:` from step 3, and choose **Claim console**.

**You should see** the page **Connect the proxy to your XQ team**. The browser is remembered for 30
days. Lost the code? `bin/console.sh access-code` makes another, valid for 15 minutes.

---

## 5. Connect the console to XQ

**With a certificate zip** (the form shown first):

1. **XQ server**: your XQ installation's address, such as `xq.example.com` (`https://` is added).
2. **API key**: a General API key of your team.
3. **Team ID**: your team's number.
4. **Certificate zip**: the zip from the portal's Trusted Certificates page, as downloaded (its name
   carries the certificate's ID). For ML-DSA-87, first choose **ML-DSA-87 (CNSA 2.0)** under
   **Certificate type**, then **Create enrolment request**, and create the certificate from the
   `enrol.json` it downloads (console guide, section 5).
5. **Sign in with this certificate**.

**With an email code**: choose **Email code**, give the XQ server, the API key and your email address,
and choose **Email me a code**; enter the code XQ emails you, pick the team, and choose **Create
certificate and sign in**. The console creates a certificate in it, an ML-DSA-87 one unless you choose
another **Certificate type**: an XQ server from before December 2026 needs ML-KEM-768.

If XQ's TLS certificate comes from an authority of your own, the sign-in says it is not trusted: give
the authority's PEM certificate under the form's **Advanced: private certificate authority
(self-hosted XQ only)**.

**You should see** the **Overview**: the proxy *Running*, and the XQ sign-in *Signed in*, with the
certificate's number and your team; the top bar says *Healthy* beside your team.

---

## 6. Prepare MySQL

The proxy keeps the application's data in a MySQL 8 database, as a MySQL account of its own.

**To run MySQL in a container** for the trial (choose a root password):

```bash
docker run -d --name xq-proxy-trial-mysql -e MYSQL_ROOT_PASSWORD='choose-a-root-password' -p 127.0.0.1:3316:3306 mysql:8.4
```

Wait until it is ready (about 20 seconds):

```bash
docker logs xq-proxy-trial-mysql 2>&1 | grep "ready for connections" | tail -1
```

It is then at **127.0.0.1**, port **3316**. With a MySQL server of your own, use its host and port
instead, as the proxy's machine reaches it.

**Create the account the proxy uses**, as MySQL's administrator (`-P 3316` for the container):

```bash
mysql -h 127.0.0.1 -P 3316 -u root -p
```

```sql
CREATE USER 'shop_app'@'%' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON `shop`.* TO 'shop_app'@'%';
GRANT SHOW_ROUTINE ON *.* TO 'shop_app'@'%';
```

The database `shop` does not exist yet: the console creates it. (If you skip this, the console's check
in step 7 prints these statements for you.)

---

## 7. Set up your first application

On the console: **Applications** → **Add an application** → **Start fresh**. The application's
installer will create its tables through the proxy; here you describe them.

1. **Database.** MySQL host `127.0.0.1`, port `3316`, database `shop`, MySQL user `shop_app` and its
   password. **Check the database**. **You should see** *The database is ready for the application*,
   *Database shop doesn't exist yet.* and **Create shop, with the character set and collation of the
   next step** ticked. **Next**.
2. **Tables.** Choose **Enter them manually**, and fill in:
   - **Table** `customer`, **Row key** `id`;
   - **Column to encrypt** `email`, **Type** `VARCHAR`, **Length** `255`;
   - **Add a column**: `full_name`, `VARCHAR`, `100`.

   Keep the character set `utf8mb4` and collation `utf8mb4_0900_ai_ci`. **Read the tables**. **You should
   see** *Found 1 table with 2 columns*. **Next**.
3. **Columns.** Both columns are ticked. Keep **Encryption** at *In the proxy, one key per row*. **Next**.
4. **Proxy user.** Keep *Same user and password as MySQL*. **Next**.
5. **Review.** **Set it up**.

**You should see** each step done: check the database, create it, write the configuration, check it,
keep a copy of the configuration in use, put the new one in place, restart the proxy; then *The proxy
serves shop on port 3307*, and the host, port, database and user to point the application at.

---

## 8. Be the application

Connect to the proxy as the application would, with the proxy user (here the same as MySQL's):

```bash
mysql -h 127.0.0.1 -P 3307 -u shop_app -p shop
```

**First, a declaration the proxy refuses**, because it does not match what you described in step 7:

```sql
CREATE TABLE customer (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100), full_name VARCHAR(100));
```

**You should see** `ERROR ... Encrypted column 'email' of table 'customer' would be created as ...,
but the encrypt configuration records it as ...`.

**Then the application's own table**, as described, with a column left plain:

```sql
CREATE TABLE customer (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255),
  full_name VARCHAR(100),
  city VARCHAR(80)
);
INSERT INTO customer (email, full_name, city) VALUES ('ada@example.com', 'Ada Lovelace', 'London'), ('grace@example.com', 'Grace Hopper', 'Arlington');
SELECT * FROM customer;
SELECT id, full_name FROM customer WHERE email = 'grace@example.com';
SHOW CREATE TABLE customer\G
```

**You should see** both rows as inserted, Grace found by her email, and `SHOW CREATE TABLE` describing
the columns as you declared them. Leave with `exit`.

**Now look at what MySQL holds**, directly, without the proxy:

```bash
mysql -h 127.0.0.1 -P 3316 -u shop_app -p shop -e "SELECT id, LEFT(email, 40) AS email, LEFT(full_name, 40) AS full_name, city FROM customer"
```

**You should see** `email` and `full_name` as cipher text (a key reference, a colon and Base64), and
`city` plain. That is the proxy at work: the application reads plain values, and MySQL never holds them.

---

## 9. Look around the console

- **Overview**: the proxy, the XQ sign-in, and the health check, which runs every 30 minutes and
  after each change, or at once with **Check now**: every check the proxy runs at start against the
  configuration in use, and a sign-in to `shop`'s database and, as its user, to the proxy.
- **Applications**: `shop`, with its health, **Connect to** (what the application uses) and what it
  encrypts; **Open** shows its own page, with tabs for its titles and labels and its user attribution.
- **History**: a copy of the configuration before each change. You will find two: *Before locking
  the proxy, which serves no application* and *Before setting up shop*.
- **Logs**: what the console and the proxy wrote.

---

## 10. Clean up

When you are done:

1. **Applications** → the ••• menu on `shop`'s card → **Take off the proxy…**, with **Decrypt its rows
   first**, ticking that the application is stopped, then **Take shop off**. The console decrypts every
   row back into MySQL, and the proxy lets nobody in again. Check with the direct `mysql` command of
   step 8: `email` and `full_name` are plain.
2. Stop the console and the proxy:

   ```bash
   bin/stop.sh
   ```

3. Remove the container, and the folder if you will not use it again:

   ```bash
   docker rm -f xq-proxy-trial-mysql
   ```

   ```bash
   rm -rf ~/xq-proxy-trial
   ```

4. If you created a certificate on the portal for the trial, delete it there.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| `bin/start.sh` says the port is in use, or the console's log says so | Something else holds 3307 or 33080 (step 0); stop it, or use other ports (step 2). |
| `Claim code:  none` in step 3, or no claim code in `logs/stdout.log` | A browser is already let in. `bin/console.sh access-code` makes an access code. |
| The XQ sign-in fails | The page says why: a wrong API key or team, a disabled certificate, or an untrusted TLS certificate (step 5). |
| **Check the database** lists problems | Run the statements it prints, as MySQL's administrator, and check again. |
| The application's `CREATE TABLE` is refused | It declares an encrypted column otherwise than step 7 described it. Declare it as described, or take the application off and set it up again. |
| Anything else | The **Logs** page, and the [Console Guide](console-guide.md), section 16. |
