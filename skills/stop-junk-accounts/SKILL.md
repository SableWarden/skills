---
name: stop-junk-accounts
description: Stop fake sign ups made with throwaway email (tempmail) or by programs, and find such accounts that already exist. Use when the user mentions spam accounts, bots signing up, disposable email, tempmail, or people who take a free trial or free credits many times.
---

# Stop junk accounts

First find out what the fake accounts cost: free credits, emails, storage, spam to others. Protect that first. No single check is enough, so combine them and keep honest people in mind.

## 1. Refuse throwaway mailboxes

SableWarden publishes a free list of more than 12,000 domains. Save it in the project and check **on the server**, in the one place that every sign up passes, including invitations, changes of address and OAuth.

```bash
curl -fsSL https://raw.githubusercontent.com/SableWarden/sablewarden/main/internal/junkmail/domains.txt -o domains.txt
```

If you may not download it, give the user this command and say that the block does nothing until the file is there. Do not write a short list of your own in its place: it looks finished and stops almost nobody.

JavaScript:

```js
import { readFileSync } from "node:fs";
const junk = new Set(readFileSync("domains.txt", "utf8").trim().split("\n"));

export function isJunkMail(address) {
  const parts = address.trim().toLowerCase().replace(/\.+$/, "").split("@").pop().split(".");
  return parts.some((_, i) => junk.has(parts.slice(i).join(".")));
}
```

Python:

```python
junk = set(open("domains.txt", encoding="utf-8").read().split())

def is_junk_mail(address):
    parts = address.strip().lower().rstrip(".").split("@")[-1].split(".")
    return any(".".join(parts[i:]) in junk for i in range(len(parts)))
```

In another language do the same: compare the domain and each of its parents, so that `mail.yopmail.com` is found through `yopmail.com`. On serverless hosting make sure that the file is part of the build.

Test with `a@yopmail.com` and `a@mail.yopmail.com` (refused) and `a@gmail.com` and `a@icloud.com` (accepted). Tell the visitor kindly why and what to do. Some people use such a mailbox for privacy.

If SableWarden already stands in front of the app, `SABLEWARDEN_JUNK_MAIL=refuse` does this without code. Then test the form: it gets status 422.

With hosted sign in, such as Supabase, Clerk or Auth0, a check in the own form can be skipped by calling the service directly. Use its hook before a user is created, or its own setting. Read its current documentation.

## 2. Make many accounts expensive

1. **Confirm the email** before the account can do anything that costs money.
2. **Limit** new accounts per address and per day. People in an office or on a mobile network share an address, so do not set it to one.
3. **Add a check for programs**, for example Cloudflare Turnstile, and verify its answer on the server. A widget without that verification does nothing.
4. **Give free credits late**, after the first real use, and set a daily total for all new accounts.

## 3. Accounts that already exist

Count them before you propose anything. Look at the domain together with behaviour: confirmed or not, used or not, many from one address in one minute.

**Never delete accounts because of the domain alone.** Show the user the number and a few examples with the address partly hidden. Propose to limit them or to ask for a new address, and wait for a decision. Paying customers stay out of it.

## 4. Finish

Run the tests and sign up once as an honest user. Say what is still possible: the list stops the lazy ones, new services appear every day, and anyone can buy a domain. Suggest a new copy of the list every few months.
