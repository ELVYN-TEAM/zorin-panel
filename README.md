<p align="center"><img src="assets/preview.png" width="180" alt="Zorin Panel"></p>

<h1 align="center">Zorin Panel</h1>
<p align="center"><b>A Cloudflare Workers VPN panel.</b><br>Clean admin interface, serverless core.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Cloudflare%20Workers-F38020?style=flat-square">
  <img src="https://img.shields.io/badge/database-D1-orange?style=flat-square">
  <img src="https://img.shields.io/badge/version-1.0-blue?style=flat-square">
</p>

---

## About

Zorin Panel is the management panel behind Zorin VPN, running entirely on Cloudflare Workers with a D1 database. No server to babysit — deploy it, log in, and manage users and subscriptions from a clean dashboard.

## Features

- **Serverless** — Cloudflare Workers + D1, nothing to maintain
- **Clean admin UI** — users, plans and subscriptions at a glance
- **Fast everywhere** — edge-deployed by default
- **Simple source layout** — worker, schema and assets included

## Download

Get `Zorin-Panel-Cloudflare-final.zip` from **[Releases](../../releases)**.

## Deploy

1. Create a Cloudflare Worker and a D1 database.
2. Apply `schema.sql` to the database.
3. Deploy `worker.js` with your own bindings and secrets.

> No tokens, passwords or account credentials are included. Configure your own.

---

<p align="center">Made by <b>Arian Pirehadi</b> · ELVYN TEAM</p>
