# Bao Buddies

A 2D teamwork platformer for 1–8 players, each on their own phone or laptop. No install, no account.

**Play:** https://romeoarp.github.io/Masak-masak/bao-buddies/

1. Player one types a name and presses **Open a room**, then **Send invite link**.
2. Friends open the link, type a name and press **Join**.
3. Player one picks a level and presses **Start**, and keeps the page open while playing.

Get the key to the door, then everyone has to go in. Friends are solid: stand on their heads, push numbered blocks together, hold buttons for each other. Twelve levels, each unlocked by clearing the one before.

- **Phone:** arrows on the left, tap the right side to jump.
- **Laptop:** A D or arrow keys, Space or W to jump, R to restart.

`index.html` needs `peerjs.min.js` ([PeerJS](https://peerjs.com) 1.5.4, MIT) beside it. Phones connect directly, or through public MQTT relays when a network blocks that. Only nicknames and game state are sent, and the relays are not private.
