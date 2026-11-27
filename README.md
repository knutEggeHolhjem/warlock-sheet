# Warlock sheet

**Live page:** https://knuteggeholhjem.github.io/warlock-sheet/

An interactive D&D 2024 character sheet for a level 5 Great Old One warlock with Pact of the Tome. It tracks hit points, spell slots and other resources. It rolls attacks, saves and skills, and lists your spells with a Book of Shadows editor. It also keeps a roll history with undo.

Everything is in one file, `index.html`: the HTML, CSS and JavaScript. There's no build step, and the only outside resource is Google Fonts.

## Where your character is saved

The sheet saves to the browser you're using (localStorage, under the key `goo-warlock-sheet-v1`). Each browser and device has its own copy. To move a character between devices, use the **Save and load** panel:

- **Download save file** and **Load save file**: a `.json` file you carry over yourself.
- **Save code**: the same data as text to copy and paste.
- **GitHub sync**: keeps the sheet in a secret gist on your GitHub account. Every device needs the same access token and gist ID.

Updating the page doesn't touch your saved character. If you change the code, keep the storage key `goo-warlock-sheet-v1` the same, or the sheet will start blank.

## Updating the page

1. Replace `index.html` in this folder with the new version, keeping the name `index.html`.
2. Commit and push:

   ```sh
   git add index.html
   git commit -m "Describe the change"
   git push
   ```

   Or, on github.com, open the repo and choose **Add file › Upload files**. Drop in `index.html` and commit.
3. GitHub Pages republishes in about a minute. Reload the page to see the change. A phone can show the old version for a few minutes because of caching.

The repo is public, so don't commit save files. `.gitignore` already leaves out `warlock-sheet-*.json`.
