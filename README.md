# Smartnet Relay

**Target:** `x86_64`

## Requirements

- `localhost` certificate chain and private key allowed
- With a local certificate, the CA root must be registered with Rust or otherwise trusted by the system
- Topology: [Iroh Relays](https://docs.iroh.computer/concepts/relays)
- `SMARTNET_RELAY_HOST` below is an example; use the actual relay IP

## Configuration

| Variable | Default | Description |
|---|---:|---|
| `SMARTNET_RELAY_HOST` | — | Relay host/IP |
| `SMARTNET_RELAY_PORT` | `3340` | HTTP port |
| `SMARTNET_RELAY_HTTPS_PORT` | `3341` | HTTPS port |

## Rate Limiting

Per-client rate limiting is supported.

- **Read rate:** 64 KiB/s per client
- **Maximum burst:** 128 KiB per client

These limits help prevent individual clients from consuming excessive bandwidth.

## Run

```bash
mkdir -p ~/bin
cp ~/ci-group-relay-linux-x86_64 ~/bin/relay
chmod +x ~/bin/relay

RUST_BACKTRACE=0 \
RUST_LOG=error \
CERT_CHAIN=/home/sth/relay/certs/.pem \
CERT_KEY=/home/sth/relay/certs/.key \
SMARTNET_RELAY_HOST=104.18.32.47 \
~/bin/relay
```

Use `RUST_LOG=debug` for detailed logs.
