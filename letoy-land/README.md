# Letoy Land

A floppy 3D co-op puzzle game for 1–4 players, each on their own phone or laptop. No install, no account.

**Play:** https://romeoarp.github.io/Masak-masak/letoy-land/

1. Player one types a name and presses **Open a room**, then **Send invite link**.
2. The friend opens the link, types a name and presses **Join**.
3. Player one picks a level and presses **Start**, and keeps the page open while playing.

Each hand grabs what it touches while its button is held. Arms point where you look: look up to reach, look down to pull yourself up. Finishing a level unlocks the next of the six.

- **Phone:** left thumb walks, drag on the right to look (also while pressing Grab).
- **Laptop:** WASD and mouse, left and right click are the two hands, F both hands, Space jump, X go limp, R back to the checkpoint.

`index.html` needs the three `.js` files beside it: [three.js](https://threejs.org) r149 (MIT), [PeerJS](https://peerjs.com) 1.5.4 (MIT) and [Rapier](https://rapier.rs) 0.14 (Apache 2.0). Phones connect directly, or through public MQTT relays when a network blocks that. Only nicknames and game state are sent, and the relays are not private.
