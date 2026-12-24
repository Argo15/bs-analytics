# bs-analytics

Tools for analyzing Beat Saber scores and building playlists.

It downloads song, leaderboard and player data from [ScoreSaber](https://scoresaber.com), caches it on disk, and
generates in-game playlists of songs worth playing next: easy rank gains, high expected PP, or practice maps.

> **Current status (December 2026):** the playlist generator can't run right now, because ScoreSaber's API has changed
> since this was last updated. Only the song list and map downloaders still work, with limits.
> See [Known issues](#known-issues).

## What you can do

Each tool is a class with its own `main` method.

| Class | What it does | Works today |
|---|---|---|
| `data.DownloadSongs` | Downloads the ScoreSaber song list, hardest first | Yes, but ends with an error ([details](#known-issues)) |
| `leaderboard.FetchLeaderboards` | Downloads details for every ranked leaderboard. Optional, but saves the playlist generator many single requests | No |
| `data.DownloadBeatmaps` | Downloads every map in the song list that isn't in your `CustomLevels` folder under its hash. This can be thousands of maps | Partly, it stops at any map BeatSaver no longer has |
| `data.DownloadUserTopScores` | Downloads all of a player's scores | No |
| `data.DownloadUserRecentScores` | Replaces the cached recent scores with those set since the last full download | No |
| `playlist.PlaylistGenerator` | Refreshes recent scores, writes the playlists below, and prints stats such as songs not yet played and average rank | No, it needs the recent scores |

"Works today" is based on the code and on whether the APIs respond, not on a full run of each tool.

### Generated playlists

Each playlist holds up to 100 songs. Existing files with the same names are overwritten.

| Files | Songs | Order |
|---|---|---|
| `30_acc.json` to `32_acc.json` | Unplayed, under 100,000 plays, under 3 stars, split by the accuracy of the rank 20 score: 98.35% and up, 97.9% to 98.35%, below 97.9% | Most plays first |
| `33_acc.json` to `35_acc.json` | Unplayed, under 100,000 plays, 3 to 6 stars, one file per star | Most plays first |
| `46_rank.json` to `48_rank.json` | 6 to 9 stars, one file per star, including songs already played | Highest expected PP first |
| `490_rank.json` to `492_rank.json` | 9 to 10, 10 to 11, and 11+ stars, including songs already played | Highest expected PP first |
| `80_practice.json` | Unplayed, 6.9+ stars, ranked within the last 750 days | Easiest first |

Expected PP is the PP of the score at a target rank. The target is between 40 and 350, and rises with the map's age.

## Setup

You need:

- **JDK 19 or newer**, the version set in `pom.xml`
- **Beat Saber on Steam**, for `DownloadBeatmaps` and `PlaylistGenerator`

The Jackson libraries are already in `lib/`.

### Configure

Settings are constants in the code:

| Setting | Where |
|---|---|
| ScoreSaber player ID | `ARGO_USER_ID` in `src/java/common/Utils.java` |
| Playlists folder | `PLAYLIST_PATH` in `src/java/playlist/PlaylistGenerator.java` |
| `CustomLevels` folder | `MAP_DIR` in `src/java/data/DownloadBeatmaps.java`, and again in the `PlaylistGenerator` constructor |
| Delay between requests | `API_SLEEP_TIME` in `src/java/common/Utils.java` (500 ms) |

The game folders default to `C:/Program Files (x86)/Steam/steamapps/common/Beat Saber/`. Both must already exist.

### Create the cache folders

Some tools fail if these are missing. In PowerShell, from the project folder, using your own player ID:

```powershell
New-Item -ItemType Directory -Force "api-data/map-info", "api-data/player/<player-id>/scores/recent"
```

### Build

Run in PowerShell from the project folder:

```powershell
javac -d out -cp "lib/*" -sourcepath src/java src/java/data/*.java src/java/leaderboard/*.java src/java/playlist/*.java
```

`mvn compile` won't build the project: the sources are in `src/java`, and `pom.xml` doesn't point Maven there.

## Run

Always run from the project folder, because `api-data/` and `thumbnails/` are relative paths. On macOS or Linux, use `:`
instead of `;` in the classpath.

```powershell
java -cp "out;lib/*" data.DownloadSongs
```

To run another tool, replace `data.DownloadSongs` with a class name from the table above. Once the
[known issues](#known-issues) are fixed, the order for a first run is:

1. `data.DownloadSongs`
2. `leaderboard.FetchLeaderboards` (optional)
3. `data.DownloadUserTopScores`
4. `playlist.PlaylistGenerator`

After that, `playlist.PlaylistGenerator` is enough to pick up new scores. Rerun `data.DownloadSongs` to pick up newly
ranked songs.

Downloads are slow on purpose, to stay under ScoreSaber's rate limit. Expect the full song list to take several
minutes.

## Known issues

- **Player scores can't be downloaded.** `DownloadUserTopScores` and `DownloadUserRecentScores` use
  `new.scoresaber.com`, which no longer exists. They need moving to a current ScoreSaber API. Don't run `DownloadUserRecentScores` or `PlaylistGenerator` until then if you have cached recent
  scores: they delete that cache before downloading.
- **`FetchLeaderboards` crashes on its first request.** It starts at page 0, but ScoreSaber now only accepts 1 and up.
- **`DownloadBeatmaps` stops at the first map BeatSaver no longer has.** Running it again stops at the same map.
- **`DownloadSongs` ends with a `NoSuchElementException`.** It crashes on the first failed request, including the 404
  after the last page. If that was the last page, the songs are all saved and you can carry on. If it stopped earlier,
  run it again; it restarts from page 1.
- **Cached leaderboards rarely refresh.** To force it, delete `api-data/leaderboard/`.

## Project layout

| Path | Contents |
|---|---|
| `src/java/common` | Shared settings and HTTP requests |
| `src/java/data` | Downloaders and score models |
| `src/java/leaderboard` | Leaderboard details and scores, fetched on demand and cached |
| `src/java/playlist` | Playlist builder and generator |
| `src/java/songs` | Song list and map details |
| `src/java/user` | A player's scores, ranks and PP |
| `thumbnails` | Playlist cover images |
| `api-data` | Downloaded data (not in Git) |

To add a playlist, use `PlaylistBuilder` in `PlaylistGenerator.java`:

```java
new PlaylistBuilder(songs, user)
        .stars(5, 6)
        .filter(played().negate())
        .sort(lowestStars())
        .limit(50)
        .title("Unplayed 5 star maps")
        .image("5.thumb")
        .save("my_playlist.json");
```
