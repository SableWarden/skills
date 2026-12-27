# Text from strangers

Everything that a visitor can influence counts: body, address, headers, cookies, file names, uploaded files, webhooks, imported data and what they saved earlier.

| Danger | Look for | Repair |
|---|---|---|
| **SQL injection** | Text joined into a query: `` `... ${id}` ``, f strings, `$queryRawUnsafe`, `sql.raw`, column names from the request | Parameters. For names of columns and directions, a fixed list. |
| **NoSQL injection** | A body object passed into `find()`, so a password can be `{"$ne": null}` | Check that each field is a string |
| **Commands** | `exec`, `shell=True`, `system` with input | Call the program with a list of arguments and no shell. Refuse values that start with `-`. |
| **Scripts in the page (XSS)** | `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `\|safe`, Markdown with HTML, links that start with `javascript:` | Let the framework escape. Clean needed HTML with a known library. Allow only `http` and `https` in links. |
| **Paths** | `../` in a file name, unpacking archives | Own names for files. Resolve the path and check that it is still inside the folder. |
| **The server opens an address (SSRF)** | Link previews, import from URL, PDF makers, webhooks that users set, image proxies | Allow known hosts. Otherwise refuse private, local and cloud metadata addresses **after** looking up the name, connect to that very address, and check again after each redirect. |
| **Redirect to a foreign site** | `redirect(req.query.next)` | Allow only paths on the same site. `//evil.example` and `/\evil.example` are not such paths. |
| **Unsafe objects** | `pickle`, `yaml.load`, `unserialize`, `eval`, templates made from input | A plain format such as JSON |
| **Special keys** | Merging a body into an object, so `__proto__` gets in | Copy named fields only |

Check the type, length and range of every field on the server. A schema library such as Zod or Pydantic is good for this, but a valid form does not prove that the visitor **may** do it. See access.md.

## Webhooks

Verify the signature over the **raw** body with the library of the sender. In Express the route needs `express.raw({ type: "application/json" })` and must come **before** `express.json()`. Then refuse old messages, and make sure that the same message twice does not count twice. After a payment, trust the amount from the provider, not from the browser.

## Changes from a foreign page (CSRF)

With sign in by cookie, every change needs `SameSite=Lax` or `Strict`, and a token or a check of `Origin`. No change through GET. CORS must not answer any `Origin` together with `Access-Control-Allow-Credentials: true`.
