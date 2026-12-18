# Math Drop

**Play it: https://pranavdevansh123.github.io/math-drop/**

A free math game for kids: a question falls from the sky and you tap the right answer before it lands.

- **Normal**: Classic (3 lives), Timer (60 seconds) or Practice, Unranked or Ranked (Bronze I to Prodigy V).
- **Race friends**: one device hosts a race, friends join with a 4-letter code, everyone gets the same questions for 60 seconds with live positions. Device to device, no database.
- **Players & saves**: a save slot for each player, save files and save codes to back up or move progress.
- Daily, weekly, monthly and all-time leaderboards (the only part that uses a database), a name filter, installable as an app, works offline.

## Files

| File | What it is |
|---|---|
| `index.html` | The game |
| `manifest.json`, `sw.js` | Let it install as an app and work offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `og.png` | The picture shown when the link is shared on WhatsApp and elsewhere |

Upload **all of them** to the same folder.

## Step 1: Put it online with GitHub Pages

1. On github.com click **New repository**, name it `math-drop`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in all the files above, click **Commit changes**.
3. Open **Settings → Pages**. Under *Branch* choose **main** and **/ (root)**, click **Save**.
4. After a minute or two the game is at `https://YOUR-USERNAME.github.io/math-drop/`.

Everything works now, **races included**. The leaderboard is kept on each device until you do Step 2.

## Step 2 (optional): One leaderboard for everyone (Firebase, free)

Only the leaderboard uses this. About 10 minutes; you need a Google account.

### 2a. Create the project and database
1. Go to <https://console.firebase.google.com>, click **Create a project**, name it `math-drop`, turn Google Analytics off, click **Create project**.
2. In the left menu open **Build → Firestore Database** → **Create database**.
3. Pick a location near you (for India: `asia-south1 (Mumbai)`) → **Next** → **Start in production mode** → **Create**.

### 2b. Paste the security rules
Open the **Rules** tab, replace everything with this, and click **Publish**.
They let anyone read the leaderboard and add or raise their own score, and block deleting,
lowering someone's points, names with symbols, and saving anything that isn't a score.
(These also cover races: when two phones can't connect directly, the race goes through Firebase.)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function okName(n) { return n is string && n.matches('^[\\p{L}\\p{M}\\p{N} ]{1,20}$'); }

    match /scores/{id} {
      allow read: if true;
      allow create, update: if id.size() <= 60
        && request.resource.data.keys().hasOnly(['name','rp','at','dk','dv','wk','wv','mk','mv'])
        && okName(request.resource.data.name)
        && request.resource.data.rp is number && request.resource.data.rp >= 0 && request.resource.data.rp <= 10000000
        && request.resource.data.at is number
        && request.resource.data.dk is string && request.resource.data.wk is string && request.resource.data.mk is string
        && request.resource.data.dv is number && request.resource.data.wv is number && request.resource.data.mv is number
        && (resource == null || request.resource.data.rp >= resource.data.rp);
      allow delete: if false;
    }

    // Races use these only when two phones can't connect directly
    match /rooms/{code} {
      allow read: if true;
      allow create, update: if code.matches('^[A-Z]{4}$')
        && request.resource.data.keys().hasOnly(['host','state','round','seed','cfg','players','created','at'])
        && request.resource.data.state in ['lobby','playing','closed']
        && request.resource.data.players is list && request.resource.data.players.size() <= 8;
      allow delete: if false;

      match /players/{pid} {
        allow read: if true;
        allow create, update: if pid.size() <= 60
          && request.resource.data.keys().hasOnly(['name','score','right','done','round','at','left'])
          && okName(request.resource.data.name)
          && request.resource.data.score is number && request.resource.data.score >= 0 && request.resource.data.score <= 100000;
        allow delete: if false;
      }
    }
  }
}
```

### 2c. Copy your settings
1. Click the **gear icon → Project settings**.
2. Under **Your apps** click the web icon `</>`, give it any nickname, leave Hosting unticked, click **Register app**.
3. Copy the part of `firebaseConfig` from `{` to `}`.

### 2d. Paste the settings into the game
Open `index.html` on GitHub, click the pencil ✏️, find `const FIREBASE_CONFIG = null;` and replace `null`
with what you copied:

```
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "math-drop-12345.firebaseapp.com",
  projectId: "math-drop-12345",
  storageBucket: "math-drop-12345.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

