# DbGate for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[DbGate](https://github.com/dbgate/dbgate)
— a database client and SQL editor — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database of its
own: it is a client, so your own database server
(MySQL, PostgreSQL, SQLite and others) is
required. Saved connections and scripts stay in
the app data folder. Packaged from the official
DbGate Community container image,
`dbgate/dbgate:7.3.7-alpine` (amd64 + arm64).

## License

DbGate Community edition is released under the
**GPL-3.0** license; see `upstream-LICENSE.txt`.

## First run

Sign in as `admin` with the password generated
randomly on first start and saved as `.password`
in the app data folder. It serves plain HTTP
while handling database credentials, so use it
only on a trusted LAN and never expose it to the
internet. The first download is about 158 MB.

## Package contents

The submitted package
(`dbgate-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`dbgate-fe2131art.lang` and
`dbgate-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
