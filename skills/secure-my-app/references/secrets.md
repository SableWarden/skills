# Keys and secrets

## Find them without showing them

These commands print names of files and commits, never the value.

Files in the project:

```bash
git grep -lIE '(sk_live_|sk-ant-|sk-proj-|service_role|sb_secret_|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}|xox[baprs]-|-----BEGIN [A-Z ]*PRIVATE KEY)'
```

Files with secrets that were ever committed:

```bash
git log --all --diff-filter=A --name-only --format= -- '.env*' '**/.env*' '*.pem' '*.key' '**/credentials*.json' | sort -u
```

Commits that added or removed a kind of key:

```bash
git log --all --oneline -S'sk_live_'
```

A hit can be an example or a test key. Look at the place, and still do not repeat the value.

## Also look here

* **The browser.** Everything in the frontend is public, including variables that start with `NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_` or `REACT_APP_`. Search the finished build too, and check whether source maps are published.
* Images and build layers of Docker (`COPY . .` without `.dockerignore`), logs of CI, mobile apps, Postman files, `.mcp.json` and `.claude/settings.local.json`.
* Fallbacks such as `process.env.JWT_SECRET || "secret"`. Refuse to start instead.
* Log lines and error pages with headers, tokens or whole requests.

These are meant to be public: Supabase publishable or `anon` keys, Firebase web keys, Stripe `pk_` keys. They are safe only when the rules behind them are right.

## Repair

1. **Replace the key at the service that issued it.** Deleting the line is not enough, because Git and copies remember. The user does this. Give them the name of the key, where it is used and the order: create the new one, put it into the hosting settings, deploy, test, then turn off the old one.
2. Look at the service for foreign use since the day of the leak.
3. Move the key to the settings of the hosting and read it only on the server.
4. Add the file to `.gitignore` and leave an `.env.example` without values.
5. Give the new key fewer rights, a spending limit and its own purpose.

Rewriting Git history is optional once the key is dead. It breaks other people's copies, so never do it without asking.
