# homelab-caddy

[Caddy](https://caddyserver.com) built from the official base image with the
[`caddy-dns/cloudflare`](https://github.com/caddy-dns/cloudflare) DNS provider,
so it can solve the ACME **DNS-01** challenge — needed for wildcard certificates
and for hosts behind CGNAT / DS-Lite where inbound HTTP-01 is unreachable.

Published to `ghcr.io/brkbkts/homelab-caddy` by GitHub Actions on every Dockerfile
change, weekly (to pick up upstream Caddy security fixes), and on manual dispatch.
Images are **cosign-signed** (keyless) with SBOM + provenance attestations.

## What's inside
The official Caddy runtime plus the Cloudflare DNS plugin — nothing else.
**No configuration and no secrets are baked in.** The Caddyfile and the
`CLOUDFLARE_API_TOKEN` are supplied at runtime.

## Usage
```bash
docker run -d --name caddy \
  -p 80:80 -p 443:443 \
  -e CLOUDFLARE_API_TOKEN=<your-token> \
  -v "$PWD/Caddyfile:/etc/caddy/Caddyfile:ro" \
  -v caddy_data:/data -v caddy_config:/config \
  ghcr.io/brkbkts/homelab-caddy:latest
```
In your Caddyfile, reference the token:
```
tls {
  dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

## Tags
- `latest` — newest build
- `sha-<commit>` — pinned to a specific source commit

## Verify provenance
```bash
cosign verify ghcr.io/brkbkts/homelab-caddy:latest \
  --certificate-identity-regexp "https://github.com/brkbkts/homelab-caddy/.*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License
The Caddyfile config and homelab that consume this image are private; this repo
(Dockerfile + workflow) may be treated as MIT.
