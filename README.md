# RCCM Bulletin

A two-page web app that produces the weekly printable bulletin for Redeemer Christian Church Manila. Content is stored in **Firebase Realtime Database**, so updating the bulletin means editing the data and clicking Save.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Public website. A single scrolling page that looks like bulletin.redeemermanila.org. Reads from Firebase in real time. Has a Download PDF button. |
| `print.html` | Booklet view. Renders the bulletin as six landscape spreads matching the printed PDF. Use its Print / Save PDF button. `print.html?print=1` opens the print dialog automatically. |
| `edit.html` | Editor. Edits all bulletin data and the song library on the page layouts, then saves to Firebase. |

All three files are standalone. There is no build step and nothing to install.

## Features

- **Auto date:** the viewer shows the coming Sunday in Manila time (today, if it is Sunday) and updates at midnight without a reload. The editor has an optional date override.
- **Song library:** save songs once (title, songwriters, lyrics), then pick them from a dropdown in the order of service.
- **Order of service:** add, delete and reorder items, with optional small notes (for example the Reader/Response lines).
- **Hide sections:** every section has a hide toggle. A hidden section leaves its page area blank so the print layout stays intact.
- **Editable content:** cover, welcome letter, reminders, doxology, announcements, Bible Reading groups, creed, giving, church plant, notes page and back cover.
- **Images and QR codes:** logo, pastor photo, giving QR, map and partner logos are uploaded in the editor. Facebook, prayer request and Bible Reading QR codes are generated from links you type in.
- **Print / Save PDF:** a button in the viewer prints the six spreads as a landscape booklet.

---

## Setup guide

### Step 1: Create the Firebase project

