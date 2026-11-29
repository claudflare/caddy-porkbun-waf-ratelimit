# caddy-porkbun-waf-ratelimit

Caddy built with the [Porkbun DNS plugin](https://github.com/caddy-dns/porkbun), the [Coraza WAF](https://github.com/corazawaf/coraza-caddy) and the [rate limit module](https://github.com/mholt/caddy-ratelimit), published as a Docker image.

Coraza is built from the latest commit on `main` on purpose, because its releases are slow to pick up rule updates.

## Image

```
ghcr.io/claudflare/caddy-porkbun-waf-ratelimit:latest
```

Multi-arch: `linux/amd64`, `linux/arm64`.

## Usage

Example `Caddyfile`:

```
{
    acme_dns porkbun {
        api_key {env.PORKBUN_API_KEY}
        api_secret_key {env.PORKBUN_API_SECRET_KEY}
    }
}

example.com {
    respond "hello"
}
```

## Docker Compose

From the [Caddy docs](https://caddyserver.com/docs/running#docker-compose), with only the `image` replaced:

```yaml
services:
  caddy:
    image: ghcr.io/claudflare/caddy-porkbun-waf-ratelimit:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      PORKBUN_API_KEY: ${PORKBUN_API_KEY}
      PORKBUN_API_SECRET_KEY: ${PORKBUN_API_SECRET_KEY}
    volumes:
      - ./conf:/etc/caddy
      - ./site:/srv
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

Put the keys in a `.env` file next to `docker-compose.yml`:

```
PORKBUN_API_KEY=your-api-key-here
PORKBUN_API_SECRET_KEY=your-secret-key-here
```