# Who may read and change what

The most common serious hole: the app checks **that** someone is signed in, but not **whose** record they ask for.

## What to look for

* A record loaded by an id from the address, the body or a form, without the owner in the same query.
* An owner, role, price, plan or organisation taken from the request. These come from the session or the database.
* A whole request body written to the database (`data: req.body`, `update(input)`). A visitor adds `"role": "admin"`. Allow named fields only.
* A check only in the interface: a hidden button, a redirect in the browser, a layout.
* Lists, search, exports, file downloads, old API versions and GraphQL fields that return more than the page shows.
* Admin routes that check only for a signed in user.
* Members of one organisation who can reach another one by changing its id.

Repair: put the owner into the query, so that a forgotten `if` cannot matter.

```js
const invoice = await db.invoice.findFirst({ where: { id, userId: session.user.id } });
if (!invoice) return notFound();
```

## Supabase

The key in the browser is public, so the rules of the database are the only protection.

Tables without rules, to run in the SQL editor:

```sql
select tablename from pg_tables where schemaname = 'public' and not rowsecurity;
```

* Every table that the API exposes needs row level security **and** fitting policies. Security without a policy refuses everybody, which is safe but breaks the app. A policy `using (true)` lets everybody in.
* Reading and deleting need `using`, inserting needs `with check`. For updates write both, or a user can hand a row over to someone else.
* A policy decides about rows, not columns. If a user may edit their own row and it holds `role`, `team`, `plan` or `credits`, they can change these too. Give the right for single columns, as below, or move them to another table.
* Never use `user_metadata` for rights. The user can change it. `app_metadata` is set only by the server.
* Views skip the rules unless they were created with `security_invoker = true`. With it, a view that reads `auth.users` fails, because users may not read that table. Leave the email out, or keep the view as it is with `where u.id = auth.uid()` and no rights for `anon`. Functions with `security definer` skip them too and must check the caller.
* Storage buckets have their own policies. A public bucket is readable by anyone who has the address.
* The secret or `service_role` key skips all rules. It belongs only on the server, and the code that uses it must check the user itself.

```sql
alter table public.notes enable row level security;
create policy "own notes" on public.notes for all to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);
```

A user may change the name in the own row and nothing else:

```sql
revoke update on public.members from anon, authenticated;
grant update (name) on public.members to authenticated;
```

Before you turn rules on for a table that is in use, find every place that reads it. Otherwise the app stops working.

## Firebase

* Look for `allow read, write: if true`, rules with only a date, and `if request.auth != null` on data that belongs to one person.
* Compare `request.auth.uid` with the owner, for the stored record and, on writing, for the new one (`request.resource.data`).
* Cloud Storage has separate rules. The Admin SDK skips all rules.

## Next.js and similar

* A server action is a public address that anyone can call, also when no button shows it. Check the user and the rights inside each one.
* Middleware is a convenience, not the only lock. Check again where the data is read.
* Everything passed to a client component reaches the browser. Pass the fields that are shown, not the whole user.

## Test

Two users and one organisation each. For every way in: signed out, user B with the id of user A, a normal user on an admin route. Expect 401, 403 or 404 and an unchanged database.
