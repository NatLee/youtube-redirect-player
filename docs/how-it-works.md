[Back to the README](../README.md)

# How it works

```mermaid
flowchart TB
    Screens["<b>Every open player</b><br/>laptop, TV, phone…<br/>templates/index.html"]
    subgraph App["Flask app"]
        WS["Socket.IO namespace /test<br/>main.py"]
        API["/playlist API<br/>playlist.py"]
    end
    DB[("playlist.db · SQLite<br/>request · default · history")]
    Y["yt-dlp + Deno"]
    YT["YouTube"]
    Screens <-- "new_request, play, pause, mute" --> WS
    Screens -- "song_request, get_playlist, ended…" --> API
    API <--> DB
    API -- "get_yt_info" --> Y
    Y <--> YT
    Screens -. "plays the direct file link" .-> YT
```

The playlist has three tables:

| Playlist | What it holds | 中文（原本的說明） |
|---|---|---|
| `RequestPlaylist` | Videos people asked for. They play first, in the order they came in. | 請求播放清單，使用者當下點的影片 |
| `DefaultPlaylist` | Videos someone saved with the Save button. After the requests, the player plays up to 200 of them, shuffled. | 預設播放清單，裏面有先前存下的影片 |
| `HistoryPlaylist` | Videos that finished playing, the newest 200. | 歷史播放清單，曾經播過的影片，最大儲存 200 筆 |

A request goes like this: the page calls `/playlist/song_request`, the server asks yt-dlp about the
video and stores it in the request playlist, and the page announces `new_request` over the socket.
Every player adds it to its queue, ahead of the saved videos but behind the one on screen. When a
video ends, the player records it with `/playlist/ended`, drops it with `/playlist/remove_request`
and asks yt-dlp for the next one's direct link.

### The API

Everything is a `GET` with query parameters, so you can try it from the address bar.

| Route | What it does |
|---|---|
| `/` | The player page. |
| `/pause` | Pauses every open player. |
| `/playlist/song_request?user=&url=` | Requests a video. Answers its info, or `[]` if it is already requested or yt-dlp can't get it. |
| `/playlist/get_playlist` | Requests first, then up to 200 shuffled saved videos. |
| `/playlist/get_request_playlist` | Just the requests. |
| `/playlist/get_yt_info?v=` | yt-dlp's answer for one video: title, duration, page link, direct file link, file type. 502 with the reason when yt-dlp fails. |
| `/playlist/add_now_video_to_default_playlist?user=&url=&duration=` | Saves a video to the default playlist. |
| `/playlist/ended?user=&url=&duration=` | Records a finished video in the history. |
| `/playlist/remove_request?url=` | Drops a video from the requests. |
| `/playlist/queue` | A test route: the info of a random video from a built-in list. |

Routes that need a video answer 400 without one. A request without `user` is filed under
`anonymous`, the same name the page uses.

## What it solved

Playing one video from the address bar is easy. This app answers the next question: "what plays
after that, and on which screen?" It keeps a queue, lets people put videos in
it by name, and fills the gaps with a shuffled list of saved favourites. Because the queue and the
controls travel over a websocket, you can play anywhere: every open page hears about a new request,
and one button pauses them all.
