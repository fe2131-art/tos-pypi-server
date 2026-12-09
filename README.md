# PyPI Server for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[PyPI Server (pypiserver)](https://github.com/pypiserver/pypiserver)
— a private Python package index: upload packages
and install them with pip — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database: packages
stay in the app data folder. Packaged from the
official pypiserver container image,
`pypiserver/pypiserver:v2.4.3` (amd64 + arm64).

## License

pypiserver is licensed under **zlib/libpng + MIT**;
see `upstream-LICENSE.txt`.

## First run

Anyone on the LAN can list and download packages
without logging in. Uploading needs the user `pypi`
and the random password saved as `.password` in the
app data folder (`auth/.password`) on first start;
keep it private. Packages not stored locally
redirect to public PyPI. The connection is plain
HTTP: use it only on a trusted LAN and never expose
it to the internet. The first download is about
33 MB.

## Package contents

The submitted package
(`pypi-server-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `pypi-server-fe2131art.lang`
and `pypi-server-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
release assets.
