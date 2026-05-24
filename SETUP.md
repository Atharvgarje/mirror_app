# Mirror App — Setup Guide

## Step 1: Firebase (5 min)

1. Go to https://console.firebase.google.com
2. Click "Add project" → name it "mirror-tracker" → Continue (disable Google Analytics) → Create project
3. Click the **</>** (Web) icon to add a web app → name it "mirror" → Register app
4. Copy the `firebaseConfig` object shown on screen
5. Open `index.html` and replace the config block near the top (lines with REPLACE_*)
6. In Firebase console → left sidebar → **Firestore Database** → Create database → Start in test mode → choose any region → Done

## Step 2: Vercel (3 min)

1. Go to https://vercel.com → Sign up free with GitHub
2. Install Vercel CLI: `npm i -g vercel`
3. Open terminal in this folder and run: `vercel`
4. Follow prompts — say Yes to everything
5. Done. Vercel gives you a URL like `https://mirror-abc123.vercel.app`

## Step 3: Add to phone home screen

**Android Chrome:** Open the URL → three dots menu → "Add to Home screen"
**iPhone Safari:** Open the URL → Share button → "Add to Home Screen"

It will appear as a real app icon. Opens fullscreen, no browser UI.

## What's saved

Every check-in is saved to Firestore under `logs/{date}`. Works across all devices logged into the same URL. Data is permanent and free (Firestore free tier = 50k reads/day, 20k writes/day — way more than you need).
