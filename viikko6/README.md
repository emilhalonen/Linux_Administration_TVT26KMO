# Week 6: Docker and virtual hosts

- **Week 6 page:** http://195.148.21.192/viikko6/
- **SearXNG behind Nginx:** http://195.148.21.192/salainenhakukone

## Task A: SearXNG in Docker

Docker is installed from Ubuntu's package repository (`docker.io`). SearXNG runs in a container
whose port is published only on localhost, and Nginx forwards `/salainenhakukone/` to it.

```bash
sudo docker run -d --name searxng --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -e SEARXNG_BASE_URL=http://195.148.21.192/salainenhakukone/ \
  -e SEARXNG_CONTACT_URL=https://github.com/emilhalonen \
  -v searxng-config:/etc/searxng \
  -v searxng-data:/var/cache/searxng \
  searxng/searxng:latest
```

| File | Purpose |
|---|---|
| `index.html` | Week 6 page, copied to `/var/www/html/viikko6/` |
| `docker-ps.png`, `docker-stats.png` | Screenshots of the running container |
| `nginx/searxng.conf` | Nginx snippet, installed as `/etc/nginx/snippets/searxng.conf` and included in the default site |

## Task B: DNS name, HTTPS and two virtual hosts

- `srv047.dyn.oulu.net` points to the server (Hurricane Electric dynamic DNS update).
- The school's wildcard certificate `*.dyn.oulu.net` is in `/etc/ssl/dyn.oulu.net/` (key mode 600, root only). Neither the certificate key nor the DNS update key is stored in this repository.
- TCP port 443 is open in the cPouta `web` security group.

| Name | Protocol | Document root | Files in this folder |
|---|---|---|---|
| https://srv047.dyn.oulu.net/ | HTTP + HTTPS | `/var/www/srv047` | `nginx/srv047.conf`, `sites/srv047/index.html` |
| http://fip-195-148-21-192.kaj.poutavm.fi/ | HTTP | `/var/www/fip` | `nginx/fip.conf`, `sites/fip/index.html` |

The Nginx files are installed in `/etc/nginx/sites-available/` and enabled with a symlink in
`sites-enabled/`. The existing `default` site is unchanged, so the plain IP address still serves weeks 1–6.

`nginx/reject-unknown-https.conf` is the default server for port 443. It refuses the TLS handshake for
any name other than `srv047.dyn.oulu.net`, so `https://fip-…` or `https://<IP>` fail cleanly instead of
showing the srv047 site with a certificate for the wrong name.
