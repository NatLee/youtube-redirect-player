[Back to the README](../README.md)

# Install and configure

## With Docker

```bash
git clone https://github.com/NatLee/youtube-redirect-player.git
cd youtube-redirect-player
docker build -t youtube-redirect-player .
docker run --rm -p 5000:5000 -v youtube-redirect-player-data:/data youtube-redirect-player
```

Or in one line, straight from GitHub without cloning:

```bash
docker run --rm -p 5000:5000 -v youtube-redirect-player-data:/data $(docker build -q https://github.com/NatLee/youtube-redirect-player.git)
```

Then open <http://localhost:5000/> in two windows, request a video in one, and watch it show up in
both. (In 2026, use a link that still plays in a browser, such as a Wikimedia Commons video page;
see [Status in 2026](history.md#status-in-2026-what-still-works).) The playlists live in the `youtube-redirect-player-data` volume, so they survive a restart.
The image runs gunicorn (a production web server) with one worker and many threads, which is how
Flask-SocketIO runs under gunicorn, as a non-root user.

## Without Docker

You need Python 3.11 or newer (tested with 3.12).

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

That starts the development server on `0.0.0.0:5000` with debug on, as it always did, and keeps the
playlists in `./playlist.db`. Run it from a terminal: Flask-SocketIO refuses to start its
development server when there is no terminal attached (under a service manager, say). Use the
Docker image for that.

## Settings

| Variable | Default | What it does |
|---|---|---|
| `PLAYLIST_DB` | `./playlist.db` (`/data/playlist.db` in Docker) | Where the SQLite file lives. A file from the first version opens fine. |
| `SECRET_KEY` | a new random key at every start | Signs the session cookie. |
| `HOST`, `PORT` | `0.0.0.0`, `5000` | Where `python main.py` listens. Port 5000 taken (macOS uses it for AirPlay)? `PORT=5001`. |

## Tests

```bash
docker build --target test .
```

That runs the pytest suite (34 tests) inside the same image the app ships in, so you don't need
Python on your machine. yt-dlp is faked; nothing talks to YouTube. The tests cover the database
(including the history limit), every API route, `/pause` and the websocket broadcast. CI runs the
same build, then starts the container and checks the page, the API and the Socket.IO handshake.