1. Go to the [Firebase console](https://console.firebase.google.com) and click **Add project**.
2. Name it (for example `rccm-bulletin`). Google Analytics is not needed, so you can turn it off.
3. Click **Create project**.

### Step 2: Register a web app and get the config

1. On the project home page, click the **Web** icon (`</>`).
2. Give the app a nickname (for example `bulletin`). Skip Firebase Hosting for now.
3. Click **Register app**.
4. Firebase shows a `firebaseConfig` object. Keep this page open, you need these values in Step 4.

### Step 3: Enable Realtime Database

> Use **Realtime Database**, not Firestore. The code calls `firebase.database()`, which only works with Realtime Database.

1. In the left menu, open **Build → Realtime Database**.
2. Click **Create Database**.
3. Pick a location. **Singapore (`asia-southeast1`)** is closest to Manila.
4. Choose **Start in locked mode** (you will set rules in Step 5).
5. After it is created, copy the database URL shown at the top of the Data tab. It looks like:
   `https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app`

You do not need Firestore, Storage or Authentication to get started. Images are saved inside the database as small data URLs, so Storage is not used.

### Step 4: Paste the config into both files

Open `index.html`, `print.html` and `edit.html`. Near the top of the script in each file, find this block and fill it in **in all three files** with the same values:

```js
const firebaseConfig = {
  apiKey: "",
  authDomain: "",
  databaseURL: "",   // the Realtime Database URL from Step 3
  projectId: "",
  appId: ""
};
```

`databaseURL` is not always included in the console snippet, so copy it from Step 3 if it is missing.

### Step 5: Set the database rules

Go to **Realtime Database → Rules**, paste one of the options below and click **Publish**.

**Option A: quick start (anyone with the URL can write)**

Fine for first-time setup and testing. Do not leave it this way on a public site, because anyone who finds `edit.html` could change your bulletin.

```json
{
  "rules": {
    "bulletin": {
      ".read": true,
      ".write": true
    }
  }
}
```

**Option B: restricted writes (recommended once it works)**

Everyone can read (the viewer), only signed-in users can write (the editor).

```json
{
  "rules": {
    "bulletin": {
      ".read": true,
      ".write": "auth != null"
    }
  }
}
```

Option B needs two extra things:

1. In the console, open **Build → Authentication → Sign-in method** and enable **Email/Password**. Then add your user under the **Users** tab.
2. `edit.html` does not have a login screen yet. Until one is added, saving will be denied under Option B. Either add a sign-in form to the editor, or keep Option A and protect the editor another way (for example, host it somewhere private or behind a password).

### Step 6: Host the files

Any static host works:

- **GitHub Pages:** push the repo, then Settings → Pages → deploy from the main branch.
- **Firebase Hosting, Netlify or Cloudflare Pages:** upload `index.html`, `print.html` and `edit.html`.
- **Locally:** open the files in a browser. This works, but a local server is more reliable than opening the file directly.

If you later use Authentication, add your domain (for example `bulletin.redeemermanila.org`) under **Authentication → Settings → Authorized domains**.

### Step 7: Add the first bulletin

1. Open `edit.html`. The status in the header should say it started from the current bulletin's content.
2. Fill in the items that are not pre-filled:
   - song lyrics (in the **Song library**)
   - the creed text
   - images: cover logo, pastor photo, giving QR, church plant map, partner logos
   - QR links: Bible Reading contact form and prayer request form
3. Click **Save to Firebase**. The status shows the save time.
4. Open `index.html` to check the website, and `print.html` to check the six spreads.

---

## Weekly workflow

1. Open `edit.html`.
2. Update the **Order of service** (people, scripture, message title) and pick the songs for the week from the saved library.
3. Update announcements and any other changed sections.
4. Click **Save to Firebase**.
5. Open `print.html`, then use **Print / Save PDF** (or use the Download PDF button on `index.html`).

The date updates by itself. Use the date override only for a special service on another day.

---

## Database structure

All data lives under one node, `bulletin`:

```
bulletin/
  time, dateOverride, serviceName, tagline, venue
  about, fb, fbQr, email, phone
  welcome, pastorName, pastorRole, reminders[]
  doxology{}, announcements[], groups[]
  groupsQr, prayerQr, prayerCaption
  order[]        // { kind: "text" | "song", label, ref, person, note, songId }
  songs{}        // { title, writers, lyrics } keyed by id
  creed{}, giving{}, plant{}
  images{}       // logo, pastor, giveQr, map, partners[] (data URLs)
  hidden{}       // section keys set to true are hidden
```

You can view and edit this directly in the console under **Realtime Database → Data**, and export it as JSON from the three-dot menu for backup.

## Page layout

The booklet prints as landscape spreads, so pages are arranged for folding rather than in reading order:

| Spread | Left | Right |
| --- | --- | --- |
| 1 | Back cover | Cover |
| 2 | Welcome (1) | Doxology, announcements, Bible Reading (10) |
| 3 | Song 4 (9) | Order of service (2) |
| 4 | Song 1 (3) | Reflection notes (8) |
| 5 | Giving and church plant (7) | Song 2 (4) |
| 6 | Creed (5) | Song 3 (6) |

The first four `song` items in the order of service fill the four song pages. Extra songs are ignored, and the editor shows a warning.

## Lyrics format

- Put section labels such as `[Verse 1]` or `[Chorus]` on their own line to show them in bold.
- Blank lines are kept.
- Make sure you have the right to reproduce each song (for example through CCLI) before printing.

## Printing

- Open `print.html` and click **Print / Save PDF**.
- Page size is set to 1308 x 924 px (landscape) with no margins.
- Turn off browser headers and footers in the print dialog.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Viewer says "Add your Firebase config" | The config block in `index.html` is empty or invalid. |
| Editor says "Firebase not configured" | Fill in the config block in `edit.html`. |
| Save fails with "Permission denied" | Check the rules in Step 5. Option B needs a signed-in user. |
| Viewer says "No bulletin published yet" | Open `edit.html` and click Save to Firebase once. |
| Viewer says "Could not read Firebase" | Check that `databaseURL` is correct and the read rule is `true`. |
| QR codes do not show | The viewer needs internet access, since QR images come from `api.qrserver.com`. |
| A song page is blank | The song item has no saved song picked, or the library entry has no lyrics. |

## Notes

- Fonts: Inter (Google Fonts), with Helvetica/Arial fallback.
- Uploaded images are stored as data URLs in the database, so keep them small.
- The Firebase web config is not a secret. Your database rules are what protect your data.
