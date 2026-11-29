# 🔵🟠 TWIN LINK: Co-op Dungeon

A neon dungeon crawler for **two**. One phone or two, one team, and plenty of chances to yell "come on, get on your rune!".

**▶️ Play now: https://kow097.github.io/twin-link/**

The whole game fits in **a single HTML file**. No installs, accounts, servers, or external libraries, images and sounds. All graphics and sounds are generated in code.

## 🎮 What's it about?

The two of you fight your way through rooms, smack down enemies and face a boss at the end of every floor. Solo heroes won't get far here:

- 🔵🟠 **Runes:** each of you stands on your own, at the same time, and the door opens.
- ⚡ **Lasers and chasms:** one holds plate **A**, the other crosses over and activates switch **B**.
- 🎁 **Chests:** you open them together, and there are 2 weapons inside.
- ❤️ **Revives:** teammate down? Stand in their circle and get them back up.
- 👑 **Boss:** while its shield faces one player, the other attacks from behind.

It's only game over when you're both down.

## 🧰 What's in the box?

- Randomly assembled rooms, 6–8 per floor, with floors getting harder
- **10 weapons**, from the Plasma Blaster and Cyber Katana to the Void Orb
- Your weapon gains +1 level after every room
- Shared coin pickups and a workshop for upgrades
- Personal buffs halfway through and a team buff after the boss
- Auto-aim and auto-fire, plus a dash that makes you invulnerable
- Separate cameras, a minimap and an arrow pointing to your teammate
- Saved games, with `.json` export and import
- **10 languages:** Hrvatski, English, Deutsch, Español, Français, Italiano, Português (BR), Polski, Русский and 简体中文

The game starts in Croatian. To switch, open `POSTAVKE` (Settings) and tap **English**.

## 📱📱 Playing on 2 phones

Connect both phones to the **same Wi-Fi** and open the game. You need internet to load the page, after which the players connect directly (WebRTC), with no game server.

1. **Player 1:** `New game` → `Create room`, and a QR code appears.
2. **Player 2:** `New game` → `Join` → scan that code to get your own QR.
3. **Player 1:** scan the answer and off you go.

**Stuck?**
- Allow camera access.
- If scanning doesn't work, open **Manual connection** and swap the codes.
- Avoid guest Wi-Fi.
- Still no luck? Turn on **Compatibility mode** in the settings on both phones. It will ask for the microphone, but nothing gets recorded or sent.

## 📱 Playing on one phone

`New game` → `Play on one device`.

With the **face to face** setting, lay the phone flat between you. Each player gets their own side of the screen, so no more finger collisions.

## ⌨️ Keyboard

| Player | Move | Dash / action |
|---|---|---|
| P1 | WASD | Space |
| P2 | Arrow keys | Enter |

When playing on 2 devices, you can use either layout on each of them.

## 🛠️ For the curious

- Plain HTML, CSS and JavaScript, Canvas 2D and Web Audio
- The host runs the game; the other player sends inputs and renders the state it receives
- Custom QR generator; scanning uses the browser's built-in reader
- Scanning requires HTTPS and a browser that can read QR codes, e.g. Chrome or Samsung Internet on Android

Want your own version? Grab `index.html`, open it in an editor and start tinkering.

## 🤙 How was it made?

This is a vibe coding project: ideas, playtesting and "can we add this too?" on one side, and an AI writing the code on the other.

Found a bug or have an idea? Open an **Issue**.

## 📄 License

[MIT-0](LICENSE). Use it, change it, share it or sell it, no attribution required. The game comes "as is", without any warranty.

Have fun, and try not to fight over who wasn't standing on their rune. 😄
