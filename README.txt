NEW YEAR COUPLE GAME 2027

1. Firebase
- Create a Firebase project.
- Create Cloud Firestore with database ID (default).
- Enable Authentication > Sign-in method > Anonymous.
- Register a Web app.
- The Firebase config is already inside index.html. If your Firebase project config differs, replace the firebaseConfig block with your own web config.
- Firestore Rules: copy firestore.rules into Firestore > Rules and Publish.

2. Hosting
Upload index.html to a GitHub repository as the root file. Turn on GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).

3. Playing
Open the GitHub Pages link. One player creates a room and sends the 6-character code. The other joins with the code. Answers stay hidden until both players submit; then both devices reveal the answers and the running match percentage.

Important: The Firebase web config is intended for client-side use. Do not upload Firebase service-account private keys or passwords.
