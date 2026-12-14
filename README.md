# 🎲 Tabletop Arcade — Party Board Game Hub

A mobile-first, zero-backend HTML board game hub designed for **GitHub Pages** and **offline phone play**.

## ✨ Features

- **Offline Pass & Play (No Internet Needed):** Open `index.html` on any phone or computer (or install to your phone's Home Screen via GitHub Pages PWA caching) and play together on one device.
- **Online Multiplayer on GitHub Pages:** Click **Online / Pass** in the top bar to **Host a Room** (generates a 4-letter code + shareable `?room=XXXX` link) or **Join a Room** using WebRTC peer-to-peer (PeerJS) with zero backend server.
- **Expandable Game Slots:** Built with a `GAMES` registry in `index.html` and ready-made slots (Slots 3–6) so you can easily plug in more board games.

## 🎮 Included Games

### 1. Tapple (The Letter Category Game)
- **Official Rules:** 20-letter classic wheel (A–Z excluding Q, U, V, X, Y, Z) or optional Full 26-letter alphabet, 10-second default timer, player elimination, category point scoring (first to 3 wins), and **Overtime Mode** (when all letters are used, letters reset and players must name 2+ items per turn!).
- **Custom Settings:**
  - Toggle between **Fixed Timer** (4–30s) and **Random Timer** (custom min–max range with optional hidden mystery countdown).
  - Add, save, and play with **Custom Categories** (saved locally in your browser).

### 2. Connections (Wavelength Dial Game)
- **Official Rules:** 180° interactive semicircle dial with opposing spectrum pairs (including *"Person you could beat up ↔ Person who would beat you up"* and 60+ built-in cards).
- **Accurate Scoring Wedges:** Random hidden target where the center bullseye is `1/30` of the 180° dial (`6°` wide) worth **4 points**, flanked by **3-point** and **2-point** zones on either side, and **0 points** outside.
- **Scoring Mode Toggle:**
  - **Single Score (Co-op):** One shared team score with the official 7-card Co-op challenge (+1 bonus card on a 4-point bullseye) and end-of-game rating scale, or Endless mode.
  - **Separate Scores:** Individual player scoreboard where each non-Psychic player locks in their own dial guess, revealed simultaneously on the dial!
- **Custom Spectrums:** Create and save your own Left ↔ Right spectrum pairs.

## 🚀 How to Host on GitHub Pages

1. Create a new GitHub repository and upload `index.html`, `manifest.json`, and `sw.js`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Open your GitHub Pages URL on your phone — tap **Share → Add to Home Screen** (iOS) or **Install App** (Android) so it works offline too!
