# Flappy Bird with Login and Public Leaderboard

Play with Space, Up Arrow, click or tap. Log in to save your best score to a public Top 10 leaderboard that anyone can view, even without an account.

GitHub Pages can only host static files, so accounts and scores are stored in a free Firebase project.

## Setup (about 5 minutes)

1. Go to https://console.firebase.google.com and create a project.
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable.**
3. **Build → Firestore Database → Create database** (production mode, any region).
4. In Firestore, open the **Rules** tab, paste the contents of `firestore.rules`, and click **Publish**.
5. **Project settings (gear icon) → Your apps → Web (`</>`)**, register an app, and copy the `firebaseConfig` values.
6. Paste them into the `firebaseConfig` block near the top of `index.html`.
7. In Authentication → Settings → **Authorized domains**, add `<your-username>.github.io`.

## Publish on GitHub Pages

1. Upload `index.html`, `firestore.rules` and `README.md` to a new repository.
2. **Settings → Pages → Deploy from a branch → main / (root) → Save.**
3. Your game is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Until the Firebase config is filled in, the game still works in offline mode with a local best score.
- The Firebase config is safe to publish. The security rules protect the data: players can only write their own entry, scores can only increase, and they are capped at 1000.
- Scores are submitted from the browser, so a determined player could still cheat within those limits. For a stricter setup, validate scores on a server.
- Accounts use a username and password (stored by Firebase as a hidden email). There is no password reset, so players should remember their password.
