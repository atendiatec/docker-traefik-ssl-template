# Docker Compose + Traefik + Let's Encrypt Template

[![Docker](https://img.shields.io/badge/Docker-27+-blue?logo=docker)](https://www.docker.com/)
[![Traefik](https://img.shields.io/badge/Traefik-v3-orange?logo=traefikproxy)](https://traefik.io/)
[![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-Automatic%20SSL-green?logo=letsencrypt)](https://letsencrypt.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Production-ready reverse proxy template with automatic SSL certificate provisioning, security headers, rate limiting, and a monitoring dashboard.

## What It Does

- **Automatic HTTPS** via Let's Encrypt (ACME HTTP challenge)
- **HTTP to HTTPS redirect** on all traffic
- **Security headers** (HSTS, X-Content-Type-Options, X-Frame-Options, etc.)
- **Rate limiting** (configurable avg/burst)
- **Gzip compression** for responses
- **Traefik dashboard** with basic auth protection
- **Zero-downtime** certificate renewal

## Architecture

```
                    Internet
                       |
              +--------+--------+
              |     Traefik     |
              |  (reverse proxy)|
              |                 |
              |  :80  -> redirect to :443
              |  :443 -> TLS termination
              |  :8080 -> dashboard (auth)
              +--------+--------+
                       |
          +------------+------------+
          |            |            |
     +----+----+  +----+----+  +----+----+
     | Service |  | Service |  | Service |
     |   app   |  |   api   |  |   ...   |
     +---------+  +---------+  +---------+
          |            |            |
          +------------+------------+
                       |
               Docker network: web
```

## Quick Start

### 1. Clone and configure

```bash
git clone https://github.com/atendiatec/docker-traefik-ssl-template.git
cd docker-traefik-ssl-template
cp .env.example .env
```

Edit `.env` with your values:

```env
DOMAIN=example.com
ACME_EMAIL=admin@example.com
DASHBOARD_USER=admin
DASHBOARD_PASSWORD=changeme
```

### 2. Prepare the certificate storage

```bash
touch acme.json
chmod 600 acme.json
```

### 3. Start

```bash
docker compose up -d
```

Your app is now live at `https://app.example.com` and the Traefik dashboard at `https://traefik.example.com:8080`.

## Configuration

### Environment Variables

| Variable             | Description                          | Example              |
| -------------------- | ------------------------------------ | -------------------- |
| `DOMAIN`             | Your root domain                     | `example.com`        |
| `ACME_EMAIL`         | Email for Let's Encrypt registration | `admin@example.com`  |
| `DASHBOARD_USER`     | Traefik dashboard username           | `admin`              |
| `DASHBOARD_PASSWORD` | Traefik dashboard password           | `changeme`           |

### Static Configuration (`traefik.yml`)

Controls entrypoints, ACME provider, Docker provider, and dashboard settings. Edit this file to change ports, switch ACME challenge type, or enable/disable the dashboard.

### Dynamic Configuration (`traefik-dynamic.yml`)

Controls middleware (rate limiting, security headers, compression). Edit this file to tune rate limits, add/remove headers, or create new middleware chains.

## Adding New Services

Add a new service to `docker-compose.yml` with Traefik labels:

```yaml
services:
  api:
    image: your-api-image:latest
    networks:
      - web
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=Host(`api.${DOMAIN}`)"
      - "traefik.http.routers.api.entrypoints=websecure"
      - "traefik.http.routers.api.tls.certresolver=letsencrypt"
      - "traefik.http.services.api.loadbalancer.server.port=3000"
      # Apply security middlewares
      - "traefik.http.routers.api.middlewares=security-headers@file,rate-limit@file,compress@file"
```

Then restart:

```bash
docker compose up -d
```

Traefik will automatically detect the new service, provision an SSL certificate, and start routing traffic.

## Security Checklist

- [ ] Change default dashboard credentials in `.env`
- [ ] Ensure `acme.json` has `600` permissions
- [ ] Never commit `.env` to version control
- [ ] Review rate limit values in `traefik-dynamic.yml` for your use case
- [ ] Consider restricting dashboard access by IP in production
- [ ] Keep Traefik image updated to the latest v3 release
- [ ] Use Docker secrets for sensitive values in production

## File Structure

```
.
├── docker-compose.yml      # Service definitions with Traefik labels
├── traefik.yml             # Traefik static configuration
├── traefik-dynamic.yml     # Traefik dynamic configuration (middlewares)
├── .env.example            # Environment variable template
├── .gitignore              # Ignores .env and acme.json
├── LICENSE                 # MIT License
└── README.md               # This file
```

## Author

**Gabriel Tavares** — independent penetration tester and security researcher. Web, API and multi-tenant SaaS pentest: [gabrielsec.com](https://gabrielsec.com)

Related writeup (in Portuguese): [Os headers de segurança que quase ninguém liga no reverse proxy](https://gabrielsec.com/writeups/traefik-security-headers.html)

## License

MIT License - Copyright (c) 2026 [AtendIA Tec](https://github.com/atendiatec)

See [LICENSE](LICENSE) for details.
