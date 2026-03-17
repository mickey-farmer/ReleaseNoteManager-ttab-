# Deploy Release Notes Manager to Render

This guide walks you through hosting the app on [Render](https://render.com) so anyone with the URL can use it. Credentials (Confluence, Jira, AI keys) stay in each user's browser—the server stays stateless.

---

## 1. Push your code to GitHub

Make sure your project is in a GitHub repo and pushed (e.g. `ReleaseNotesManager`). Render will clone from there.

```bash
cd /path/to/ReleaseNotesManager
git add .
git commit -m "Add Render deployment config"
git push origin main
```

---

## 2. Create a Render account and connect GitHub

1. Go to [render.com](https://render.com) and sign up (or log in).
2. Click **Dashboard** → **New** → **Web Service**.
3. Connect your GitHub account if you haven’t already (Render will ask for repo access).
4. Select the repo that contains **ReleaseNotesManager** (e.g. `ReleaseNotesManager` or `confluence-release-manager`).
5. Confirm the **Branch** (e.g. `main`).

---

## 3. Configure the Web Service

Use these settings (they match `render.yaml` if you use the blueprint later):

| Field | Value |
|-------|--------|
| **Name** | `release-notes-manager` (or any name you like) |
| **Region** | Choose one (e.g. Oregon) |
| **Runtime** | **Node** |
| **Build Command** | `npm run install:all && npm run build` |
| **Start Command** | `npm start` |
| **Instance Type** | Free (or paid if you need more resources) |

Optional: under **Environment**, add:

| Key | Value |
|-----|--------|
| `NODE_ENV` | `production` |

(Render often sets `NODE_ENV=production` for web services automatically.)

---

## 4. Deploy

1. Click **Create Web Service**.
2. Render will clone the repo, run the build command, then start the app. The first deploy can take a few minutes (installing deps and building the React client).
3. When the build succeeds, Render assigns a URL like:
   - `https://release-notes-manager-xxxx.onrender.com`

---

## 5. Open the app

1. Open that URL in your browser.
2. You should see the Release Notes Manager UI.
3. Open **Settings** (e.g. top-right) and add your Confluence (and optional Jira / AI / LaunchNotes) credentials. They are stored only in your browser.

---

## 6. (Optional) Use a Blueprint instead of manual setup

If your repo has `render.yaml` in the root:

1. In Render Dashboard: **New** → **Blueprint**.
2. Connect the same repo and branch.
3. Render will create the Web Service from the YAML (same build/start commands and env).

You can still change the service name or region in the Render dashboard after creation.

---

## Troubleshooting

- **Build fails on "npm run build"**  
  Ensure both root and `client` dependencies install: the build command is `npm run install:all && npm run build`.

- **Blank page or "Cannot GET /"**  
  Confirm `NODE_ENV=production` is set so the server serves the built client from `client/build`.

- **API errors in the browser**  
  The app is designed to be served from the same origin as the API. Don’t host the frontend and backend on different domains unless you change the client to use an API base URL and configure CORS.

- **Free instance spins down**  
  On the free tier, the service may sleep after inactivity. The first request after that can be slow until it wakes up.

---

## Security note

Credentials are stored in the browser and sent to your server only when making Confluence/Jira/AI requests. Use HTTPS (Render provides it) and, for sensitive teams, consider restricting CORS or putting the app behind your own auth.
