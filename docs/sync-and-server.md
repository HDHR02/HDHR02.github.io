# Sync and server

Run the sync server on your own machine.

The app works alone. To use it on several computers, or to let an agent in, run the server on a machine that stays on. It is one program that keeps its data in a folder, with no database.

## Install it on Linux

The server's code is not public yet. These are the steps once you have it, from its folder:

```sh
sudo apt install -y build-essential pkg-config
cargo build --release --no-default-features --features server --bin yata-serveur
sudo cp target/release/yata-serveur /usr/local/bin/
sudo useradd --system --home /var/lib/yata --create-home yata
sudo cp deploy/yata.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now yata
```

## Put HTTPS in front

Never expose the server without it. With [Caddy](https://caddyserver.com), the whole configuration is:

```text
tasks.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

## Settings

| Variable | Default | What it does |
| --- | --- | --- |
| `YATA_ADDR` | `0.0.0.0:8787` | Address to listen on. Use `127.0.0.1:8787` behind Caddy |
| `YATA_DATA` | `./donnees` | Data folder. Back it up |
| `YATA_INSCRIPTIONS` | closed | `1` lets new accounts be created |

Start it once with `YATA_INSCRIPTIONS=1`, create your account, then restart it without.

## Connect the app

Settings › Account and sync › **Sign in to a server**, then your address. A change is sent two seconds after you make it. The app looks for changes made elsewhere every five minutes, or when you press **Sync now**.

## When two computers change the same task

Changes to different fields are both kept: a new title from one, a new date from the other. When both changed the same field, the later edit stays. [See the screens catch up on the home page](/#sync).

## Back up

```sh
sudo systemctl stop yata
sudo sh -c 'umask 077; tar -C /var/lib -czf /var/backups/tasks-$(date +%F).tar.gz yata'
sudo systemctl start yata
```

`GET /api/health` answers `{"ok":true,…}` when the server is up.
