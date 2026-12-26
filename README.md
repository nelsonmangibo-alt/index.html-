# Sorting Season – Online School Life Simulator

Open `index.html` in a modern browser to run the game.

## Enable online multiplayer
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App and copy its Firebase web configuration.
3. Enable Authentication → Sign-in method → Anonymous.
4. Create Realtime Database.
5. In `index.html`, find `const firebaseConfig = {` and replace the `PASTE_...` placeholders with the values from your Firebase Web App config.
6. Publish this repository with GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/ (root)`).

The multiplayer buttons will not connect until a real Firebase project configuration and database rules are added. Do not put Firebase service-account private keys in this file.
