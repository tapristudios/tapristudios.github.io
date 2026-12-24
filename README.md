# tapristudios.github.io

Official website, privacy policies and support for Tapri Studios games.

- Website: https://tapristudios.github.io/
- Cricket Supercharged privacy policy: https://tapristudios.github.io/privacy.html
- Contact: tapristudios@gmail.com

Plain HTML and CSS. There is no JavaScript, build step, framework, external font, cookie or tracker.

| File | Purpose |
| --- | --- |
| `index.html` | Home page: studio, games and contact |
| `privacy.html` | Cricket Supercharged privacy policy |
| `styles.css` | Styles shared by every page |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

This repository is public. Never add signing keys, passwords or game source files.

## Preview on your computer

From this folder:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ and press Ctrl+C in the terminal when you are done.

## Publish with GitHub Pages

**Any push to `main` goes public within a few minutes if Pages is already turned on.** Before the first push, set the effective date in `privacy.html` to the day of publication, both in the text and in `datetime`.

1. Commit and push the website files to `main`.
2. Open the repository's Settings on GitHub.
3. Go to Pages.
4. Under Source, select Deploy from a branch.
5. Select `main` and `/ (root)`.
6. Save.
7. Open https://tapristudios.github.io/ and https://tapristudios.github.io/privacy.html in a private window and check both.

## Add the Google Play link

When Cricket Supercharged is live, open `index.html` and replace `<span class="status">Coming Soon</span>` with:

```html
<a class="button" href="STORE PAGE ADDRESS">Get it on Google Play</a>
```

Copy the address from the game's public store page. Update the "coming soon" wording in the two description tags at the top of the file as well.

## Add another game

1. In `index.html`, copy the whole `<article class="game">` block and paste it below the last one.
2. Change its `id`, the matching `aria-labelledby`, the text, the drawing and the links.
3. Copy `privacy.html` to a new file such as `privacy-game-name.html`, and write a policy that is true for that game. Change its title, description, canonical address and `og:url`.
4. Link the new policy from the game's article.

Keep `privacy.html` at its present address, because Cricket Supercharged and Google Play link to it. Once there are several policies, the Privacy links in the header and footer can point to a page that lists them.

## Update the privacy policy

Edit `privacy.html` and change the effective date. Update it whenever the game's data use, ad SDK or audience changes.

## Add app-ads.txt for AdMob

The file is left out on purpose until the exact line is known. Do not publish a placeholder or type the line by hand.

1. In AdMob, open Apps, then View all apps, then the app-ads.txt tab.
2. Copy the line AdMob shows for your account.
3. Save it, unchanged, as `app-ads.txt` in the root of this repository, next to `index.html`.
4. Push it and check that https://tapristudios.github.io/app-ads.txt opens and shows only that line.
5. In Google Play Console, set the developer website to https://tapristudios.github.io/ so that AdMob can find the file.
6. Allow at least 24 hours, then check for updates in AdMob.
