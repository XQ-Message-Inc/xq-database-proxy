# Database Proxy Limitations

## 1. Scope

What a client may not do against a schema that has encrypted columns, and what the proxy answers
differently from MySQL when it does. Only MySQL is supported in this release.

Each entry is marked:

- **Refused (clause)** — the statement uses a clause the proxy does not support against an
  encrypted table, and is refused on sight. Whether it is refused depends only on the clause being
  there, so the rule is easy to apply: a server-side prepared statement, for one. No example is
  needed, because every statement carrying the clause is refused.
- **Refused (shape)** — the clause is supported, and this particular arrangement of it is not. Two
  statements using the same clauses can differ here, so each of these entries carries an **example
  that was run against this release** and the message it produced.
- **Silent** — the proxy answers, and the answer is not MySQL's. These are the dangerous ones and
  are listed first within each section where both occur. §11 lists every one of them in one place.
  Those that can be written as a query are held as runnable cases in the `incorrect` category of
  the test harness, so the set is measured rather than remembered.

A refusal is a message that names the SQL form it will not accept, and nothing else counts as one
here. A statement that throws instead — reaching the caller as `Unknown exception` with a Java
exception behind it — is a **fault**, not a limitation, however deliberate the code behind it. No
fault is listed in this document: each is held as a runnable case in
`proxy/frontend/dialect/mysql/src/test/resources/xq/sql/error.json`, so the set shrinks as they are
fixed. Where a section loses an entry that way it says so, and points there.

Where a limitation applies to only one encrypt policy mode it is tagged **EIP**
(`ENCRYPT_IN_PROXY`) or **EID** (`ENCRYPT_IN_DATABASE`). Untagged entries apply to both.

### 1.1 Why the modes differ

Under **EID** the statement is rewritten so MySQL does the work: an encrypted column is read as
`CONVERT(AES_DECRYPT(col, X'…') USING <plainCharset>) COLLATE <plainCollation>`. MySQL evaluates
the query, so MySQL's semantics apply throughout.

Under **EIP** the rows are read out of the database and the query is evaluated inside the proxy by
Calcite. Every function, operator and comparison therefore has to be one Calcite can execute *and*
one that gives the answer MySQL would have given. Most of this document is the gap between those
two.

A statement is routed into the in-proxy path when it inserts into a table with encrypted columns,
reads or writes one of their encrypted columns, selects `*` or `table.*` over such a table, or is an
`UPDATE` assigning a column of a primary or unique key of such a table, the columns a row's key is
labelled by. An `INSERT` is routed only at `ROW` or `VALUE` grain, and never when it is a `REPLACE`.
Every other statement, including a `SELECT`, `UPDATE` or `DELETE` that reads and writes only an
encrypted table's other columns, is run by MySQL as written, so nothing in this document applies to
it. Whether a statement reads or writes an encrypted column is decided on its text: a mention of the
column's name as a word, wherever it is, keeps the statement here.

### 1.2 Server-side prepared statements

**Refused, both modes.** A client that sends a statement over the binary protocol
(`COM_STMT_PREPARE` then `COM_STMT_EXECUTE`) gets:

```
Unsupported SQL operation: server-side prepared statements are not supported,
send statements as text instead (for example useServerPrepStmts=false on MySQL Connector/J).
```

The values of such a statement arrive as bound parameters, and parameters are encrypted by a
different part of the rewrite than literals are — one that is built without the connection behind
it. A value encrypted there is keyed as though it belonged to no session: under EID that fails
outright, and under EIP it *succeeds* and writes a row keyed a value at a time, shared with the
default recipient and authorised by the proxy's own device token rather than the connection's.
Nothing reports it. The command is refused rather than left to do that quietly.

Sending the same statement as text is not a workaround with a penalty attached — it is the
supported path, and the one every limitation in this document is written against. Most drivers
interpolate parameters client-side by default, so in most cases nothing needs changing.

| Client | Setting that keeps statements as text | Default |
| --- | --- | --- |
| MySQL Connector/J | `useServerPrepStmts=false` | already false |
| MariaDB Connector/J | `useServerPrepStmts=false` | server-side in 3.x — **change this** |
| PHP PDO_MySQL | `PDO::ATTR_EMULATE_PREPARES => true` | true, but frameworks often turn it off |
| Go `go-sql-driver/mysql` | `interpolateParams=true` | server-side whenever a query has arguments — **change this** |
| Node.js `mysql2` | use `connection.query()`, not `connection.execute()` | `query()` is text |
| Python `PyMySQL` / `mysqlclient` | nothing to change | client-side |
| Python `mysql-connector-python` | do not pass `prepared=True` to `cursor()` | client-side |
| .NET `MySqlConnector` | `IgnorePrepare=true` | varies by version — check yours |

Defaults move between driver versions. If a statement is refused, the driver is preparing
server-side whatever its documentation says the default is; confirm the setting for the version you
are running rather than the one the table assumes.

This is a limitation of the current release, not of the approach. It lifts once the connection
context reaches the parameter rewriters, at which point bound parameters are keyed exactly as
literals are.

### 1.3 Sessions

The proxy runs each statement of a session on a connection from its own pool, so what a session sets
has to be carried to each connection its statements run on. Since November 2026 (the database proxy's
fixed issues, §2.55 to §2.58, §2.62 to §2.70, §2.75 and §2.80):

