# XQ Database Proxy — Recording who acted

The proxy registers and reads every key under its own XQ identity, the device its certificate names.
The XQ dashboard therefore shows the proxy behind every key and every read, even though most
applications act for a person who is signed in. With user attribution, the application names that
person in a comment on each statement it sends. The proxy reads the comment and records the person in
XQ.

## Contents

1. [What XQ shows](#1-what-xq-shows)
2. [Turn it on](#2-turn-it-on)
3. [The comment](#3-the-comment)
4. [Adding the comment in an application](#4-adding-the-comment-in-an-application)
5. [Privacy](#5-privacy)
6. [Limits](#6-limits)

---

## 1. What XQ shows

**Tags on new keys.** Each key the proxy makes for a new row is tagged with the person and the address,
for example `user:alice@example.com` and `client-ip:203.0.113.5`. The XQ dashboard shows the tags on
the key's communication, in the list and on its page, and the list can be filtered by tag. The tags
follow the labels the table's encryptor gives every key (`default-labels`, which the console's Key
titles and labels page or the XQ portal writes from a table's key labels). Keys made before attribution
was turned on keep the tags they had.

**Access summaries in the event log.** The proxy keeps keys for a while, so XQ sees few of the reads an
application makes, and none of who they were for. With summaries turned on, the proxy sends XQ's event
log one event a minute for each person, address, table and kind of access (read or write). Each event
says how many values of each column were read or written, and between when. A value read is one the
proxy decrypted for the person's statement, including one it decrypted only to compare or sort it; a
value written is one it encrypted for an `INSERT` or an `UPDATE`.

| Field | Holds |
| --- | --- |
| Action | `user_database_access` |
| Principal | The user followed by `(inherited)`, such as `alice@example.com(inherited)`; the proxy's device where only the address is recorded |
| Message | Such as `Read 12 values of shop.customer` |
| `data.user`, `data.client_ip` | Who the values were read or written for, as recorded |
| `data.database`, `data.table`, `data.operation` | Where, and `read` or `write` |
| `data.values` | How many values of each column, such as `{"email": 12, "phone": 12}` |
| `data.from`, `data.to` | The minute it covers, in UTC |

XQ forwards these events to the team's event connectors with its other events.

## 2. Turn it on

**In the console.** On the Applications page, choose **User attribution** on the application:

- **The user** (`xq_user`), **the address they reached the application from** (`xq_client_ip`), or
  both.
- **Record each as a keyed hash rather than as given** (section 5).
- **In XQ's event log**: the access summaries of section 1.

**Save and restart the proxy** checks the new configuration and restarts the proxy, as for key titles.
Applications connected through the proxy lose their connections for a few seconds. The console refuses
summaries or hashing with nothing chosen to record. With a key per column, or with encryption in the
database, the proxy makes no key for each row, so nothing can be tagged: the console then also refuses
recording without summaries.

**In a configuration written by hand.** Set these properties on the XQ encryptor of each table, or on
the shared `xq` encryptor:

| Property | Value |
| --- | --- |
| `attribution` | `user`, `client-ip`, or `user,client-ip`. Not set: nothing is recorded. |
| `attribution-hash-secret` | A secret of your choosing: each value is recorded as its keyed hash. |
| `attribution-events` | `true` to send access summaries. |

The proxy refuses to start with any other value, or with a hash secret or summaries while `attribution`
names nothing.

Then make the application add the comment (sections 3 and 4). Until it does, nothing is recorded.

## 3. The comment

The application adds a comment to each statement, written the way
[sqlcommenter](https://google.github.io/sqlcommenter/) writes one:

```sql
SELECT * FROM orders WHERE id = 7 /*xq_user='alice%40example.com',xq_client_ip='203.0.113.5'*/
```

- **Keys.** `xq_user` names the person and `xq_client_ip` names the address. The comment may hold other
  keys, such as the ones sqlcommenter adds itself, which the proxy ignores. It can go anywhere in the
  statement.
- **Values.** Each value is in single quotes and percent-encoded, as in a URL: `%40` for `@`, `%27` for
  a single quote, `%20` for a space. A `+` is read as a plus sign. A backslash before a character also
  escapes it.
- **The user** is at most 256 characters, without control characters.
- **The address** is an IPv4 or IPv6 address. Anything else, such as a host name or the list an
  `X-Forwarded-For` header holds, is left out, and the user is still recorded.

The proxy records no one rather than the wrong one:

- **It reads each statement on its own.** Nothing carries over to the next statement, so a connection
  pool that serves many users in turn cannot mix them up.
- **It does not read session variables** for this. A variable set on a pooled connection stays for
  whoever uses the connection next.
- **Any doubt means no one.** Two attribution comments, a key given twice, or a value that does not
  decode record no one for that statement. So does a comment inside a string.
- **Several statements in one packet** are read as one: a single comment names the person for all of
  them, and two name no one.

Some clients drop comments before they send a statement. The `mysql` command-line client does in some
versions: start it with `--comments`. MySQL Connector/J, PHP's mysqli and PDO, Node's `mysql2` and Go's
MySQL driver send comments as written.

## 4. Adding the comment in an application

Take the person from the request being served: the signed-in user and the request's address. Never
take them from a variable that outlives the request. The examples below add the comment at the end of
each statement.

### WordPress

The release holds a plugin, `attribution/wordpress/xq-attribution.php`. Copy it into the site's
`wp-content/mu-plugins/` folder (create the folder if there is none). WordPress loads it on every
request, and it cannot be turned off from the dashboard. It names the signed-in user by login once
WordPress knows who is signed in, and the address from `$_SERVER['REMOTE_ADDR']`. To name users by
email instead, add this to `wp-config.php`:

```php
define( 'XQ_ATTRIBUTION_USER_FIELD', 'user_email' );
```

Behind a reverse proxy or a load balancer, `REMOTE_ADDR` is the reverse proxy's address, unless the web
server sets it from the address the reverse proxy forwards.

### Ruby on Rails (7.1 and later)

Rails' query logs write sqlcommenter comments:

```ruby
# config/application.rb
config.active_record.query_log_tags_enabled = true
config.active_record.query_log_tags_format = :sqlcommenter
config.active_record.query_log_tags = [
  {
    xq_user: ->(context) { context[:controller]&.current_user&.email },
    xq_client_ip: ->(context) { context[:controller]&.request&.remote_ip }
  }
]
```

A tag whose value is `nil` is left out, so a statement made outside a request, such as one from a
background job, names no one.

### Django

Add a middleware after `django.contrib.auth.middleware.AuthenticationMiddleware`:

```python
from contextlib import ExitStack
from urllib.parse import quote

from django.db import connections

class XQAttributionMiddleware:
    """Names the signed-in user and their address in a comment on each statement, for the XQ database proxy."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        pairs = []
        user = getattr(request, "user", None)
        if user is not None and user.is_authenticated:
            pairs.append("xq_user='%s'" % quote(user.get_username(), safe=""))
        address = request.META.get("REMOTE_ADDR")
        if address:
            pairs.append("xq_client_ip='%s'" % quote(address, safe=""))
        if not pairs:
            return self.get_response(request)
        comment = " /*" + ",".join(pairs) + "*/"

        def add_comment(execute, sql, params, many, context):
            # With parameters, the MySQL driver formats the statement with %, so a % in the comment is doubled.
            return execute(sql + (comment.replace("%", "%%") if params is not None else comment), params, many, context)

        with ExitStack() as stack:
            for connection in connections.all():
                stack.enter_context(connection.execute_wrapper(add_comment))
            return self.get_response(request)
```

Statements a streaming response makes after the view returns name no one.

### Spring Boot with Hibernate

A `StatementInspector` sees each statement before Hibernate sends it:

```java
public final class XQAttributionInspector implements StatementInspector {

    @Override
    public String inspect(final String sql) {
        List<String> pairs = new ArrayList<>(2);
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (null != authentication && authentication.isAuthenticated() && !(authentication instanceof AnonymousAuthenticationToken)) {
            pairs.add("xq_user='" + encode(authentication.getName()) + "'");
        }
        if (RequestContextHolder.getRequestAttributes() instanceof ServletRequestAttributes attributes) {
            pairs.add("xq_client_ip='" + encode(attributes.getRequest().getRemoteAddr()) + "'");
        }
        return pairs.isEmpty() ? sql : sql + " /*" + String.join(",", pairs) + "*/";
    }

    private static String encode(final String value) {
        return URLEncoder.encode(value, StandardCharsets.UTF_8).replace("+", "%20");
    }
}
```

```properties
spring.jpa.properties.hibernate.session_factory.statement_inspector=com.example.XQAttributionInspector
```

`URLEncoder` writes a space as `+`, which the proxy reads as a plus sign: hence the `replace`. Keep
Connector/J's default `useServerPrepStmts=false`, since the proxy refuses server-side prepared
statements (limitations §1.2).

### Node.js with mysql2

Keep the person for the request in `AsyncLocalStorage`, and add the comment where the application
sends its statements:

```js
const { AsyncLocalStorage } = require('node:async_hooks');

const attribution = new AsyncLocalStorage();

// Express, after the middleware that signs users in.
app.use((req, res, next) => attribution.run({ user: req.user?.email, clientIp: req.ip }, next));

const encode = (value) => encodeURIComponent(value).replace(/'/g, '%27');

function withAttribution(sql) {
  const actor = attribution.getStore();
  const pairs = [];
  if (actor?.user) pairs.push(`xq_user='${encode(actor.user)}'`);
  if (actor?.clientIp) pairs.push(`xq_client_ip='${encode(actor.clientIp)}'`);
  return pairs.length === 0 ? sql : `${sql} /*${pairs.join(',')}*/`;
}

const [rows] = await pool.query(withAttribution('SELECT * FROM orders WHERE id = ?'), [7]);
```

`encodeURIComponent` leaves single quotes as they are, which would end the value: hence the
`replace`. Use `query`, not `execute`, which prepares the statement on the server. Express's `req.ip`
follows its `trust proxy` setting.

### Go with database/sql

Keep the person in the request's context, and add the comment as each statement is sent:

```go
type actorKey struct{}

type Actor struct{ User, ClientIP string }

func WithActor(ctx context.Context, actor Actor) context.Context {
	return context.WithValue(ctx, actorKey{}, actor)
}

func Attributed(ctx context.Context, query string) string {
	actor, _ := ctx.Value(actorKey{}).(Actor)
	var pairs []string
	if actor.User != "" {
		pairs = append(pairs, "xq_user='"+encode(actor.User)+"'")
	}
	if actor.ClientIP != "" {
		pairs = append(pairs, "xq_client_ip='"+encode(actor.ClientIP)+"'")
	}
	if len(pairs) == 0 {
		return query
	}
	return query + " /*" + strings.Join(pairs, ",") + "*/"
}

func encode(value string) string {
	return strings.ReplaceAll(url.QueryEscape(value), "+", "%20")
}
```

```go
rows, err := db.QueryContext(ctx, Attributed(ctx, "SELECT * FROM orders WHERE id = ?"), id)
```

Add `interpolateParams=true` to the data source name, so that the driver sends text statements rather
than preparing them on the server.

### Any other application

Wherever the application builds or sends its SQL for a request, add the comment of section 3, with
the user signed in for that request and that request's address. Percent-encode each value; an
encoder that leaves the single quote alone needs it replaced with `%27`.

## 5. Privacy

- **Who sees it.** The tags and the summaries are visible to the team's administrators in XQ, and XQ
  forwards the summaries to the team's event connectors. In many places a user's address is personal
  data. Record only what you need: the user alone is often enough.
- **Keyed hashes.** Hashed, each value is recorded as `hmac:` followed by 22 characters (128 bits of
  HMAC-SHA256, in base64url), such as `user:hmac:Wl3cxkb2…`. The same user always gets the same
  pseudonym, so the dashboard can still group what they did. XQ cannot turn the pseudonym back into the
  user. Whoever holds the key can, by hashing a guess. The console keeps the key in its state, in
  `conf/console`, and writes it into the application's configuration file in `conf` as
  `attribution-hash-secret`, which the History page hides: keep `conf` private. The console makes the key when
  hashing is first chosen, and keeps it if hashing is turned off and on again, so pseudonyms stay the
  same.
- **Tags feed access policies.** XQ matches a team's access policies with label conditions against a
  key's tags. A policy that names a tag such as `user:alice@example.com` therefore applies to the keys
  tagged with it. The tags are not added to the team's catalogue of labels.

## 6. Limits

- **The proxy believes the comment.** Anyone who can send statements to the proxy as the
  application's MySQL user can name anyone. What is recorded is only as trustworthy as the application
  that writes the comment.
- **Only keys made for new rows are tagged.** XQ takes tags only as a key is registered: adding them
  later would put each in the team's catalogue of labels. A row written later by someone else keeps
  the tags of whoever made its key. Where a partition setting makes rows share a key, in a
  configuration written by hand, the key records who the statement that made it acted for. The access
  summaries record every read and write.
- **A tagged key is made with its row.** A new row normally takes a key the proxy registered ahead of
  it (limitations §4), but such a key has no tags. A row whose statement names someone gets a key
  registered with the row, so that write waits for XQ: about 40 ms on a local XQ.
- **A key's labels and tags fit in 512 characters.** XQ refuses a key whose labels and tags, joined
  with commas, come to more. A key whose tags would take it past that gets its encryptor's
  `default-labels` alone, and the proxy logs the first such key. The summaries still record the
  person.
- **Summaries are sent a minute after their first value.** Summaries not yet sent when the proxy stops
  are lost. A minute holds at most 1,000 summaries. Past that, the proxy's log says how many values went
  unrecorded. A summary XQ does not take is logged, not sent again. XQ's version 2 API has no event log:
  the proxy logs that once and sends nothing.
