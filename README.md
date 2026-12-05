# Livecrash demo page

A football "next moment" streak game (demo, virtual money only), published with GitLab Pages.

`public/index.html` is a sign-in page. The game inside it is encrypted, and opens only with the shared
login and password. Those are not in this project: whoever deploys keeps them and sends them to players.

## Settings
- **Settings → General → Visibility → Pages:** set to **Everyone**, so people without a GitLab account
  can open the link. The repository itself can stay private.
- The link is shown under **Deploy → Pages** after the first pipeline passes.

## Update the game or change the password
In the game's source folder (not this project):

```bash
python3 build-wincrash.py && node build-locked.mjs
```

That rebuilds `public/index.html` here. Then commit and push. Players who ticked «Запомнить» stay signed in
after a game update. A new password (edit `deploy-access.json` in the source folder, then rebuild) locks out
everyone who had the old one, and remembered devices are asked to sign in again.
