<div align="center">

# LastCardCall

**English** · [日本語](README.ja.md)

**Match. Drop. Call the last card.**

A fast four-player card game in a single HTML file. Match color or number, stack draw cards, and call Last Card before anyone else empties their hand.

A personal side project by he4dman. No account, no installation.
Open the file and play.

[![Version](https://img.shields.io/badge/version-v1.6-blue)](https://github.com/he4dman/LastCardCall/releases/tag/v1.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/LastCardCall/)

### [TRY IT ONLINE](https://he4dman.github.io/LastCardCall/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/he4dman/LastCardCall/releases/latest)

![LastCardCall](docs/screenshots/lastcardcall.png)

</div>

## Highlights

- **Four Modes**: Quick Match, Wild Arena, 2v2 teams, and P2P rooms
- **House Rules**: draw stacking, 7-0 swap and rotate, jump-in, blitz timer
- **Progression**: coins and trophies earned by playing, spent on table themes
- **Private Hands Online**: each player only ever receives their own cards

## What Is New

- **Renamed and moved:** this game retired from its old bundle and now lives
  in its own personal repository as LastCardCall. The game itself is unchanged
  apart from the name and the update-check target, and saved data from the
  old version carries over in the same browser.

## Getting Started

### Option 1: Play Online

Open the [live demo](https://he4dman.github.io/LastCardCall/) and play.

### Option 2: Download and Play Locally

Download `LastCardCall.html` from the
[latest release](https://github.com/he4dman/LastCardCall/releases/latest) and open
it in a modern browser. The file is self-contained and works offline for
solo and local play.

## How It Works and Privacy

Online rooms are peer to peer, using PeerJS signaling to connect browsers
directly. There is no game server and no account. Share the room code with
the people you want to play with.

- **Internet is required for online rooms**, for the signaling connection.
  Solo and local play work fully offline.
- **Your IP address is visible to the other players** in your room, as with
  any direct peer-to-peer connection. Share codes only with people you trust.
- **The host browser runs the room.** If the host leaves, the room ends.

Nothing is uploaded anywhere. Saved data stays in your browser on your device.

## Known Limitations

- Online rooms need an internet connection for PeerJS signaling
- Two-device online play has not been verified on real hardware yet
- Saved data lives in the browser. Clearing site data deletes your profile and coins

## License

MIT. See [LICENSE](LICENSE). Embedded libraries keep their own licenses.
