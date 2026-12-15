# RCCM Bulletin

A two-page web app that produces the weekly printable bulletin for Redeemer Christian Church Manila. Content lives in Firebase Realtime Database, so updating the bulletin is a matter of editing the data and saving.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Viewer. Reads from Firebase in real time and renders the bulletin as six landscape spreads, matching the printed PDF. |
| `edit.html` | Editor. Edits all bulletin data and the song library, then saves to Firebase. |

Both files are standalone (no build step, no dependencies to install).

## Features

- **Auto date:** the viewer shows the coming Sunday in Manila time (today, if it is Sunday) and refreshes at midnight without a reload. An optional date override is available in the editor.
- **Song library:** save songs once (title, songwriters, lyrics) and pick them from a dropdown in the order of service.
- **Order of service:** add, delete and reorder items, with optional small notes (for example Reader/Response lines).
- **Hide sections:** every section has a hide toggle. A hidden section leaves its page area blank so the print layout stays intact.
- **Editable content:** cover, welcome letter, reminders, doxology, announcements, Bible Reading groups, creed, giving, church plant, notes page and back cover.
- **Images and QR codes:** logo, pastor photo, giving QR, map and partner logos are uploaded in the editor (resized and stored in Firebase). Facebook, prayer request and Bible Reading QR codes are generated from the links you enter.
- **Print / Save PDF:** the viewer has a button that prints the six spreads as a landscape booklet.

## Setup

1. Create a Firebase project and enable **Realtime Database**.
2. Copy your web app config into the `firebaseConfig` block at the top of the script in **both** `index.html` and `edit.html`:

   ```js
   const firebaseConfig = {
     apiKey: "",
     authDomain: "",
     databaseURL: "",
     projectId: "",
     appId: ""
   };
   ```

3. Set database rules (see below).
4. Host the two files anywhere static (GitHub Pages, Firebase Hosting, Netlify) or open them locally.
5. Open `edit.html`, fill in the content and click **Save to Firebase**. The first time, the editor starts from the current bulletin's content.

## Database

All data is stored under one node:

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

### Suggested rules

The viewer only needs read access. Restrict writes, since the editor has no login of its own.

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

If you use these rules, add Firebase Authentication to `edit.html` (or write through a trusted environment), otherwise saving will be denied.

## Page layout

The booklet is printed as landscape spreads, so pages are imposed rather than in reading order:

| Spread | Left | Right |
| --- | --- | --- |
| 1 | Back cover | Cover |
| 2 | Welcome (1) | Doxology, announcements, Bible Reading (10) |
| 3 | Song 4 (9) | Order of service (2) |
| 4 | Song 1 (3) | Reflection notes (8) |
| 5 | Giving and church plant (7) | Song 2 (4) |
| 6 | Creed (5) | Song 3 (6) |

The first four `song` items in the order of service fill the four song pages. Extra songs are ignored.

## Lyrics format

In the song editor, put section labels such as `[Verse 1]` or `[Chorus]` on their own line to show them in bold. Blank lines are kept. Make sure you have the right to reproduce each song (for example through CCLI) before printing.

## Printing

- Click **Print / Save PDF** in the viewer.
- Page size is set to 1308 x 924 px (landscape) with no margins.
- Turn off browser headers and footers in the print dialog.

## Notes

- Fonts: Inter (Google Fonts), with Helvetica/Arial fallback.
- QR codes are generated through `api.qrserver.com`, so the viewer needs internet access for them.
- Uploaded images are stored as data URLs in the database; keep them small.
