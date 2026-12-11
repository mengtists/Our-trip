# Our trip

A shared trip planner for two people, built for phones. Everything you change shows up on the other person's phone straight away.

- **Plan**: day-by-day itinerary. Tick each stop when you've done it.
- **Map**: every stop opens in Google Maps, plus directions for a whole day.
- **Budget**: log spending in yen or baht, split 50/50 or personal, see who owes whom.
- **Tasks**: shared checklist with packing, booking and shopping categories.
- **Notes**: shared notes, each one linked to a day.
- **¥ → ฿ button**: quick yen/baht converter on every tab.

The code has no trip details in it. Your itinerary lives only in your own Firebase database.

## Setup (about 5 minutes)

### 1. Create a Firebase project
1. Go to <https://console.firebase.google.com> and tap **Create a project**. Any name works, for example `our-trip`. You can turn off Google Analytics.
2. On the project home, tap the **Web** icon (`</>`) to add a web app. Give it a name and skip Hosting.
3. Firebase shows a `firebaseConfig = { ... }` block. Copy it.

### 2. Turn on anonymous sign-in
**Build → Authentication → Get started → Sign-in method → Anonymous → Enable**.

### 3. Create the database
1. **Build → Firestore Database → Create database**.
2. Pick a location, for example `asia-southeast1` (Singapore), and choose **production mode**.
3. Open the **Rules** tab, replace everything with the contents of [`firestore.rules`](firestore.rules), and tap **Publish**.

### 4. Connect the app
Pick one of these:

- **Easiest:** open the site, paste the config into the box on the Plan tab and tap **Connect**.
- **Or:** paste the config into [`config.js`](config.js) as `window.FIREBASE_CONFIG = { apiKey: "...", ... };`. Then every phone connects without pasting anything.

### 5. Load the itinerary and share it
1. Tap **Sync & share → Import a trip file** and choose your trip `.json` file.
2. In the same box, tap **Copy link** and send the link to your travel partner. The link holds the trip's private code, so anyone who has it can open and edit the trip. Only send it to people you trust.

**Add to the home screen:** in Safari tap Share → Add to Home Screen. In Chrome tap ⋮ → Add to Home screen.

## Privacy
- The Firebase config in `config.js` is not a secret. Google designs it to be public. Access is controlled by `firestore.rules`.
- Each trip is stored under a long random code. The rules don't allow anyone to list trips, so a trip can only be opened by someone who has its link.
- **Sync & share → Download a backup** saves everything as a `.json` file.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app, in one file |
| `config.js` | Optional Firebase config |
| `firestore.rules` | Database security rules to paste into Firebase |
