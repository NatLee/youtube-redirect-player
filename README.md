<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/hero-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/hero-light.png" width="960" alt="YouTube Redirect Player, built with Flask, Socket.IO, SQLite and yt-dlp. Every open player talks to Flask and Socket.IO, which relays requests and play, pause and mute to everyone, uses yt-dlp to find each direct link and keeps three SQLite playlists: request (plays first), default (shuffled) and history (last 200). A strip at the bottom shows the two Docker commands that start it.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/youtube-redirect-player/actions/workflows/ci.yml"><img src="https://github.com/NatLee/youtube-redirect-player/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.12-3776ab" alt="Python 3.12">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/NatLee/youtube-redirect-player" alt="License: MIT"></a>
</p>

> There's a newer project for this: [streaming-player](https://github.com/NatLee/streaming-player).

YouTube Redirect Player is a small Flask app that turns any number of browser tabs into one player.
You request a video by its YouTube link, [yt-dlp](https://github.com/yt-dlp/yt-dlp) finds the
video's direct file link, and the page plays that file. The playlist lives in SQLite, and
[Socket.IO](https://socket.io/) (a websocket library) carries every request and every play, pause
and mute to all open players. Open it on a laptop and a TV, and both follow along.

## What it solved

Playing one video from the address bar is easy. This app answers the next question: "what plays
after that, and on which screen?"

- **A shared queue**: people put videos in it by name, and saved favourites fill the gaps.
- **Every screen in step**: a new request reaches all open pages, and one button pauses them all.

## Does it still work?

Checked on 2026-11-04: requests, playlists and the shared controls all work. **YouTube videos don't play**,
because YouTube no longer streams those links to a browser; other sites yt-dlp knows, such as Wikimedia
Commons, play end to end. [What was tested](docs/history.md#status-in-2026-what-still-works).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/screenshot-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/screenshot-light.png" width="100%" alt="Two windows of the player, a desktop one and a phone-sized one, paused on the same frame with the same queue">
  </picture>
</p>
<p align="center"><sub>Two windows, one queue. Spring © Blender Foundation, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub></p>

## Run it

```bash
git clone https://github.com/NatLee/youtube-redirect-player.git
cd youtube-redirect-player
docker build -t youtube-redirect-player .
docker run --rm -p 5000:5000 -v youtube-redirect-player-data:/data youtube-redirect-player
```

Open <http://localhost:5000/> in two windows, request a video in one, and watch it show up in both.

## Documentation

| Page | What's in it |
|---|---|
| [Install and configure](docs/usage.md) | Docker, plain Python, settings, tests |
| [How it works](docs/how-it-works.md) | The diagram, the playlists, the API |
| [Status, then and now](docs/history.md) | What still works in 2026, before and after |

## Credits

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) finds the links, [Video.js](https://videojs.com/) plays
  them, and [Flask-SocketIO](https://github.com/miguelgrinberg/Flask-SocketIO) keeps the screens in
  step.

## License

[MIT](LICENSE)
