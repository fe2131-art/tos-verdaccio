# Verdaccio for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Verdaccio](https://verdaccio.org/) — the open-source
private npm registry: publish and install your own
JavaScript packages on your local network, with proxying
and caching of the public npm registry — for TerraMaster
NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official Verdaccio container image,
`verdaccio/verdaccio:6.11.4`. Published packages, cached
proxy packages and accounts are stored in the TOS data
folder.

## License

Verdaccio is licensed under the **MIT** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

No account is pre-created and no default password is
packaged, but registration is open by default: anyone who
can reach the port can register an account, publish
packages and download packages, so use it only on a
trusted LAN and do not expose it beyond the LAN. Fetching
and publishing public packages needs internet access to
the public npm registry. Keep the data folder private and
back it up: it contains your private packages and account
password hashes.