Optional, just below: put an email address in `const CONTACT_EMAIL = "";` so parents can ask you to remove a name.

## Step 3: Make the share preview work

Near the top of `index.html`, in this line, replace `YOUR-USERNAME` with your GitHub username:

```
<meta property="og:image" content="https://YOUR-USERNAME.github.io/math-drop/og.png">
```

## How races work

- The device that taps **Make a race** is the **host**: it runs the race. Friends' devices connect straight to it.
- A free helper service (PeerJS) introduces the devices to each other; after that the game talks device to device.
  Nothing from a race is saved anywhere.
- Up to 8 players. The host should **keep the game open on screen** during the race; if the host closes it,
  everyone finishes the race they are in and then it ends.
- **Same Wi-Fi always works.** Some mobile networks block direct connections between phones. When that
  happens and Firebase is set up (Step 2), the game automatically sends that race through Firebase instead.
  A race uses only about 20–40 database writes. A TURN relay (Step 4) is an optional extra, not needed.
- Races don't work inside Claude's preview of the game (it blocks device-to-device connections). They work on GitHub Pages.

## Step 4 (optional): TURN relay server

Some mobile networks (common with Jio, Airtel and Vi) don't let two phones connect directly, so a friend
on mobile data may fail to join. A relay server fixes this by passing the race messages along. It is
only used when a direct connection fails, and it doesn't save anything. Races send only tiny score
updates, so the free plans are far more than enough.

### Option A (recommended): Metered Open Relay, free 20 GB a month
1. Go to <https://www.metered.ca/tools/openrelay/> and sign up for a free account.
2. When asked, create an app. Its **app name** is the first part of your dashboard address:
   if it is `mathdrop.metered.live`, the app name is `mathdrop`.
3. In the dashboard, open the TURN server section and copy your **API key**.
4. In `index.html`, find `const METERED_TURN = null;` and replace `null`:
   ```
   const METERED_TURN = { app: "mathdrop", apiKey: "paste-your-api-key-here" };
   ```
5. Commit the change. The game now fetches fresh relay passwords by itself whenever a race starts.

### Option B: any other relay (TURN) provider
For example ExpressTURN (free plan with a Bengaluru server), Cloudflare, or your own. Copy the server
address, username and password from its dashboard into `const RACE_ICE_SERVERS = null;`:
```
const RACE_ICE_SERVERS = [
  { urls: "turn:the-server-address:3478", username: "your-username", credential: "your-password" }
];
```

**Good to know:** anyone who opens your game can see this key or password in the page, so in theory
someone could use your free relay allowance for their own app. If that ever happens, refresh the
key in the provider's dashboard and paste the new one in.

## Check it works

1. Open your game link on two phones. On the first, tap **⚡ Race friends**, type a name, **Make a race**.
   On the second, type a name and the code, tap **Join**. Press **Start race** on the first.
   To check the relay, turn Wi-Fi off on both phones and race on mobile data.
2. Switch to **Normal → Ranked**, play one game, open **🏆 Leaderboard**: your score is there.
3. On a phone, tap **📲 Install app** (Android) or Share → **Add to Home Screen** (iPhone).

## Good to know

- **Names:** rude words in English and Hindi (also written with numbers like `sh1t`), phone numbers and symbols are blocked
  in the game, and the rules above block symbols on the leaderboard too. To remove a name, open
  **Firestore Database → Data → scores** in the Firebase console and delete it.
- **Saves** live in the browser; clearing browser data erases them. Use **💾 → Download save file** or **Copy save code** to back up.
- **Cheating:** someone with technical know-how could post a fake score or race score. That is normal for a free setup like this.
- **Cost:** the free Firebase plan allows 50,000 reads and 20,000 writes a day, far more than the leaderboard needs. Races cost nothing.
- **The `apiKey` is not a password.** Firebase web keys are meant to be public; the rules protect the data.
- **Updating the game later:** upload a new `index.html`. Players get it the next time they open the game online.
