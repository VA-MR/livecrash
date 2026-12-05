# Livecrash demo page

A football "next moment" streak game (demo, virtual money only), published with GitHub Pages.

`public/index.html` is a sign-in page. The game inside it is encrypted, and opens only with the shared
login and password. Those are not in this project: whoever deploys keeps them and sends them to players.
The repository is public because free GitHub Pages needs that; it holds only the encrypted page.

## Settings
- **Settings → Pages → Build and deployment:** deploy from the `gh-pages` branch, folder `/`.
  That branch holds only the contents of `public/`.
- The link is shown under **Settings → Pages**.

## Update the game or change the password
In the game's source folder (not this project):

```bash
python3 build-wincrash.py && node build-locked.mjs
```

That rebuilds `public/index.html` here. Then, in this project, commit and publish:

```bash
git commit -am "Update the Livecrash page" && git push origin main && git subtree push --prefix public origin gh-pages
```

Players who ticked «Запомнить» stay signed in
after a game update. A new password (edit `deploy-access.json` in the source folder, then rebuild) locks out
everyone who had the old one, and remembered devices are asked to sign in again.
