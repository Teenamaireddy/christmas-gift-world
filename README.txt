# Christmas Gift World — setup guide

This is a Firebase-backed starter website for a shared Christmas gift-tree experience.

## Files
- `index.html` — complete frontend.
- `firestore.rules` — database access rules.
- `README.txt` — this guide.

## 1. Create a separate Firebase project
Use a separate project for Christmas Gift World rather than mixing it with DJGST Travels.

1. Open https://console.firebase.google.com/
2. Create a project, for example `christmas-gift-world`.
3. Add a Web App and copy its Firebase configuration.
4. In `index.html`, find `const firebaseConfig = { ... }`.
5. Replace each `PASTE_...` value with the matching value from your Firebase web app config.

Do not paste private service-account keys into the website. The normal Firebase web app config is intended to be used in client apps; the Firestore rules protect the data.

## 2. Enable Anonymous Authentication
Firebase Console → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.

## 3. Create Firestore
Firebase Console → Firestore Database → Create database.
Choose a location and create the database.

Open the Rules tab and replace the rules with the complete contents of `firestore.rules`, then click Publish.

## 4. Publish with GitHub Pages
1. Create a new GitHub repository, e.g. `christmas-gift-world`.
2. Upload `index.html` to the repository root.
3. Upload `firestore.rules` too (for reference; publish the rules in Firebase Console separately).
4. GitHub repository → Settings → Pages.
5. Select Deploy from a branch → `main` → `/ (root)` → Save.
6. Wait for GitHub Pages to publish the site.

## 5. Test
1. Open the published website.
2. Create a tree and copy its link.
3. Open that link in another browser/device (or a private/incognito window).
4. Choose Send a Gift, customize the box, write a message and send it.
5. Return to the tree owner's browser. The gift should appear live. Open it to reveal the message.

## Important current-version notes
- This starter uses anonymous Firebase sign-in. The browser keeps the anonymous account identity, so clearing browser data or changing browser/device can mean the owner can no longer manage the same tree. A future upgrade should add Google/email sign-in and account recovery.
- Tree details are public by tree code. Gift messages are readable only by the tree owner's signed-in account under the supplied rules.
- Anyone who has a tree link/code can submit a gift. Do not share private or sensitive information in messages.
- This first version supports one active tree per browser via local storage. Account dashboard, multiple trees, custom uploaded artwork, moderation/reporting, and gift deletion are future upgrades.
- This is a starter implementation. Test with two separate browser sessions before sharing widely.
