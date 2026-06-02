# caddy-custom

Custom Caddy image with the modules used by the home Raspberry Pi reverse proxy:

- `github.com/caddy-dns/cloudflare`
- `github.com/mholt/caddy-ratelimit`

The image is published to:

```text
ghcr.io/kevinbaijnath/caddy-custom:latest
```

GitHub Actions rebuilds the image weekly and can also be run manually.
