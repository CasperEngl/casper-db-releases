# Casper DB

A native database viewer for SQLite, PostgreSQL, MySQL, MariaDB, Redis and Cloudflare D1.

## Apple Silicon Mac

[Download Casper DB](https://github.com/CasperEngl/casper-db-releases/releases/latest/download/Casper-DB.dmg), open the disk image and drag Casper DB to Applications. This build is self-signed. macOS may require approval under **System Settings → Privacy & Security** on first launch.

## Linux x86-64

Download the [Linux binary](https://github.com/CasperEngl/casper-db-releases/releases/latest/download/casper-db-linux-x86_64) and install it in a writable location.

```sh
install -Dm755 casper-db-linux-x86_64 ~/.local/bin/casper-db
```

For protected queries and edits, download the [polkit policy](https://github.com/CasperEngl/casper-db-releases/releases/latest/download/com.casperengelmann.casper-db.policy). Review it before installing.

```sh
sudo install -Dm644 com.casperengelmann.casper-db.policy /usr/share/polkit-1/actions/com.casperengelmann.casper-db.policy
```

## Updates

Open Settings and choose **Check for Updates**. On Mac you can also use the Casper DB menu. Updates are signed. No GitHub login is needed.
