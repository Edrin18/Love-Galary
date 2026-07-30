# Our Love Gallery 💛

A private, password-protected photo & video gallery for two people — built to run on
[Render](https://render.com) with files stored safely in the cloud (not on any one
person's laptop, so both of you can always reach it).

## What it does
- One shared password to get in the door
- A "who am I" picker (your name / her name) so uploads are tagged
- Drag-and-drop upload of photos and videos, with a caption
- A **second password** (`EdrinSwethaMJ` by default) required specifically to play any video
- Favorite (♥) memories, filter by Photos / Videos / Favorites / Uploaded by me
- Delete — only the person who uploaded something can remove it
- An "About Us" page with your names, anniversary date, and a live days-together counter
- Fully responsive, works on phones

## How it's built
- **Node.js + Express** server, **EJS** templates
- **Cloudinary** stores the actual photo/video files (free tier: 25GB storage + bandwidth/month)
- **MongoDB Atlas** stores captions, who-uploaded-what, and favorites (free tier: 512MB, permanent)
- Sessions stored in Mongo too, so logins survive server restarts

You need free accounts with Cloudinary and MongoDB Atlas — Render itself does not keep
uploaded files permanently on its free tier, so this is the correct free setup rather
than a workaround.

---

## 1. Create your free accounts (10 minutes)

### MongoDB Atlas (database)
1. Go to mongodb.com/atlas and sign up free.
2. Create a free "M0" cluster.
3. Under **Database Access**, create a user with a password.
4. Under **Network Access**, add `0.0.0.0/0` (allow from anywhere — needed since Render's IP isn't fixed).
5. Click **Connect > Drivers**, copy the connection string. It looks like:
   `mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/lovegallery`
   Replace `<user>` and `<password>` with what you set in step 3, and add `/lovegallery` before the `?`.

### Cloudinary (photo/video storage)
1. Go to cloudinary.com and sign up free.
2. Your dashboard shows **Cloud Name**, **API Key**, and **API Secret** right away — copy all three.

---

## 2. Push this project to GitHub
1. Create a new **private** repository on GitHub (keep it private — it's just for you two).
2. Upload/push everything in this folder to that repo.

---

## 3. Deploy on Render
1. Go to render.com, sign up/log in, click **New > Web Service**.
2. Connect your GitHub repo.
3. Render will detect `render.yaml` automatically — click **Apply**.
   (If it doesn't, set these manually: Build Command `npm install`, Start Command `npm start`.)
4. When prompted, fill in the environment variables it asks for:
   - `SITE_PASSWORD` — the shared password you'll both type to enter
   - `VIDEO_PASSWORD` — the extra password for videos (defaults to `EdrinSwethaMJ` if you type that)
   - `MONGODB_URI` — the connection string from step 1
   - `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — from step 1
   - `PARTNER_ONE_NAME`, `PARTNER_TWO_NAME` — your two names (already defaulted to Edrin & Swetha, edit if needed)
   - `ANNIVERSARY_DATE` — format `YYYY-MM-DD`
5. Click **Create Web Service**. First deploy takes 2–4 minutes.
6. Once it says "Live", open the URL Render gives you — that's your site.

**Important:** the free Render plan spins down after 15 minutes of no traffic and takes
~30–50 seconds to wake back up on the next visit. That's normal, not a bug.

---

## 4. Running it locally first (optional, to test)
```bash
npm install
cp .env.example .env
# fill in .env with your real values
npm run dev
```
Then open `http://localhost:3000`.

---

## Changing things later
- **Change either password:** update `SITE_PASSWORD` or `VIDEO_PASSWORD` in Render's
  Environment tab, then click "Manual Deploy" or wait for auto-restart.
- **Change names / anniversary date:** update `PARTNER_ONE_NAME`, `PARTNER_TWO_NAME`,
  `ANNIVERSARY_DATE` the same way.
- **Storage limits:** Cloudinary's free tier is generous (25GB) but not infinite — if you
  ever outgrow it, Cloudinary's paid tiers or an AWS S3 bucket are drop-in upgrades.

## A note on privacy
This app is as private as: (1) your two passwords, and (2) keeping your GitHub repo and
Render dashboard private. Don't share the site URL or passwords with anyone else, and
don't make the GitHub repo public since `.env` values shouldn't leak — though `.gitignore`
already keeps your real `.env` out of the repo either way.
