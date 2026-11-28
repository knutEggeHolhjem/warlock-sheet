# Warlock sheet

**Live page:** https://knuteggeholhjem.github.io/warlock-sheet/

An interactive D&D 2024 character sheet for a forest gnome Great Old One warlock with Pact of the Tome. You can switch it between levels 3 and 7. It tracks hit points, spell slots and other resources. It rolls attacks, saves and skills, and lists your spells with a Book of Shadows editor. It also keeps a roll history with undo.

On a phone, the sheet is split into sections: **Combat**, **Spells**, **Resources**, **Checks** and **More**. A bar at the top always shows hit points, spell slots left and what you're concentrating on. Tap the hit points to open a keypad for damage, healing or temp HP. The roll bar at the bottom keeps Eldritch Blast short, with to-hit and damage for each beam plus the total; tap it to see the dice. On a computer, everything shows on one page, and clicking the hit point number opens the same keypad.

Everything is in one file, `index.html`: the HTML, CSS and JavaScript. There's no build step, and the only outside resource is Google Fonts.

## Where your character is saved

The sheet always saves to the browser you're using (localStorage, under the key `goo-warlock-sheet-v1`). To see the same character on every device, turn on GitHub sync. To move it by hand, use the save files.

### GitHub sync (every device, automatic)

The sheet keeps a copy in a secret gist on your GitHub account, in a file named `warlock-sheet.json`.

1. Create a token once. On github.com, go to **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**. Give it an expiry date, and under **Account permissions** set **Gists** to **Read and write**. It needs nothing else.
2. On each device, paste the token into **Access token** in the **Save and load** panel. The browser remembers it, along with the gist ID, so you do this once per device. The first device creates the gist, and the others find it by themselves.

With **Sync automatically** on, the sheet:

- loads the latest copy when you open it or switch back to it;
- saves to GitHub a few seconds after each change;
- asks which sheet to keep if this device and GitHub have both changed, so one device never silently overwrites another.

The badge next to the level buttons shows the sync state. Tap it to open the sync settings.

Things to know:

- A "secret" gist is unlisted, not private: anyone with its link can read it.
- The token can read and edit all your gists, so keep it to yourself. Never put it in `index.html` or the repo.
- When the token expires, the sheet says so. Create a new token and paste it on each device.
- A private or incognito window forgets the token when it closes. Safari can also clear a site's saved data if you haven't opened it for a while. Your character is still safe in the gist; paste the token again.

### Working with save files instead

- **Download save file** and **Load save file**: a `.json` file you keep on your PC or in a cloud drive.
- **Save code**: the same data as text to copy and paste.

If you load a file or code while auto-sync is on, the sheet asks first. **Load and stop syncing** keeps everything on this device, and GitHub keeps the last synced sheet. **Load and sync** replaces the GitHub copy everywhere. You can also turn **Sync automatically** off at any time. Nothing is sent to GitHub until you turn it back on or press **Save to GitHub**.

Updating the page doesn't touch your saved character. If you change the code, keep the storage key `goo-warlock-sheet-v1` the same, or the sheet will start blank.

## Updating the page

The auto-sync and the phone layout exist only in this repo's `index.html`. A version written from an older copy, such as one from a chat that started before these were added, still has the old sync. It has to be merged in rather than copied over. Do the merge with the local `chat-…` tags (`git tag -l 'chat-*'`), which hold each earlier chat version. To avoid merging, give the chat the current `index.html` from this repo (or the live page) to build on.

1. Put the new or merged version in this folder as `index.html`.
2. Commit and push:

   ```sh
   git add index.html
   git commit -m "Describe the change"
   git push
   ```

   Or, on github.com, open the repo and choose **Add file › Upload files**. Drop in `index.html` and commit.
3. GitHub Pages republishes in about a minute. Reload the page to see the change. A phone can show the old version for a few minutes because of caching.

The repo is public, so don't commit save files. `.gitignore` already leaves out `warlock-sheet-*.json`.
