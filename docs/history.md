[Back to the README](../README.md)

# Status, then and now

## Status in 2026: what still works

Checked on 2026-11-04 with this version in Docker and two headless Edge windows:

- **The player part works.** Requests, the three playlists, the queue order, the history limit, and
  play, pause and mute across windows all behave as described in [How it works](how-it-works.md). The socket runs over a real
  websocket.
- **yt-dlp found YouTube links at first,** with the right title and duration, but **YouTube did
  not stream them to the browser.** The player says "The media could not be loaded"; Edge blocks
  the reply as `ERR_BLOCKED_BY_ORB`, which means YouTube answered with something other than video.
- **YouTube also rations the links.** After about fifteen lookups in forty minutes from the same
  machine, it answered "Sign in to confirm you're not a bot" instead. While that lasts, a request
  comes back as `[]` and `get_yt_info` answers 502 with that message. Half an hour later the links
  came back.
- **Other sites yt-dlp knows still play end to end.** The screenshot below runs on Blender's open
  movies from Wikimedia Commons.

When YouTube changes how it hands out formats, a newer yt-dlp is usually the fix: bump the
`yt-dlp[default,deno]` line in [`requirements.txt`](../requirements.txt) to the latest release and
rebuild.

## Then and now

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/screenshot-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/youtube-redirect-player/main/docs/images/screenshot-light.png" width="960" alt="Today's version in two windows, a desktop one and a phone-sized one. Both show Spring - Blender Open Movie requested by natlee, paused on the same frame. The desktop window shows bob's request, the Every player buttons and an Up next list with two requests ahead of four saved videos. Both socket logs list the same new_request and pause messages.">
  </picture>
</p>
<p align="center"><sub>Today's version in Docker, in two windows at once: bob's request and "Pause all player" from the big one reached the small one too.<br>The queue is made of Blender's open movies on Wikimedia Commons, because YouTube's own links no longer play in a browser (see above).<br>Spring © Blender Foundation, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub></p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/10178964/214097192-32ef6390-4481-4301-8743-98571192449f.png" width="480" alt="The 2023 version: a Video.js player above plain text lines with the title, link, duration and user, then unstyled buttons and the socket log.">
</p>
<p align="center"><sub>The page as it shipped in 2023: the same buttons, no styling.</sub></p>
