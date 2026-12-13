# Week 7: Hardening and firewall

Live pages: http://195.148.21.192/viikko7/

| Task | Page | Content |
|---|---|---|
| A | [/viikko7/apparmor/](http://195.148.21.192/viikko7/apparmor/) | Node.js TCP logger limited by AppArmor and `chattr +a`, run as a systemd service |
| B | [/viikko7/nftables/](http://195.148.21.192/viikko7/nftables/) | nftables firewall on server A, tested from server B |
| C | [/viikko7/cisa/tehtava-c.html](http://195.148.21.192/viikko7/cisa/tehtava-c.html) | CVE-2024-1086 and Log4Shell from the CISA KEV catalog |
| D | [/viikko7/cisa/tehtava-d.html](http://195.148.21.192/viikko7/cisa/tehtava-d.html) | Node2Shell (Node.js) and NGINX Rift (Nginx) |

## Files

| File | Installed as |
|---|---|
| `config/server.js` | `/opt/tcp-logger/server.js` |
| `config/tcp-logger.apparmor` | `/etc/apparmor.d/tcp-logger` |
| `config/tcp-logger.service` | `/etc/systemd/system/tcp-logger.service` |
| `config/nftables.conf` | `/etc/nftables.conf` |
| `apparmor/`, `nftables/`, `cisa/`, `index.html` | `/var/www/html/viikko7/` |

The final firewall does not use `flush ruleset`. It recreates only its own table, so Docker's rules stay in place. It also allows Docker's bridge in the forward chain (SearXNG from week 6) and MySQL replication from server B (week 2).
