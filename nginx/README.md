# Nginx Reverse Proxy Configs

Configs deployed to `/opt/homebrew/etc/nginx/servers/` on the home Mac (subbiahs-macbook-pro).

## homeassistant.conf

Reverse proxy for Home Assistant running on the home LAN.

- **Upstream**: `homeassistant.local:8123` (HA on LAN, currently 10.0.0.47)
- **Listen**: `0.0.0.0:4200`
- **Access via VPN**: `http://100.84.124.96:4200/` (Tailscale IP of the Mac)
- **WebSocket**: enabled for HA frontend live updates

### Deploy

```bash
cp homeassistant.conf /opt/homebrew/etc/nginx/servers/
nginx -t && nginx -s reload
```
