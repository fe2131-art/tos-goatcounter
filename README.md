# GoatCounter for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[GoatCounter](https://github.com/arp242/goatcounter)
— privacy-friendly web analytics — for
TerraMaster NAS devices running TOS 7.0+.

Single container with embedded SQLite in the
app data folder and no external database. On
first start, create the site and admin account
in the wizard at once: until then anyone
reaching the port can claim it. Leave the
domain empty unless one points at the NAS.
Tracked pages must reach this port, so this is
mainly for LAN sites; adapt the snippet to the
NAS address and enable `allow_local`.
Packaged from the author's official Docker
Hub image, `arp242/goatcounter:2.7.0`
(amd64 + arm64).

## License

GoatCounter is released under a modified
**EUPL-1.2** license (count.js is ISC); see
`upstream-LICENSE.txt`.

## First run

WARNING: the interface is plain HTTP, so use
it only on a trusted LAN and never expose it
to the internet. The first download is about
18 MB.

## Package contents

The submitted package
(`goatcounter-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`goatcounter-fe2131art.lang` and
`goatcounter-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
