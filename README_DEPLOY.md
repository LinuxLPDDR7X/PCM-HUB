# PCM // CBT HUB (PWA) — Step-by-Step Firebase + Vercel Setup Guide

Follow these exact steps in order. No prior Firebase experience needed — takes ~10 minutes total and costs ₹0 on Firebase Spark + Vercel Hobby.

---

## PART 1: Set Up Firebase (Google Login + Cloud Database)

### Step 1: Create Your Firebase Project
1. Open [console.firebase.google.com](https://console.firebase.google.com/) and sign in with your Google account.
2. Click **"Create a Firebase project"** (or **"Add project"**).
3. Enter a name like `pcm-cbt-hub` → click **Continue**.
4. You can turn **OFF** Google Analytics (not needed) → click **Create project** → wait ~20 seconds → click **Continue**.

### Step 2: Turn On Google Login
1. In the left sidebar, click **Build → Authentication**.
2. Click **Get started**.
3. Under **Sign-in method**, click **Google**.
4. Flip the **Enable** switch to **ON**.
5. Pick your Gmail under **Project support email** → click **Save**.

### Step 3: Create the Cloud Firestore Database
1. In the left sidebar, click **Build → Firestore Database**.
2. Click **Create database**.
3. Choose location: **`asia-south1 (Mumbai)`** (fastest for India) → click **Next**.
4. Select **Start in production mode** → click **Create**.

### Step 4: Paste Security Rules (Protects Mistakes & Invites)
1. Inside **Firestore Database**, click the **Rules** tab at the top.
2. Delete everything in the editor and paste the full contents of `firestore.rules` from this folder.
3. Click **Publish**.

### Step 5: Copy Your Firebase Web App Config
1. Click the **Gear icon** next to *Project Overview* (top-left) → click **Project settings**.
2. Scroll down to **Your apps** and click the **`</>` (Web)** icon.
3. Enter nickname `pcm-cbt-hub-web` (leave "Firebase Hosting" unchecked) → click **Register app**.
4. Copy the `firebaseConfig` object shown on screen (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`).

### Step 6: Paste Config into `index.html`
1. Open `index.html` in VS Code / Notepad.
2. Search for `const FIREBASE_CONFIG = {` (near the top of the `<script>` tag).
3. Paste your 6 values inside the quotes and save `index.html`.

---

## PART 2: Deploy on Vercel & Authorize Google Login

1. Push this entire folder (`index.html`, `manifest.json`, `sw.js`, `vercel.json`, `icons/`, etc.) to a GitHub repo and deploy it on [vercel.com](https://vercel.com) as a static site (Framework Preset: **Other**, Output Directory: leave blank).
2. Copy your live Vercel domain (example: `pcm-cbt-hub.vercel.app` — **without** `https://`).
3. **CRITICAL STEP (Google Login won't work without this!):**
   - Go back to **Firebase Console → Authentication → Settings tab → Authorized domains**.
   - Click **Add domain** → paste `your-app-name.vercel.app` → click **Add**.

---

## PART 3: Install as an Android App (PWA)
1. Open your live Vercel URL in **Chrome on Android**.
2. Tap the **Install App** button in the top bar (or Chrome menu `⋮` → **Add to Home screen / Install app**).
3. It installs like a native full-screen dark app with its own icon!

---

## PART 4: Invite & Compare With Your Study Partner
1. Sign in with Google on your device; your partner signs in with their Google account on theirs.
2. In the **Telemetry** column → click **Compare Partners (+ Invite)** → enter your partner's Gmail → **Send Invite**.
3. Your partner sees an **Incoming Request** badge → clicks **Accept** → head-to-head chapter comparison unlocks for both of you!