- **MySQL's errors reach the client.** A `SET`, a `SHOW` or a `SELECT` without a table that MySQL
  refuses fails with MySQL's error. Until November 2026 the proxy answered such a `SET` as done, such a
  `SHOW` with one row holding `1`, and such a `SELECT` with a row holding `1`, or a variable's default, in
  each column (§11 #22).
- **Session variables** a client sets, such as `time_zone`, `group_concat_max_len`,
  `foreign_key_checks` or `sql_mode`, are run on MySQL as the client sets them, so a value MySQL refuses
  fails the `SET` with MySQL's error, and the value MySQL took is set on each connection the session's
  statements run on, then set back as the connection returns to the pool. The proxy keeps for the
  session itself the character sets and collation of the client's connection, `autocommit`, and the
  transaction's isolation and access mode, which `SET transaction_isolation` and
  `SET transaction_read_only` set as `SET SESSION TRANSACTION` does. `SELECT @@name` answers what MySQL
  answers for the session, and the proxy answers the ones it keeps from the session. Until then every
  variable but `sql_mode` was accepted and dropped, a value was not checked, and `SELECT @@name` answered
  a fixed value (§11 #17, #18). Each assignment is run as the client wrote it and in its order, one that
  sets a variable twice included, and a variable is recorded by its name in lower case, so `SQL_MODE`
  and `sql_mode` are one (§11 #26, #27). A connection is set back, as it returns to the pool, to the
  value it held before the session first set the variable, read from MySQL then: `DEFAULT` would not
  do, as MySQL takes `SET foreign_key_checks = DEFAULT` and `SET unique_checks = DEFAULT` as `0`
  (§11 #25). A variable the proxy does not know, such as `restrict_fk_on_non_standard_key`, which
  MySQL 8.4 added, is left for MySQL to accept or refuse; before the session uses a database it is
  refused as unknown (1193), since nothing would check it until it is replayed.
- **Global variables** are refused: `SET GLOBAL`, `SET PERSIST` and `SET PERSIST_ONLY`, in either
  form, such as `SET @@GLOBAL.max_connections = 200`. MySQL starts a new connection's session values
  from the global ones, and the proxy runs a session's statements on pooled connections it opened
  before, which keep the values they started with, so a global value set through the proxy would not
  reach the sessions that follow. Set them on MySQL directly — **Refused (shape)**:

  ```
  Unsupported SQL operation: The proxy runs a session's statements on pooled connections, which keep
  the session values they started with, so a GLOBAL value set through it would not reach the sessions
  that follow. Set `max_connections` on MySQL directly.
  ```

  Until November 2026 a global variable was set on MySQL, a persisted one, or one that followed `GLOBAL`
  in the statement, such as `b` in `SET GLOBAL a = 1, b = 2`, was set for the session only, and one set
  before the session used a database was dropped (§11 #28).
- **The results' character set** is the one the client writes its statements in: `SET NAMES` and
  `SET CHARACTER SET` set both, and `SET character_set_results` is refused unless it names that character
  set or `NULL`, where MySQL would convert the results — **Refused (shape)**:

  ```
  set character_set_results = latin1;
  -- Unsupported SQL operation: The proxy writes results in the character set the client writes its
  -- statements in, `utf8mb4`, and cannot write them in `latin1`. Set both with SET NAMES.
  ```
- **A character set, the connection's collation or a transaction characteristic set from an
  expression**, such as `SET character_set_client = @saved_cs_client`, which a dump made by `mysqldump`
  writes after each table, is worked out on MySQL, where the session's user variables are set, and the
  value MySQL gives is applied to the session. `NULL` sets `character_set_results` to each column's own
  character set, and is refused for the others with MySQL's error 1231. A read of `@@character_set_client`
  or `@@character_set_results` in a `SET`, such as `SET @saved_cs_client = @@character_set_client`, reads
  the session's value, which the proxy keeps, where MySQL would read the proxy's own connection's. Any
  other statement MySQL runs that reads one of them is refused while the proxy's connection holds a value
  other than the session's; `SELECT @@character_set_client` on its own is answered by the proxy —
  **Refused (shape)**:

  ```
  select concat(@@character_set_client, '');   -- from a client writing in latin1
  -- Unsupported SQL operation: The proxy keeps `character_set_client` for the session, `latin1`, and
  -- MySQL would read the value of the proxy's own connection, `utf8mb4`. Read it on its own, as
  -- SELECT @@character_set_client, or in a SET.
  ```

  Also refused: such an expression before the session uses a database; one after a user variable the
  same statement sets, which MySQL would read with its new value; and a read of the client's character
  sets after an assignment to them in the same statement, since the proxy reads the values the session
  held before the statement. Until November 2026 `SET character_set_client = @saved_cs_client` failed
  with `Unknown character set: '@saved_cs_client'`, so no dump made by `mysqldump` could be loaded through
  the proxy, Grafana 13's schema among them, and `SET @x = @@character_set_client` saved the proxy's
  connection's character set (§11 #37).
- **User variables** that a session sets with `SET`, such as `SET @old_sql_mode = @@sql_mode`, hold
  for the session. The `SET` runs on MySQL, and the value MySQL took is recorded with its type, and a
  string with its character set and collation, then set on each connection the session's statements
  run on and cleared as the connection returns to the pool, so a later statement may read it. A
  statement that sets a user variable with `:=` and uses it in itself, such as
  `SELECT id, @n := @n + 1 FROM t, (SELECT @n := 0) init`, is answered as in MySQL, and its variables
  are cleared from the connection before it returns to the pool. A statement that reads a user variable
  the session has not set with `SET`, sets with `:=` one it has, or sets one with `SELECT … INTO @x` or as
  a routine's argument, `CALL p(@out)`, none of which the proxy can record, gets — **Refused (shape)**:

  ```
  Unsupported SQL operation: The proxy runs each statement of a session on a connection of its own, so
  it keeps a user variable, such as `@total`, from one statement to the next only when the session sets
  it with SET. A statement may read such a variable, or set one with := and use it in itself.
  ```

  A `SET` of a user variable before the session uses a database is refused, since its value could only
  be worked out as it is replayed, and so is a statement the proxy evaluates itself, as it reads an
  encrypted column, that uses a user variable (§7):

  ```
  Unsupported SQL operation: The proxy evaluates this statement itself, as it reads an encrypted column,
  and cannot use a user variable, such as `@u`, in it. Give the statement the variable's value instead.
  ```

  Until November 2026 a user variable a statement set stayed on the pooled
  connection it ran on, where a later statement of the session might not find it and another session's
  might (§11 #20), and `SET @x` was refused, first as an unknown system variable, then as a user
  variable that would not hold (the database proxy's fixed issues, §2.62).
- **Named locks** hold as on MySQL. MySQL keeps a lock that `GET_LOCK` takes on the connection that took
  it, so once a session calls `GET_LOCK` the proxy keeps the session's connections for the rest of the
  session, as it does for a transaction, and releases every named lock on them (`RELEASE_ALL_LOCKS()`)
  before they go back to the pool, as the session ends or its connection is reset. Each such session
  holds a connection of the proxy's pool while it lasts, so a pool must be sized for the sessions that
  take named locks at once. A transaction in such a session runs on the held connections, which take its
  settings as it begins and give them back as it ends. Until November 2026 the lock stayed on the pooled
  connection the statement ran on, taken after the session ended, and `RELEASE_LOCK` on another
  connection answers `0` and leaves it taken (§11 #29). Magento takes them for its indexers and cron jobs, and Matomo
  for its archiving.
- **Table locks** hold as on MySQL. MySQL keeps the locks `LOCK TABLES` takes on the connection that took
  them, and lets that connection read only the tables it locked, under the names it locked them with, so
  from `LOCK TABLES` the proxy keeps the session's connections until `UNLOCK TABLES`, and unlocks them
  before they go back to the pool, as the session ends or its connection is reset. Until November 2026
  the locks stayed on the pooled connection `LOCK TABLES` ran on: the session's next statements could run
  on another connection, without them, and another session given that connection had its statements
  refused with `Table 'x' was not locked with LOCK TABLES`, as Grafana 13's migration to its unified
  storage was (§11 #38).
- **A reset of the connection** (`COM_RESET_CONNECTION`, which drivers such as MySqlConnector for .NET
  send as they reuse a pooled connection) resets the session as MySQL does: the transaction is rolled
  back, named locks are released, the variables and user variables the session set are forgotten, and
  the character sets and collation are the server's global ones. Until November 2026 the proxy only
  rolled the transaction back, and kept replaying what the session had set (§11 #30).
- **`LAST_INSERT_ID()`** answers the session's own last generated id, as on MySQL, on whichever pooled
  connection its statement runs. After a statement that reports an insert id the proxy asks MySQL what
  `LAST_INSERT_ID()` answers on that connection, one more round trip, and sets it as `last_insert_id`
  on each connection the session's later statements run on, as it sets the session variables above;
  `SET last_insert_id = 5` and `@@last_insert_id` are MySQL's too. A session that has inserted
  therefore costs a `SET` as each of its statements is given a connection and another as the connection
  goes back, which a session that sets variables already pays. `SELECT LAST_INSERT_ID(5)` sets the value
  on its connection only; use it inside a transaction, or `SET last_insert_id = 5`. Until December 2026
  `LAST_INSERT_ID()` answered whatever the connection last generated: a session that went idle after
  its insert, while another inserted, read the other session's id, and a new session read an old one's
  rather than `0` (the database proxy's fixed issues, §2.103).
- **Another database's tables** are refused: a statement may name a table of the database the session
  uses, or of a system schema such as `information_schema`, and no other, because the proxy applies the
  session's database's rules, such as which columns are encrypted, to every table a statement names
  (§11 #19) — **Refused (shape)**:

  ```
  -- in a session using ds_1, with ds_2 also served by the proxy
  select id, username from ds_2.t_users;
  -- Unsupported SQL operation: A statement in database `ds_1` cannot name a table of database `ds_2`,
  -- whose rules, such as which columns are encrypted, the proxy would not apply. Run it in database `ds_2`.
  ```

  A database the proxy does not serve is unknown to it, as before (`ERROR 1049`).
- **A connection without a database** is answered as MySQL answers one, as far as the proxy can tell
  what a statement reads. `SELECT DATABASE()` and `SELECT SCHEMA()` answer `NULL`, and so do calls of
  them in a `SELECT` without a table, such as the mysql client's `select DATABASE(), USER() limit 1`;
  `SHOW TABLES`, `SHOW TABLE STATUS`, `SHOW TRIGGERS` and `SHOW EVENTS` without `FROM` are refused with
  MySQL's `ERROR 1046 No database selected`. A `SELECT`, `INSERT`, `UPDATE` or `DELETE` that names its
  tables with their database, such as `SELECT INFO_STRING FROM ofbiz_enc.CONTACT_MECH`, runs as it runs
  in a session using that database, which the session is given for that statement alone, so its
  encrypted columns are decrypted, compared, sorted and written as there. One naming a table without its
  database is refused with MySQL's `ERROR 1046`, and one naming tables of two databases, a system schema
  such as `information_schema` beside another counted, is refused as it is in a session using either
  (`Can not support multiple logic databases`). Until December 2026 such a statement was run by MySQL as
  written: an encrypted column came back as its cipher text, a comparison or a join on one matched no row,
  an update or a delete found by one changed none, and a `LIKE` on one was refused by the encrypt rule
  (the database proxy's fixed issues, §2.127). Any other statement runs on a connection to MySQL that has
  a database, the first the user may use, so a statement that names a table and calls `DATABASE()` or
  `SCHEMA()` is refused, where MySQL would answer `NULL` for them, and so is a `SELECT` without a table
  that calls one beside a subquery naming a table, as `select database(), (select ... from ds_1.t_users)`;
  a stored function called without its database runs in the database the statement names its tables in,
  or else in the first the user may use, as `SELECT my_function()` does, where MySQL refuses it with
  `ERROR 1046`. Until December 2026 each of these read that database, so `SELECT DATABASE()` answered it
  and `SHOW TABLES` listed its tables (the database proxy's fixed issues, §2.115) — **Refused (shape)**:

  ```
  -- connected without a database
  select count(*) from information_schema.tables where table_schema = database();
  -- Unsupported SQL operation: On a connection without a database, MySQL answers DATABASE() with NULL,
  -- and the proxy runs a statement that names a table in a database of the user's. Choose a database first.
  select username from ds_1.t_users where database() is null;
  -- Unsupported SQL operation: On a connection without a database, MySQL answers DATABASE() with NULL,
  -- and the proxy runs this statement in database `ds_1`, whose tables it names. Choose a database first.
  ```
- **The account a statement runs as.** In a `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `SET`, `DO` or `CALL`,
  `USER()`, `SESSION_USER()` and `SYSTEM_USER()` answer the client's own user and the host it connected to the
  proxy from, as MySQL answers them for a client connected to it (the database proxy's fixed issues, §2.120). A
  view, trigger, stored routine or event runs on the proxy's own connection to MySQL, so one that calls them
  answers the account the proxy signs in to MySQL with, and the proxy's host; so does a statement prepared with
  `PREPARE ... FROM`, whose text is a string, and an object created through the proxy has that account as its
  `DEFINER`. `CURRENT_USER` answers the account the proxy signs in to MySQL with, in a statement MySQL answers,
  so that it agrees with the privileges `information_schema` and `SHOW GRANTS` report for it; a `SELECT
  CURRENT_USER()` without a table answers the proxy account the client signed in as. Where the console sets up
  the proxy's users each signs in to MySQL under its own name, and the two agree (§11 #49) — **Silent**.
- **`SHOW` statements the proxy answers itself** are answered by MySQL where they read what MySQL holds:
  `SHOW [FULL] TABLES` on the storage unit the database's tables are kept in, and `SHOW FUNCTION STATUS` and
  `SHOW PROCEDURE STATUS` there for each database the user may use, each with its `LIKE` or `WHERE` applied by
  MySQL; `SHOW DATABASES` lists the proxy's databases and has MySQL apply its filter (the database proxy's fixed
  issues, §2.119). A system schema, such as `sys`, is answered for the account the proxy signs in to MySQL
  with, which may be refused it (`ERROR 1044`) where the client's own account would not be.
- **A statement the proxy evaluates itself** — **EIP** — follows the session's `group_concat_max_len`,
  cutting each `GROUP_CONCAT` there as MySQL does, its connection's collation (§10), and every variable
  only MySQL's part of it reads, such as `time_zone`, under which MySQL hands it `TIMESTAMP` values. It
  follows MySQL's defaults for `sql_select_limit`, `div_precision_increment`, `max_sort_length`,
  `sql_auto_is_null`, `windowing_use_high_precision`, `default_collation_for_utf8mb4`, and the
  `sql_mode` flags `ANSI`, `PIPES_AS_CONCAT`, `NO_BACKSLASH_ESCAPES`, `HIGH_NOT_PRECEDENCE`,
  `IGNORE_SPACE`, `NO_UNSIGNED_SUBTRACTION` and `PAD_CHAR_TO_FULL_LENGTH`, and is refused while the
  session holds another. It follows `ANSI_QUOTES`, which Grafana 13 sets on each connection: a session
  holding it has each name it writes in double quotes written in backquotes before the proxy reads the
  statement, which MySQL reads the same under the flag, and that is all the flag changes. Until November
  2026 a statement the proxy evaluates was refused under `ANSI_QUOTES` too (the database proxy's fixed
  issues, §2.82) — **Refused (shape)**:

  ```
  set div_precision_increment = 8;
  select sum(char_length(username)) / 3 as q from t_users;
  -- Unsupported SQL operation: The proxy evaluates this statement itself, under MySQL's default
  -- `div_precision_increment`, and the session sets it to `8`. Set it to DEFAULT to run the statement.
  ```

  WordPress's `sql_mode`, which drops strict modes and `ONLY_FULL_GROUP_BY`, holds none of these flags.

### 1.4 Who a statement acts for

The proxy registers and reads keys as its own XQ device. Since December 2026 it can also record in XQ
the person and the address a statement acts for. The application names them in a comment on the
statement, `/*xq_user='…',xq_client_ip='…'*/`. The proxy then tags each key it makes for a new row with
them, and can summarise each minute, in XQ's event log, the values read and written for each person
(*Recording who acted*, in the setup documents). The proxy reads the comment of each statement on its
own. It never reads the person from a session variable, which a pooled connection would carry over to
whoever uses it next. Two such comments, or a value it cannot read, record no one rather than a guess.
A key made for a row whose statement names someone is registered with the row rather than ahead of it
(§4), since XQ takes tags only as a key is registered.

## 2. Column eligibility

A column may be encrypted only if all of the following hold.

**Enforced at proxy startup**, which refuses to start and names the column:

- The column is **not** part of a primary key or any unique key. The database would otherwise
  enforce uniqueness over the cipher text rather than over the value the application wrote. A
  statement through the proxy that would create such a key is refused (§3).
- The table's storage engine is **InnoDB** — the only engine that can move a wide cipher column out
  of the row.
- The storage unit's `sql_mode` contains `STRICT_TRANS_TABLES` or `STRICT_ALL_TABLES`. Without a
  strict mode MySQL truncates an over-long value instead of reporting an error, and truncated
  cipher text cannot be decrypted. This is checked at startup only. A session can still turn
  strict mode off, as WordPress does on every connection. The proxy then refuses, in any mode, a
  value whose cipher text is longer than its cipher column, with the error MySQL gives in strict
  mode, where MySQL without a strict mode would truncate it — **EIP**. A value longer than the column
  was declared to hold, though its cipher text fits, is refused the same way when the encrypt
  configuration records the declared type as `plainDataType` and `plainSize`, unless what is past the
  length is only spaces, tabs and line breaks, which are cut as MySQL cuts them. The proxy refuses to
  start with an encrypted column whose configuration does not record them (§11 #10).

  ```sql
  -- note is VARCHAR(20), so its cipher column is VARCHAR(256)
  set session sql_mode = 'NO_ENGINE_SUBSTITUTION';
  insert into t_notes (id, note) values (3, repeat('x', 200));  -- written as a 200 character literal
  -- ERROR 1406 (22001): Data too long for column 'note' at row 1
  insert into t_notes (id, note) values (7, 'thirty characters long, 30 chr');
  -- ERROR 1406 (22001), where MySQL without a strict mode stores 20 characters
  ```
- The encrypt configuration records `dataType` and `size` for the column, plus `charset` and
  `collation` when `dataType` is a character type and neither when it is a binary one.
- The encrypt configuration records `plainDataType` and `plainSize`, the type and length the column was
  declared with, as one the proxy fits a value to: `CHAR`, `VARCHAR`, a `TEXT` type, `BINARY`,
  `VARBINARY` or a `BLOB` type. The configuration UI writes them since delta-portal `28670dfa`; a
  configuration generated before has to be generated again. Until November 2026 the proxy warned of a
  column without them and started (the database proxy's fixed issues, §2.54).
- The physical cipher column exists in the table and matches the recorded type.
- The column's encryptor has a `key-name` or a `locator` with a value.
- The column sets named by the encryptor's `default-title` `%LABEL(...)%` and `default-partition`
  `%ID(...)%` are a primary or unique key of the table. The proxy names the columns and the key it
  expected: `The column(s) [memo] in the default-partition encrypt rule property of audit_note is
  not a unique or primary key of t_account_type. The correct values are [id]`. This is what the
  refusal to drop a key in §3.1 protects.
- The column has **no** default and is **not** a generated column. The database writes either value
  itself, as plain text in a column that holds cipher text, and the value cannot be read back. A
  `CREATE TABLE` or `ALTER TABLE` through the proxy that declares either is refused (§3).
- The column is **not** referenced by, and does not reference, a foreign key. The database would
  compare cipher text with a plain value, so no row would match.
- The column is **not** part of a prefix or fulltext index, which would index the cipher text.

These four were checked only when the configuration was generated until November 2026, so a column
that acquired one afterwards was not caught (the database proxy's fixed issues, §2.39).

**Enforced when the configuration is generated**, not at startup:

- The type is `CHAR`, `VARCHAR` or `TEXT`. Once a column is encrypted the database holds only its
  cipher column, so the type it had before cannot be checked again.

### 2.1 Refused unless reviewed

These stop the proxy from starting unless a person has reviewed each one and listed it under the
column's `reviewedReaders` in the encrypt configuration. The configuration UI reports them per column,
and shows the text of the database object when you hover over it, so that a person can decide whether
it is an acceptable usage: it can only determine whether the column name appears in the text, not
whether it is used as a column reference. If it is used as one, the object refers to the encrypted text
and may give an incorrect result or fail. The proxy finds them again each time it starts, so an object
added after the configuration was generated is caught too, and it refuses to start until each one is
listed or dropped, naming the entry that would list it, such as `view v_users`. Each entry is the
object's kind and name: `functional index`, `view`, `generated column`, `check constraint`, `trigger`,
`routine` (a stored procedure or function) or `event`, then the name, compared without case,
backquotes or extra spaces. A listed object is logged when the proxy starts. An object the proxy's
database user may not see, such as a routine it holds no privilege on, is not found. Until November
2026 the proxy only logged a warning for each (the database proxy's fixed issues, §2.51). It counts an
object as reading a column when the object's text names the column and its table as whole words, or
names the column and belongs to its table:

- The column has a functional index.
- The column has views that read the column.
- The column has generated columns that read the column.
- The column has check constraints that read the column.
- The column has triggers that read the column.
- The column has stored procedures that read the column.
- The column has events that read the column.

A view that only selects an encrypted column unchanged, perhaps under another name, is decrypted
instead (December 2026). The column lists each such view column under `viewColumns` in the encrypt
configuration, as `view.column`, such as `v_shipping_labels.shipping_city`. The proxy then decrypts
it with the column's own encryptor and key whenever a statement reads the view through the proxy,
and the view needs no entry in `reviewedReaders`. Statements can then filter, sort, group and join
on the view column as on the table's. The console finds these columns itself and writes them. Only
a single `SELECT` from tables is followed: a view with `UNION`, `WITH`, a derived table, `DISTINCT`
or a sort by position is still a reader that needs a review. So is a view that does anything else
with the column, such as filtering on it, joining on it or computing from it. Neither are views
that read another view. Triggers, routines, events, check constraints, generated columns and
functional indexes run inside MySQL with nothing passing through the proxy, so they are always
readers. Each start checks every listed view column against its view's definition. It refuses to
start when the view column computes from the column, or selects something else, and when the name
is a table rather than a view. It refuses a view that still reads the column some other way, unless
`reviewedReaders` lists it. A listed view that is not in the database yet, as while a dump is
loaded through the proxy, is decrypted once it is created and checked at the next start. A view
changed while the proxy runs is checked only then too.

- **Writing through a view the proxy decrypts** is refused. The proxy encrypts a value with keys
  titled after the row's key in its table, and finds the rows an `UPDATE` or `DELETE` touches by
  that key, and a view carries neither. Write to the table the view selects from instead — **Refused
  (shape)**, run against MySQL 8.4.2 with `orders.shipping_city` listing
  `v_shipping_labels.shipping_city`:

  ```
  UPDATE v_shipping_labels SET shipping_city = 'Paris' WHERE order_id = 2
  Unsupported SQL operation: UPDATE through view v_shipping_labels, whose columns the proxy decrypts:
  it cannot write through a view as it writes to a table, so write to the table the view selects from.
  ```

  `INSERT`, `REPLACE` and `DELETE` are refused the same way, and so is an `UPDATE` that joins the
  view.

## 3. DDL

- **Temporary tables** are run by MySQL, on the connections of the session that created them. MySQL
  keeps a temporary table on the connection that created it, so once a session runs `CREATE TEMPORARY
  TABLE` the proxy keeps the session's connections for the rest of the session, as it does for a named
  lock (§1.3), and drops the session's temporary tables before those connections go back to the pool,
  as the session ends or its connection is reset. A statement that names one of the session's temporary
  tables is passed to MySQL as written, on the database's storage unit, since the proxy's metadata holds
  no table only one session can see; the text protocol only, a prepared statement over one is still
  refused as naming an unknown table. Such a statement may not name a table with encrypted columns, whose
  cipher text it would copy into the temporary table or compare there — **Refused (shape)**:

  ```
  Unsupported SQL operation: A statement that creates or uses a temporary table cannot name `t_users`,
  a table with encrypted columns, whose cipher text it would copy or compare. Read the table in a
  statement of its own.
  ```

  A database with more than one storage unit refuses a temporary table's statements. Until November 2026
  a temporary table could be created and dropped, and a statement that read or wrote it was refused
  with `Table or view 'x' does not exist`; Magento's indexers build their indexes in temporary tables, and
  Matomo builds a segment in one unless `enable_segments_cache = 0` (the database proxy's fixed issues,
  §2.75).

### 3.1 ALTER TABLE

None of this applies to a table with no encrypted columns, which is passed to MySQL as written.

For a table that has them, the rewriter does three different things with a statement's clauses.
It **rewrites** `ADD COLUMN`, replacing an encrypted column's definition with its cipher column,
and adjusts the column positions of `ADD`, `MODIFY`, `CHANGE` and `DROP COLUMN`. It **examines**
the clauses below and refuses the statement where one of them would leave the database and the
encrypt configuration disagreeing. Everything else it **passes to MySQL untranslated**.

- **Refused (shape) — a rename, of either the table or an encrypted column.** A rename succeeds in
  the database while the encrypt configuration goes on naming what was there before, which leaves
  the column, or the whole table, unreachable with nothing said at the time. The configuration is a
  file this proxy reads, not something a statement can rewrite, so the rename is refused.

  ```sql
  alter table t_accounts rename column email to email2;
  -- Unsupported SQL operation: RENAME of encrypted column email.
  alter table t_accounts rename to t_accounts_old;
  -- Unsupported SQL operation: RENAME of table t_accounts, which has encrypted columns.
  ```

  Renaming a column that is **not** encrypted is allowed, and so is renaming a table that has no
  encrypted columns, with `ALTER TABLE … RENAME` or with `RENAME TABLE`, whose renames are checked and
  applied in statement order, so that `RENAME TABLE a TO a_old, a_new TO a, a_old TO a_new` swaps two
  tables, as Magento's indexers do. `RENAME TABLE` of a table with encrypted columns, or to a name the
  encrypt configuration gives encrypted columns, by a table or a table template, is refused:
  `Unsupported SQL operation: RENAME of table t_users, which has encrypted columns.` Until November 2026
  `RENAME TABLE` in any form was refused by the proxy itself, for every table, encrypted or not
  (the database proxy's fixed issues, §2.73).
- **Refused (clause) — `CONVERT TO CHARACTER SET` on a table with encrypted columns (EIP)**:
  `ALTER TABLE '<table>' CONVERT TO CHARACTER SET is refused, because it would also convert the
  table's cipher columns …`. Under **EID** it is allowed and harmless to the cipher columns, which
  are binary there (`VARBINARY`, `MEDIUMBLOB`) and are left alone by MySQL's conversion.
- **Refused (shape) — `MODIFY`, `CHANGE` or `DROP` of an encrypted column.** The cipher column is
  the one the table actually has, and these three would change or remove it out from under the
  encrypt configuration.

  ```sql
  alter table t_accounts modify column email varchar(300);
  -- Unsupported SQL operation: MODIFY of encrypted column email.
  alter table t_accounts change column email e9 varchar(300);
  -- Unsupported SQL operation: CHANGE of encrypted column email.
  alter table t_accounts drop column email;
  -- Unsupported SQL operation: DROP of encrypted column email.
  ```
- **Refused (shape) — a key over an encrypted column.** A key over an encrypted column is a key
  over the cipher text, which is not the value the application wrote. Startup validation refuses
  to run against a schema in that state (§2), so the statement is refused rather than left to
  create it.

  ```sql
  alter table t_account_type add constraint uq_an unique (audit_note);
  -- Unsupported SQL operation: UNIQUE constraint on encrypted column audit_note.
  alter table t_account_type add primary key (audit_note);
  -- Unsupported SQL operation: PRIMARY KEY on encrypted column audit_note.
  alter table t_account_type add index ix_an (audit_note);
  -- Unsupported SQL operation: INDEX on encrypted column audit_note.
  ```
- **Refused (shape) — a default set on an encrypted column.** The database would write the default
  itself, as plain text in a column that holds cipher text. `SET DEFAULT NULL` and `DROP DEFAULT` go
  through, and so does a default on a column that is not encrypted.

  ```sql
  alter table t_notes alter column note set default 'x';
  -- Unsupported SQL operation: SET DEFAULT on encrypted column note.
  ```

  `ADD COLUMN` of an encrypted column is refused for anything its cipher column cannot carry, as in
  `CREATE TABLE` (§3.2).
- **Refused (shape) — making an encrypted column invisible.** MySQL leaves an invisible column out
  of `SELECT *`, while the proxy's metadata keeps it, so a statement the proxy evaluates over the whole
  table fails. `SET VISIBLE` goes through, and so does either on a column that is not encrypted.

  ```sql
  alter table t_notes alter column note set invisible;
  -- Unsupported SQL operation: SET INVISIBLE on encrypted column note.
  ```
- **Refused (shape) — dropping a key from a table that has encrypted columns.** The same hazard
  read backwards: an encryptor's `%LABEL(...)%` and `%ID(...)%` name column sets that have to stay
  a primary or unique key, and the statement names the index it drops rather than the columns, so
  there is no way to tell from it which of them is going. Both leave a schema the next start will
  not accept.

  ```sql
  alter table t_accounts drop primary key;
  -- Unsupported SQL operation: DROP PRIMARY KEY on table t_accounts, which has encrypted columns.
  alter table t_accounts drop index uk_accounts_review_risk_closed;
  -- Unsupported SQL operation: DROP INDEX on table t_accounts, which has encrypted columns.
  ```

  A table with no encrypted columns is not affected, and neither is adding a key over columns that
  are not encrypted: `ALTER TABLE t_accounts ADD INDEX ix (status)` is allowed.
- **Not translated — `REPLACE COLUMN`, `RENAME INDEX`, `MODIFY`/`VALIDATE CONSTRAINT`,
  `ALGORITHM=`, `LOCK=`.** These are passed to MySQL as written, with no encrypt rewriting applied.
  None of them changes what the encrypt configuration records, so passing them through is harmless.

### 3.2 CREATE TABLE

- The definition of each encrypted column is replaced by its cipher column, and by the assisted
  query and like query columns when they are configured, so one source column may become three.
- `ROW_FORMAT=DYNAMIC` is appended unless the statement already declares `DYNAMIC` or `COMPRESSED`.
- **Refused (shape) — an encryptor's `default-title` `%LABEL(...)%` or `default-partition`
  `%ID(...)%` names a column set that is not a primary or unique key of the table being created.**
  
    ```sql
  The column(s) [memo] in the default-partition encrypt rule property of audit_note is not a unique or 
  primary key of t_account_type. The correct values are [id]
  ```
- **Refused (shape) — a declaration on an encrypted column that its cipher column cannot carry.**
  The cipher column is declared by its name and type alone. A default other than `NULL`, `ON UPDATE`,
  `AUTO_INCREMENT` and a generation are values the database would write itself, as plain text in a
  column that holds cipher text. A primary key, a unique key and a check are rules the database
  would enforce over the cipher text. `INVISIBLE` would break the statements the proxy evaluates
  (§3.1). Until November 2026 all of them were dropped with nothing said (the database proxy's fixed
  issues, §2.40, §2.41).

  ```sql
  create table t_notes (id int primary key, note varchar(20) default 'x', memo text);
  -- Unsupported SQL operation: DEFAULT on encrypted column note.
  create table t_notes (id int primary key, note varchar(20) as (concat(id, 'x')) stored, memo text);
  -- Unsupported SQL operation: GENERATED ALWAYS AS on encrypted column note.
  create table t_notes (id int primary key, note varchar(20) check (note <> ''), memo text);
  -- Unsupported SQL operation: CHECK constraint on encrypted column note.
  ```

  `DEFAULT NULL` is allowed, because it is the same value either way. WooCommerce and Matomo
  declare it on columns they encrypt.
- **Refused (shape) — a primary or unique key over an encrypted column.** Such a key is a key over
  the cipher text, and startup refuses the schema it leaves (§2). This covers a key declared on the
  column, a key in the table definition, and `CREATE UNIQUE INDEX`.

  ```sql
  create table t_notes (id int primary key, note varchar(20), memo text, unique key uq_note (note));
  -- Unsupported SQL operation: UNIQUE constraint on encrypted column note.
  create unique index uq_note on t_notes (note);
  -- Unsupported SQL operation: UNIQUE index on encrypted column note.
  ```

  A plain index over an encrypted column is allowed in `CREATE TABLE` and `CREATE INDEX`. It indexes
  the cipher text, so it finds nothing, but it does no harm, and WooCommerce declares two. `ALTER
  TABLE … ADD INDEX` refuses the same index (§3.1).
- **Not refused — a foreign key, a prefix or fulltext index, or a table check reading an encrypted
  column.** The parser keeps none of the detail needed to tell. The first two stop the proxy at its
  next start (§2), and a table check stops it unless a person has reviewed it (§2.1). MySQL refuses a
  fulltext index that mixes an encrypted column with plain ones itself (`Column 'billing_name' cannot
  be part of FULLTEXT index`), since the cipher column's character set is not theirs. An application
  that declares one has to declare it without the encrypted columns: each of Magento's admin grids does,
  over its copies of names and addresses, and the Magento application test installs a module,
  `Xq_EncryptedGrids`, that declares them over the plain columns only. A
  search over the index then finds nothing in the encrypted columns, which a search naming them would
  be refused for anyway (§8.7).
- **Kept — `NOT NULL` and a comment on an encrypted column.** Both are written on the cipher column.
  At `ROW` and `VALUE` grain a NULL is stored as the row's key locator with an empty value, so MySQL
  never sees NULL in the cipher column. The proxy refuses a NULL for a `NOT NULL` encrypted column
  itself, before encrypting anything, with MySQL's error. This covers `INSERT` in every form,
  `REPLACE`, `ON DUPLICATE KEY UPDATE` and `UPDATE`, including the ones the proxy evaluates.

  ```sql
  create table t_notes (id int primary key, note varchar(20) not null comment 'the note', memo text);
  insert into t_notes (id, note) values (1, null);
  -- ERROR 1048 (23000): Column 'note' cannot be null
  ```

  An `INSERT` that leaves out a `NOT NULL` encrypted column is refused with the same error. MySQL
  answers `1364 Field 'note' doesn't have a default value` in strict mode, and without a strict mode
  it stores an empty string, where the proxy refuses the row. Whether a column refuses NULL is read
  from the table's metadata, so a table created before November 2026, whose cipher column is
  nullable, does not refuse NULL.
- **Refused (shape) — the cipher column the statement would create differs from the one the
  encrypt configuration records.**

  ```sql
  create table t_accounts (id int, user_id int, email varchar(50), memo varchar(100)) engine=innodb;
  -- Encrypted column 'email' of table 't_accounts' would be created as 'VARCHAR(388) CHARACTER SET
  -- latin1 COLLATE latin1_bin', but the encrypt configuration records it as 'MEDIUMTEXT CHARACTER
  -- SET latin1 COLLATE latin1_bin', and the two must agree.
  ```

### 3.3 How an encrypted column is described

- **Supported — an encrypted column is described as the application declared it**, by the type,
  length, character set and collation the encrypt configuration records as `plainDataType`,
  `plainSize`, `plainCharset` and `plainCollation`, rather than by its cipher column's. This holds in
  `information_schema.COLUMNS` (`DATA_TYPE`, `COLUMN_TYPE`, `CHARACTER_MAXIMUM_LENGTH`,
  `CHARACTER_OCTET_LENGTH`, `CHARACTER_SET_NAME`, `COLLATION_NAME`), in `SHOW [FULL] COLUMNS` and
  `DESCRIBE` (`Type`, `Collation`), and in `SHOW CREATE TABLE`, which writes the column with its
  character set and collation. A tool that compares the schema it declares with the database's, as
  Magento's `bin/magento setup:upgrade` does, finds nothing to change. Its nullability, default and
  comment are the cipher column's, which the proxy creates with the declared ones (§3.2). `SHOW CREATE
  TABLE` also shows the `ROW_FORMAT=DYNAMIC` the proxy creates an encrypted table with. Until November
  2026 the cipher column's type was shown, `varchar(1476)` in `latin1_bin` for a column declared
  `varchar(255)` in `utf8mb4`, and `setup:upgrade` failed (the database proxy's fixed issues, §2.78).
  A result column that reads an encrypted column is described the same way, in the column
  definitions that come before a result's rows, since December 2026 (§11 #54, the database proxy's
  fixed issues, §2.137).

  ```sql
  select column_type, character_set_name from information_schema.columns
   where table_schema = database() and table_name = 't_users' and column_name = 'username';
  -- text  utf8mb4, where the cipher column is mediumtext in latin1
  ```
- **Refused (shape) — a query of `information_schema.COLUMNS` whose rows are not one per column, or
  that filters or sorts on a column's type,** in a database with encrypted columns: one that groups,
  is `DISTINCT`, aggregates or is a `UNION`, or whose where clause or `ORDER BY` names `DATA_TYPE`,
  `COLUMN_TYPE`, a length, `CHARACTER_SET_NAME` or `COLLATION_NAME`. MySQL would group, filter or sort
  by the cipher columns' types, and the proxy describes a column as declared only row by row.

  ```sql
  select data_type, count(*) from information_schema.columns where table_schema = database() group by data_type;
  -- Unsupported SQL operation: A query of information_schema.COLUMNS that groups, is DISTINCT,
  -- aggregates, is a UNION, or filters or sorts on a column's type, is not supported in a database with
  -- encrypted columns: ...
  ```
- **Refused (shape) — `SHOW COLUMNS` filtered on `Type` or `Collation`** of a table with encrypted
  columns, for the same reason. A filter on `Field` is run as MySQL runs it; until November 2026 it
  failed with `Unknown column 'Field' in 'where clause'` (§2.79).

  ```sql
  show columns from t_users where Type like 'varchar%';
  -- Unsupported SQL operation: SHOW COLUMNS filtered on Type or Collation is not supported for table
  -- `t_users`, which has encrypted columns: ...
  ```

## 4. INSERT

- **Keys registered ahead of their rows (EIP, Row grain)**: each new row is encrypted under a key of its
  own, and since November 2026 the proxy registers such keys with XQ ahead of the rows that take them,
  eight for each key title by default (`key-pool-size`), so that an insert does not wait for XQ. Since
  December 2026 a title whose rows take its keys faster than the proxy registers them holds more, up
  to 32 times `key-pool-size`, 256 by default, and goes back to eight once its keys go unused. What
  follows from that:
  - A key exists in XQ before the row it protects, for at most five minutes (`key-pool-max-age-secs`).
    One that no row takes in that time is dropped by the proxy and stays registered, unused, until its
    time to live ends, a hundred years unless `ttl` is set, and so are the keys the proxy holds when it
    stops: XQ does not let a device revoke a key. After a busy spell that can be up to 256 keys for
    each title.
  - A key whose title names a value of its row, `%LABEL(id)%`, as the configuration UI writes it, is
    registered titled as not used yet, `customer - not used yet`, and retitled with the row's value
    once the row takes it, `customer - id=2049`, in the background. Such a key is registered hidden, and
    the retitle shows it, so the XQ dashboard lists it only once a row has taken it; a key no row takes,
    or whose retitle XQ refuses three tries, stays out of its listings and counts. An XQ that cannot
    register a key hidden, older than December 2026, lists it titled `not used yet` until it is retitled;
    before December 2026 the title was the one written, `customer - %LABEL(id)%`. So a key's registration (XQ's
    `store_key` event) never carries its row's value, and its retitle (`update_communication`) does.
    Where one of XQ's data-loss policies matches the new title, XQ replaces the key's labels with that
    policy's.
    The encryptor's `label-format: value` writes the row's values without their columns,
    `customer - 2049`; the console's Key titles page sets it, and the title, per table.
  - Only keys registered under the proxy's own device token are registered ahead: a session that gives
    an XQ token of its own (`XQ_AUTH`) registers each key with its row. Where the XQ API cannot retitle
    a key (version 2), a key whose title names a value of its row is registered with its row.
  - `key-pool-size: 0` registers every key with its row, as before.
  - A key carries its encryptor's `default-labels`, whether it is registered ahead of its row or with
    it. XQ takes labels only as a key is registered, so a key keeps the labels it was registered with.
    From August to December 2026 no key registered for a row carried labels (the database proxy's
    fixed issues, §2.124). The proxy takes no labels from a session: `SET XQ_LABELS` is refused. The
    console's Key titles and labels page sets them: a table's with a key per row, each column's with a
    key per value.
- **A new row whose id MySQL generates (EIP, Row and Value grain)**: an `INSERT` that leaves an
  `AUTO_INCREMENT` key to MySQL, by not naming it or by giving it `NULL` in every row, runs as written.
  A key whose title names that id, `customer - %LABEL(id)%`, cannot know it while the row is encrypted:
  it is registered as `customer - new row` (or taken from the keys registered ahead, as
  `customer - not used yet`), and retitled `customer - id=2049` from the ids MySQL reports once the
  `INSERT` has run, in the background. What follows from that:
  - The ids are matched to rows only where the statement wrote every row it lists and nothing else.
    Where it did not, the key keeps `customer - new row`: an `INSERT IGNORE` that skipped a row, a
    `REPLACE` that replaced one, an `INSERT … ON DUPLICATE KEY UPDATE` (whether MySQL inserted the row
    or updated one), an `INSERT` giving the id a value in one row and leaving it in another, and the
    statements of a multi-statement batch. So does a key whose title names any other column the
    statement does not give.
  - A multi-row `INSERT` is matched through the ids Connector/J reports: the first row's, then one
    `auto_increment_increment` apart. MySQL gives a statement's rows consecutive ids unless, under
    `innodb_autoinc_lock_mode = 2` (MySQL 8's default), an `INSERT … SELECT` or `LOAD DATA` into the
    same table runs at the same time; the titles of such a statement's rows may then name ids of other
    rows.
  - Where the XQ API cannot retitle a key (version 2), such keys are titled `customer - new row`.
  - Until December 2026 the proxy wrote such a row in two statements in one transaction, the row
    without its encrypted columns and then an `UPDATE` of them against the id MySQL reported, so that
    the key was titled when registered. The `UPDATE` fired the table's `UPDATE` triggers, and moved
    its `ON UPDATE CURRENT_TIMESTAMP` columns, on every `INSERT`; and until §2.101 it dropped `IGNORE`
    and `ON DUPLICATE KEY UPDATE`, so a duplicate failed the statement where MySQL skips or updates the
    row (the database proxy's fixed issues, §2.101 and §2.102).
- **Supported (EIP) — `INSERT … SELECT` that writes or reads encrypted data**: one that inserts into
  a table with encrypted columns, or whose select names an encrypted column anywhere or selects
  `*` / `table.*` while reading a table with encrypted columns. A column counts as encrypted when any
  encrypted table the statement reads has an encrypted column of its name. The proxy answers the
  select first, as a select from the client is answered, decrypting what it reads and evaluating a
  filter, sort or expression over an encrypted column itself. It then runs the insert with the rows
  it answered written as `VALUES` rows of literals, keeping the column list, `IGNORE` and
  `ON DUPLICATE KEY UPDATE`: encrypted where the table has encrypted columns, and by MySQL as written
  where it has none. A select that answers no row inserts nothing. One that copies only plain columns
  is run by MySQL as written, as Matomo's
  `INSERT INTO user_token_auth (login, …) SELECT login, … FROM user WHERE login = 'anonymous'` is with
  the user's password encrypted. Magento refreshes its order, invoice, shipment and credit-memo grids
  this way on every order. Until November 2026 the statement was refused, and Magento could not take an
  order with its order addresses encrypted (the database proxy's fixed issues, §2.77).

  ```sql
  insert into t_departments (dept_name) select username from t_users where id = 1;
  -- answered: t_departments.dept_name holds the decrypted username
  insert into t_departments (dept_name) select country from t_users where id = 1;
  -- runs as written: country is not encrypted
  ```

  The select and the insert are two statements. Inside a transaction both run on the transaction's
  connection, so the select sees the transaction's own rows, but it reads as a plain select does:
  MySQL's `INSERT … SELECT` takes shared locks on the rows it reads, and the proxy's read takes none.
  Outside a transaction a row another session changes between the two is read as it was. Every row
  is held by the proxy and sent in one statement, which MySQL refuses beyond `max_allowed_packet`.
  A value copied into a column that is not encrypted is stored there in plain text, as it would be if
  the application read it and wrote it back, so the copy has to be encrypted as well if it is to be
  protected. Magento's grids hold such copies of names and addresses; the Magento application test
  encrypts them, with a Magento module that keeps them out of the grids' fulltext indexes (§3).
- **Refused (shape) — `ON DUPLICATE KEY UPDATE` of such an `INSERT … SELECT` that reads the select's
  tables or holds a subquery** (EIP). The select is gone from the statement that runs, so what it named
  would be read from another table or not at all. Read the inserted value with `VALUES()`; the target
  table's own columns may be read too.

  ```sql
  insert into t_probe (id, note) select u.id, u.username from t_users u on duplicate key update note = u.country;
  -- Unsupported SQL operation: ON DUPLICATE KEY UPDATE of an INSERT ... SELECT over encrypted columns
  -- that reads `u.country`, which is not a column of the table inserted into, is not supported in
  -- ENCRYPT_IN_PROXY mode: the proxy answers the select first and inserts its rows as values. Read the
  -- inserted value with VALUES().
  ```
- **Refused (shape) — `REPLACE … SELECT` that writes or reads encrypted data, and any `INSERT … SELECT`
  over encrypted data in `ENCRYPT_IN_DATABASE` mode.** The statement would be run by MySQL as
  written, which would copy or compare cipher text as though it were the value.

  ```sql
  replace into t_departments (dept_name) select username from t_users where id = 1;
  -- The SQL clause 'INSERT ... SELECT ...' is unsupported in encrypt feature.
  ```
- **Supported (EIP) — a value read from an encrypted column through a subquery**, in a `VALUES` row,
  in `INSERT … SET`, in `ON DUPLICATE KEY UPDATE`, and in the same places of a `REPLACE`. The proxy
  answers each such subquery as it answers a select from the client, decrypting what it reads and
  evaluating a filter on an encrypted column itself, and writes the answer into the statement as a
  literal before running it. A subquery that answers no row gives `NULL`, and one that answers more
  than one row or column fails with MySQL's error for it. A subquery that reads no encrypted column is
  left for MySQL. Until November 2026 MySQL answered all of them and copied the cipher text (the
  database proxy's fixed issues, §2.30).

  ```sql
  insert into t_accounts (id, user_id, email, memo) values (120, 1, (select username from t_users where id = 1), 'm120');
  insert into t_accounts set id = 123, user_id = 4, email = (select username from t_users where id = 4),
    contact_note = concat('n:', (select phone_number from t_users where id = 4)), memo = 'm123';
  ```

  The subquery is answered by a statement of its own just before the insert runs, so the two are not
  one read: a row another session changes in between is read as it was when the subquery ran. Where
  the column written is encrypted, the answer is subject to the rule below, so a subquery inside an
  expression, such as `concat((select …), '@x.io')`, is refused there.
- **Refused (shape) — a subquery over an encrypted column that refers to the row being inserted, or
  that is tested as a set** (EIP). One that names a column of a table it does not read itself, or
  calls `VALUES()`, has no answer until the row exists. One tested with `EXISTS`, `IN`, `ANY` or
  `ALL` stands for a set, which a literal cannot replace.

  ```sql
  insert into t_accounts (id, user_id, email, memo) values (126, 6, 'x', 'm120')
    on duplicate key update email = (select u.username from t_users u where u.id = t_accounts.user_id);
  -- Unsupported SQL operation: an INSERT value read from a subquery over an encrypted column that refers
  -- to the row being inserted is not supported in ENCRYPT_IN_PROXY mode.
  ```
- **Refused (shape) — a computed value for an encrypted column.** A literal is accepted; anything
  the proxy would have to evaluate is not.

  ```sql
  insert into t_accounts (id, user_id, email, memo) values (901, 1, concat('a','b'), 'm901');
  -- The SQL clause 'INSERT with a computed value for encrypted column email' is unsupported in encrypt feature.
  ```
- **Refused (shape) — `ON DUPLICATE KEY UPDATE` with a computed value** for an encrypted column.

  ```sql
  insert into t_accounts (id, user_id, email, memo) values (1, 1, 'x', 'm1')
    on duplicate key update email = concat(email, 'z');
  -- The SQL clause 'ON DUPLICATE KEY UPDATE with a computed value for encrypted column email' is unsupported …
  ```
- **EIP — `REPLACE INTO` is not routed in-proxy**, and neither is any `INSERT` at `COLUMN` grain.

## 5. UPDATE

- **Refused (shape) — a correlated column in the subquery's select list** (EIP). A correlated
  subquery is answered once and its correlation applied as the answer is read, which can be done
  only for a predicate; a column in the select list is part of the value itself.

  ```sql
  update t_accounts a set email = (select a.memo from t_users u where u.id = a.user_id) where a.id = 1;
  -- Unsupported SQL operation: setting email from a subquery that reads a.memo of the row being
  -- updated in its select list.
  ```
- **Refused (shape) — an expression referencing a column of another table** (EIP).

  ```sql
  update t_accounts a, t_users u set a.email = u.username where u.id = a.user_id;
  -- Unsupported SQL operation: setting email from username, which is not a column of t_accounts,
  -- is not supported in ENCRYPT_IN_PROXY mode.
  ```
- **Refused (shape) — one assignment reads a column that an earlier assignment in the same
  `UPDATE` sets from a subquery** (EIP).

  MySQL evaluates assignments left to right, so a later one sees the value just written rather
  than the stored one: in `SET email = CONCAT(email, '.uk'), contact_note = LOWER(email)` the note
  is built from the new address. The proxy reproduces that by pasting the earlier value into the
  later expression before evaluating it. That works for an ordinary expression, and the statement
  just quoted is evaluated correctly. It does not work when the earlier value is a **subquery**,
  because the pasted copy then has to be answered a second time, in a place where its answer was
  never prepared.

  ```sql
  update t_accounts
     set email        = (select username from t_users where id = 1),
         contact_note = concat(email, (select username from t_users where id = 2))
   where id = 3;
  -- Unsupported SQL operation: setting contact_note from this expression is not supported in
  -- ENCRYPT_IN_PROXY mode: it reads 2 subqueries where 1 were answered.
  ```

  MySQL accepts the statement. Assign the subquery's value to the later column directly, rather
  than reading it back through the column the earlier assignment writes.

  Where the later assignment has no subquery of its own, the same shape throws instead of being
  refused, and is held as a case in `error.json`.

- **Refused (shape) — joined on an encrypted column.**

  ```sql
  update t_accounts a join t_users u on a.email = u.address set a.memo = 'x';
  -- The SQL clause 'UPDATE joined on encrypted column email' is unsupported in encrypt feature.
  ```

- **Supported — a value copied from another table's encrypted column through a subquery** (EIP),
  whether the subquery stands alone, is correlated to the row, sits inside an expression or reads a
  derived table, and whether or not the updated table has encrypted columns of its own. Until
  November 2026 an `UPDATE` of a table with no encrypted column copied the cipher text this way
  without an error (the database proxy's fixed issues, §2.29).

  ```sql
  update t_accounts a set a.email = (select u.username from t_users u where u.id = a.user_id) where a.id in (4, 5);
  update t_accounts set email = concat((select username from t_users where id = 11), '.uk') where id = 13;
  ```

## 6. DELETE

- **A deleted row's key stays registered (EIP, Row grain)**: the proxy does not revoke the key of a row
  it deletes, as XQ does not let a device revoke a key, so the key stays in XQ until its time to live
  ends, a hundred years unless `ttl` is set. The values it protected are gone with the row.

- **Refused (shape) — joined on an encrypted column.**

  ```sql
  delete a from t_accounts a join t_users u on a.email = u.address;
  -- The SQL clause 'DELETE joined on encrypted column email' is unsupported in encrypt feature.
  ```

## 7. SELECT

- **Refused (shape) — a set operation that reads an encrypted column (EIP).** Under **EID** a set
  operation is answered: each branch is a select of its own and is rewritten in its own right, so a
  column is read through the expression that decrypts it before the database combines anything.
  `UNION`, `UNION ALL`, `INTERSECT` and `EXCEPT` all work there, including across tables whose
  columns use different encryptors, and in a derived table, an `IN`, an `EXISTS`, a scalar subquery
  or a CTE body. Under **EIP** the branches would have to be read into the proxy and combined here,
  which cannot be done, so a select is refused when any select in it names an encrypted column or
  selects `*` while the statement reads an encrypted table. One that reads only plain columns is run
  by the database as written, and gives MySQL's answer. A statement other than a select that holds a
  set operation is refused whenever it reads an encrypted table.

  ```sql
  -- Refused: username is encrypted.
  select id from t_users where username = 'mhutsby0' union select id from t_users where id = 2;
  -- Run: id is not, as in WooCommerce's order list working out its date range.
  select min(id), max(id) from ((select id from t_users where id < 5 order by id desc limit 1)
      union all (select id from t_users where id > 10 order by id limit 1)) d;
  ```

  The refusal names the operator the statement was written with:

  | Written | Message |
  |---|---|
  | `UNION` | `The SQL clause 'UNION' is unsupported in encrypt feature.` |
  | `UNION ALL` | `The SQL clause 'UNION ALL' is unsupported in encrypt feature.` |
  | `INTERSECT` | `The SQL clause 'INTERSECT' is unsupported in encrypt feature.` |
  | `EXCEPT` | `The SQL clause 'EXCEPT' is unsupported in encrypt feature.` |

- **Refused (shape), EIP — MySQL user variables in a statement evaluated in the proxy.** Calcite has no
  session variables, so a statement the proxy evaluates that uses one, such as `@counter := @counter + 1`
  or `WHERE username = @u`, is refused (§1.3). A statement that reads no encrypted column is run by
  MySQL and keeps its variables. Matomo ranks report rows this way when archiving, and its AI assistant
  referrer report also counts distinct `log_visit.user_id`, so with that column encrypted the report
  cannot be archived, and Matomo then discards the archive of the whole period. Until November 2026
  such a statement failed with Calcite's parse error, `Lexical error at line 1, column 760.  Encountered:
  "@"` (the database proxy's fixed issues, §2.66).
- **Fault, EIP — an expression over the encrypted column of a table's second alias, where the table
  is also the statement's first.** `select b.id, upper(c.username) from t_users b join t_users c on
  c.id = b.id` fails with `Unknown column 'c.username' in 'field list'`. The column itself,
  `c.username`, is answered, and so is an expression over either alias when the first table is another,
  as in Magento's customer grid, which joins `customer_address_entity` twice to `customer_entity`.
- **Supported (EIP) — a subquery inside a select item or a join's `ON` condition, in a statement
  evaluated in the proxy.** Its tables are loaded and it is evaluated for each row, as MySQL evaluates
  it: `SELECT id, 1 + (SELECT COUNT(*) FROM t_accounts a WHERE a.user_id = u.id) FROM t_users u
  WHERE username LIKE '%a%'`, a correlated subquery that is the whole select item, `EXISTS` as a
  value or inside a `CASE` inside a `SUM`, as WooCommerce's customer report counts orders, `COALESCE`
  over a subquery, and Grafana's join of `user_auth` on `user_auth.id = (SELECT id FROM user_auth
  WHERE user_auth.user_id = team_member.user_id ORDER BY created DESC LIMIT 1)`. A condition of an
  inner join that holds a subquery is evaluated as part of the where clause, which answers the same.
  Until November 2026 these failed: `Object 't_accounts' not found`, `Unknown column` for a correlated
  whole select item, a `NullPointerException` for `(select 1)`, and the WooCommerce report and
  Grafana's team member list with them (the database proxy's fixed issues, §2.91). The cases are held
  in the harness's `select-subquery` category.
- **Refused (EIP) — a subquery in the `ON` condition of an outer join that reads the joined table**,
  or of an inner join a `RIGHT` or `FULL` join follows: `select u.id, a.id from t_users u left join
  t_accounts a on a.user_id = u.id and exists (select 1 from t_brokers b where b.id = a.broker_id)`
  fails with `Unsupported SQL operation: a subquery in the ON condition of a LEFT JOIN that reads a,
  the table the join joins`. Calcite cannot take such a subquery out of the join, and answered it
  with no rows. One that reads only the tables before the join, as Grafana's does, is answered.
  Write the subquery's condition into a derived table of the joined table, or, where an inner join
  will do, into the where clause.
- **Supported (EIP) — a subquery in the where clause that filters on an encrypted column, or is
  correlated to the row outside it.** `EXISTS`, `NOT EXISTS`, `IN`, `NOT IN` and comparisons with
  `ALL` or `ANY` are evaluated in the proxy with every filter of the subquery, its grouping and its
  limit, inside parentheses as well; a select item that is an uncorrelated subquery is answered once
  and read as that answer. Until November 2026 these lost or misapplied a filter (the database
  proxy's fixed issues, §2.34):

  | Statement | Proxy before | MySQL |
  |---|---|---|
  | `select * from t_accounts a where exists (select 1 from t_users u where a.user_id = u.id and username = 'mhutsby0')` | 20 rows | 1 |
  | `select a.id from t_accounts a where not exists (select 1 from t_users u where u.id = a.user_id and u.username = 'mhutsby0')` | 20 rows | 19 |
  | `select * from t_accounts a where id > all (select id from t_users u where a.user_id = u.id and username = 'mhutsby0')` | 0 rows | 19 |
  | `select id from t_accounts a where user_id in (select min(id) from t_users u where username like '%a%' group by country)` | 0 rows | 10 |
  | `select (select count(*) from t_users where username = 'mhutsby0') as username from t_users where t_users.username = 'mhutsby0'` | 20 rows | 1 |

  The cases are held in the harness's `select-subquery` category. A join of nested derived tables
  that was listed with them, filtered on `c.country = 'Canada'`, lost its rows to collation instead,
  and is fixed with it (§10).
- **Fault, EIP — a subquery compared with `=` in the where clause, uncorrelated, over an encrypted
  filter.** The outer column it is compared with is not loaded, so
  `select id from t_accounts a where user_id = (select id from t_users u where username = 'mhutsby0')`
  fails with `Column 'user_id' not found in any table`. The harness holds it in `error-gap`.
- **Supported (EIP) — a subquery in the where clause that MySQL can answer in full**, reading no
  encrypted column and correlated to nothing: it is answered once, aggregates included, and its
  answer is read as it is. Until November 2026 it was evaluated again over its answer, so
  `WHERE username LIKE '%a%' AND id < (SELECT COUNT(*) FROM t_accounts)` compared `id` with 1 (the
  database proxy's fixed issues, §2.35).

### 7.1 Common table expressions

- **Refused (shape) — a CTE whose body is a set operation, in a statement that reads an encrypted
  table (EIP).** A recursive CTE is written this way — its seed, then its step — and so is a CTE
  written over a `UNION`. Under **EID** both are answered, as §7 describes. Under **EIP** the proxy
  would have to read the branches in and combine them here, so a statement that reads an encrypted
  table is refused.

  ```sql
  with recursive n (x) as (select 1 union all select x + 1 from n where x < 20)
    select a.id from n join t_accounts a on a.id = n.x;
  -- Unsupported SQL operation: a common table expression whose body is a set operation, in a
  -- statement that reads encrypted table t_accounts.
  ```

  A CTE of this kind in a statement that reads **no** encrypted table runs in either mode — the
  database has recursion, and set operations, of its own. Ordinary CTEs are unaffected, however
  many of them there are and whether or not they read encrypted columns.

## 8. Functions — EIP only

In EIP every function in a routed statement is checked by name before the statement runs, against
the **allowlist of 102 names** in §8.1. Every other function is refused, whether or not this
document names it — the refused set is every function MySQL has except those 102, and it grows by
itself as MySQL adds functions. The check is `CalciteFunctionSupport.checkFunctionsSupported`; the
lists live in `proxy/frontend/dialect/mysql/src/main/resources/xq/`.

Membership of the allowlist requires two things: Calcite must be able to run the function, and the
result must be the one MySQL gives. The operator table alone establishes neither — the list was
built by running each call on MySQL and through the proxy and comparing the two.

**Sections 8.2 to 8.4 are not the refused set.** They are the 61 names for which a reason is on
record, kept so that a refusal that would otherwise look arbitrary can be explained. That file is
read by nothing but the tests; it does not drive the refusal, and a name's absence from it means
only that nobody wrote the reason down.

Three refusals are worded apart, because each asks something different of whoever wrote the query:

| Refusal | Message | What fixes it |
|---|---|---|
| Not on the allowlist | `function X is not supported in ENCRYPT_IN_PROXY mode` | the function has to come out of the statement |
| On the allowlist, but given a string literal where it wants a date (§8.5) | `function X with a string literal argument is not supported in ENCRYPT_IN_PROXY mode` | pass a column or a `CAST`, not a quoted string |
| `AVG` over a window (§8.6) | `function AVG over a window is not supported in ENCRYPT_IN_PROXY mode` | use it as a plain aggregate |

### 8.1 Supported (102)

`ABS` `ACOS` `ANY_VALUE` `ASCII` `ASIN` `ATAN` `ATAN2` `AVG` `BIN` `BIT_AND` `BIT_COUNT` `BIT_LENGTH`
`BIT_OR` `BIT_XOR` `CEIL` `CEILING` `CHAR` `CHARACTER_LENGTH` `CHAR_LENGTH` `COALESCE` `CONCAT`
`CONCAT_WS` `COS` `COT` `COUNT` `CRC32` `DATE` `DAYOFMONTH` `DAYOFWEEK` `DAYOFYEAR` `DEGREES`
`EXP` `EXTRACT` `FIND_IN_SET` `FLOOR` `GROUP_CONCAT` `GROUPING` `HOUR` `IF` `INSTR` `JSON_ARRAY`
`JSON_DEPTH` `JSON_KEYS` `JSON_LENGTH` `JSON_OBJECT` `JSON_REMOVE` `JSON_REPLACE` `JSON_TYPE`
`JSON_VALUE` `LAST_DAY` `LEFT` `LENGTH` `LN` `LOG` `LOG10` `LOG2` `LOWER` `LPAD` `LTRIM` `MAX`
`MD5` `MIN` `MINUTE` `MOD` `MONTH` `NULLIF` `POSITION` `POW` `POWER` `QUARTER` `RADIANS`
`REGEXP_INSTR` `REGEXP_LIKE` `REGEXP_REPLACE` `REGEXP_SUBSTR` `REPEAT` `REPLACE` `REVERSE` `RIGHT`
`ROUND` `RPAD` `RTRIM` `SECOND` `SHA1` `SIGN` `SIN` `SOUNDEX` `SPACE` `SQRT` `SUBSTR` `SUBSTRING`
`SUM` `TAN` `TIME` `TIMESTAMP` `TIMESTAMPADD` `TIMESTAMPDIFF` `TO_BASE64` `TRIM` `TRUNCATE`
`UPPER` `YEAR`

### 8.2 Refused — Calcite has no function of this name (33)

`ADDDATE` `CONV` `CURDATE` `CURTIME` `DATE_FORMAT` `DAY` `ELT` `FIELD` `FORMAT` `FROM_DAYS`
`FROM_UNIXTIME` `ISNULL` `LCASE` `LOCATE` `MAKEDATE` `MICROSECOND` `NOW` `OCT` `ORD` `SEC_TO_TIME`
`SHA2` `STR_TO_DATE` `SUBDATE` `TIME_FORMAT` `TIME_TO_SEC` `TO_DAYS` `UCASE` `UNHEX`
`UNIX_TIMESTAMP` `UUID` `WEEKDAY` `WEEKOFYEAR` `YEARWEEK`

### 8.3 Refused — runs, and returns something MySQL does not (26)

Refused precisely because they would otherwise answer the query with a wrong value and report
nothing.

| Function | What it does instead |
|---|---|
| `DATE_ADD` | **ignores the interval unit** and adds the quantity as days: `INTERVAL 2 MONTH` over `2024-01-01` gives `2024-01-03`, `INTERVAL 1 YEAR` gives `2024-01-02`, `INTERVAL 5 HOUR` gives `2024-01-06` and drops the time. Only `DAY` and `WEEK` are right. |
| `DATE_SUB` | the same, subtracting: `INTERVAL 2 MONTH` over `2024-03-01` gives `2024-02-28`. |
| `STDDEV_POP`, `STDDEV_SAMP`, `VAR_POP`, `VAR_SAMP` | keep the integer type of their input — over 1 and 2 `STDDEV_POP` gives `0`, not `0.5` |
| `STDDEV`, `VARIANCE` | the same, and wrong a second way the type hides: Calcite declares both the **sample** variant where MySQL's are the **population** ones. See the note below |
| `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` | evaluated in the proxy's time zone, not the database's |
| `RAND` | drawn from the proxy's generator, not the database's |
| `GREATEST`, `LEAST` | `GREATEST(1, NULL)` gives `1`, not `NULL`; wrong on ordinary nullable columns |
| `STRCMP` | **sign inverted** — `STRCMP('a','b')` gives `1`, not `-1`, so an `ORDER BY` on it runs backwards |
| `HEX` | hexes the digits of a number, not its value: `HEX(255)` gives `323535`, not `FF`. `HEX` of a string agrees |
| `FROM_BASE64` | returns the bytes, not the text |
| `JSON_INSERT`, `JSON_SET` | write an added number as a string |
| `JSON_PRETTY` | does not indent, which is the only reason to call it |
| `JSON_STORAGE_SIZE` | different size entirely |
| `DAYNAME` | `Tue`, not `Tuesday` |
| `MONTHNAME` | `Jan`, not `January` |
| `PI` | full double precision, not MySQL's 6 decimal places |
| `WEEK` | does not count weeks in MySQL's default mode 0 |
| `IFNULL` | fails on some column-type mixes and works on others; refused wholesale because the check cannot see column types. **Use `COALESCE`**, which agrees with MySQL on every case |

**Replacements.** `DATE_ADD(d, INTERVAL n u)` → `d + INTERVAL n u`, and `DATE_SUB` →
`d - INTERVAL n u`; the infix forms are correct for every unit. `TIMESTAMPADD(u, n, d)` is also
correct and supported. `IFNULL` → `COALESCE`.

### 8.4 Refused — wrong signature or not implemented (2)

- `DATEDIFF` — Calcite takes the unit first, as `DATEDIFF(DAY, <DATE>, <DATE>)`, and that form then
  fails at code generation.
- `SUBSTRING_INDEX` — declared, but refuses every argument spelling including an explicit `CAST`.

### 8.5 Refused by argument form (16)

These work on a date, time or timestamp **value** but are refused when an argument is a **string
written out in the query**. MySQL converts such a string; Calcite throws on it.

`DATE` `DAYOFMONTH` `DAYOFWEEK` `DAYOFYEAR` `EXTRACT` `HOUR` `LAST_DAY` `MINUTE` `MONTH` `QUARTER`
`SECOND` `TIME` `TIMESTAMP` `TIMESTAMPADD` `TIMESTAMPDIFF` `YEAR`

A string that arrives some other way — from `CONCAT`, or from a `VARCHAR` column — is not caught
here and still fails inside Calcite, as a fault rather than a refusal. Catching it needs the column
types, which this check does not have. Both forms are held as cases in `error.json`.

### 8.6 Refused — `AVG` over a window

**Refused (shape) — `AVG(...) OVER (...)`.**

```sql
select id, avg(char_length(email)) over () a from t_accounts;
-- Unsupported SQL operation: function AVG over a window is not supported in ENCRYPT_IN_PROXY mode.
```

`AVG` is on the allowlist only because the proxy rewrites it: Calcite gives
`AVG` the type of its argument, so over 1 and 2 it answers 1 where MySQL answers 1.5. That rewrite
does not reach inside a window, so a windowed `AVG` left to run would answer with Calcite's
semantics and report nothing. Use it as a plain aggregate.

**Other window functions read the decrypted value.** This section used to say that every window
function other than `AVG` read the cipher text: `lag(email)` returning it, `sum(char_length(email))`
measuring it and `row_number() over (order by email)` numbering in its order. Checked again in
November 2026 over `t_users.username`, at both `ROW` and `VALUE` grain, `LAG`, `SUM(CHAR_LENGTH(...))`
and `MAX` over a partition, and `ROW_NUMBER` ordered by the column, all answered from the decrypted
values. The harness cases that had shown cipher text read `t_accounts.email`, a plain column that an
`UPDATE` had filled with cipher text (the database proxy's fixed issues, §2.29). An ordering inside a
window compares text under the column's collation, as the rest of the statement does (§10).

A windowed call still reaches the parser as an analytic expression rather than a function, so the
allowlist check above never sees it. Only `AVG` is picked up. Any other function used over a window
runs in Calcite unchecked, including the 61 of §8.2 to §8.4 that are refused in every other position.

### 8.7 Refused — `MATCH … AGAINST` over an encrypted column

**Refused (shape) — a full-text search that names an encrypted column**, wherever it stands: in the
where clause, the select list or `ORDER BY`, in a subquery or a `UNION`. A full-text index on an
encrypted column indexes its cipher text, in which no word of the value can be found, and the proxy has
no full-text search of its own. A column counts as encrypted when a table the statement names has an
encrypted column of its name. A search over plain columns only is passed to MySQL, as before.

```sql
select id from t_users where match(address) against('Main');
-- Unsupported SQL operation: MATCH ... AGAINST over an encrypted column, such as `address`, is not
-- supported in ENCRYPT_IN_PROXY mode: MySQL's full-text index holds the column's cipher text, in which
-- no word of the value can be found.
```

Magento's admin grids search their copies of names and addresses this way, so a grid whose copies are
encrypted cannot be searched by keyword. Until November 2026 such a statement was passed to MySQL as
written, which found no row (the database proxy's fixed issues, §2.76).

## 9. Operators and expressions — EIP

Everything in this section is **EIP only**. Under EID the statement is answered by MySQL, which has
the type names and the operators below, so none of it applies.

- **Refused (shape) — `CAST(… AS SIGNED)` and `CAST(… AS UNSIGNED)`.** These are how MySQL spells
  an integer in a `CAST`, and the in-proxy evaluator has neither name.

  ```sql
  select id, email, CAST('12' AS SIGNED) c from t_accounts where id = 1;
  -- Unsupported SQL operation: CAST to SIGNED.
  select id, email, CAST('12' AS UNSIGNED) c from t_accounts where id = 1;
  -- Unsupported SQL operation: CAST to UNSIGNED.
  ```

  Use `CAST(… AS DECIMAL)` or `CAST(… AS CHAR)`, which both engines have. A cast to `CHAR` keeps the
  whole value, as in MySQL; until November 2026 the proxy kept only its first character (the database
  proxy's fixed issues, §2.37).

- **Dates and times are computed to the millisecond, a column read as it stands keeps its
  microseconds, and a `TIME` beyond a single day is refused.** Calcite holds a time to the millisecond.
  Since December 2026 a column a statement reads as it stands, selected, chosen by `MAX` or `MIN`, or
  read through a derived table, comes back to the microsecond as MySQL stores it, unless another value
  of the column falls in the same millisecond and no other column of the row tells the two apart. A
  time the statement computes keeps its milliseconds, and one converted to text loses its fraction;
  values in one millisecond compare, sort and group as equal; and a `TIME` outside `00:00:00` to
  `23:59:59.999` is refused, where MySQL holds up to 838 hours either side of zero (§11 #62).

  ```sql
  select id, d6 from t where email like '%';                      -- 2024-01-02 10:11:12.123456, as MySQL
  select d6 + interval 1 second from t where email like '%';      -- 2024-01-02 10:11:13.123, MySQL .123456
  select tw from t where email like '%';                          -- refused for a TIME of -01:02:03
  ```

- **Integers are computed in 64 bits, as MySQL computes them, and a result beyond 64 bits is refused
  with MySQL's error.** Since December 2026, a statement the proxy evaluates adds, subtracts,
  multiplies and divides integers as `BIGINT`s whatever their columns are declared, and answers
  error 1690, `BIGINT value is out of range`, where the result does not fit, as MySQL does. Until then
  an `INT` was computed in 32 bits and wrapped around, and an unsigned value beyond the signed range
  was read as a negative one (§11 #61).

  ```sql
  select id, i + 1 from t where email like '%';   -- 2147483648 for an INT of 2147483647
  select big + 2 from t where email like '%';     -- ERROR 1690 (22003) for a BIGINT of 9223372036854775806
  ```

Forms that MySQL answers but that throw inside the proxy, each held as a runnable case in
`proxy/frontend/dialect/mysql/src/test/resources/xq/sql/error.json` under an `eip-` name. These are
faults rather than limitations: the set is meant to shrink as they are fixed.

| Form | What happens | Works instead |
|---|---|---|
| `DIV`, `^`, `<<`, `>>` | Calcite does not parse them; the caller gets a parser dump | — |

## 10. Collation and comparison — EIP

The proxy compares, sorts and groups each column's text by that column's collation: an encrypted column's
is the one it had before it was encrypted, its `plainCollation`, and a plain column's its own (the database
proxy's fixed issues, §2.36, §2.38 and §2.48). A column that was `utf8mb4_0900_ai_ci` compares case- and
accent-insensitively in the proxy as it does in MySQL. Two values of different collations are compared as
MySQL compares them: a column's collation wins over a literal's, a `_bin` collation over another of its
character set, and `utf8mb4` over another character set, and two other column collations, such as
`utf8mb4_0900_ai_ci` and `utf8mb4_unicode_520_ci`, are refused with MySQL's error 1267, `Illegal mix of
collations`. That holds
for equality and ranges, `IN` lists and subqueries, join conditions, `LIKE`, `POSITION`, `INSTR`,
`FIND_IN_SET`, `ORDER BY`, `GROUP BY`, `DISTINCT`, `MIN`, `MAX` and `COUNT(DISTINCT)`.

A value written with a `COLLATE` clause is compared under the collation it names instead, as in MySQL,
where an explicit collation takes precedence over a column's. Nextcloud searches this way, with
`displayname COLLATE utf8mb4_general_ci LIKE '%ali%'`, to ignore case in a `utf8mb4_bin` column. This
holds in comparisons, `LIKE`, `POSITION`, `INSTR` and `FIND_IN_SET`, and for an `ORDER BY`, `GROUP BY`,
`MIN`, `MAX` or `COUNT(DISTINCT)` of the expression the clause is written on. `POSITION` and `INSTR`
search under the searched text's collation, as MySQL's do, whatever collation the substring names. Until
November 2026 such a statement was refused or failed (the database proxy's fixed issues, §2.42).

A `COLLATE` clause is carried through the functions that return text made from their arguments, such as
`LOWER`, `CONCAT` and `CASE`, and into an `IN`, `ANY` or `ALL` subquery compared with the value it is
written on. A window partitions and orders under the collation, a windowed text `MIN` or `MAX` takes the
collation's least or greatest value, and a `GROUP BY … WITH ROLLUP` groups under it and shows null for
the text a row rolls up. A binary collation that pads spaces, as `utf8mb4_bin` does, ignores trailing
spaces in comparisons and groups, and a case-sensitive one, such as `utf8mb4_0900_as_cs`, sorts by letter,
then accent, then case. Until November 2026 all of these compared text code unit by code unit (the
database proxy's fixed issues, §2.43). What still differs:

- **`GROUP_CONCAT(DISTINCT …)` of text** is refused under a collation that folds case or accents:
  MySQL keeps the first of each set of equal values and orders what is left by the collation, which the
  proxy's aggregate cannot. Under a binary collation it is answered, and refused when it reaches a value
  it would answer differently: one ending in a space or a control character under a collation that pads
  spaces, as `utf8mb4_bin` does, which MySQL equates with or orders before the same value without it,
  and one holding a character past `U+FFFF`, which MySQL orders after `U+E000` to `U+FFFF`. Until
  November 2026 those were answered (the database proxy's fixed issues, §2.49).
- **Other functions that compare text** are refused rather than answered: `LOCATE`, `FIELD`, `STRCMP`,
  `LEAST` and `GREATEST` (§8), and `UNION` over an encrypted table.
- **Rows the collation finds equal** sort in the order the proxy read them. MySQL leaves that order
  undefined, and its order does not always agree.
- **Other collations are refused.** The proxy compares text by the weights MySQL 8.4 gives each
  character, taken from MySQL itself, and answers as MySQL does, in every script, under
  `utf8mb4_0900_ai_ci`, `utf8mb4_0900_as_ci`, `utf8mb4_0900_as_cs`, `utf8mb4_0900_bin`, `utf8mb4_bin`,
  `utf8mb4_general_ci`, `utf8mb4_unicode_ci`, `utf8mb4_unicode_520_ci`, `binary` and the `utf8mb3`
  collations of the same names (the database proxy's fixed issues, §2.47). It refuses to start with an
  encrypted column whose `plainCollation` is any other, such as `utf8mb4_sv_0900_ai_ci` or
  `latin1_swedish_ci`, and refuses a statement it evaluates that compares, sorts or groups text under
  one: a plain column's, or one a `COLLATE` clause names. Text under one that a statement only reads is
  answered. Until November 2026 the proxy compared such text without the language's rules, or by an
  approximation of the collation, and only warned at startup (§2.49).
- **A literal takes the collation of the client's connection**, as in MySQL: the one the client named as
  it connected, or set with `SET NAMES`, `SET character_set_connection` or `SET collation_connection`,
  which the proxy sets on its own connections to MySQL for the session's statements. A session under a
  collation the proxy does not follow exactly, such as `latin1_swedish_ci`, has a statement the proxy
  evaluates refused where it compares two literals. Until November 2026 a literal took the collation of
  the proxy's own connections, `utf8mb4_0900_ai_ci` by default, whatever the client set (§11 #15, §2.50).
  `SET CHARACTER SET` gives the connection the database's collation, and `SELECT @@collation_connection`
  answers the session's, since §2.55.
- **Refusals name one pair.** An `IN` list or `BETWEEN` whose values hold collations MySQL will not
  choose between is refused with error 1267 for the first pair, where MySQL raises 1270 naming all of
  them. `MIN` or `MAX` of a value combined from two such collations, as `CONCAT` of one column of each
  is, is refused with error 1267 as MySQL refuses it since November 2026 (§2.49).

**EID does not carry this.** `EncryptInDatabaseExpression.decrypt` wraps the decrypted value in
`CONVERT(… USING <plainCharset>) COLLATE <plainCollation>`, so MySQL's comparison semantics are
preserved through the rewrite.

## 11. Silent issues, in full

Every case where the proxy answers and the answer is not MySQL's.  

| # | Silent issue | Mode | Expressible as a query |
|---|---|---|---|
| 1 | ~~**Collation is ignored at run time**~~ — fixed in November 2026: text is compared, sorted and grouped by the encrypted columns' `plainCollation` (the database proxy's fixed issues, §2.36). What still differs is #11 | EIP | — |
| 2 | ~~**A window function reads the cipher text**~~ — not reproduced in November 2026 at `ROW` or `VALUE` grain; the cases that showed it read a column filled by #8 (§8.6) | EIP | — |
| 3 | ~~**Eligibility rules enforced only when the configuration is generated**~~ — fixed in November 2026: startup refuses an encrypted column with a default, a foreign key, a prefix or fulltext index, or a generation (the database proxy's fixed issues, §2.39) | both | — |
| 4 | ~~**Permitted but unsafe database objects**~~ — refused since November 2026: the proxy does not start while a view, trigger, generated column, check constraint, functional index, stored procedure or event reads an encrypted column, unless a person has reviewed it and listed it under the column's `reviewedReaders` (§2.1; the database proxy's fixed issues, §2.51). Since December 2026 a view that only selects the column unchanged is decrypted instead, once the column lists it under `viewColumns` (§2.1; fixed issues, §2.141). An object the proxy's database user cannot see is not found | both | — |
| 5 | ~~**An uncorrelated aggregate subquery is evaluated twice**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.35) | EIP | — |
| 6 | ~~**A session without strict mode stores cipher text truncated**~~ — fixed in November 2026: a value whose cipher text does not fit its cipher column is refused with `Data too long for column`, in any `sql_mode` (the database proxy's fixed issues, §2.32). A value that fits is #10 | EIP (EID not checked) | — |
| 7 | ~~**A value that cannot be decrypted is returned as its cipher text**~~ — fixed in November 2026: the statement fails, unless XQ refused the key as revoked, forbidden or blocked by a policy and the encryptor's `error-response` sets a marker for that (the database proxy's fixed issues, §2.31). A key XQ does not find, as an expired one is, was answered as `(not-found)` under `translate` until December 2026, and fails the statement since (§2.99) | EIP | — |
| 8 | ~~**An UPDATE or INSERT copying another table's encrypted column through a subquery stores its cipher text**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.29 and §2.30) | EIP | — |
| 9 | ~~**A subquery evaluated in the proxy can lose or misapply a filter**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.34). The join of nested derived tables listed with it was collation, #1 | EIP | — |
| 10 | ~~**A value longer than its column is stored whole when its cipher text fits**~~ — fixed in November 2026: a value longer than the type the application declared, which the encrypt configuration records as `plainDataType` and `plainSize`, is refused with `Data too long for column`, in any `sql_mode`, as a value too long for the cipher column is (the database proxy's fixed issues, §2.45). Spaces, tabs and line breaks past the length are cut, as MySQL cuts them, and a `CHAR` value is stored without its trailing spaces, as MySQL reads one back (§2.46). A column configured without them was not checked, and the proxy only warned of it, until the proxy refused to start with one (§2.54); the configuration UI writes them since delta-portal `28670dfa` | both | — |
| 11 | ~~**Text is compared under a collation other than its own**~~ — fixed in November 2026, as far as the proxy can tell a value's collation. The `utf8mb4` and `utf8mb3` collations without a language in their name are followed by MySQL's own weights (the database proxy's fixed issues, §2.47); each column is compared under its own collation, with MySQL's error 1267 where MySQL refuses a mix (§2.48), and so is each column of a derived table or a common table expression, and text a derived table MySQL computes builds from its columns (§2.49). The proxy refuses to start with an encrypted column under any other collation, and refuses a statement that compares, sorts or groups text under one (§2.49). Since then each select item of a derived table MySQL computes holds the collation MySQL derives for it, and a cast to `CHAR` the connection's (§2.52). A select item of a derived table MySQL computes from a column of a table outside the statement's database held the statement's collation until such a table was refused (§2.56). `GROUP_CONCAT(DISTINCT …)` under a binary collation is answered except on the values it would get wrong, which it refuses (§10). Windows, rollups, `COLLATE` inside an expression, padded binary and case-sensitive collations compared text code unit by code unit until November 2026 (§2.43) | EIP | — |
| 12 | ~~**A default or a generation on an encrypted column is dropped by `CREATE TABLE`**~~ — fixed in November 2026: `CREATE TABLE` and `ALTER TABLE` refuse a default other than `NULL`, a generation, `ON UPDATE`, `AUTO_INCREMENT`, a key or a check on an encrypted column (the database proxy's fixed issues, §2.40) | EIP (EID not checked) | — |
| 13 | ~~**`NOT NULL`, `COMMENT` and `INVISIBLE` on an encrypted column are dropped by `CREATE TABLE`**~~ — fixed in November 2026: `NOT NULL` and a comment are kept, the proxy refuses a NULL for a `NOT NULL` encrypted column with MySQL's error 1048, and `INVISIBLE` is refused (the database proxy's fixed issues, §2.41) | EIP (EID not checked) | — |
| 14 | ~~**Two selected columns of the same name come back with the second renamed**~~ — fixed in November 2026: `u.id` and `a.id` of a left join answered as `id` and `id0`, where MySQL answers `id` twice (the database proxy's fixed issues, §2.44) | EIP | — |
| 15 | ~~**A literal takes the collation of the proxy's connections, not the one the client set**~~ — fixed in November 2026: the collation a client gives its connection, as it connects or with `SET NAMES … COLLATE`, `SET NAMES` or `SET collation_connection`, is set on the proxy's connections to MySQL for the session's statements, and a literal in a statement the proxy evaluates takes it (the database proxy's fixed issues, §2.50). Until then, after `SET NAMES utf8mb4 COLLATE utf8mb4_bin`, `select 'a' = 'A'` answered 1, where MySQL answers 0 | both | — |
| 16 | ~~**A position after `*` in `ORDER BY` or `GROUP BY` counts a hidden column**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.53). Until then `SELECT * … ORDER BY 2`, in a statement the proxy evaluates, sorted by the first column, and `ORDER BY 1` by the order rows were loaded in | EIP | yes |
| 17 | ~~**A session variable other than `sql_mode` is dropped**~~ — fixed in November 2026: each variable a session sets is run on MySQL as the session sets it, and the value MySQL took is set on each connection the session's statements run on (§1.3; the database proxy's fixed issues, §2.55). Until then `SET time_zone = '+05:00'` left `NOW()` in the server's zone, `SET group_concat_max_len = 4` left `GROUP_CONCAT` whole and `SET div_precision_increment = 8` left `1/3` at `0.3333`; `SET transaction_isolation` was dropped; and a value MySQL refuses, such as `SET time_zone = 'Mars/Base'`, was accepted | both | — |
| 18 | ~~**`SELECT @@name` answers a fixed value**~~ — fixed in November 2026: MySQL answers it for the session, and the proxy answers the variables it keeps from the session (§1.3, §2.55). Until then `@@collation_connection` was `utf8mb4_unicode_ci`, `@@SESSION.sql_mode` the strict default and `@@autocommit` `1`, whatever the session set, and `@@collation_server` and `@@collation_database` were `utf8mb4_unicode_ci` whatever the server's | both | — |
| 19 | ~~**A statement naming a table of another database the proxy serves reads its encrypted columns as cipher text and writes them as plain text**~~ — refused since November 2026 (§1.3, §2.56): the proxy applies the session's database's rules to every table a statement names | both | — |
| 20 | ~~**A user variable a statement sets stays on the pooled connection it ran on**~~ — fixed in November 2026 (§1.3, the database proxy's fixed issues, §2.57): a later statement of the session might not find it, and another session's might. A statement that sets each user variable it uses with `:=` is answered, and its variables cleared from the connection after it; one that reads a user variable another statement would have set is refused. `SET @x` was already refused, as an unknown system variable. Since §2.62 a user variable a session sets with `SET` holds for the session | both | — |
| 21 | ~~**A statement the proxy evaluates does not cut `GROUP_CONCAT` at `group_concat_max_len`, and ignores the session settings it does not follow**~~ — fixed in November 2026: `GROUP_CONCAT` is cut there, 1024 bytes by default, and a statement is refused while the session holds a setting it does not follow, such as `div_precision_increment` or `sql_select_limit` (§1.3, §2.58). Until then a `GROUP_CONCAT` longer than 1024 bytes was answered whole, under any session | EIP | — |
| 22 | ~~**A `SET`, `SHOW` or table-less `SELECT` that MySQL refuses is answered**~~ — fixed in November 2026: MySQL's error reaches the client (§1.3, the database proxy's fixed issues, §2.59). Until then `SET time_zone = 'Mars/Base'` was answered as done, `SELECT nosuch_fn(1)` with `1` and an unknown `SHOW` with one row holding `1` | both | — |
| 23 | ~~**A computed column a statement the proxy evaluates selects without an alias is named `EXPR$0`**~~ — fixed in November 2026: it is named as MySQL names it, by its text as written (the database proxy's fixed issues, §2.60). A computed item of a derived table or a common table expression written without an alias and read through `*` is refused, asking for an alias. Until then `select count(*) from t_users` answered its column as `EXPR$0`, where MySQL names it `count(*)` | EIP | — |
| 24 | ~~**A table's columns read through `t.*` after another select item come in another order**~~ — fixed in November 2026 (§2.61). Until then `select substring(u.username, 1, 4), u.*` answered `username` before `id`, where MySQL answers the table's order | EIP | — |
| 25 | ~~**A connection a session set `foreign_key_checks` or `unique_checks` on goes back to the pool with them off**~~ — fixed in November 2026: a connection is set back to the value it held before the session first set the variable (§1.3, the database proxy's fixed issues, §2.63). Since §2.55 the proxy set it back with `SET foreign_key_checks = DEFAULT`, which MySQL takes as `0`, so a later session given that connection wrote without foreign key checks, and `SET foreign_key_checks = 0` from a migration was enough to leave one connection so | both | — |
| 26 | ~~**A session variable set in capitals, such as `SET SQL_MODE = 'PIPES_AS_CONCAT'`, escapes the checks of a statement the proxy evaluates**~~ — fixed in November 2026: a variable is recorded by its name in lower case (§1.3, §2.64). Until then `SQL_MODE` and `sql_mode` were recorded apart, replayed in no set order, and the checks of §2.58 read only `sql_mode` and `group_concat_max_len` as so written | both | — |
| 27 | ~~**A `SET` that assigns one variable twice runs only its last assignment**~~ — fixed in November 2026: each assignment runs as the client wrote it, in its order (§1.3, §2.64). Until then `SET sql_mode = 'ANSI', sql_mode = CONCAT(@@sql_mode, ',NO_ZERO_DATE')` ran as its second assignment alone, against the session's earlier `sql_mode` | both | — |
| 28 | ~~**`SET GLOBAL` and `SET PERSIST` are not applied as MySQL applies them**~~ — refused since November 2026 (§1.3, §2.65). Until then `b` in `SET GLOBAL a = 1, b = 2` was set for the session only, `SET PERSIST` was taken for a session variable, a global variable set before the session used a database was dropped, and a global value set on MySQL did not reach the proxy's pooled connections | both | — |
| 29 | ~~**A named lock a session takes stays on the pooled connection it was taken on**~~ — fixed in November 2026: a session that calls `GET_LOCK` keeps its connections until it ends, and they go back to the pool with their named locks released (§1.3, the database proxy's fixed issues, §2.67). Until then a lock a session left taken as it ended stayed on its pooled connection, where MySQL releases it, so fresh sessions found it taken and a session later given that connection took it on top; and `RELEASE_LOCK` run on another connection than the one holding the lock answers `0` and leaves it taken | both | — |
| 30 | ~~**A reset of the connection keeps the session's variables**~~ — fixed in November 2026: `COM_RESET_CONNECTION` forgets the variables and user variables the session set, releases its named locks, and gives it the server's global character sets and collation, as MySQL does (§1.3, §2.68). Until then only the transaction was rolled back | both | — |
| 31 | ~~**A table named with a system schema, such as `mysql.user`, is read in the application's own schema**~~ — fixed in November 2026: the schema is kept (the database proxy's fixed issues, §2.71). Until then the proxy removed it, as it removes the logical database's name, so `mysql.user` read an application table named `user` where there was one, and `DESCRIBE information_schema.COLLATION_CHARACTER_SET_APPLICABILITY` failed | both | — |
| 32 | ~~**`TRIM` of an encrypted column is the cipher text trimmed**~~ — fixed in November 2026: a statement with `TRIM`, `EXTRACT`, `CONVERT(… USING …)`, a `->` path or a JSON function over an encrypted column is evaluated in the proxy, or refused where Calcite cannot (the database proxy's fixed issues, §2.72). Until then the parser's own expressions for these were not searched for columns, so `select trim(address) from t_users` answered the cipher text, `where trim(address) = '…'` found no row, `order by trim(address)` sorted by cipher text, Magento's customer grid held its customers' addresses as cipher text, and `JSON_ARRAYAGG(address)` put cipher text in the document | EIP | `select trim(address) from t_users` |
| 33 | ~~**`SHOW TABLES LIKE` names its column without the pattern**~~ — fixed in November 2026: the column is named as MySQL names it, `Tables_in_shop (order%)` (§2.74). Until then the pattern was left out, so a client reading the column by MySQL's name found nothing | both | `show tables like 't_%'` |
| 34 | ~~**A full-text search of an encrypted column searches its cipher text**~~ — refused since November 2026 (§8.7, the database proxy's fixed issues, §2.76). Until then `MATCH (address) AGAINST ('Main')` was passed to MySQL, which with a full-text index on the column found no row, without an error | EIP | `select id from t_users where match(address) against('Main')` |
| 35 | ~~**`INSERT … SELECT` over encrypted columns is refused**~~ — answered since November 2026: the proxy answers the select and inserts its rows as literals (§4, the database proxy's fixed issues, §2.77). Until then Magento could not take an order with its order addresses encrypted, since each order refreshes its admin grid this way | EIP | `insert into t_departments (dept_name) select username from t_users where id = 1` |
| 36 | ~~**An encrypted column is described by its cipher column's type**~~ — fixed in November 2026: `information_schema.COLUMNS`, `SHOW [FULL] COLUMNS`, `DESCRIBE` and `SHOW CREATE TABLE` describe it by the type, length, character set and collation the application declared, and a query that would group, filter or sort by its cipher column's type is refused (§3.3, the database proxy's fixed issues, §2.78). Until then they answered `varchar(1476)` `latin1_bin` for a column declared `varchar(255)` `utf8mb4`, and Magento's `bin/magento setup:upgrade`, which every deploy runs, failed with `Unsupported SQL operation: MODIFY of encrypted column city` | both | `select column_type from information_schema.columns where table_schema = database() and table_name = 't_users' and column_name = 'username'` |
| 37 | ~~**A read of the client's character sets in a statement MySQL runs answers the proxy's connection's**~~ — fixed in November 2026 for a `SET`, which reads the session's values, and refused for any other statement while the proxy's connection holds another value (§1.3, the database proxy's fixed issues, §2.80). Until then, for a client writing in `latin1`, `SET @saved_cs_client = @@character_set_client`, which a dump made by `mysqldump` writes before each table, saved `utf8mb4`, the restore after the table left the session in `utf8mb4`, and `select concat(@@character_set_client, '')` answered `utf8mb4` | both | `select concat(@@character_set_client, '')` |
| 38 | ~~**The locks `LOCK TABLES` takes stay on the pooled connection it ran on**~~ — fixed in November 2026: a session keeps its connections from `LOCK TABLES` until `UNLOCK TABLES`, and they are unlocked before they go back to the pool (§1.3, the database proxy's fixed issues, §2.83). Until then the session's next statements could run on another connection, without the locks, so `LOCK TABLES … WRITE` kept no other session out; its `UNLOCK TABLES` could run on another connection and leave them taken; and another session given the connection was refused with `Table 'x' was not locked with LOCK TABLES` | both | — |
| 39 | ~~**A value an update writes to an encrypted column is cut at its first colon**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.89). An update writes the row's key locator, a colon and the value, and an encrypted column that held no value was written without a locator, so a colon of the value's own was read as the end of one: where the row's key was cached, `UPDATE data_source SET basic_auth_user = 'ops:x'` stored `x`; otherwise the update failed with `{Error.NotFound}`, as Grafana's `mysql:3306` did | EIP | — |
| 40 | ~~**An encrypted column named `user`, `uid`, `level`, `day`, `rowid` or `sysdate` is written as plain text and read as cipher text**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.90). The binder left a column of such a name unbound, taking it for an Oracle pseudo column, so the encrypt rule did not see that it belonged to an encrypted table: Grafana's `data_source.user` was stored as plain text | both | — |
| 41 | ~~**A decimal column read in the proxy loses its fraction wherever an expression is typed as the column**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.93). A decimal column loaded for a statement the proxy evaluates was typed `DECIMAL(19, 0)`, whatever its scale, and Calcite cast a value to that type wherever an expression took the column's type: `COALESCE(balance, 0)` answered `123` for `123.45` and `12000` for `12000.00`, a `CASE` choosing the column cut it the same way, and `COALESCE(SUM(balance), 0)` failed. A column is now typed with the scale of its values | EIP | `select id, coalesce(balance, 0) from t_accounts where email like '%'` |
| 42 | ~~**Two blank lines in a statement end it**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.92). JSQLParser reads three line feeds in a row as the end of a statement, and the proxy evaluated what came before them: Grafana's user search, which writes two blank lines before its where clause, listed every user instead of those it searched for, and, without its join, was refused by the encrypt rule for a `LIKE` it did not see | EIP | `select id from t_users` + two blank lines + `where username like '%a%'` |
| 43 | ~~**A `CASE` writes a number it chooses at the scale of a decimal it could have chosen instead**~~ — fixed in November 2026 (the database proxy's fixed issues, §2.94). `CASE WHEN balance > 30000 THEN balance ELSE 0 END` answered `0.00` where MySQL answers `0`, and `ELSE 0.5` answered `0.50` where MySQL answers `0.5`: Calcite cast every result of a `CASE` to the `CASE`'s type, where MySQL writes the result it chose as that result is | EIP | `select case when balance > 30000 then balance else 0 end from t_accounts where email like '%'` |
| 44 | ~~**Grouping on an `IF` keeps apart numbers that differ only in scale**~~ — fixed in November 2026 (§2.94). `GROUP BY IF(id > 3, 0.00, 0)` answered two groups, `0` and `0.00`, where MySQL answers one, `0.00`, and `SELECT DISTINCT` kept both; `SUM(IF(balance > 90000, balance, 0))` answered `0` where MySQL answers `0.00`, and `IF(…) + 1` answered `1` for `1.00`. Calcite leaves the results of an `IF` as they are, and Java tells `0` from `0.00` where Calcite groups values | EIP | `select if(id > 3, 0.00, 0) as k, count(*) from t_accounts where email like '%' group by k` |
| 45 | ~~**A number turned into text is written as Java writes it**~~ — fixed in November 2026 (§2.95). `CONCAT('x', balance / 100000)` answered `x.120000` where MySQL answers `x0.120000`, `CONCAT(username, ' ', 0.5)` wrote `.5`, and a double was written `12000.0`, `0E0` or `1.0E20` where MySQL writes `12000`, `0` and `1e20`: Calcite writes a decimal below 1 without its leading zero and a double as Java does | EIP | `select concat('x', balance / 100000) from t_accounts where email like '%'` |
| 46 | ~~**A column named in other capitals than its table's is compared as cipher text**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.116). MySQL compares column names without case, and a statement the proxy evaluated matched them as written: with `email` encrypted, `WHERE EMAIL = 'a@b.test'` found no row, `WHERE EMAIL IS NULL` counted none and `DELETE … WHERE EMAIL = …` deleted nothing, as MySQL compared the value with the column's cipher text | EIP | `select count(*) from t_users where USERNAME is null` |
| 47 | ~~**`SHOW TABLES`, `SHOW DATABASES` and the routine `SHOW` statements answered from the proxy's metadata**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.119). `SHOW FULL TABLES WHERE Table_type = 'VIEW'` listed every table, `Table_type` read `TABLE` where MySQL reads `BASE TABLE`, `SHOW DATABASES WHERE …` listed every database, and `SHOW FUNCTION STATUS` and `SHOW PROCEDURE STATUS` answered no rows whatever routines the databases held. They are now answered by MySQL, or filtered by it | both | — |
| 48 | ~~**`USER()` answered the proxy's own MySQL account**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.120). `SELECT USER()`, `SESSION_USER()` and `SYSTEM_USER()` answered the account the proxy signs in to MySQL with and the proxy's host. A statement now answers the client's own | both | — |
| 49 | **A view, trigger, stored routine or event that calls `USER()` or `CURRENT_USER` answers the proxy's MySQL account, and so does `CURRENT_USER` in a statement MySQL answers** — kept by decision in December 2026 (§1.3). `CURRENT_USER` agrees with the privileges MySQL reports, which a client reading its own, as Magento's installer does, compares it with. Such an object runs on the proxy's connection to MySQL, so an audit trigger recording `USER()` records the proxy's account and host where a client connected to MySQL would record its own, and an object created through the proxy has the proxy's account as its `DEFINER`. Where the console sets up the proxy's users, each signs in to MySQL under its own name, and only the host differs | both | — |
| 50 | ~~**A column read from a derived table, a view or a common table expression was labelled as written**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.121). MySQL labels such a column by its name in the table it reads from, where it merges that table into the statement: `SELECT d.EMAIL FROM (SELECT email FROM customer) d` is labelled `email`. The proxy labelled it `EMAIL` | both | — |
| 51 | ~~**An encrypted column a derived table or a common table expression renamed was returned as cipher text**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.122). `SELECT x.E FROM (SELECT email AS e FROM customer) x`, and a common table expression's column list in any capitals, returned the stored value | EIP | — |
| 52 | ~~**Ordering on an encrypted column read through a derived table or a common table expression ordered the cipher text**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.122). `SELECT d.email FROM (SELECT email FROM customer) d ORDER BY d.email LIMIT 3` returned the wrong rows | EIP | — |
| 53 | ~~**A `DATETIME` was described as a `TIMESTAMP`, and numbers and dates in the session's character set**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.123). MySQL Connector/J read a `DATETIME` with `getObject` as a `java.sql.Timestamp` rather than a `LocalDateTime`, and every string was flagged `UNSIGNED` | both | — |
| 54 | **A column a statement computes, or one a statement the proxy evaluates reads through a grouping or a sort, is not always described as MySQL describes it** — narrowed in December 2026 (the database proxy's fixed issues, §2.137 and §2.138). A column MySQL answers is described as MySQL described it, its type, length, flags, decimals and collation, converted to the character set the client reads its results in as MySQL converts it; an encrypted column as MySQL describes the column the application declared, `VARCHAR(255)` in `utf8mb4` with length 1020 where the cipher column gave 1508; and a column a statement the proxy evaluates reads from a table as MySQL defined it there, null on the side of an outer join that may have no row. Until then every column was described from JDBC's summary: a text column's length in characters, not bytes, most flags left out (keys, `BINARY`, `BLOB`, `ENUM`, `SET`), a `TINYINT(1)` 3 wide, which clients that read it as a boolean by its width read as a number, and, in a statement the proxy evaluates, no flags at all, a text column 0 long and a `DATETIME` as a `TIMESTAMP`. A column a statement the proxy evaluates computes takes the type MySQL gives it (§2.138), which decides the class a driver reads its value as: an integer is a `BIGINT`, a sum of integers a `DECIMAL`, a row's number or rank in a window a `BIGINT UNSIGNED`, and the least or greatest value of a column, a value a window takes from another row or a `CASE` choosing between one column and `NULL` the column's type; until then `LENGTH(email)` and `id + 1` were `INT`s, which Connector/J reads as an `Integer` where MySQL's `BIGINT` is a `Long`, and a sum an `INT` where MySQL's `DECIMAL` is a `BigDecimal`, 60 columns of the `correct` suite read as another class than MySQL's. What still differs: a column a statement the proxy evaluates computes does not always take MySQL's length, decimals or flags, a decimal average 21 long where MySQL gives 15, and 8 columns of the `correct` suite are still read as another class: an integer key of a `ROLLUP` is a `BIGINT` where MySQL gives an `INT`, a `NULLIF` MySQL groups by through a temporary table an `INT` where MySQL gives a `BIGINT`, a sum of integers inside an expression, `SUM(id > 10) * 2`, a `BIGINT` where MySQL gives a `DECIMAL`, `FLOOR(AVG(x))` a `DECIMAL` where MySQL gives a `BIGINT`, and the two lengths of an encrypted column the proxy answers from `information_schema.COLUMNS`, `CHARACTER_MAXIMUM_LENGTH` and `CHARACTER_OCTET_LENGTH`, text where MySQL gives numbers; the columns of an `information_schema` query the proxy answers itself, as it answers `information_schema.COLUMNS` in a database with encrypted columns, are described as `VARCHAR`s 20 long, shorter than a `COLUMN_TYPE` or a column's name can be, so a client that sizes a buffer by a column's length, as some ODBC applications do, can cut the value; a column such a statement reads keeps its table's key flags where MySQL, evaluating it through a temporary table, drops them; an integer a statement MySQL answers computes is described 21 wide where MySQL may give fewer, `id + 1` 12; under `character_set_results = NULL` a column in another character set than the client's, such as `latin1`, is named in the client's, which the proxy writes it in; and in EID an expression over an encrypted column is described as MySQL describes it over the decrypted bytes. The values are MySQL's in every case | both | — |
| 55 | ~~**An `INSERT` fired the table's `UPDATE` triggers**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.102). Every row inserted through the proxy fired the table's `AFTER UPDATE` trigger, so a trigger keeping an audit of updates wrote a row for each insert, and set a column declared `ON UPDATE CURRENT_TIMESTAMP`, where MySQL does neither on an insert | EIP | — |
| 56 | ~~**`LAST_INSERT_ID()` answered another session's id**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.103). A session's `SELECT LAST_INSERT_ID()` answered the id another session's insert had generated since, and a new session's answered an earlier session's rather than `0`, so `INSERT INTO child (parent_id) VALUES (LAST_INSERT_ID())` could link a row to another session's | both | — |
| 57 | ~~**`SCHEMATA` answered no row to a select without the schema name**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.112). `SELECT DEFAULT_COLLATION_NAME FROM INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME = ?`, which Gitea reads at each start, answered no row, and so did `SELECT count(*) FROM information_schema.SCHEMATA`, not even `0` | both | `select count(*) from information_schema.SCHEMATA` |
| 58 | ~~**`SHOW CREATE DATABASE` left out the database's character set and collation**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.114). It answered ``CREATE DATABASE `inventory`;``, where MySQL writes the database's default character set, collation and encryption, and left out the `IF NOT EXISTS` that `mysqldump --databases` asks for | both | — |
| 59 | ~~**A connection without a database read the user's database**~~ — fixed in December 2026 (the database proxy's fixed issues, §2.115). `SELECT DATABASE()` answered the user's database where MySQL answers `NULL`, `SHOW TABLES`, `SHOW TABLE STATUS`, `SHOW TRIGGERS` and `SHOW EVENTS` listed its objects where MySQL answers `1046 No database selected`, and `information_schema.TABLES WHERE TABLE_SCHEMA = DATABASE()` counted its tables. With a database or without, `SELECT DATABASE() AS d` was labelled `DATABASE()` and `SELECT VERSION()` `version()`, where MySQL labels a column by its alias or by the item as written | both | — |
| 60 | ~~**A statement naming its table with its database, on a connection without a database, read encrypted columns as cipher text**~~ — fixed in December 2026 (§1.3, the database proxy's fixed issues, §2.127). Connected without a database, `SELECT INFO_STRING FROM ofbiz_enc.CONTACT_MECH` returned the stored value, `UPPER(INFO_STRING)` upper-cased it, `WHERE INFO_STRING = '…'` and a join on it matched no row, and `UPDATE` and `DELETE` found by it changed none, though the same statements were answered in a session using the database. A `LIKE` on it was refused by the encrypt rule | EIP | `select username from ds_1.t_users where id = 1`, connected without a database |
| 61 | **Integers a statement the proxy evaluates computed wrapped around, unsigned ones beyond the signed range came back negative, and a `FLOAT` was computed in single precision** — narrowed in December 2026 (the database proxy's fixed issues, §2.138). The proxy computed a loaded `INT` in Java's 32 bits and wrapped around without an error: with `i` 2,147,483,647, `i + 1` answered −2,147,483,648 and `i * 2` −2, and over three rows `SUM(i)` answered 1,352,516,351 for 5,647,483,647 and `AVG(i)` 450,838,783.6667 for 1,882,494,549.0000. An `INT UNSIGNED` of 4,294,967,295 was read as −1, selected as it stands too, and a `BIGINT UNSIGNED` of 18,446,744,073,709,551,615 as well; a `BIGINT` result beyond 64 bits wrapped where MySQL refuses it with error 1690; and `f * 2` over a `FLOAT` of 0.1 answered 0.2 where MySQL, which computes a `FLOAT` as a `DOUBLE`, answers 0.20000000298023224. Integers are now computed in 64 bits, as MySQL computes them, a result beyond them is refused with MySQL's error 1690, `BIGINT value is out of range`, an unsigned value is read as it stands and a `FLOAT` is computed as a `DOUBLE`. What still differs: a sum of integers is computed in 64 bits where MySQL sums them as a decimal, so one beyond ±9,223,372,036,854,775,807 wraps | EIP | `select i + 1, sum(i) from t where email like '%'` over an `INT` of 2147483647 |
| 62 | **Fractional seconds were cut, or written without MySQL's trailing zeros** — narrowed in December 2026 (the database proxy's fixed issues, §2.139). A `TIME` with a fraction lost it in every statement, `TIME(3)` `10:11:12.500` answering `10:11:12`, and one outside a single day, `-01:02:03` or `100:00:00`, failed the statement with Connector/J's `invalid TIME value`: the proxy read a `TIME` as a `java.sql.Time`, a time of day without a fraction. A `DATETIME`, `TIMESTAMP` or `TIME` was written without the zeros MySQL pads its fraction with to the column's digits, `2024-01-02 10:11:12` for a `DATETIME(3)`'s `2024-01-02 10:11:12.000`, which a client parsing with a fixed format, as PHP's `Y-m-d H:i:s.v`, refuses. In a statement the proxy evaluates, a `DATETIME(6)` kept only its milliseconds, `.123456` answering `.123`, which an application saving the row back writes; a `TIME` read through a derived table answered `00:00:00`; and a string compared with a date and time or a time lost its fraction, so `d3 = '2024-01-02 10:11:12.5'` found no row. A `TIME` is now read as the duration MySQL holds, every date and time and time is written to its column's digits, and a statement the proxy evaluates gives back the value it read from a table to the microsecond, types a column with its digits as far as the milliseconds Calcite holds, and reads a compared string's fraction. What still differs, in a statement the proxy evaluates only: Calcite holds a time to the millisecond, so a time the statement computes, `d6 + INTERVAL 1 SECOND`, keeps three of a `DATETIME(6)`'s six digits; a time converted to text, `CAST(d3 AS CHAR)` or `COALESCE(d3, '2000-01-01')`, loses its fraction; two values of a column in the same millisecond compare, sort and group as one, and one read without a column telling its row apart, or chosen by `MAX` or `MIN`, comes back to the millisecond; `TIME` arithmetic past midnight wraps, `t + INTERVAL 1 SECOND` answering `00:00:00.999` for MySQL's `24:00:00.999`; and a `TIME` outside a single day is refused, `the TIME value '-01:02:03.250000' is outside the single day a statement the proxy evaluates can hold` | both | `select t3, d6 from t` over a `TIME(3)` of `10:11:12.5` and a `DATETIME(6)` of a whole second |
