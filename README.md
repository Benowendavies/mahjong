# Mahjong Solitaire

A mahjong solitaire tile-matching game that runs in any web browser and installs on Android like an app.

- 15 shaped levels, from Easy to Hard: Garden, Pyramid, Cross, Star, Hourglass, Diamond, Cat, Heart, Flower, Arena, Fortress, Bridge, Butterfly, Twin Towers and Turtle
- Every deal is random, and every deal can be cleared
- Hint, Undo and a Shuffle that keeps the board solvable
- Pinch to zoom, 3D stacked tiles, sound effects and fireworks when you win
- Works offline once it has been opened

**How to play:** tap two matching tiles to remove them. A tile can only be picked when nothing sits on top of it and its left or right side is open. Any flower matches any flower, and any season matches any season.

---

## Put it on GitHub (no coding needed)

You only need a web browser and a free GitHub account. This takes about 10 minutes and is easiest on a computer.

### 1. Create the repository

1. Sign in at [github.com](https://github.com). Create a free account if you don't have one.
2. Click the **+** at the top right, then **New repository**.
3. In **Repository name**, type `mahjong`.
4. Choose **Public**. Free GitHub Pages only works on public repositories.
5. Leave everything else as it is and click **Create repository**.

### 2. Upload the game files

1. On the new repository page, click the **uploading an existing file** link.
2. Unzip `mahjong-github.zip` on your computer.
3. Open the unzipped folder, select **everything inside it** (`index.html`, `sw.js`, `manifest.webmanifest`, `README.md` and the `icons` folder) and drag it all onto the GitHub page.
   - Check that the `icons` folder went up too. Dragging works in Chrome, Edge and Firefox.
4. Click the green **Commit changes** button at the bottom.

### 3. Turn on GitHub Pages (this gives the game a web address)

1. In the repository, click **Settings**, which is the tab with the cog icon.
2. In the menu on the left, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
5. Wait 1 to 2 minutes, then refresh the page. A box appears saying **Your site is live at**:

   `https://YOUR-USERNAME.github.io/mahjong/`

That link is the game. Send it to anyone you like.

---

## Install it on an Android phone

1. Open the link (`https://YOUR-USERNAME.github.io/mahjong/`) in **Chrome**.
2. Tap the **⋮** menu at the top right.
3. Tap **Add to Home screen**, then **Install**. Older versions of Chrome call this **Install app**.
4. A Mahjong icon appears on your home screen. It opens full screen with no browser bar and works without internet.

On iPhone, open the link in Safari, tap the **Share** button, then tap **Add to Home Screen**.

---

## Other ways to share it

- **Download ZIP:** anyone can open the repository, click the green **Code** button, choose **Download ZIP**, unzip it and open `index.html` in a browser.
- **Just the file:** `index.html` holds the whole game. You can email it or send it over WhatsApp, and it opens in a phone's browser.
- **A real Android app file (APK):** go to [pwabuilder.com](https://www.pwabuilder.com), paste your GitHub Pages link, click **Package for stores** and choose **Android**. You get an APK you can install on phones or send to the Google Play Store.

---

## Updating the game later

1. In the repository, click `index.html`, then the pencil icon. Or use **Add file → Upload files** and upload the new `index.html` over the old one.
2. Open `sw.js` and change the version on line 3, for example from `mahjong-v2` to `mahjong-v3`. This tells installed phones to download the new version.
3. Commit the changes. The site updates within a couple of minutes. Installed copies update the next time they're opened with an internet connection.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole game: graphics, levels, sounds and logic |
| `manifest.webmanifest` | Lets Android install it as an app, with its name, colours and icon |
| `sw.js` | Saves the game on the phone so it works offline |
| `icons/` | The home-screen icons |
