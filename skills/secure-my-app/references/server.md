# Packages, server and settings

## Packages

* Run the check of the package manager: `npm audit --omit=dev`, `pip-audit`, `composer audit`, `bundle audit`, `govulncheck ./...`. Read whether the app uses the affected part. Start with the web framework and the sign in library.
* The lockfile is committed and the build installs from it (`npm ci`).
* Before adding a package check its exact name, age and source. AI assistants sometimes invent names, and attackers register them.

## Settings in production

* Debug mode is off. Error pages show no code, paths or versions.
* `.env`, `.git`, backups, source maps and API descriptions cannot be opened from outside.
* The database, Redis, queues and admin panels are not reachable from the internet, and have passwords anyway. Docker opens published ports **past** many firewalls, so use `127.0.0.1:5432:5432` or no port at all.
* The app does not run as root. Its database user cannot change the structure when it does not need to.
* HTTPS everywhere, with `Strict-Transport-Security`.
* Test versions are behind a login and hold no real data.

## Headers

A Content Security Policy that allows only needed sources, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `frame-ancestors` against foreign frames. Start the policy with `Content-Security-Policy-Report-Only` and try the pages, because a wrong one breaks the site.

## GitHub Actions

`permissions: contents: read` by default, foreign actions pinned to a commit, no code of strangers under `pull_request_target`, and no `${{ github.event... }}` text inside `run:`. Pass it through `env:`.

## When it goes wrong

A backup that was restored once, a copy that the server cannot delete, and logs of sign ins, changes of rights and admin actions without passwords or tokens.
