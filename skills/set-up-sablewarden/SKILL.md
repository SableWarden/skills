---
name: set-up-sablewarden
description: Install and connect SableWarden, a free open source reverse proxy that notices AI attack agents and scanners, plants fake secrets and can block attackers. Use when the user asks to install, configure, update or check SableWarden, or wants to see who attacks the site that they host themselves.
---

# Set up SableWarden

SableWarden stands between the visitors and the app: visitor, web server or CDN, SableWarden, app. By default it only watches. The full description is in its README: https://github.com/SableWarden/sablewarden. Read it when something here does not fit, because it may be newer.

## 1. Does it fit?

It needs a machine where a program can run all the time in front of the app: a server, a VPS or Docker.

**On Vercel, Netlify, GitHub Pages, Shopify and similar it cannot stand in front of the app.** Say so honestly. These still help there:

* the Scout, which checks the site from outside (step 6),
* the rules for Cloudflare: https://github.com/SableWarden/sablewarden/blob/main/docs/cloudflare.md,
* the skills `secure-my-app` and `stop-junk-accounts`.

Look at the machine before you ask: what listens on which port (`ss -tlnp`), Caddy, nginx, Traefik or Docker, and whether a CDN is in front. Try it on a test site first when there is one. Ask for a yes before you change the web server of a live site, and keep a copy of its configuration.

## 2. Install

Linux on x86. For ARM write `arm64`:

```bash
curl -fsSLO https://github.com/SableWarden/sablewarden/releases/latest/download/sablewarden_linux_amd64.tar.gz
```

Compare it with the checksums on the release page, unpack it and put `sablewarden` into `/usr/local/bin`. If the download answers 404, there is no release yet. Then build it with Go 1.25 or newer:

```bash
go install github.com/SableWarden/sablewarden/cmd/sablewarden@latest
```

`sablewarden demo` shows how it works, without any setup.

## 3. Run it as a service

The app keeps its port, here 3000, and must listen only on `127.0.0.1`. SableWarden listens on 8080. Put the settings into `/etc/sablewarden.env`, readable only by root (`chmod 600`):

```ini
SABLEWARDEN_UPSTREAM=http://127.0.0.1:3000
SABLEWARDEN_LISTEN=127.0.0.1:8080
SABLEWARDEN_SITE=https://example.com
SABLEWARDEN_DATA_DIR=/var/lib/sablewarden
SABLEWARDEN_TRUSTED_PROXIES=127.0.0.1
SABLEWARDEN_ALERT_LANGUAGE=en
```

`/etc/systemd/system/sablewarden.service`:

```ini
[Unit]
Description=SableWarden
After=network-online.target
Wants=network-online.target

[Service]
EnvironmentFile=/etc/sablewarden.env
ExecStart=/usr/local/bin/sablewarden run
User=sablewarden
StateDirectory=sablewarden
StateDirectoryMode=0700
Restart=always
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Create the user with `useradd --system --no-create-home --shell /usr/sbin/nologin sablewarden`, then `systemctl enable --now sablewarden`.

With Docker follow `compose.example.yaml` in the repository. Only SableWarden publishes a port, the app does not. Inside a container the web server has a different address than `127.0.0.1`, so set the trusted proxies to that network.

## 4. Send the visitors through it

First ask SableWarden directly: `curl -i -H "Host: example.com" http://127.0.0.1:8080/` must show the app. Only then change the web server from port 3000 to 8080.

Caddy:

```
example.com {
	reverse_proxy 127.0.0.1:8080
}
```

**Caddy behind Cloudflare needs one thing more.** Caddy throws away the address of the visitor unless it trusts Cloudflare, and then SableWarden sees only Cloudflare's addresses. Save the list first (as root):

```bash
v4=$(curl -fsS https://www.cloudflare.com/ips-v4) && v6=$(curl -fsS https://www.cloudflare.com/ips-v6) &&
echo trusted_proxies static $v4 $v6 > /etc/caddy/cloudflare-proxies
```

Then put this at the very top of the Caddyfile, or add `servers` to the block that is already there:

```
{
	servers {
		import /etc/caddy/cloudflare-proxies
		trusted_proxies_strict
	}
}
```

nginx, inside `location /`:

```nginx
proxy_pass http://127.0.0.1:8080;
proxy_set_header Host $host;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Check the configuration before you reload (`caddy validate`, `nginx -t`). The way back is one line: port 3000 again.

**Trusted proxies decide whose address is seen.** List only proxies that the user controls. For Cloudflare add the word `cloudflare`. If they are wrong, all visitors look like one address, or an attacker can invent addresses.

**Close the side door.** The app port, and with a CDN also the server itself, must not be reachable around SableWarden.

## 5. Check that it works

1. The site, sign in, uploads and live updates work as before.
2. Open `https://example.com/.env` from another network. The keys that appear are planted fakes, not real ones. If the app had a real `.env` there, that is an emergency: see `secure-my-app`.
3. `sudo sablewarden report -data /var/lib/sablewarden` shows this visit with the **real** address of the visitor. If it shows `127.0.0.1` or an address of the CDN, repair the trusted proxies first.
4. The panel is on `127.0.0.1:9090`, never public. From the own computer: `ssh -L 9090:127.0.0.1:9090 user@server`, then http://localhost:9090. The user reads the password with `sudo sablewarden password -data /var/lib/sablewarden`. Do not print it into the chat.

## 6. Look at the site from outside

```bash
sablewarden scout -site https://example.com
```

It reads only, and works only on a site that proves it belongs to the user. Without SableWarden in front it shows a text to publish first. Repair what it finds, the worst first.

## 7. Later, with the user

* **Alerts**: Discord, Telegram or a webhook, set in the same file. The keys are entered by the user. `sablewarden test-alert` tries them.
* **Blocking** only after about a week of watching. Look at `would_block` in the report together. If no honest visitor is there, set `SABLEWARDEN_BLOCKING=true`. Do not turn it on by yourself.
* **Throwaway email**: skill `stop-junk-accounts`.
* **Privacy**: the log holds IP addresses, so the privacy policy should mention it.

Finish with what runs where, how to stop it, how to go back, and what you did not test. SableWarden does not replace updates, second factors or repairs in the code. Say so.
