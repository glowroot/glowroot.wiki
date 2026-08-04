This page explains **Administration → Users** and **Administration → Roles**.

---

## Default: anonymous access

A fresh install allows **anonymous** UI access until you add users and tighten roles. Anyone who can reach the UI port can view data and (with default permissions) change configuration.

For production, define at least one admin user and restrict anonymous permissions early.

---

## Users

Each user has a username, password, and one or more **roles**. Passwords are stored hashed in Glowroot config (embedded H2 or Central Cassandra).

Use **Change password** (profile menu) for the logged-in user; admins manage other accounts under Administration → Users.

---

## Roles and permissions

Roles are named bundles of **permissions** such as:

- View vs edit for configuration areas (`config:view`, `config:edit`, …)
- Administration actions (`admin:edit:storage`, `admin:edit:web`, …)
- Agent rollup scope on Central (which agents a user may see or configure)

Permissions gate both UI pages and `/backend/…` JSON endpoints. If an action fails with forbidden/unauthorized, check the user’s roles first.

On **Central**, some permissions are scoped per agent rollup; on **embedded**, the single agent tree is implicit.

---

## API authentication

The UI API does **not** use HTTP Basic auth.

1. `POST /backend/login` with JSON `{"username":"…","password":"…"}`  
2. Reuse the **`GLOWROOT_SESSION_ID`** session cookie on later requests.

Full curl examples: [[HTTP API and export]].

If anonymous access is still allowed, some read-only endpoints may work without login — do not rely on that in production.

---

## See also

- [[HTTP API and export]]
- [[Administration-Web]]
- [[Troubleshooting Tips]]
