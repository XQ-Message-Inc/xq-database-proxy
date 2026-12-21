# XQ Database Proxy

A MySQL proxy that encrypts the columns you choose with XQ keys, and a web console that sets it up.
Applications connect to the proxy as they would to MySQL. MySQL holds only ciphertext for those
columns, and the proxy takes the keys to read them from XQ.

This repository holds the releases and the instructions to run them. The source code is not
published here.

## Release 0.1.0-alpha.3

Download from the [release page](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/tag/v0.1.0-alpha.3):

| File | What it is |
|---|---|
| [`xq-database-proxy-0.1.0-alpha.3.tar.gz`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-database-proxy-0.1.0-alpha.3.tar.gz) | The proxy and its console, for macOS, Linux and Windows. Needs Java 21. Unpacks into `xq-database-proxy/`. |
| [`xq-database-proxy-0.1.0-alpha.3-docker-amd64.tar.gz`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-database-proxy-0.1.0-alpha.3-docker-amd64.tar.gz) | The proxy's Docker image for linux/amd64, for `docker load`; tagged `xq-database-proxy:0.1.0-alpha.3-amd64`. |
| [`xq-database-proxy-0.1.0-alpha.3-docker-arm64.tar.gz`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-database-proxy-0.1.0-alpha.3-docker-arm64.tar.gz) | The proxy's Docker image for linux/arm64, for `docker load`; tagged `xq-database-proxy:0.1.0-alpha.3-arm64`. |
| [`xq-dbschema-0.1.0-alpha.3-linux-amd64`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-dbschema-0.1.0-alpha.3-linux-amd64) | `xq-dbschema`, the schema tool the XQ portal's configuration uses, for Linux on amd64. |
| [`xq-dbschema-0.1.0-alpha.3-linux-arm64`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-dbschema-0.1.0-alpha.3-linux-arm64) | `xq-dbschema`, the schema tool the XQ portal's configuration uses, for Linux on arm64. |
| [`xq-dbschema-0.1.0-alpha.3-macos-arm64`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/xq-dbschema-0.1.0-alpha.3-macos-arm64) | `xq-dbschema`, the schema tool the XQ portal's configuration uses, for macOS on arm64. |
| [`SHA256SUMS`](https://github.com/XQ-Message-Inc/xq-database-proxy/releases/download/v0.1.0-alpha.3/SHA256SUMS) | The SHA-256 checksum of each file above. |

Check what you downloaded against `SHA256SUMS`, in the folder that holds the files:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Each file you downloaded should be listed as `OK`. On Linux, `sha256sum -c SHA256SUMS --ignore-missing`
does the same.

The [release notes](RELEASE-NOTES.md) say what is in each release, what was checked, and what it needs
from the XQ server.

## Get started

You need Java 21, a MySQL 8 server (or Docker to run one) and, from the XQ management portal, a
**General** API key, your team's ID and a way to sign in to XQ. The [quickstart](docs/console-quickstart.md) goes
from the downloaded archive to a first application whose columns the proxy encrypts, step by step:

```bash
mkdir -p ~/xq-proxy-trial
tar -xzf xq-database-proxy-0.1.0-alpha.3.tar.gz -C ~/xq-proxy-trial
cd ~/xq-proxy-trial/xq-database-proxy
PROXY_CONSOLE=true bin/start.sh --with-claim-code
```

then open the `Console:` address it prints, `http://127.0.0.1:33080`, and enter the claim code.

## Documentation

- [Quickstart](docs/console-quickstart.md): from the archive to a first application.
- [Console guide](docs/console-guide.md): every page of the console, running it in a container, and
  what can go wrong.
- [Recording who acted](docs/user-attribution.md): how an application tells the proxy which person
  each statement is for, so that XQ records them.
- [Limitations](docs/limitations.md): what the proxy answers differently from MySQL, and what it
  refuses.

## The xq-dbschema binaries

A file downloaded through a browser loses its permission to run, and macOS quarantines it. Before the
first run:

```bash
chmod +x xq-dbschema-*
```

and, on macOS only:

```bash
xattr -d com.apple.quarantine xq-dbschema-*
```

## Licences

The proxy is built on [Apache ShardingSphere](https://shardingsphere.apache.org/), under the Apache
License 2.0. The archive holds its `LICENSE` and `NOTICE`, and the licences of the libraries it
bundles under `licenses/`.
