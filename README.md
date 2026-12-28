# Warung Kebut

A 3D co-op cooking game for 1–4 players, each on their own phone. It runs in the browser, with no install and no account.

**Play:** https://romeoarp.github.io/Masak-masak/

## Play together
1. Player one opens the link, types a name and presses **Open a kitchen**.
2. Press **Send invite link**, or tell your friend the 4-letter code.
3. The friend opens the link, types a name and presses **Join**.
4. Player one picks a level and presses **Start cooking**, and must keep the page open while playing.

There are ten levels, from easy to expert. One star unlocks the next one. Progress is saved on each phone.

## GitHub Pages
Settings → Pages → Source: **Deploy from a branch** → **main**, **/(root)** → Save.

Every push to `main` is published automatically. A page waiting on the menu checks for a new version every minute and reloads itself; a running game is never interrupted.

## Files
- `index.html`: the game
- `three.min.js`: 3D graphics, [three.js](https://threejs.org) r149, MIT
- `peerjs.min.js`: phone-to-phone connection, [PeerJS](https://peerjs.com) 1.5.4, MIT

All three files must stay in the same folder.

## Connection
Phones connect directly over WebRTC. If a network blocks that, the game falls back to public MQTT relays (EMQX, HiveMQ). Only nicknames and game state are sent, and the relays are not private, so do not use personal details as a name.
