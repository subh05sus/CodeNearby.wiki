This page outlines how to deploy the CodeNearby platform on **Vercel** for simplicity or a **VPS** for full control and performance.

---

## Option 1: Deploying on Vercel (Recommended for Simplicity)

### Step 1: Import GitHub Repo

Go to [vercel.com/import](https://vercel.com/import) and connect your GitHub account. Select the CodeNearby repo.

### Step 2: Environment Variables

In the Vercel dashboard:

* Navigate to your project > Settings > Environment Variables.
* Add all the keys from `.env.example`.

Example:

```
NEXTAUTH_SECRET=
MONGODB_URI=
...
```

> Use the **Production** and **Preview** environment tabs appropriately.

### Step 3: Set Build Settings

Ensure the default settings are:

* Framework Preset: **Next.js**
* Root Directory: `./`

### Step 4: Deploy

Click **Deploy**. It will auto-detect the framework and deploy to `https://<project-name>.vercel.app`.

