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
