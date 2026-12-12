# Native Linux deployment

The release design includes Linux x86_64 and aarch64 tarballs with SHA-256 checksum files and a systemd installer. Confirm the desired assets actually exist in [GitHub Releases](https://github.com/KRDucky/muster/releases).

The deployment documentation lists Debian 12/13, Ubuntu 24.04/26.04/26.10, and Fedora 44/45 as supported targets; PostgreSQL 16 or newer is required for native deployment. This wiki has not independently run the distribution matrix.

## Installation

Download the matching tarball and checksum from the same release. Replace `VERSION` with the actual version (and use `linux-aarch64` on ARM64).

```sh
VERSION=YOUR_RELEASE_VERSION
sha256sum -c "muster-${VERSION}-linux-x86_64.tar.gz.sha256"
tar xzf "muster-${VERSION}-linux-x86_64.tar.gz"
cd "muster-${VERSION}-linux-x86_64"
sudo ./install.sh
sudoedit /etc/muster/muster.env
sudo systemctl enable --now muster
sudo -u muster sh -c 'set -a; . /etc/muster/muster.env; exec muster-server create-admin'
```

Provision a PostgreSQL database and role first. Set the database connection, public URL, storage and media settings in the environment file. Protect the file because it contains secrets. Install a TLS proxy and open only required public ports.

The documented installer places `muster-server` and `muster-indexer` in `/usr/local/bin`, configures the `muster` service user and systemd unit, and retains existing configuration during upgrades. The indexer is not required for an ordinary server.

```sh
sudo systemctl status muster
sudo journalctl -u muster -n 100 --no-pager
curl -fsS http://127.0.0.1:8781/health/ready
```

Review [Configuration](Configuration) and [Maintenance and Troubleshooting](Maintenance-and-Troubleshooting) before exposing the instance.

## Source references

- [`docs/backend/DEPLOYMENT.md`](https://github.com/KRDucky/muster/blob/main/docs/backend/DEPLOYMENT.md)
- [`server/src/main.rs`](https://github.com/KRDucky/muster/blob/main/server/src/main.rs)
