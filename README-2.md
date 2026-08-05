# Team Tap

Pick a team, tap to score, watch everyone's taps update the leaderboard live.

It's a single static file (`index.html`) — no build step, works on GitHub Pages.
Without setup it still runs, but scores only update on your own device. To make
the scoreboard truly live for everyone, connect a free Firebase database
(5 minutes, no credit card).

## 1. Put this on GitHub Pages

1. Create a new repository on GitHub (e.g. `team-tap`).
2. Upload `index.html` (and this `README.md`) to the repo — drag and drop on
   the GitHub website works fine, or:
   ```
   git init
   git add index.html README.md
   git commit -m "Team Tap"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/team-tap.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**. Save.
5. After a minute, your site is live at:
   `https://YOUR_USERNAME.github.io/team-tap/`

That's it for hosting. At this point the site works, but each person's taps
only count on their own device. Do the steps below to make it shared.

## 2. Connect Firebase (makes the scoreboard live for everyone)

1. Go to [console.firebase.google.com](https://console.firebase.google.com/)
   and sign in with any Google account.
2. Click **Add project**, give it any name, and finish the wizard (you can
   turn off Google Analytics — not needed).
3. In the left sidebar, click **Build → Realtime Database**, then
   **Create Database**. Choose any region, then start in **test mode**
   (this lets your page read/write without a login — fine for a casual game;
   see the security note below).
4. Still in the sidebar, click the gear icon → **Project settings**.
5. Scroll to **Your apps**, click the **</>** (web) icon to register a new
   web app. Give it any nickname, skip Firebase Hosting, click **Register app**.
6. Firebase shows you a `firebaseConfig` object like:
   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy...",
     authDomain: "team-tap-xxxx.firebaseapp.com",
     databaseURL: "https://team-tap-xxxx-default-rtdb.firebaseio.com",
     projectId: "team-tap-xxxx",
     storageBucket: "team-tap-xxxx.appspot.com",
     messagingSenderId: "...",
     appId: "..."
   };
   ```
7. Open `index.html`, find the `firebaseConfig` block near the top of the
   `<script>` section, and paste your values in over the placeholders.
8. Commit and push the change. Reload your GitHub Pages site — the "connecting…"
   badge at the top should switch to "live".

Now every visitor's taps write to the same database, and every open tab
updates within a fraction of a second.

### Security note

Test mode leaves the database open to anyone with the URL for 30 days, then
locks it. For a casual/private scoreboard that's usually fine. If you want it
locked down long-term, go to **Realtime Database → Rules** and set:

```json
{
  "rules": {
    "scores": {
      ".read": true,
      ".write": true,
      "$team": {
        ".validate": "newData.isNumber() && newData.val() >= 0"
      }
    }
  }
}
```

This still allows anyone to tap (no login needed), but stops anyone from
writing junk data types into the database.

## 3. Your 16 teams

This site is wired up for your actual 16 teams (Bie the Scarlet, Snoopy Ruby
Chan!, Yellow, Ivory About U, Doo White, Rage Beige, Purple P, Pinkypie, Red
Bull, Black Label, Rainbow, Pokemon Gold, น้องมาแล้วพี่บราว, Silver Wolf,
สักรัตนะ Emerald, Greencerine Borax), using each team's own poster image as
its icon.

All 16 team photos are wired up in `assets/teams/` — nothing missing.

### Customizing further

Each entry in the `TEAMS` array in `index.html` looks like:

```js
{ id: "bie-scarlet", name: "Bie the Scarlet", img: "assets/teams/bie-scarlet.jpeg", initials: "BS", color: "#C23B3B" },
```

- `id` — the database key for that team's score. Keep it short, unique, no spaces.
- `name` — shown on screen.
- `img` — path to the team's photo, or `null` to show the placeholder badge.
- `initials` — shown on the placeholder badge when there's no photo yet.
- `color` — hex accent color used for that team everywhere (badge ring,
  score glow, leaderboard bar).

Add, remove, or edit entries freely — the grid and leaderboard adjust
automatically to however many teams you list.

## How it works

- Team choice is saved in the browser's `localStorage`, so returning visitors
  rejoin the same team automatically.
- Tapping is purely visual + local at first (instant feedback, no lag), then
  batched and written to Firebase every ~250ms so a burst of fast taps doesn't
  flood the database with requests.
- The leaderboard listens to the database in real time (`onValue`), so it
  updates the instant *anyone* on *any* device taps — no refresh needed.
