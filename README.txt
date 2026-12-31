HORDE ARENA — installable web app package

What's new:
- Nine Horde themes: Zombies, Goblins, Token Swarm, Dragons, Eldrazi, Vampires, Skeletons, Spirits and Beasts.
- Each starter deck is exactly 100 entries: 60 themed creature tokens and 40 creature cards.
- Starter lists contain creature cards and creature tokens only; noncreature spells and artifacts are excluded.
- Create or upload a custom Horde deck in the app. Use one entry per line:
    TOKEN, Zombie Token
    CREATURE, Diregraf Ghoul
  Custom lists must contain exactly 60 TOKEN entries and 40 CREATURE entries. The app checks that each CREATURE entry resolves to a creature card through Scryfall.
- Export a deck as a text file to keep a copy or edit it later.

Files:
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icon-192.png / icon-512.png: app icons

Setup:
1. Extract this ZIP.
2. Upload the contents of this folder to your existing GitHub Pages repository, replacing the old files.
3. Commit the changes and wait for GitHub Pages to finish deploying.
4. Open your existing Pages URL in Safari on iPhone and refresh; the existing Home Screen icon should update.

Card art and card type validation use Scryfall and require an internet connection. This is an unofficial fan-made game aid. Starter lists are sample Horde lists, not official or tournament-verified decklists.
