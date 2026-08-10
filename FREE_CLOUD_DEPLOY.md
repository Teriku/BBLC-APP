# Totally Free Cloud Server for BBLC

You can host the BBLC API **100% free** (no paid plan required).

## Option A — Render Free (recommended permanent host)

Render Free Web Service:
- Cost: **$0**
- Public HTTPS URL
- Sleeps after idle (~15–30s wake on first request)

### Steps

1. Create a free account: https://dashboard.render.com/register
2. Push this project to GitHub (or upload the `server` folder).
3. In Render: **New** → **Web Service**
4. Connect the repo (or use Blueprint with `server/render.yaml`)
5. Settings:

| Setting | Value |
|---------|-------|
| Root Directory | `server` |
| Runtime | Node |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Instance Type | **Free** |
| Health Check Path | `/health` |

6. Deploy. Copy your URL, example:

```text
https://bblc-api.onrender.com/
```

7. Put it in project `gradle.properties`:

```properties
API_BASE_URL=https://bblc-api.onrender.com/
```

8. Rebuild/reinstall the Android app.

Optional free database: add MongoDB Atlas free URI as `MONGODB_URI` in Render Environment (see `server/README.md`). Without it, the free server still works with in-memory demo data.

## Option B — Free temporary public URL (right now)

If the API is running on your PC:

```bash
cd server
npm start
npx localtunnel --port 3000
```

You get a free URL like `https://something.loca.lt`.  
This only works while your computer is on.

## Option C — Docker on any free host

`server/Dockerfile` works with free tiers on:
- Render
- Fly.io (free allowance)
- Koyeb free

## After deploy — point the Android app

`gradle.properties`:

```properties
API_BASE_URL=https://YOUR-FREE-URL/
```

Login screen should show **Online** when the free cloud server is reachable.
