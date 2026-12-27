# Sign in, uploads and abuse

## Sign in

* Prefer the sign in of the framework or a known service to an own one.
* Passwords are stored with Argon2id, scrypt or bcrypt. Never SHA or MD5.
* Attempts are limited per account **and** per address, also for reset codes and one time codes. Do not lock an account for good, or anyone can lock out its owner.
* Wrong password, unknown account and password reset give the same answer.
* Links for a reset are random, work once and expire within an hour. The address in the email comes from the configuration, not from the `Host` header.
* A new session starts at sign in. Changing the password ends the others.
* Cookies are `HttpOnly`, `Secure` and `SameSite`. A token in `localStorage` can be stolen by any script on the page.
* JWT: a known library, the algorithm named in the code, expiry, issuer and audience checked. Decoding is not verifying.
* OAuth: exact return address, `state` and PKCE. Join accounts by email only when the provider says that the email is verified.
* Admins use a second factor.

## Uploads

Check size and real type on the server. Give the file a new name. Store it outside the site folder or in object storage, on another domain when others can open it. SVG and HTML can carry scripts, so serve them as a download. Private files need a check of the owner or a short lived link.

## Things that cost money

List what a visitor can trigger: email, SMS, AI calls, image work, exports, search. For each one set

* a limit per user and per address, kept in a shared store when several servers run,
* a limit on size and time,
* a daily total, and a spending limit with an alert at the provider.

The address of a visitor comes from the proxy that you control. `X-Forwarded-For` from anyone else is made up.

Look for tricks with order and time: a coupon used twice at the same moment, a negative amount, a skipped step. Use a transaction or a unique rule in the database.

Many fake accounts? Use the skill `stop-junk-accounts`.
