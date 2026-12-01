# Sentinel Docs

[![CI](https://github.com/Isaiasv45/sentinel-docs/actions/workflows/ci.yml/badge.svg)](https://github.com/Isaiasv45/sentinel-docs/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-22.13%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A collaborative document editor with role-based sharing. You can write rich text with autosave, import `.docx` / `.md` / `.txt` files, and share each document as **owner**, **editor** or **viewer**. Permissions are enforced on the server, not just hidden in the UI.

**▶ Live demo:** https://ajaia-docs-hrva.onrender.com
<sub>Free hosting tier: the first load after a while can take 30–50 s while the server wakes up.</sub>

![Rich text editor](docs/screenshots/3-editor.png)

<table>
  <tr>
    <td><img src="docs/screenshots/2-home.png" alt="Home: my documents and shared with me"></td>
    <td><img src="docs/screenshots/4-sharing.png" alt="Sharing dialog with owner, editor and viewer roles"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home: <b>My documents</b> and <b>Shared with me</b></sub></td>
    <td align="center"><sub>Sharing by email with <b>edit</b> or <b>view</b> roles</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/5-viewer-read-only.png" alt="Viewer sees the document read-only"></td>
    <td><img src="docs/screenshots/1-login.png" alt="Demo sign-in screen"></td>
  </tr>
  <tr>
    <td align="center"><sub>A viewer gets a read-only document</sub></td>
    <td align="center"><sub>Demo sign-in: pick a user, no password</sub></td>
  </tr>
</table>

## Features
- **Rich text editing:** headings, bold, italic, underline, strikethrough, lists, quotes and links (Quill 2).
- **Autosave:** debounced saves with a *Saving… / Saved / Not saved* indicator, retry on failure, and a flush when you leave the page.
- **File import:** turn a `.txt`, `.md` or `.docx` file (max 2 MB) into a new document, or insert it into the one you're editing. Imported HTML is sanitised.
- **Sharing with roles:** share by email as *Can edit* or *Can view*, change the role, or revoke access. The home screen separates **My documents** from **Shared with me**.
- **Server-side access control:** a single middleware checks every document route. Users without access get `404` so document ids don't leak, and viewers get `403` on writes.
- **Persistence:** SQLite through Node's built-in `node:sqlite`, so there are no native modules to compile.

## Try it
Sign-in is mocked: pick a demo user, no password needed. Use **Switch user** to change.

| User | Email | Role in the "Welcome" doc |
|---|---|---|
| Alice Owner | alice@sentinel.test | Owner |
| Bob Editor | bob@sentinel.test | Can edit |
| Carol Viewer | carol@sentinel.test | View only |

**Sharing in 30 seconds:** sign in as Alice → **New document** → **Share** → `carol@sentinel.test`, *Can view* → **Switch user** → Carol. The document shows up under **Shared with me** and opens read-only.

## Tech stack
| Layer | Choice | Why |
|---|---|---|
| Backend | Node.js, Express 5 | One service serves the API and the frontend |
| Database | SQLite (`node:sqlite`) | Zero setup: `npm install && npm start` just works |
| Frontend | Vanilla JS + Quill 2 | One screen-level app doesn't need a framework |
| Import | `mammoth` (.docx), `marked` (.md) | Converts files to HTML, which is then sanitised |
| Tests | `node:test` | API tests against an in-memory database |
| CI / Deploy | GitHub Actions, Render | Tests on every push, one-click blueprint deploy |

## Architecture
```
Browser (vanilla JS + Quill) ──JSON / multipart──▶ Express 5 ──▶ SQLite
                                                     │
                                          access.js: owner / editor / viewer
```

```
src/app.js        routes, validation, error handling
src/access.js     permission rules (owner / editor / viewer)
src/db.js         schema and seed data
src/importer.js   .txt / .md / .docx → sanitised HTML
public/           frontend (vanilla JS + Quill 2)
test/             API tests
docs/             architecture notes, AI workflow note, screenshots
```

More detail and the design trade-offs are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run locally
Requires **Node.js 22.13 or newer**.
```bash
npm install
npm start      # http://localhost:3000
npm test       # API tests on an in-memory database
```

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `DB_PATH` | `./data/app.db` | SQLite file location |
| `COOKIE_SECRET` | dev value | Signs the session cookie. Set it in production. |

Delete the `data/` folder to reset to the demo data.

## Deploy
The repo includes a [Render](https://render.com) blueprint (`render.yaml`): **New → Blueprint**, pick the repo, done. On the free tier the disk is temporary, so the data resets to the demo seed on each restart.

## Roadmap
- [ ] Postgres for durable storage
- [ ] Edit-conflict detection (optimistic concurrency on `updated_at`)
- [ ] Version history
- [ ] Export to Markdown and PDF
- [ ] Browser end-to-end tests with Playwright
- [ ] Real-time co-editing (CRDT, e.g. Yjs)

## License
[MIT](LICENSE) © Isaias Velazquez
