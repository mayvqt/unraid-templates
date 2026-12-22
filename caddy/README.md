# Caddy

Puts your apps on your own domains, with automatic HTTPS.

## Before you start

- **Free ports 80 and 443.** Unraid's web UI uses them by default. Change its ports
  in **Settings > Management Access**, for example to 8080 and 8443. The web UI is
  then at `http://YOUR-UNRAID-IP:8080`.
- **Forward ports 80 and 443** on your router to your Unraid IP.
- **Point your domain** at your home IP with a DNS record for each site.

## Install

1. Open the Unraid terminal (the `>_` icon at the top right) and paste this. It
   never replaces files you already have.

   ```bash
   wget -nc -P /boot/config/plugins/dockerMan/templates-user https://raw.githubusercontent.com/mayvqt/unraid-templates/main/caddy/my-Caddy.xml
   wget -nc -P /mnt/user/appdata/caddy/conf https://raw.githubusercontent.com/mayvqt/unraid-templates/main/caddy/Caddyfile
   chown -R nobody:users /mnt/user/appdata/caddy
   ```

2. Go to **Docker > Add Container**, choose **Caddy** in the **Template** list, and
   click **Apply**. Everything is already filled in.
3. Open `http://YOUR-UNRAID-IP`. It should say "Caddy is running".

## Add your sites

The Caddyfile is at `/mnt/user/appdata/caddy/conf/Caddyfile`, or `caddy/conf` in the
`appdata` network share. Add one block per site, with the app's IP and port:

```
watch.example.com {
	reverse_proxy 192.168.1.10:8096
}
```

Restart the container after every change. Caddy gets the certificate by itself,
usually within a minute. If a site doesn't load, the container's log says why; most
often it's the DNS record or the port forward.

Files for plain websites go in `/mnt/user/appdata/caddy/sites`, which Caddy sees as
`/srv`.

## Cloudflare

Only needed if your DNS records are proxied (orange cloud).

- Set **SSL/TLS** to **Full (strict)**. "Flexible" causes an endless redirect.
- Apps see Cloudflare's address instead of the visitor's. The
  [full example](#full-example) fixes that.

## Updating

**Docker > Check for Updates**, then **Update All**. Your Caddyfile, certificates and
sites are kept.

## Full example

A complete Caddyfile with one site, which passes the visitor's real IP to the app. It
works with or without Cloudflare's proxy. Replace everything in your Caddyfile with
it, then change the domain, IP and port.

```
{
	servers {
		# Only Cloudflare's own addresses may say who the visitor is.
		trusted_proxies static 173.245.48.0/20 103.21.244.0/22 103.22.200.0/22 103.31.4.0/22 141.101.64.0/18 108.162.192.0/18 190.93.240.0/20 188.114.96.0/20 197.234.240.0/22 198.41.128.0/17 162.158.0.0/15 104.16.0.0/13 104.24.0.0/14 172.64.0.0/13 131.0.72.0/22 2400:cb00::/32 2606:4700::/32 2803:f800::/32 2405:b500::/32 2405:8100::/32 2a06:98c0::/29 2c0f:f248::/32
		client_ip_headers CF-Connecting-IP
	}
}

(real_ip) {
	header_up X-Real-IP {client_ip}
	header_up X-Forwarded-For {client_ip}
}

watch.example.com {
	reverse_proxy 192.168.1.10:8096 {
		import real_ip
	}
}
```

For more sites, copy the last block.
