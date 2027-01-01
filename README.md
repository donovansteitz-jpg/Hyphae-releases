# Hyphae

<p align="center">
  <img src="docs/branding/hyphae-banner.png" alt="Hyphae: a living network for your music" width="100%">
</p>

Hyphae is a music app for Windows, macOS, Linux and Chrome OS. It plays your own library, downloads music from Deezer, and draws a visualizer behind the player. It also makes playlist links that you can send to other people, and it can run as a small server on your own network.

Hyphae is a standalone app. It carries its own download engine, Python, ffmpeg, ffprobe and yt-dlp, so you install one file. You need no Python, no pip and no other program. The desktop window talks to a private connection inside the app; you do not start a server or open a browser.

Hyphae is closed-source software. Public downloads contain installers only. The source code is private.

![Hyphae visualizer](docs/screenshots/visualizer.jpg)

## Download

All installers are on the [Releases page](https://github.com/donovansteitz-jpg/Hyphae-releases/releases/latest). Each release carries files with these names, where `<version>` is the release number:

| Platform | File | Notes |
| --- | --- | --- |
| Windows 10/11 (x64) | `Hyphae-<version>-win-x64.exe` | Installer for Intel and AMD PCs |
| Windows 11 (arm64) | `Hyphae-<version>-win-arm64.exe` | Installer for Windows on ARM PCs |
| macOS (Apple silicon) | `Hyphae-<version>-mac-arm64.dmg` | For M1, M2, M3 and M4 |
| macOS (Intel) | `Hyphae-<version>-mac-x64.dmg` | For Intel Macs |
| Linux (x64) | `Hyphae-<version>-linux-x86_64.AppImage` | AppImage for Intel and AMD PCs |
| Linux (arm64) | `Hyphae-<version>-linux-arm64.AppImage` | AppImage for ARM PCs |
| Debian and Ubuntu (x64) | `Hyphae-<version>-debian-amd64.deb` | Debian package for Intel and AMD PCs |
| Debian and Ubuntu (arm64) | `Hyphae-<version>-debian-arm64.deb` | Debian package for ARM PCs |
| Chrome OS (x64) | `Hyphae-<version>-chromeos-amd64.deb` | Debian package for Intel and AMD Chromebooks |
| Chrome OS (arm64) | `Hyphae-<version>-chromeos-arm64.deb` | Debian package for ARM Chromebooks |

## Install

### Windows

1. Download the `.exe` file for your PC: `x64` for Intel and AMD, or `arm64` for Windows on ARM.
2. Run it. Windows SmartScreen may warn because the file is not signed. Choose **More info**, then **Run anyway**.
3. Choose an install folder and finish. Start Hyphae from the Start menu.

### macOS

1. Download the `.dmg` for your Mac. Use `arm64` for Apple silicon and `x64` for Intel.
2. Open the image and drag **Hyphae** to **Applications**.
3. The app is not signed. Open it once with Control-click (or right-click) and choose **Open**, then **Open** again. If macOS blocks it, open **System Settings > Privacy & Security** and choose **Open Anyway**.

### Linux

1. Download the `.AppImage` file for your PC: `x86_64` for Intel and AMD, or `arm64` for ARM.
2. Make it executable: `chmod +x Hyphae-*-linux-x86_64.AppImage` or `chmod +x Hyphae-*-linux-arm64.AppImage`.
3. Run it: `./Hyphae-*-linux-x86_64.AppImage` or `./Hyphae-*-linux-arm64.AppImage`.
4. If your system has no FUSE, run it with `--appimage-extract-and-run`.

### Debian and Ubuntu

1. Download the `.deb` file for your PC: `amd64` for Intel and AMD, or `arm64` for ARM.
2. Install it: `sudo apt install ./Hyphae-*-debian-amd64.deb` or `sudo apt install ./Hyphae-*-debian-arm64.deb`.
3. Start **Hyphae** from your applications menu.

### Chrome OS

1. Turn on **Linux** in Chrome OS settings if it is off.
2. Download the `.deb` file for your Chromebook: `amd64` for Intel and AMD, or `arm64` for ARM.
3. Open **Files** and double-click the file, or run `sudo apt install ./Hyphae-*-chromeos-amd64.deb` in the Linux terminal. Use the `arm64` file on ARM Chromebooks.
4. Start **Hyphae** from the Linux apps folder.

Chrome OS runs Linux apps in a Debian container, so the Chrome OS package has the same contents as the Debian package.

The app is not signed yet. Windows SmartScreen and macOS Gatekeeper ask for a confirmation on the first start.

**Updates.** The desktop app asks the public Releases page for the newest version at start and every 6 hours. When a newer version exists, it downloads the installer for your system in the background and checks its SHA-256 checksum. The banner and **Settings > Updates** show the progress. When the file is ready, choose **Restart and install**, or quit the app: it installs the update, and the next start uses it. On Windows the installer runs silently. On Linux the AppImage file is replaced. On macOS the app bundle is replaced. The Debian and Chrome OS packages do not update themselves yet; install the newer `.deb` file to update them. If the app runs from a read-only folder, a development checkout, an unpacked AppImage, or the release has no checksum, the banner keeps a **Download update** link instead. **Settings > Updates** also shows the current version and has **Check for updates**.

## Get your Deezer ARL

Hyphae uses your own Deezer account. The ARL is a private cookie that Deezer gives your browser after you log in. Hyphae uses it to reach Deezer. It is not your password, but it gives access to your account. Keep it private.

1. Open [deezer.com](https://www.deezer.com) in your browser and log in.
2. Open the browser developer tools. Press `F12`, or right-click the page and choose **Inspect**.
3. Open **Application** (Chrome, Edge, Brave) or **Storage** (Firefox).
4. Open **Cookies**, then choose `https://www.deezer.com`.
5. Find the cookie named `arl`. Copy its value.
6. Start Hyphae. Paste the value into the **Deezer ARL token** box and choose **Log in**.

On the desktop app, you can also choose **Find my ARL in this browser**. It reads the cookie from a browser on the same computer.

Hyphae keeps the ARL on this computer only. It sends it only to Deezer. If login stops working, log out and in again on deezer.com, copy a new ARL, and paste it in **Settings**.

A free Deezer account can download at 128 kbps. A paid account can use 320 kbps and FLAC.

## First start

1. Log in with your ARL.
2. Open **Settings** and choose the folder that holds your music.
3. Scan the folder. Hyphae reads the tags and covers. It then watches the folder for new or removed files.
4. Open **My music** and press **Play all**. The visualizer opens behind the player.

## First-release core

The first release focuses on the local music player. Each core item is in this build:

- **Modern local music player.** Gapless playback, crossfade, ReplayGain, a 10-band equalizer, playlists, ratings, favorites and play counts over your own files.
- **MilkDrop visualizer integration.** Butterchurn draws MilkDrop presets behind the player, with 100 bundled presets, beat rotation, local preset packs, import and export.
- **CD ripping and transcoding.** Secure double-read CD rips with AccurateRip checks after reading, plus queued conversion and batch transcoding in MP3, FLAC, OGG, Opus, AAC, WAV, WMA and ALAC.
- **Smart playlists.** Rule-based mixes that rebuild when the library changes, with folders and M3U, PLS and XSPF export.
- **Interface.** Six themes, album covers, album and artist pages, search, a queue drawer and mobile layouts.
- **Spectrogram viewer.** Spectrogram Lab draws a labelled frequency heat map with five colour maps, a frequency analyzer and PNG export.
- **Self-hosted streaming.** Run Hyphae on your own computer or node and stream your library to a browser, phone or tablet with adaptive bitrate, offline sync and an installable PWA.
- **Windows, macOS and Linux support.** Ten installers cover Windows x64 and arm64, macOS Intel and Apple silicon, Linux AppImage x86_64 and arm64, Debian amd64 and arm64, and Chrome OS amd64 and arm64.

The network, studio, cloud, communities, intelligence and creator tools layer on top of that base. The next sections describe each layer.

## Screenshots

| Library | Studio |
| --- | --- |
| ![Library](docs/screenshots/library.jpg) | ![Studio](docs/screenshots/studio.jpg) |

| Video studio | Music network |
| --- | --- |
| ![Video studio](docs/screenshots/video-studio.jpg) | ![Music network](docs/screenshots/network.jpg) |

These screenshots show Hyphae 2.5.1 with a demo library and three local demo peers.

| Smart mixes | Album art reel |
| --- | --- |
| ![Smart mixes](docs/screenshots/mixes.jpg) | ![Album art reel](docs/screenshots/reel.jpg) |

<p align="center">
  <img src="docs/screenshots/film.jpg" alt="Film projector effect" width="420">
  <img src="docs/screenshots/spectrograph.jpg" alt="Clean spectrograph with log frequency and time axes" width="420">
</p>

The logo, colours, type and voice are in [docs/BRANDING.md](docs/BRANDING.md).

## Network showcase

Hyphae turns each computer into a node of a music mesh. There is no central server: nodes find each other on the local network or through known peers, exchange catalogs, search each other, and download shared files in verified pieces. These screenshots show one node ("Donovan's music room") with three peers. Moss & Mica and Night Orchard Radio are direct peers; Cedar Tape Club was found by peer exchange.

**Visual node network and mesh infographics.** The graph draws your node on the left and your peers beside it. Direct peers and peers found by peer exchange use different lines. The infographics show nodes online, shares, bytes, files per node, Kademlia routing buckets and downloads.

| Visual node network | Mesh infographics |
| --- | --- |
| ![Visual node network with one node and three peers](docs/screenshots/network.jpg) | ![Mesh infographics with node, share and download charts](docs/screenshots/network-mesh.jpg) |

**Browse a peer.** Click a node to open a peer's profile, community hubs, shared playlists and shared songs by album. Each shared song shows its license. **Get** downloads one track; **Get playlist** downloads a whole shared playlist.

![Peer catalog: Browsing through Moss & Mica](docs/screenshots/network-peer.jpg)

**People-first search across the network.** A search asks connected peers and lists people before files. Each person card shows why it matched. Files with the same CID appear once with every source: in this search, "Greenhouse Light" has two sources, Moss & Mica and Cedar Tape Club, and one **Get** button.

![Network search results with people cards and files with sources](docs/screenshots/network-search.jpg)

**Synced playlists and artist discovery.** Follow a public playlist from a peer and Hyphae keeps a local copy in step. Ask connected peers for the artists they publish, then search their shared files.

| Synced playlists | Artists across the network |
| --- | --- |
| ![Two synced playlists from peers](docs/screenshots/network-playlists.jpg) | ![Artists across the network from three peers](docs/screenshots/network-artists.jpg) |

**Shares and transfers.** Share only music you own or have the right to share, with a license for each track. Downloads fetch 256 KiB pieces from every peer that holds the file, check each piece against SHA-256, save the finished file to `Network Inbox` and add it to your library.

| My shares | Transfers |
| --- | --- |
| ![My shares list with a license for each track](docs/screenshots/network-shares.jpg) | ![A finished transfer saved to Network Inbox](docs/screenshots/network-transfers.jpg) |

**IPFS Drive and public profile.** Every node runs its own embedded Helia IPFS node. Pin files here with no account and share them by CID; files stay online while any node pins them. Each node also has a public profile with a bio, avatar, shared counts, top genres and artists, and switches to hide artists, albums, genres or playlists.

| IPFS Drive | Public profile |
| --- | --- |
| ![IPFS Drive with pinned files](docs/screenshots/network-ipfs.jpg) | ![Public profile of the node with bio, shared counts and publish switches](docs/screenshots/network-profile.jpg) |

## What it does

- **Visualizer.** A full-window visualizer, drawn behind the menus and the library. Switch between MilkDrop, Spectrograph, Oscilloscope, Bars, Fractal, Tunnel, Plasma, Pixel glitch and Interference, or show your whole library as a scrolling wall of album art that moves with the music. The Spectrograph is a clean, detailed frequency history with a log frequency axis, a time axis, a level key and a peak readout. It has no VHS, film or glitch pass. The other modes can use an audio-reactive VHS filter that can cut into a film projector look, pixel doubling for weak machines, and a choice of backgrounds. Studio **Visuals** manages MilkDrop preset packs, imports and exports community JSON packs, and lists the included WebGL2 shader pack.
- **Library.** Hyphae reads the folder you choose and lists MP3, FLAC, AAC, ALAC (M4A), OGG, Opus, WAV, AIFF, WV and APE files with their covers. It watches the folder in the background, so new or removed files show up without a manual scan. The library page updates through server events. Every row shows the format and the bitrate. Files are read in parallel, and unchanged files only need one stat call on later scans.
- **Import.** Press **Import files**, or drag audio files onto the **My music** page. Hyphae checks that the file is readable audio, saves it in the `Imports` folder inside your download folder and adds it to the library. A file can be up to 512 MB. A name that already exists gets a number, so nothing is overwritten.
- **Global search.** The top bar searches your library, its artists and albums, your smart mixes and Deezer in one place. Local matches show first. Press play on a local match to play it from the library.
- **Playback.** Gapless playback keeps the next track on a second audio deck, so the join does not wait for the file. Crossfade overlaps the two decks for 0 to 12 seconds. ReplayGain uses the track or album tags. The 10-band equalizer runs from 32 Hz to 16 kHz, with Flat, Bass, Vocal, Bright and Warm presets. WMA, ALAC and raw AAC files play through a cached FLAC copy.
- **Tags and artwork.** Edit the title, artist, album, album artist, year, genre and track number of a library track. Hyphae writes the tags into the file. For the cover, **Find artwork** downloads art from Deezer, and **Upload artwork** saves your own JPEG, PNG or WebP image as `cover.jpg`, `cover.png` or `cover.webp` beside the track. A new cover replaces older `cover.*` files, and Hyphae uses `cover.*` before `folder.*`, `front.*` and `album.*`. **Remove cover file** deletes only the `cover.*` files Hyphae saved. Embedded art and folder art with other names stay. Studio **Library tools** adds batch tagging, whole-library metadata repair and a missing-artwork finder.
- **Organize.** Set 1 to 5 stars on a track, and let Hyphae count the plays. The library report finds duplicate songs, files with no artwork or tags, and shows storage, listening time and the average bitrate.
- **Smart mixes.** Make lists from rules, like iTunes smart playlists: rating, genre, year, artist, album, format, bitrate, play count, last played, date added, length or file size. Match all rules or any rule, then sort and limit the list. A mix rebuilds itself when the library changes. Put mixes in named folders to group them, and move a mix to another folder at any time. Export a mix as M3U, PLS or XSPF.
- **Video studio.** Make visualizer videos for stream backgrounds and track uploads. Pick a library track to see its waveprint (peaks and RMS), scrub the playhead, step frame by frame (←/→ for one frame, Shift+←/→ for ten), zoom the timeline, and split at the playhead, with the Cut tool, by double-click or from the right-click menu. Each scene picks its own visualization: MilkDrop, Bars, Oscilloscope, Spectrograph, Fractal, Tunnel, Plasma, Pixel glitch or Interference. Scene changes are cuts, dissolves, wipes or flashes centred on the boundary, and dragging an edge snaps it to loud peaks in the waveprint. Add up to 6 overlay layers above the base scenes. Each layer has its own clips, visibility switch, opacity, blend mode and stack order, and renders over the base scenes in the preview and the export. Templates set where the album art, title, subtitle and progress bar sit; drag them on the preview, change size, colour, blur, vignette and grain, pick Sans, Serif or Mono text with an outline and a shadow, then save your own templates. The Neon poster template shows the new text controls. Export 16:9, 9:16 or 1:1 at 720p, 1080p or 1440p and 24, 30 or 60 fps. Export records in real time in the browser (WebM VP8/Opus) and the server turns MP4 into H.264/AAC with ffmpeg.
- **Convert.** Copy tracks, one album, one artist, the whole library or an M3U, M3U8, PLS or XSPF playlist into MP3, FLAC, OGG, Opus, AAC (M4A), WAV, WMA or ALAC. A background queue shows progress, and you can cancel, retry or remove a job. Tags and cover art are kept when the format holds them. The originals never move.
- **Rip a CD.** Read a disc, find its names on gnudb (CDDB) and MusicBrainz, then rip the tracks to WAV and convert them to MP3, FLAC, OGG, Opus, AAC, WAV, WMA or ALAC. You can set the artist, album, year, genre and every track title. Every track is read twice and the two WAV files must match; a damaged track is tried again before the rip reports an error. After the secure read, Hyphae compares each track with the AccurateRip database and shows the confidence for every match. On Windows, Hyphae reads the disc through Windows itself, so you need no extra program. On macOS and Linux, install `cdparanoia` (or use a full ffmpeg build with libcdio); the Studio names the missing tool and shows the exact command.
- **Themes.** Midnight, Dark, Light, OLED Black, Neon and Synthwave, with the choice saved on this computer.
- **Glass interface.** Turn on **Glass** in the sidebar footer or **Settings → Appearance** to make the top bar, sidebar, player, panels, dialogs and chat translucent. Surfaces blur what is behind them, add soft top-edge reflections and shadows, and show a faint colored backdrop. A slow light sweep crosses the top bar and chat frame, and primary buttons lift 1px on hover. Motion uses `transform` and `opacity` only and turns off with reduced-motion settings. The switch works with every theme and is saved in this browser.
- **Downloader.** Make a queue from Deezer links, albums, artists and playlists. Watch the progress, pause, cancel, retry, and save the file or a ZIP. Pick 128 kbps, 320 kbps or FLAC. A playlist that fails is split track by track, so you still get the music.
- **Web downloader.** After you log in with Deezer, open **Web downloader** in the sidebar and paste a link from YouTube, Facebook, Vimeo, Instagram, TikTok, X, Reddit, SoundCloud or another site that has an embedded video. Save the video (MP4 when the site offers it; otherwise the site's own format, such as WebM), or convert it to MP3 at 128, 192 or 320 kbps. Pick a video quality up to 1080p, or best MP4. Jobs join the normal Downloads queue with progress, pause, cancel, retry and save buttons. Videos go to the `Web` folder inside your download folder. MP3 files join your music library with tags and cover art when the site provides them. The desktop app carries yt-dlp and the Web downloader page shows its version. When GitHub has a newer yt-dlp release, the page offers **Update yt-dlp**: Hyphae downloads the official file, checks its SHA-256 checksum, tests it, and saves it in `bin/hyphae-ytdlp` in the Hyphae data folder (`~/.hyphae/bin`; `/data/bin` in Docker). A Hyphae Node also needs `yt-dlp` on PATH or its path in Settings (`HYPHAE_YTDLP_BIN`). Only download videos you have the right to save.
- **Browse.** Deezer charts, search, albums, artists and your own playlists.
- **Playlist sharing.** Make a link from a playlist, with no expiry or 7, 30 or 90 days. The link holds only Deezer track links, never files. Revoke it at any time.
- **Your own server.** Run Hyphae on one computer and open it from your phone, tablet or another computer on your network. A password keeps other people out. Share links work for anyone who has them.

## Hyphae 2.5.1

Hyphae 2.5.1 adds library organization, offline playlists and Debian and Chrome OS packages. It also makes startup and yt-dlp detection more reliable on slow computers.

- **Library organizer.** In **My music**, choose **Organize files** to preview and apply a move of your tracks into `Artist/Album/Track` folders inside your music folder. Hyphae keeps album covers, skips files without tags, and keeps favorites, ratings, playlists and queue items linked after a move. New imported files and finished downloads organize themselves.
- **Offline playlists.** Choose **Add to playlist** on an artist, album or track. The new **Offline playlists** page lets you rename and delete playlists, remove tracks or missing entries, and export M3U, PLS or XSPF files. Hyphae also writes each playlist as an M3U8 file in the `Playlists` folder in your music folder.
- **Debian and Chrome OS packages.** New `.deb` packages cover Debian and Ubuntu on amd64 and arm64, and Chrome OS in its Linux container on amd64 and arm64. The AppImage, Windows and macOS installers remain.
- **Slow start fixes.** The desktop app now waits up to 120 seconds for its local server on a slow machine. A yt-dlp file that starts slowly no longer shows a false "not found" error. The IPFS node joins the network after the app opens, so a slow IPFS start no longer blocks the rest of the app.

## Hyphae 2.5.0

Hyphae 2.5.0 adds a chat page with text effects and a translucent glass interface. It also removes the last parts of the earlier brand names from the app and the download pages.

- **Chat rooms and instant messaging.** Open **Chat** in the sidebar for a full-height messaging layout with rooms, direct messages and people. **Lobby** and **Now Playing** are always there, and every member can make a room. Members use the same profile as Communities. Unread badges, room owners, message deletion and a phone layout with a back button are included. An open thread refreshes every 1.5 seconds, and the room list and people refresh every 4 seconds while the tab is visible.
- **Text effects.** Each message can use **Rainbow**, **Wave**, **Rainbow wave** or **Save screen**. Save screen borrows the look of the save screen on Paper Mario for Nintendo 64: rainbow, wavy, color-changing letters over a moving tiled checkerboard made with CSS and inline SVG. A preview shows the effect above the message box before you send. Reduced-motion settings stop the movement.
- **Glass interface.** Turn on **Glass** in the sidebar footer or **Settings → Appearance** to make the top bar, sidebar, player, panels, dialogs and chat translucent. It adds blur, light reflections, soft shadows and a faint colored backdrop. A slow reflection crosses the top bar and chat frame, and buttons lift 1px on hover. It works with all six themes, and reduced-motion settings stop the motion.
- **Earlier brand names removed.** Hyphae no longer copies settings from old brand folders. The old-brand download repositories and release files are gone. Use the [Releases page](https://github.com/donovansteitz-jpg/Hyphae-releases/releases/latest) for all Hyphae downloads.

## Hyphae 2.4.0

Hyphae 2.4.0 is the rebrand release: the app, the source repository, the installer workflows and all six installers now carry the Hyphae name.

- **New name and logo.** The app is now Hyphae, with a new logo, colours and brand identity. The installers use the names `Hyphae-2.4.0-*`. The earlier brand names are gone from the code, docs and UI.
- **Video studio transitions and text styles.** Scene changes now include Wipe and Flash beside Cut and Dissolve. Title and subtitle text can use Sans, Serif or Mono fonts, an outline and a shadow. A new Neon poster template uses these controls. The timeline, the right-click menu and the Scene sequence panel show the new transitions, and the updated screenshots show the editor.
- **Hands-off music network.** A background mesh loop now starts with the server. Every 20 seconds it refreshes peers, syncs due playlists, retries failed downloads up to two times when a source is back, and drops expired provider records. The Music network page shows the loop state and the automatic retry count.
- **Mesh infographics and IPFS Drive.** The Music network page now shows the mesh as live infographics: nodes online, files and bytes shared, files per node, Kademlia routing buckets and download totals. A new **IPFS Drive** panel runs an embedded Helia IPFS node as both client and server, so every node can pin files to free decentralized storage with no account.
- **Automatic updates.** The desktop app now downloads a newer release in the background and checks its SHA-256 checksum. Choose **Restart and install** in the update banner or **Settings > Updates**, or quit the app and let the update install for the next start. Windows runs the installer silently; Linux replaces the AppImage; macOS replaces the app bundle. If this copy cannot update itself, the banner keeps the manual download link.
- **Update checks trust the release checksum.** The update check now reads the SHA-256 checksum that GitHub reports for each release asset, so the desktop app verifies every automatic download before it runs or replaces a file.

## Hyphae 2.3.1

- **Faster, safer start.** The desktop app now opens its local server before it reads the music folder. A large or slow library no longer makes the start wait 30 seconds and stop with a port error. If port 6596 is already in use, the app uses a free port. A folder change made during the first scan is not lost.
- **Library and search wait for the first scan.** The library, search and smart-mix pages show your saved tracks after the first folder read.

## Hyphae 2.3.0

- **Web video and MP3 downloads.** The new **Web downloader** page saves the video from YouTube, Facebook, Vimeo, Instagram, TikTok, X, Reddit, SoundCloud and other sites that have an embedded video. Pick a video quality up to 1080p, or convert it to MP3 at 128, 192 or 320 kbps. Jobs join the normal Downloads queue. The desktop app now carries yt-dlp. Video files go to the `Web` folder; MP3 files join your music library. Only download videos you have the right to save.

## Hyphae 2.2.1

- **Installer names.** The installers changed to names that match the app name. See [Hyphae 2.4.0](#hyphae-240) for the current name and the steps to upgrade an earlier build.

## Hyphae 2.2

- **Video timeline layers.** The video studio now has overlay layers, timeline zoom, right-click clip menus and start trimming.
- **Automatic music network.** Nodes find each other on the local network, join the mesh after Deezer login, and can share new downloads and CD rips when the owner turns on automatic sharing. Synced network playlists and artist search across the network are included.
- **Hyphae Node.** Run the server on a PC, NAS, VPS or Raspberry Pi with Docker, Docker Compose or the included systemd unit.

## Hyphae 2.0

### Discover

Open **Discover** in the sidebar. Everything here comes from the tags, ratings and play counts already on your computer. There is no account and no cloud call.

- **Mood mixes.** Deep focus, High energy, Chill evening, After hours, Feel good, Rainy night, Road trip, Dreamy and Workout. Each list is scored from genre families, title or album words and analyzed audio traits where present, then sorted by rating and plays. A library with no genre tags still gets its best-loved tracks.
- **Similar artists.** Hyphae compares genres, shared artist or collaborator names and release years. Each card names the artist it came from and why, for example “Both feature Tame Impala” or “Same style: electronic”.
- **Related albums.** More albums by the same artist, albums by related artists and albums in the same style.
- **Stations.** Choose a seed artist, a mood and a length. A station mixes the seed with related tracks and limits how many songs one artist can take in the first pass, so one album does not fill the queue.
- **Play.** Every card and station plays your local files with the normal player, visualizer and listening history.

### Music network

Open **Music network** in the sidebar. The mesh needs **no central server**. Each node runs its own peer endpoints, finds other nodes directly, and keeps the peers it has verified. Before any login the network is off, and while it is off the peer endpoints answer 404 and nothing is advertised or uploaded. After a successful Deezer login the node joins automatically, unless you turn automatic join off or switch the network off. The [Network showcase](#network-showcase) shows these features with screenshots.

- **Deezer identity.** The existing Deezer ARL login is the first identity for the mesh. Hyphae copies only the public account id, name and profile picture into the node identity and display name. The ARL stays in the local config store and is never sent to peers or written to `network.json`. Logging out clears the linked identity and turns the automatic mesh off.
- **Opt-in sharing with a license per track.** A track is shared only after you pick the license that is true for it: *I own the rights*, *Creative Commons*, *Public domain* or *Artist permission*, and confirm that you have the right to share it. For files that arrive from the download queue, CD ripper, converter or network downloads, you can turn on **Share new downloads and CD rips automatically**. It is off by default and needs a license and an explicit rights confirmation. Existing tracks are not changed. The license is a promise by the owner. Hyphae cannot check copyright ownership, so do not share files you downloaded from a streaming service unless you have the right to share them. Hyphae has no feature that bypasses DRM or account limits. Deezer downloads use your own account.
- **Content ids.** Each shared file is hashed with SHA-256. The whole-file SHA-256 is its content id (CID). Files are split into 256 KiB pieces with their own SHA-256 list. Files larger than 512 MiB cannot be shared or downloaded.
- **Automatic mesh configuration.** Nodes announce their reachable LAN addresses on UDP port `41234` with multicast and broadcast packets. A node that hears an announcement verifies it with a normal `/net/v1/hello` call before it lists or trusts the peer. Verified peers are saved in `network.json` and probed again after a restart, and peers pass along the other nodes they know (peer exchange) with a small Kademlia-style k-bucket routing table (k = 8 per bucket). Empty bootstrap lists are normal on a LAN. You can still add a bootstrap address, for example `192.168.1.20:6595`, for a remote node. LAN discovery is off while a network passphrase is set, so the passphrase is never broadcast. The node answers searches and shares files only with verified peers that hold the matching license.
- **Background mesh automation.** While the mesh is on, a background loop runs every 20 seconds without a button press. It refreshes peers, syncs subscribed playlists that are due, tries failed downloads again up to two times when a source is back online, and drops provider records older than ten minutes. The Music network page shows the loop state, the last run and the automatic retry count.
- **Desktop peer endpoint.** The desktop app keeps the browser interface on `127.0.0.1` and opens a second listener with only the `/net/v1/*` peer routes on `0.0.0.0` at port `PORT + 1` (default `6597`). These routes answer only while the mesh is on. The standalone server already listens on `0.0.0.0` on port `6595`. Set `HYPHAE_MESH_PORT` to choose another desktop peer port, or `HYPHAE_DISCOVERY_PORT` to choose another UDP discovery port. The operating system firewall may ask once for permission on the peer and discovery ports.
- **Wider network limits.** Peers must be able to reach each other over HTTP or HTTPS. Hyphae does not punch through a NAT router or run a relay or central tracker, so two home networks behind routers need a port forward, a reachable address or a private tunnel such as a VPN. The mesh scales by nodes meeting on a LAN or through known peers and exchanging peer lists; it does not depend on any dedicated server platform.
- **Distributed search.** A search asks connected nodes. Each peer also forwards it up to two hops. Results gather on your computer, and copies with the same CID become one row with every verified source. A source must answer with the same node id it claims.
- **Music swarm transfers.** A download asks the peers that hold the file for its manifest, then fetches pieces with up to six workers across all sources. Each piece and the finished file are checked against SHA-256. Finished files go to `Network Inbox` inside your download folder and join your library.
- **Visual node network.** The network page draws you and your peers as a node graph. Direct peers and peers found by exchange use different lines. Click a person to browse their shared songs by album, and press **Get** to download.
- **Mesh infographics.** Below the node graph, **Mesh infographics** shows live cards and charts from the `stats` field of `GET /api/network/overview`. The cards show nodes online, total file shares (local plus online peers' advertised totals; a file pinned by two nodes counts twice), bytes shared, distinct files known, mesh links and routing buckets. Ring charts show nodes online, files shared by you and by peers, and downloads; bar charts show files shared by each node and the Kademlia routing buckets in use. Nodes exchange `sharedBytes` in the `/net/v1/hello` payload, profile, catalog and peer lists. The page refreshes these stats every 5 seconds while the mesh is on.
- **IPFS Drive (free decentralized storage).** A separate **IPFS Drive** panel on the same page is always available, even while the music mesh is off. Every server starts its own Helia IPFS node (libp2p + bitswap) with a persistent block store and datastore under `dataDir/ipfs`. Upload files with **Upload files to IPFS** to pin them locally and announce them on the IPFS network with provider records; paste a CID and press **Fetch by CID** to pull a file from IPFS peers or a public HTTP gateway (`dweb.link`, `ipfs.io`) and pin a copy here. Files are public to anyone with the CID, up to 512 MB each, and stay online while any node pins them. There is no account, fee or central server. If the public IPFS network is blocked or no bootstrap peer is reachable, uploads and local downloads still work and the panel shows **IPFS local only**. As with any home IPFS node, other internet peers can dial this node directly only when it has a reachable address (a public IP with a port forward or a tunnel); uploads, gateway links and Fetch by CID work without one.
  - IPFS API: `GET /api/ipfs` returns `{ status, files }`; `POST /api/ipfs/files` takes the raw file body and `x-hyphae-filename` (URL-encoded); `POST /api/ipfs/fetch` takes `{ cid }`; `GET /api/ipfs/files/:cid/content` streams the file; `DELETE /api/ipfs/files/:cid` unpins and removes it.
- **Public profiles.** Each node has a public profile with a display name, bio, avatar, join date, shared counts, top genres and top artists. You can hide artists, albums, genres or playlists from the public profile and catalog. Tracks stay visible only when you share them with a license.
- **People-first search.** A search returns people before files. Each person card shows why it matched: tracks, artists, albums, genres, playlists or hubs. Click a person to open their profile, hubs and shared playlists, then browse their catalog.
- **Friends.** Add a peer as a friend from the peer list. Friends stay on your computer and are not published in your profile. A friend badge appears in search results and peer profiles.
- **Community hubs.** A hub is a public group around a style or scene, with a name, topic, description and members. Create a hub, add peers, or join a hub from another person's profile. Hubs appear on your public profile and in people search.
- **Shared playlists.** Make a playlist from tracks you already share, add or remove tracks, and publish it. Other people can see it on your profile and download the whole list. A playlist never contains a file you did not share.
- **Playlist synchronization.** Open a peer and press **Sync playlist** beside a published playlist. Hyphae saves a local copy of its track list and lists it under **Synced playlists**. **Sync now** pulls new or removed tracks, **Download new tracks automatically** fetches tracks when they join the list, and **Download tracks** fetches the whole list. Tracks that look already present (same artist, title and byte size) are skipped. Sync runs by hand and in the background every five minutes while the node is on. If the peer is offline, the saved list stays and shows the error. Up to 50 playlists, 100 tracks each. Every track keeps its shared license.
- **Artist discovery.** **Artists across the network** asks up to 12 online peers for the artists they publish, merges the list and filters by artist, genre or album. **Show tracks** runs a normal network search for that artist. Artists hidden with **publish.artists** stay hidden. No outside catalogue is used.
- **Provider records.** When a peer announces a file, the node keeps a short-lived provider record for that content id. A later download can use the record without a new search. Records expire after ten minutes.
- **Privacy and safety.** The optional network passphrase is sent in `x-hyphae-network-token` and stays on the server. Settings and peer catalogs never return it. Discovery packets carry only the node id and reachable addresses, never the passphrase or library contents. While no access password is set, the `/api/network/*` write routes stay on the computer that runs the server. Peer calls do not follow redirects, and transfer sources are limited to peers the node has verified.
- **How it is built.** The music mesh is JSON over HTTP with a UDP LAN discovery beacon, a persisted known-peer list, an in-memory k-bucket table, provider records, gossip search and a chunk swarm. It keeps the ideas of Kademlia, libp2p and IPFS content addressing, but the music mesh does not use libp2p or QUIC; the separate IPFS Drive runs a real embedded Helia IPFS node over libp2p. Neither part needs a central server, and neither is a WebRTC or Tauri/Rust rewrite. Music mesh peers must be reachable over HTTP or HTTPS; there is no hole punching or relay.

### Universal library

Open **Universal library** in the sidebar. There are three tabs.

- **Search everything.** One query searches local files, followed podcast episodes, Internet Archive audio, Jellyfin and Plex at the same time. Local files and podcasts answer at once. If a remote source is offline or slow, the other results still show and the page names the source that did not answer.
- **Podcasts.** Follow any public RSS or Atom feed. Episode titles, dates, durations and notes are read by the server. Audio streams through this server, so the browser never contacts the podcast host directly.
- **Internet Archive.** Search public audio by keyword, open an item and play its MP3, FLAC, OGG, Opus, M4A, AAC, WAV or AIFF files. Streams go through this server. `HYPHAE_ARCHIVE_BASE` points the connector at another Internet Archive address.
- **Jellyfin and Plex.** Enter the server address and an API token (a Jellyfin API key or a Plex `X-Plex-Token`). Hyphae checks the server, reads the music library and streams tracks with the token. Tokens stay on the server and are never sent back to the browser. Plex streams are limited to `/library/parts/` paths.
- **Physical shelf.** Add the records you own with title, artist, format (Vinyl, CD, Cassette or Other), year and notes. Hyphae marks a record “In your digital library” when a local track with that artist and album or title exists. That puts your digital copy and your shelf copy in one view.
- **Bandcamp purchases.** Bandcamp has no public purchase API, so Hyphae does not sign in to Bandcamp. Albums and tracks you bought and saved to your download folder are already part of Local files and universal search.
- **Remote playback.** Press play on a remote row. The player streams it through this server and the player bar shows the current title. Remote playback queues with the normal player and does not open the full visualizer.

## Phase 2: Hyphae Studio

Studio is the media workbench. It has five tabs: Convert, Rip a CD, Library tools, Visuals and Library health.

### Library tools

- **Duplicate detection.** Library health groups duplicate songs by normalized artist and title with lengths within three seconds.
- **Missing artwork finder.** Choose **Find artwork for N of M missing**. Hyphae asks Deezer's album search by artist and album, saves `cover.jpg` in the album folder, and scans again. It checks up to six missing tracks per press and one cover per folder. Each press moves on to tracks you have not tried yet in this visit. When every missing track has been tried, the button changes to **Retry artwork search** and starts again. If nothing matches, the track stays in the list. A cover file applies to every track in that folder.
- **Metadata repair.** Hyphae reads the tags stored in each file, then plans repairs for missing title, artist, album or track number using the file name and its folder (`Artist/Album/07 - Title.mp3`). Extra spaces are cleaned. Real embedded tags win and are never overwritten with folder names. Top-level files and `Imports` do not get an album name from the folder. Preview the changes first, then apply them. Files are checked in chunks so large libraries are covered. WAV and raw AAC cannot be written and appear in the failed list.
- **Batch tagging.** Choose tracks in the list, type title, artist, album, album artist, year, genre or track number, then apply. Leave a field empty to keep it as it is. Use **Only fill fields that are empty** to keep existing values, or turn on **Clear the typed fields** to remove the tags you typed in overwrite mode. In fill mode, Album artist is skipped because the track list does not show its current value. Tags are written into each file. Up to 500 tracks per request; the interface sends larger selections in chunks.
- **Playlist folders.** Smart mixes live in optional folders (up to 60 characters). Folders group the list and can be changed from the selected mix. Empty folders are not stored.
- **Cross-library search.** The top bar searches local tracks, artists, albums, smart mixes and Deezer together, with local matches first.

### CD and conversion

CD ripping with secure double reads and AccurateRip, FLAC encoding, MP3 and AAC (M4A) conversion, batch transcoding and audio format conversion are in the same Studio tabs. **Convert** accepts one album, one artist, the whole library, selected tracks or an M3U/M3U8/PLS/XSPF playlist, and outputs MP3, FLAC, OGG, Opus, AAC, WAV, WMA or ALAC through a background queue. **Rip a CD** reads a disc with `cdparanoia` (or the Windows reader), looks up names on gnudb and MusicBrainz, and converts the tracks to the format you pick.

### Visuals

- **MilkDrop-compatible visualizer.** Butterchurn draws MilkDrop presets. Presets rotate on the beat and blend between scenes; a preset that cannot draw is skipped, and the built-in feedback shader takes over if Butterchurn cannot start.
- **Shader pack.** Five WebGL2 shader scenes are included: Fractal, Tunnel, Plasma, Pixel glitch and Interference. They scale with bass, mid, treble and level.
- **Community presets and offline marketplace.** The bundled collection of 100 Butterchurn presets is split into three included packs: Five-star MilkDrop (42 presets), Community picks (15) and Deep cuts (43). Turn packs on or off, import Butterchurn/MilkDrop `.json` presets or Hyphae packs, export any pack, and remove imported packs. If no pack is on, the visualizer falls back to Five-star MilkDrop. Packs stay in this browser's local storage (up to 20 packs and 60 presets per pack). There is no remote store or pack download; the marketplace is the local pack manager plus import and export.

### Spectrogram Lab

Open **Spectrogram Lab** in the sidebar. It is inspired by Aphex Twin's hidden spectrogram art.

- **Spectrogram viewer.** The server decodes the track with ffmpeg to mono 22.05 kHz (up to the first 180 seconds), runs a 1024-point FFT with 512-sample hops, and returns a 720 × 256 spectrogram. The page draws it on canvas with frequency and time axes, five colour maps, linear or logarithmic frequency scale, gain, candidate markers and PNG export.
- **Frequency analyzer.** Draws the average spectrum, energy share for low (<250 Hz), mid (250 Hz–2 kHz) and high (>2 kHz), six frequency bands, strongest peaks, spectral centroid, bandwidth and upper spectral edge.
- **Hidden image detector.** Scores sliding 12-second high-band windows (1.5–10 kHz) for contrast, dark/bright balance, sharp edges and flat interiors. Windows above 58/100 are marked as candidates and drawn on the spectrogram. This is a heuristic indicator, not proof that an image was intended.
- **Watermark detector.** Finds narrow-band tones above 1 kHz that stay strong across a large share of frames, and detects a sharp low-pass edge well below 11 kHz. This is a heuristic indicator. It does not decode spread-spectrum, psychoacoustic or proprietary watermarks, and cannot prove ownership.
- **Signal analysis tools.** Shows peak and RMS level, crest factor, dynamic range, DC offset, samples at or above full scale, silence ratio and spectral edge. Analysis is cached on the server until the file size changes.

### Not in this build yet

Internet radio, a libp2p/QUIC transport for the music mesh (the IPFS Drive already uses Helia over libp2p), ActivityPub, Matrix and the Tauri/Rust rewrite are still on the vision list. Music Communities (Phase 5) adds circles, album clubs and artist talks on one Hyphae server, but there is no federation between servers, no live audio streaming and no scene feed yet. The Spectrogram Lab detectors are signal heuristics, not an AI image recognizer or a commercial watermark decoder. Music Intelligence (Phase 6) adds on-device discovery and optional local model briefs, but there is no model downloader, no cloud AI call, no external catalogue similarity search and no key, vocal, lyric or instrument detection.

## Phase 3: Personal Cloud

Open **Personal Cloud** in the sidebar. Everything here runs on your own Hyphae server and stays local-first: there is no sign-up, no Hyphae account and no mandatory cloud. Move your music, history and favorites between the devices you own, and stop needing a separate streaming account for your own files.

### Streaming

- **Remote library streaming.** Run Hyphae on one computer and open its address from a phone, tablet or another computer on your network (or through a VPN or port forward). The browser player streams your library from your server. Set an access password in Settings before you open it to other devices.
- **Adaptive bitrate streaming.** The player has a quality picker: Auto, 96 kbps, 160 kbps, 320 kbps or Original. Low, medium and high are MP3 copies made by ffmpeg on first use and cached in `~/.hyphae/stream-cache/`; Express sends range requests so seeking works. Auto uses 96 kbps when the browser sends Save-Data or reports a 2G connection, and 160 kbps otherwise. When a stream fails, the player tries the next lower quality (down to the original) before it skips a track. Changing quality while a library track plays keeps the playback position. Without a working ffmpeg/libmp3lame encoder, the server sends the original file instead.
- **Browser player.** The normal Hyphae player, queue, visualizer, equalizer, crossfade and gapless playback work in any modern browser, including phones.
- **Mobile companion app.** Hyphae is an installable Progressive Web App (PWA). `manifest.webmanifest`, the app icons and a service worker let Android and iPhone users add Hyphae to the home screen. On iPhone or iPad use Safari's Share -> Add to Home Screen. Browsers only install a PWA or run its offline shell over HTTPS (or localhost). There are no native Play Store or App Store binaries in this phase.
- **Offline sync.** In Personal Cloud, save single tracks or all favorites (96 kbps, 160 kbps, 320 kbps or Original) to the browser. Audio and cover blobs live in IndexedDB. When the server cannot be reached, Hyphae opens a saved-music page; playback uses the local blobs and plays made there wait in an outbox. When the server returns, queued plays are sent with unique event ids, so a retry after a lost answer never counts a play twice.

### Multi-device sync

Sign in to the same server in a browser on Windows, Mac, Linux, Android and iPhone. Each browser registers as a device.

- **Play history sync.** Play counts and the last-played time live on the server. Plays sent from offline outboxes merge into the same history.
- **Favorites sync.** The heart button on each library row keeps favorites separate from star ratings. The Favorites filter shows only hearted tracks. Favorites and ratings appear on every signed-in device.
- **Playlist sync.** Smart mixes share one revision with history and favorites. Open pages and the Smart mixes page reload when the revision changes. The offline snapshot also stores the mix list. Smart mixes are server-side rule lists; local custom files and M3U exports stay files.
- **Device transfer.** In Personal Cloud, send the current library queue, track and playback position to another paired device. The target device shows an accept/dismiss banner at the top of the page. Continue here claims the transfer, loads the same queue and resumes at the saved position (paused if it was paused). A handoff expires after 10 minutes and only one pending handoff is kept per target device. Both devices need the same tracks in the library.

### User accounts and Hyphae Cloud

- **Local-first account.** The local account is just a display name on your server (`~/.hyphae/cloud.json`, mode 0600). No email, password reset or external identity provider is involved. The browser keeps its own device id and name in local storage.
- **Optional Hyphae Cloud settings backup.** Off by default. There is no hosted Hyphae Cloud service. Enter a WebDAV file address and optional user name and password (for example Nextcloud, ownCloud, a NAS or another WebDAV server). Hyphae builds a backup with safe server settings, play history, favorites, ratings, smart mixes and display preferences (theme, audio/EQ settings, stream and offline quality, visualizer background, chosen preset packs). It encrypts the file on your server with AES-256-GCM and a scrypt-derived key from your passphrase, then uploads it with PUT. The WebDAV provider sees only an encrypted envelope. Restore downloads and decrypts the file, applies favorites and ratings for tracks in the backup, merges play history (the higher play count and the later last-played time win) and safe settings, merges smart mixes without deleting local mixes that are not in the backup, applies browser preferences on the next reload and advances the sync revision. The passphrase is never stored; without it the backup cannot be restored.
- **WebDAV target notes.** The WebDAV address must be a full file URL; the parent folder must already exist on the provider. Hyphae sends the file with PUT and reads it with GET. Redirects are refused so the WebDAV password cannot leak to another host. The WebDAV password is stored in `cloud.json` (mode 0600) on your server; clear it on the Personal Cloud page or disconnect the target to remove it.

### Personal Cloud checklist

- Stream your library remotely: yes, through your Hyphae server and browser player.
- Browser player: yes, desktop and mobile browsers.
- Mobile companion app: installable PWA (not a native app store build).
- Offline sync: downloaded tracks and covers in IndexedDB plus a queued play outbox.
- Adaptive bitrate streaming: Auto, 96/160/320 kbps MP3 copies, original, position-preserving quality changes and error fallback.
- Play history, favorites, smart mixes sync across Windows, Mac, Linux, Android and iPhone browsers: yes.
- Device transfer: yes, queue + track + position handoff with accept/dismiss on the target.
- Local-first account: yes. No mandatory cloud: yes. Optional Hyphae Cloud settings backup: encrypted WebDAV target you provide.

## Phase 5: Music Communities

Open **Communities** in the sidebar. It combines a small Discord-style social room, RateYourMusic-style album talk and reviews, and showcases for your music library. Everything runs on your own Hyphae server: members, posts, circles, playlists, clubs and collections are stored in `~/.hyphae/communities.json` (mode 0600). There is no hosted community service.

### Profiles and access

- Create a local community profile with a display name, bio and accent color. This browser keeps the member id and secret token in local storage (`hyphae.community.identity`); the server keeps only a SHA-256 hash of the token. Every write sends the member headers over the same-origin API.
- A profile belongs to one browser. Clearing site data, using another browser or switching devices needs a new profile; old posts keep their original name. There is no login, recovery or profile merge.
- Reads work while the app is unlocked. Writes use the strong API gate: while no access password is set, other devices can browse but cannot post or change anything. Set an access password in Settings and unlock the other device to join from a phone or another computer.

### Social features

- **Music circles.** Create a group around a sound, topic or mood, join or leave circles, and talk in a dedicated circle chat room. The circle owner edits or deletes the circle and cannot leave it. Link playlists, album clubs, listening sessions and artist talks to a circle.
- **Listening sessions.** Host a live room with a shared queue of library tracks. The host controls play, pause, previous, next, restart, cueing, queue edits and ending the session. The shared clock moves to the next queued track when one ends and pauses at the end of the last track. Members join to chat and see the host's playback clock; message authors and the host can delete room messages. **Listen here** starts your own local player at the host's position when the track now playing is in your library. The player stays on the Communities page so you can keep chatting.
- **Community playlists.** Build collaborative or owner-curated playlists from library tracks. Collaborative circle playlists accept tracks from circle members; open collaborative playlists accept tracks from any member. Every track shows who added it. The owner edits, removes or deletes; in a collaborative playlist linked to a circle, the circle owner can also remove any track; members who added a track can remove their own; saving another member's playlist shows in your saved state and builds their Playlist creator score.
- **Album clubs.** Members join a club, nominate albums from the library or by hand, vote in the queue, and the host picks the next album to open a new round. Members review the current album with a 0.5–5 star half-step rating and optional text. Helpful marks from other members apply only to the current round; earlier reviews stay for history and reputation. Only the author or club host deletes a review.
- **Live chat.** A lobby open to all members plus one chat room per circle. Circle rooms are readable by everyone and writable only by circle members. Authors delete their own messages; circle owners moderate their circle room. Rooms refresh every two seconds while open.
- **Artist discussions.** Start an artist talk with title, body and optional circle link. Reply, upvote talks and replies, and delete own content (circle owners moderate linked talks). Circle-linked talks need circle membership to post or upvote. Own upvotes are blocked.

### Collections and showcase

- **Library showcase.** Shows your library counts (tracks, albums, artists) plus up to 8 featured tracks. Library counts are visible to members by default and can be hidden; featured tracks can be played when they exist in the viewer's library.
- **Playlists.** Playlists you create appear on your profile with track and save counts.
- **Rare recordings.** List up to 30 pressings with title, artist, optional year, format (`Vinyl`, `Cassette`, `Reel-to-reel`, `Minidisc`, `CD-R`, `Demo`, `Other`) and notes.
- **Favorite artists.** Up to 30 names shown as profile chips.
- **Visualizer looks.** Share up to 20 ideas per member: a title, visualizer mode, optional preset name and notes. Looks can be liked by other members; they are shared descriptions, not synced engine state.

### Reputation system

Scores are computed live from stored activity, never saved as points. Each role has four levels.

| Role | How points are earned | Levels |
| --- | --- | --- |
| **Trusted curator** | 2 per album club review + 1 per helpful mark received on a current-round review + 1 per upvote on an artist talk or reply you posted | New voice (0), Curator (3), Trusted curator (10), Scene guide (25) |
| **Playlist creator** | 3 per playlist you own + 1 per save from another member + 1 per track you added to someone else's playlist | New collector (0), Playlist maker (3), Playlist creator (8), Tastemaker (20) |
| **Metadata contributor** | 1 per successful tag edit written through Studio (single-track tags, batch tags, metadata repair); dry runs, failed edits and edits without member headers give no points | Not yet (0), Metadata helper (1), Metadata contributor (10), Library archivist (50) |
| **Visualizer creator** | 2 per look shared + 1 per like from another member | New eye (0), Visualizer creator (2), Visualizer artist (8), Scene designer (20) |

Own likes, saves and upvotes are blocked where they would feed your own score. The Home pulse shows one leader per role, recent highlights and the visualizer wall so there is something to do even with nothing playing.

### Limits

Up to 60 members, 40 circles, 100 community playlists (300 tracks each), 40 album clubs (50 nominations and 800 reviews each), 12 live listening sessions (100 queue tracks and 150 messages each), 300 artist talks (200 replies each), 250 chat messages per room (2,500 total), 30 rare recordings, 30 favorite artists, 8 featured tracks and 20 visualizer looks per member. Ended listening sessions leave the overview and are kept for 7 days.

## Chat rooms and instant messaging

Open **Chat** in the sidebar. It is a full-height instant messaging layout: a conversation sidebar on the left and the open thread on the right. Chat uses the same profile as Communities (display name, accent color and avatar). A new browser makes a profile with a name and color first; the name and avatar then follow you through Communities, rooms and direct messages. On a narrow screen the sidebar and the thread become two views with a back button, and an open conversation hides the page header so the message box stays on screen.

### Rooms, direct messages and read marks

- **Rooms.** Two default rooms, **Lobby** and **Now Playing**, are always there. Any member can make a room (up to 40 rooms), set a topic, and rename or delete rooms they made. Default rooms cannot be edited or deleted. Every member can read and post in any room.
- **Direct messages.** Pick a person under **Start a direct message** to open a private thread. Only the two participants can open a direct thread; the server refuses any other member with a 403 error.
- **Read marks and unread badges.** Opening a room marks it read. Unread badges count messages from other people since you last read that room, and posting marks your own place too. A room that is open refreshes every 1.5 seconds; the room list and people refresh every 4 seconds while the tab is visible.
- **Authors and owners.** Authors delete their own messages. Room owners also delete any message in their room. Deleting a room removes its messages.

### Text effects

Every message can carry one text effect. Pick a chip below the message box: **Plain**, **Rainbow**, **Wave**, **Rainbow wave** or **Save screen**. A live preview shows the effect above the message box before you send, and each styled message gets a small effect tag. Press Enter to send and Shift+Enter for a new line.

- **Rainbow** flows a rainbow gradient across the letters with CSS `background-clip: text`.
- **Wave** moves each letter up and down on a staggered CSS keyframe animation.
- **Rainbow wave** combines moving letters with a color cycle that changes each letter as the wave travels.
- **Save screen** borrows the look of the save screen on Paper Mario for Nintendo 64: rainbow, wavy, color-changing letters over an animated tiled checkerboard. The tiles are one inline SVG `<pattern>` with gems and a second star layer; SVG SMIL `animateTransform` scrolls both patterns in opposite directions while CSS keyframes cycle the tile colors, spin the gems and twinkle the stars. A light sweep crosses the bubble, and the composer preview and onboarding card use the same tiles.

Effects are built with HTML text spans, CSS animations and inline SVG. They load no image files, send no extra data and do not need a network connection. Screen readers get the plain message text. With **prefers-reduced-motion** on, the movement stops and Save screen shows static rainbow tiles with steady yellow letters.

### Limits

Up to 40 rooms, 400 messages per room and 6,000 messages in total (oldest messages drop first); 150 messages show in one thread. Room names are 48 characters, topics 160 characters and messages 1,000 characters. Up to 400 direct threads. Reads work while the app is unlocked; writes use the strong API gate, so another device needs the access password before it can post. Chat data lives in `~/.hyphae/chat.json` (mode 0600).

## Phase 6: AI Music Intelligence

Open **Music Intelligence** in the sidebar. It has five tabs: **Ask for a mix**, **Library analysis**, **Listening habits**, **Saved mixes** and **Local AI**. Everything works on this computer by itself; a local model is optional. Built-in rules need no model, no account and no network connection.

### Ask for a mix

Type a request in your own words or pick an example, such as “Build me a rainy-night jazz playlist.”, “Find albums similar to Boards of Canada.” or “Generate a road-trip mix from my collection.”

- **Playlist requests.** The built-in rules read moods (rainy night, road trip, workout, deep focus, high energy, chill, after hours, dreamy, feel good), style families, decades, artists in your library, words, count limits (5 to 50; “half an hour” gives 8 tracks, “an hour” gives 15), and filters for favorites, high ratings or unplayed tracks. Tracks are scored from those rules, your ratings, favorites and play counts, then a diversity step stops one artist from filling every slot. Repeated copies of the same track (same artist and title, for example two files of one recording) are skipped so one song fills one slot. Every track shows a short reason.
- **Open requests.** A request with no clear mood or style is ranked from your ratings, favorites and play history, with a small push for tracks you have not played.
- **Similar requests.** “Find albums similar to …”, “artists like …” and “more like …” search only your own library. Hyphae looks for the named artist or album first (exact or close name), then lists close artists and albums from shared style families, shared artist names, release years and analyzed audio where present. For an album seed, similar artists are based on that album's artist. If the name is not in your library, Hyphae says so, does not guess from an outside catalogue, and offers artists from your library you can try instead (name matches first, then artists with the most music in your library).
- **Honest reasons.** Each result lists the making of the mix: matched moods, styles, words, years, flags, audio coverage and track count. A mood-only request with no tag or audio matches falls back to your best-loved tracks and says that it did. A request with a year or other strict filter returns an empty result with a note instead of filling the gap.
- **Play and save.** Play all tracks with the normal player, or save the mix under **Saved mixes**.

### Mood detection and library analysis

Open **Library analysis** to see counts, styles, decades, moods, top artists and a sound map of your library.

- **Audio features.** Press **Analyze my library**. The server decodes up to the first 60 seconds of each file with ffmpeg to mono 11.025 kHz and measures three simple traits: **energy** (loudness from RMS, mapped from −36 to −3 dBFS as 0–100), **brightness** (spectral centroid, log-scaled as 0–100) and **tempo** (estimated from the onset envelope between 60 and 180 BPM, or empty when no steady beat is found). These are signal heuristics, not trained audio models.
- **Cache.** Features are saved in `~/.hyphae/ai.json` together with the file size. A changed file size triggers a fresh analysis for that track. A batch stops and lists the files that ffmpeg could not read; you can run it again later.
- **Sound map.** Each analyzed track is a dot with brightness on the horizontal axis and energy on the vertical axis, coloured by style family. The map shows up to 200 analyzed tracks. Hover a dot to see the track title, artist and numbers; keyboard and screen-reader users can focus each dot for the same details in its label.
- **Mood detection.** Nine moods use style families, title and album words and audio traits. A score needs more than one weak signal, so a single near-miss number does not count as a full match. For a track without analyzed audio, one style family match is enough (score 1.5). When audio traits exist, the bar rises to 3 for most moods: a style match needs at least one agreeing audio trait, and a track with no matching style needs three agreeing audio traits. Broad moods with wide audio ranges (High energy, Road trip, Workout, Feel good, Dreamy) use a bar of 4, so a style match needs two agreeing audio traits (or one trait plus a matching title or album word). A style boost cannot pull a track into a mix when the request names a mood and the track fails that mood. This stops a broad style tag from locking in a mood that the sound contradicts. A track can fit more than one mood. Moods, artists, albums and stations on the Discover page use the same nine moods, the same scores and the same cached audio features as Music Intelligence once tracks are analyzed.
- **Coverage.** Moods, styles and years still work without audio analysis. Tags, titles and cached audio are combined when present, and the page shows how many tracks have audio features.

### Similar artist and album matching

Similarity uses only the files you own. Artists and albums are compared by shared style families, shared or overlapping artist names (for example collaborators), release years and average audio traits. A close sound adds “close sound” to the reason and a small score boost. Style families are broad, so one shared tag can make a match loose; the reason line shows why each entry appears. The **Discover** page and the **Ask for a mix** tab share this engine. There is no call to Deezer, MusicBrainz or any other catalogue for similarity results.

### Listening habit analysis

Open **Listening habits** for an honest summary from stored play counts, ratings, favorites and last-played times.

- **What it shows.** Total plays, an estimated listening time (stored play count × current file length), tracks and artists played, favorites, average rating, top artists, top tracks, most played styles, moods that fit your plays, recent plays, one-track artists, tracks you rated highly but played once or never, and favorites to rediscover after 30 days.
- **Day parts.** Morning, afternoon, evening and night bars use the latest play time of each track. Hyphae does not keep a full play log, so these bars do not count every past play.
- **Empty history.** Before any plays are recorded, the page says so and still lists favorites and ratings that are waiting for a listen.

### Saved mixes

Saved mixes keep their original request, title, description, source, model name and track IDs in `~/.hyphae/ai.json`. When you open the tab, each mix is checked against your library; removed tracks are hidden and counted in a warning. You can play or delete a mix. Up to 50 mixes are kept, each with up to 100 tracks.

### Local AI (optional)

Open **Local AI** to choose **Built-in rules**, **Ollama** or **llama.cpp server**.

- **Ollama.** Install Ollama, run `ollama serve`, and pull a model such as `ollama pull gemma3:4b` or `ollama pull qwen2.5:3b`. Hyphae uses `http://127.0.0.1:11434` by default, lists models from `/api/tags`, and asks for a brief from `/api/chat`.
- **llama.cpp.** Start `llama-server -m your-model.gguf --port 8080`. Hyphae uses `http://127.0.0.1:8080` by default, lists models from `/v1/models`, and asks for a brief from `/v1/chat/completions`. Leave the model field empty to use whichever model the server has loaded.
- **Local addresses only.** Hyphae accepts `localhost`, `127.0.0.1` and `::1` over HTTP or HTTPS and rejects public hosts, other network addresses and addresses with a user name or password. There is no cloud AI option.
- **What the model sees.** Only your request text, the built-in rules parse and a short summary of your library (track count, artist names and style counts). Audio files, file paths, tags with personal data, ratings, play counts and saved mixes never go to the model.
- **What the model does.** It returns a small JSON brief: title, description, mood IDs, style family IDs, up to five keywords, an artist from your library or null, two boolean boosts and a track limit. Hyphae checks every value against its known lists and clamps it. Moods, styles, artists, keywords, counts and years that the built-in rules read from your request keep priority; the model fills gaps and can write the title and description. **Track choice always stays with the built-in rules**; the model never lists or picks tracks. Requests to a local server never follow HTTP redirects, so a local port cannot bounce request text to another host.
- **Fallback.** If the server is off, slow, returns an error or sends bad JSON, Hyphae builds the mix with built-in rules and shows a note that says the local model was not used. The model test lists models and never changes the library.
- **No downloads.** Hyphae does not install, download or manage models or model servers.

### Honest limits of “Discovery rivals streaming services”

Music Intelligence is built to rival streaming discovery inside the music you already own: plain-language mixes, explained picks, mood and sound matching, similar artists and albums, habit reports and saved mixes. It cannot suggest or play a track that is not in your library, cannot use other listeners' data, and does not query streaming catalogues. There is no benchmark against Spotify or another service; treat the phrase as a design goal for local discovery, not a measured claim.

## Phase 7: Creator Platform

Open **Creator platform** in the sidebar. It has five tabs: **Storefront**, **Following**, **Purchases**, **Alerts** and **Artist studio**. The goal is “Become the Steam of Independent Music”: independent artists upload music, sell albums, offer FLAC downloads, take donations and sell merchandise, while fans follow artists, support them directly and get alerts for new releases and concerts. Everything runs on your Hyphae server and stores its records in a local ledger; no card is charged and no payout is sent.

### Artist accounts

Open **Artist studio** and create an account with an artist name, optional location and bio, and an artist color. Hyphae shows your artist id (`art_…`) and a 48-character artist key once. Keep the key safe: it is stored only in this browser and is the only way to sign in to your studio from another browser (enter the artist id and key under **Sign in with your artist key**). There is no email, no password reset and no account recovery.

- **Upload music.** Create a draft release with a title, optional genre and description, release date and price in US dollars. Upload a cover image (JPEG, PNG or WebP, up to 8 MB) and up to 30 tracks per release (MP3, FLAC, WAV, M4A, AAC, OGG, OPUS, AIFF, WV or APE, up to 256 MB each). The server checks that each file is real audio with ffprobe. When ffmpeg is available it also makes a 45-second MP3 preview. Publish a release (at least one track) to open it to fans; unpublish or delete it at any time. Tracks can be removed only while a release is a draft.
- **Sell albums.** Set a price from $0 to $1000 (or $0 for a free release). A paid release needs a fan profile to check out; the server records the order, stores the revenue split and unlocks every track and the album ZIP for that fan. Checkout is a local ledger only. Buyers keep access to a bought release under **Purchases** even when the artist unpublishes it.
- **Offer FLAC downloads.** Leave **Offer FLAC downloads** on and buyers (or you) can download per-track FLAC copies and a FLAC album ZIP. A FLAC copy is made with ffmpeg on the first request and cached. Buyers can also download the original files. If FLAC is turned off, FLAC requests are rejected and only original downloads work.
- **Accept donations.** Set a support note and suggested donation amounts (in US dollars), and optionally add an external payment link on your artist profile. Fans send a donation with an optional message and can choose to show it on the public supporter wall. The donation is recorded in your ledger; the payment link opens outside Hyphae for a real payment.
- **Sell merchandise.** Add up to 30 items per artist with a name, description, price from $1 to $1000, up to 8 options (for example S, M, L) and an optional stock limit. A fan order reduces stock, stores the item name and option at the time of the order, and appears under **Orders**. Mark each merchandise order **Mark fulfilled** after you ship it.
- **Post concerts.** Add up to 40 concerts per artist with a title, venue, city, local date and time, optional ticket link and notes. Upcoming shows appear on the storefront and your artist page; past shows move to a Past shows list. Followers get an alert when a concert is posted.

### Fan features

- **Fan profile.** Create a profile from the fan bar with only a display name. The fan id and token stay in this browser's local storage. Rename the profile or press **Forget profile** to remove it from this browser; there is no login or recovery. **Forget profile** does not delete the server copy: orders, follows, alerts and the fan slot stay on the server.
- **Purchases.** The **Purchases** tab lists bought releases and orders. Open a bought release to download its tracks or album ZIP, even after the artist unpublishes it.
- **Follow artists.** Press **Follow artist** on an artist page. The **Following** tab lists the artists you follow, their releases and upcoming shows; **View alerts** opens the Alerts tab.
- **Direct support.** On an artist page, send a donation in US dollars with an optional message. Public donations show on the supporter wall with the name and message; private ones are not shown there.
- **New release alerts.** When an artist you follow publishes a release, you get one alert for that release. Republishing the same release does not create a second alert.
- **Concert alerts.** When an artist you follow posts a concert, you get an alert with the date, venue and city.
- **Alerts tab.** Alerts show unread and read state, a count badge on the tab, **View** (opens the release or artist and marks the alert read), **Mark read** and **Mark all read**. Each fan keeps the newest 100 alerts. Deleting a release or concert removes its alerts. A page that stays open refreshes alerts and follows on tab switch, on window focus and every 20 seconds; there is no push socket.

### Revenue model

- **Platform listing (default):** the artist keeps 95% and the platform fee is 5%. The fee is rounded to the nearest cent on each order and the artist receives the remainder.
- **Self-hosted:** the artist keeps 100% and the platform fee is 0%.
- Each artist account chooses its own mode under **Artist studio > Overview > Revenue model** and presses **Save revenue model**. The choice applies only to that artist: one artist switching to self-hosted does not change another artist's split. Each order stores the mode and split it used, so changing the mode never changes past orders. The storefront header and notice explain both options.

### Honest limits

- Checkout is a local ledger, not a payment system. Hyphae does not charge cards, hold funds, issue refunds, send payouts, handle shipping or calculate tax. Orders unlock downloads and record what an artist is owed; real payment happens through the artist's own payment link or outside Hyphae.
- The creator platform is a single-server storefront, not a hosted marketplace or federated network. Artists, fans, orders, alerts and files live on one Hyphae server. There is no artist discovery outside that server, no artist admin tools beyond editing `creators.json`, and no account recovery: if the browser loses the artist key or fan token, that identity is gone.
- Prices, donations and totals are in US dollars only. Maximums are 40 artists, 300 fan profiles, 30 releases per artist, 30 tracks per release, 30 merchandise items per artist, 40 concerts per artist, 5000 orders, 100 alerts per fan, a 256 MB audio file and an 8 MB cover image per upload. There are no artist or fan delete routes: **Forget profile** clears only the browser, so forgotten fan profiles still count toward the 300 limit. To free slots, edit `creators.json` with the server stopped or start a fresh data folder.
- An album ZIP download is limited to 4 GB (the ZIP format's 32-bit size fields). A larger album returns an error and its tracks must be downloaded one by one. A release's cover image stays private while the release is a draft and becomes public when the release is published.
- Preview clips and FLAC copies need ffmpeg on the server. Without ffmpeg, uploads still work and original downloads still work, but tracks have no preview clip and non-FLAC tracks cannot be converted to FLAC. WAV, M4A or MP3 uploads are not lossless; a FLAC copy made from them is lossless only in format, not in quality.
- Deleting a release removes its files from disk and buyers can no longer download it, while old orders stay in the ledger. Deleting or replacing `creators.json` resets the whole platform.
- “Become the Steam of Independent Music” is the product goal, and “independent artists actively distribute through Hyphae” is the success metric. There is no analytics or benchmark that measures it in this build.

## Run a Hyphae Node

Hyphae Node is the headless server that runs on a PC, NAS, VPS, Raspberry Pi or home server. It streams your library to a browser, serves the installable PWA, shares licensed tracks on the mesh and answers peer calls. The desktop app includes the same server and needs no setup. For a Raspberry Pi, use a 64-bit OS on a Pi 4 or newer.

### Docker (Linux NAS, VPS, Raspberry Pi, home server)

Prebuilt images are published on GitHub Container Registry for `linux/amd64` and `linux/arm64`:

```sh
docker pull ghcr.io/donovansteitz-jpg/hyphae-node:latest
docker run -d --name hyphae-node --restart unless-stopped --network host \
  -v hyphae-data:/data -v hyphae-music:/music \
  ghcr.io/donovansteitz-jpg/hyphae-node:latest
```

Then open `http://<node-address>:6595` in a browser and set an access password in **Settings**. The image tags are `latest` and the release number (for example `2.4.0`). On Docker Desktop, remove `--network host` and add `-p 6595:6595 -p 41234:41234/udp`. To update, run `docker pull ghcr.io/donovansteitz-jpg/hyphae-node:latest`, remove the container and run it again; the `/data` and `/music` volumes keep your settings and music. If you cannot pull the image without a GitHub login, open the `hyphae-node` package settings on GitHub and set its visibility to Public.

The image includes Node.js, ffmpeg, yt-dlp and the Deezer download engine (deemix with Python 3), so Deezer downloads work with no extra setup. The Web downloader page shows the yt-dlp version and can install a newer yt-dlp into `/data/bin`. Streaming, the local library, network sharing and playlist sync also work.

From a source checkout:

```sh
docker compose up -d --build
```

The Compose file keeps data in the named volume `hyphae-data` and the music library in `hyphae-music`. To use host folders instead, replace the two volume lines with `./data:/data` and `./music:/music`, then run `sudo chown -R 1000:1000 ./data ./music` so the container user can write to them. The Compose file uses host networking on Linux so UDP LAN discovery can reach other nodes. On Docker Desktop, remove `network_mode: host` and publish ports `6595/tcp` and `41234/udp`; use bootstrap peer addresses for nodes on other machines.

### systemd (PC, NAS, VPS or Raspberry Pi without Docker)

Install Node.js 20.19.2 or newer, pnpm, ffmpeg and yt-dlp. Then run from the source checkout:

```sh
pnpm install --frozen-lockfile
pnpm build
sudo useradd --system --home-dir /var/lib/hyphae --create-home --shell /usr/sbin/nologin hyphae
rm -rf /tmp/hyphae-server
pnpm --filter @hyphae/server deploy --prod /tmp/hyphae-server
sudo mkdir -p /opt/hyphae/ui
sudo rm -rf /opt/hyphae/server /opt/hyphae/ui/dist
sudo cp -a /tmp/hyphae-server /opt/hyphae/server
sudo cp -a apps/ui/dist /opt/hyphae/ui/dist
sudo cp deploy/hyphae-node.service /etc/systemd/system/hyphae-node.service
sudo systemctl daemon-reload
sudo systemctl enable --now hyphae-node
```

Open `http://<node-address>:6595` and set an access password in **Settings**. The unit runs as the `hyphae` user, stores data in `/var/lib/hyphae` and reads the app from `/opt/hyphae`. If Node.js is not at `/usr/bin/node`, change `ExecStart` in the unit file.

### Node settings

- `PORT` changes the port (default 6595).
- `HOST` changes the network address to listen on (default: all of them).
- `HYPHAE_DATA_DIR` changes the data folder (`~/.hyphae` by default; `/data` in Docker, `/var/lib/hyphae` with the unit).
- `HYPHAE_DOWNLOAD_DIR` sets the default library and download folder when `config.json` has no saved folder (`/music` in Docker).
- `HYPHAE_YTDLP_BIN` points Hyphae at a `yt-dlp` command for web video and MP3 downloads (default: `yt-dlp` on PATH; `/usr/local/bin/hyphae-ytdlp` in Docker; `~/.hyphae/bin/hyphae-ytdlp` after an in-app update).
- `HYPHAE_DOWNLOADER_BIN` points Hyphae at the Deezer download engine (in Docker: `/usr/local/bin/hyphae-downloader`, a deemix wrapper). `HYPHAE_DOWNLOADER_CONFIG_DIR` changes the folder for the engine settings and the `.arl` file (`/data/downloader` in Docker).
- `HYPHAE_MESH_PORT` changes the desktop app's peer-only port (default 6597). `HYPHAE_DISCOVERY_PORT` changes the UDP discovery port (default 41234).
- In **Settings**, set an access password so other devices must type it. Without a password, this computer still opens Hyphae, and other devices on your network can browse and play.
- LAN auto-discovery and its UDP port `41234` work on one local network or a VPN. Across the internet, forward TCP `6595` (or your chosen port) to the node and add its reachable address as a bootstrap peer on the other nodes. Hyphae has no relay or NAT hole punching.

The server keeps only a hash of the password, never the password itself. A new password logs the other devices out.

To run the server in the foreground without Docker or systemd:

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm start
```

## Build from source

Hyphae needs Node.js 20.19.2 or newer and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm desktop        # build and run the app
pnpm build          # build the interface and the server only
```

Make each installer on its own system, because the download engine is packed for the machine that builds it:

```sh
pnpm --filter @hyphae/desktop dist:win
pnpm --filter @hyphae/desktop dist:mac
pnpm --filter @hyphae/desktop dist:linux
```

GitHub Actions does the same on `windows-latest` and `windows-11-arm`, `macos-26` (Apple silicon, with `xcode-27` and then `macos-15` as fallbacks if a runner cannot start) and `macos-15-intel` (Intel, with `macos-26-intel` as a fallback), and `ubuntu-24.04` and `ubuntu-24.04-arm`. Each Linux job builds an AppImage, a Debian `.deb` package and a Chrome OS `.deb` copy. It installs each Windows file, mounts both macOS images, extracts both Linux AppImages and both `.deb` packages, and runs the bundled download engine, ffmpeg and ffprobe inside them with an empty `PATH`. It also starts each packaged app in smoke mode, including one run with port 6596 already busy, and checks that the page and `/api/access` answer. A preflight job compares a release tag with the version in the four `package.json` files and `apps/server/src/version.ts`, so a wrong tag stops the run before the builds start. Each build keeps its installer in the Actions cache. A `v*` tag publishes the ten files to the public download repository `Hyphae-releases` when the `RELEASES_TOKEN` secret is set; the release page gets the `## Hyphae <version>` notes from this README and the SHA-256 checksum of each file. See [docs/RELEASING.md](docs/RELEASING.md).

## Visuals and sound

Hyphae draws the visualizer from the audio that plays. Butterchurn and its preset pack draw the MilkDrop scenes. The Spectrograph reads the full frequency spectrum and draws a labelled heat map. The VHS filter listens too: bass shakes the tape, treble adds snow, and a hard track cut or a strong music hit turns the tape into a film print for a few seconds. The app remembers your visualizer, VHS and skin choices.

Hyphae does not host or stream music that you do not have. It shows 30-second Deezer previews, plays the files in your library, and downloads with your own account. Share links hold Deezer track lists, not audio.

## Known limits

- WASAPI, ASIO and other exclusive output modes need a native audio engine. This build uses the normal system output, and the Audio settings say so.
- CD reading on macOS and Linux needs `cdparanoia` or a full ffmpeg build with libcdio. The Studio names the missing tool and shows the install command.
- Video studio export needs a browser with `MediaRecorder` and canvas capture (current Chrome, Edge or Firefox). MP4 export also needs ffmpeg with libx264 and AAC. WebM export works without ffmpeg. Export records in real time, so a track takes about its own length to render.
- AccurateRip needs an internet connection. If the database cannot be reached, the local double read still protects the rip and the Studio says the lookup was offline.
- WMA, ALAC and raw `.aac` files play through a temporary FLAC copy on the server. The library file is not changed. FLAC keeps ALAC lossless; WMA and AAC cannot gain quality after decoding.
- Raw `.aac` files (ADTS) cannot hold tags like M4A files do. Use `.m4a` for AAC or ALAC with tags and cover art. Tag editing is not offered for raw `.aac`.
- Folder watch uses operating system file events. On some network shares or Linux setups, events can be missed. Use **Scan folder** to check again. If the system cannot watch subfolders, Hyphae watches the top folder only and the library page says so in the label and tooltip.
- Cover files sit beside the audio, so a cover change applies to every track in that folder. Hyphae writes and removes only `cover.*` files. Other folder art (`folder.jpg`, `front.png`, `album.webp`) is left alone and shows again when no `cover.*` file is present.
- The music network uses JSON over HTTP with an in-memory Kademlia-style routing table, provider records, gossip search and a chunk swarm. It does not use libp2p or QUIC, and it has no NAT traversal or relay. The app still runs on React, TypeScript and Node.js, not Tauri and Rust. IPFS, libp2p, ActivityPub and Matrix are optional ideas for later and are not used in this build.
- Synced playlists keep a local snapshot. **Sync now** and the five-minute background pass follow the owner's list; leaving tracks off a remote playlist does not delete files already in your library. Automatic downloads start only for tracks that join the list, and only tracks not found in your library by artist, title and byte size. A peer that is offline keeps the saved list and records the error. Up to 50 synced playlists, 100 tracks each. Artist discovery covers only peer-published artists and asks at most 12 online peers per check.
- Hyphae Node runs the same server as the desktop app. The Docker image is published on GitHub Container Registry as `ghcr.io/donovansteitz-jpg/hyphae-node` for `linux/amd64` and `linux/arm64`, and includes Node.js, ffmpeg, yt-dlp and the Deezer engine (deemix). There is no server installer and no 32-bit image; use a 64-bit OS on a Raspberry Pi 4 or newer. The systemd unit builds from a source checkout and needs `yt-dlp` and, for Deezer downloads, a downloader command set with `HYPHAE_DOWNLOADER_BIN` or in **Settings**. On Linux, Docker host networking is needed for LAN UDP discovery; bridge networking can still use bootstrap peer addresses. CD ripping needs an optical drive and `cdparanoia` (or a full ffmpeg build with libcdio). The systemd unit assumes Node.js at `/usr/bin/node`.
- Web video downloads use yt-dlp and need a site that yt-dlp supports. Some videos need a login, are private, region-locked or age-gated; Hyphae does not sign in to other sites or read browser cookies. One link saves one video (the first item of a playlist link). Video quality and format depend on the site: Hyphae picks the best MP4 up to the chosen quality, then falls back to the site's own format, and if a site has only a larger file, Hyphae saves it. MP3 conversion re-encodes the site's audio stream and cannot be better than it. The desktop app carries yt-dlp and shows its version in the Web downloader; **Update yt-dlp** needs an internet connection to GitHub and verifies the official SHA-256 checksum before it uses the new copy. A Hyphae Node needs `yt-dlp` on PATH or `HYPHAE_YTDLP_BIN` (or the path in Settings). Download only content you have the right to save.
- The universal library needs a reachable Jellyfin or Plex server and a valid token. Bandcamp purchases are covered as files saved to your download folder, because Bandcamp has no public purchase API.
- Spectrogram Lab analyzes a mono 22.05 kHz decode of the first 180 seconds and needs ffmpeg. Frequencies above 11.025 kHz are not shown. Its hidden-image and watermark detectors are heuristics: a flagged tone or block can come from music or synthesis, and a real hidden image or watermark can be missed. Levels are not a loudness meter and can exceed 0 dBFS after lossy decoding.
- The visual preset marketplace is offline. It lists the bundled packs, imports local JSON packs and exports packs; it does not host a server-side store or sync packs between devices. Imported packs and pack choices stay in browser local storage.
- **Find my ARL in this browser** reads Firefox cookies on Windows, macOS and Linux, and Chromium cookies on Linux. Chrome, Edge and Brave on Windows and macOS encrypt cookies with the system account, so paste the `arl` cookie there instead. It also needs Node.js 22.5 or newer.
- The missing-artwork finder uses Deezer's public album search and may pick the wrong release or find nothing. It saves one managed `cover.*` file per folder. Batch tagging and metadata repair cannot write tags to WAV or raw `.aac` files, and report those files as failed.
- The mobile companion app is an installable PWA, not a native Android or iOS package. Browsers only offer installation and offline service worker caching over HTTPS or localhost; a plain HTTP LAN address still streams in the browser but does not install or cache its shell. Offline music is stored per browser and can be removed by clearing site data or when the browser is low on space. Background sync while the browser is closed is not available; queued plays send when Hyphae is open online again.
- Adaptive streaming needs ffmpeg with libmp3lame on the server for the 96/160/320 kbps copies. Without it, Hyphae falls back to the original file. Auto resolves from the browser's Save-Data and effective connection type, not from a live bandwidth probe.
- Automatic updates work for the installed Windows app, the Linux AppImage and a macOS app in a writable folder. Debian and Chrome OS `.deb` installs do not update themselves yet; install the newer `.deb` file to update. A development checkout, an unpacked AppImage, a read-only folder, or a release without a SHA-256 digest keeps the manual download link. A download that is still running stops when the app exits and starts again on the next check.
- Multi-device sync covers browsers signed in to the same Hyphae server on Windows, macOS, Linux, Android and iPhone. It is not a set of native desktop or phone sync clients, and every device must be able to reach the server (LAN, VPN or HTTPS reverse proxy). Playback transfer needs both devices registered, requires the access password when used from another device, and only works for tracks that exist in the receiving library. Queued offline sync covers plays only; favorite and rating changes need the server online. A device with Allow sync turned off stays paired and shows presence, but the server rejects its queued-play pushes and no playback transfers can be sent to it.
- Hyphae Cloud is an optional encrypted backup to a WebDAV file URL that you provide; there is no hosted Hyphae cloud storage, account recovery or passphrase reset. The parent folder of the WebDAV file must exist, and WebDAV servers that reject PUT or direct file GET cannot be used. Custom uploaded visual preset packs are not included in the settings backup; chosen bundled or imported pack ids are.
- Music Communities are local profiles on one Hyphae server, not a federated or hosted social network. There is no login, token recovery or profile merge: the member token lives in that browser's local storage, so a cleared browser or new device starts a new profile and old posts keep their original name. Reads are open while unlocked; writes need the access password when they come from another device. Updates arrive by polling (overview every 4 seconds, chat every 2 seconds, session details every 1.5 seconds), not by a push socket; there are no notifications or direct messages. Moderation is limited to content owners and circle/club owners; there are no server-wide admin tools beyond editing or replacing `communities.json`.
- Listening sessions share a queue and a server-clock playback state, not live audio. The clock moves to the next queued track when a track with a known duration ends, and pauses at the end of the last track; a track with no known duration keeps counting without auto-advance. Hosts can seek by cueing or restarting tracks, but there is no shared audio stream or drift correction. **Listen here** works only when the track now playing exists in your library; it starts the local player at the host's position and opens no visualizer. Other queued tracks missing from your library are skipped. Ended sessions leave the overview and highlights, and are removed after 7 days while the server runs or on its next start. Session queue and chat limits follow the fixed caps in the Phase 5 section.
- Album club reviews rate and discuss albums; manual nominations do not upload custom cover images (library nominations use the library track cover). Review helpful marks only work for the current round, and old reviews keep their helpful counts from when they were current. Listening-session and chat history is capped and trimmed oldest-first.
- Visualizer looks share a scene name, optional preset label and notes. They do not save, sync or apply engine settings, custom Butterchurn presets or shader parameters, and they do not start the visualizer automatically. Library showcases show counts (tracks, albums, artists) to other members by default; hide the showcase if you prefer, and featured tracks only play when the viewing member has the same track in their library.
- Metadata contributor points count successful tag writes through the Studio API (single-track tags, batch tags, metadata repair) that carry a member profile's headers. Dry runs, failed writes, WAV/raw AAC files that cannot be tagged, and changes made outside Hyphae earn no points. Points count edit actions, not distinct tracks. The server keeps the last 20 metadata edits per member; the member's own profile shows that list, and other members never see it.
- Everything in Communities is stored in one server file (`communities.json`). Deleting or replacing that file resets all community profiles, posts, circles, sessions, playlists, clubs and collections. Back it up first if you want to keep them.
- Chat is a local page on one Hyphae server with the same local profiles as Communities, not a federated or hosted messenger. It has no group direct messages, attachments, typing indicators, receipts, push notifications or message editing. New messages arrive by polling, not by a WebSocket. Moderation is limited to message authors and room owners; there are no server-wide admin tools beyond editing `chat.json`. The Save screen tiles scroll with SVG SMIL animation, which older browsers without SMIL show as still tiles; colors, wave motion and the rainbow effects use CSS. Effects depend on the fonts and rendering of the browser. Deleting `chat.json` resets rooms, messages, direct threads and read marks; member profiles stay in `communities.json`.
- Music Intelligence works only on music in your library. It cannot search external catalogues, play tracks you do not own, use other listeners' habits or learn a trained taste model. The success goal “discovery rivals streaming services” describes the local discovery experience; no comparison test against Spotify or another service is measured.
- Audio analysis in Music Intelligence decodes up to 60 seconds of each file at 11.025 kHz mono with ffmpeg. Energy, brightness and tempo are simple signal heuristics, not trained models. Hyphae does not detect key, vocals, lyrics, instruments or spoken word, and tempo can be empty or land on half or double the beat for some music. Features are cached by file size; a tag edit that changes the file size makes that track stale until it is analyzed again. Analysis needs ffmpeg on the server and reports files it cannot read.
- Mood detection is heuristic. It combines style families, title and album words and audio traits; tracks without audio analysis need one style family match, and tracks with audio features need a score of 3 for most moods or 4 for the broad High energy, Road trip, Workout, Feel good and Dreamy moods. One track can fit several moods, and an untagged, unanalyzed library only gets taste-based fallbacks. It is not emotion recognition.
- Listening habits have no full play log. Listening time is an estimate from stored play count times the current file length, rediscovery uses the latest play time (30 days or more), and morning/afternoon/evening/night bars count when each track was last played, not every past play. Clearing `library-state.json` or the library history resets these reports.
- Similarity matching stays inside your library. If an artist or album is missing, Hyphae returns an honest not-found result with local artists to try; it does not fetch similar names from an outside catalogue. Similarity depends on the tags, years and audio coverage your files have.
- Local AI supports the Ollama chat/tags API and the llama.cpp server chat-completions/models API only, and accepts loopback addresses only. Model behavior varies: replies can be slow, cut off or invalid JSON, in which case Hyphae falls back to built-in rules and says so in the mix. The local model receives only your request and a short library summary, never audio or file paths, and it only refines a small JSON brief. Hyphae does not download, start, stop or update models or servers, and does not pass API keys or run cloud AI. The model field may be left empty for llama.cpp, which sends `local-model`.
- Saved AI mixes, cached audio features and local AI settings live in `~/.hyphae/ai.json` (mode 0600). Deleting that file removes saved mixes, the feature cache and the chosen local AI settings; it does not touch your library, ratings, favorites or plays.
- Creator platform checkout is a local ledger only: it records orders, donations, merchandise stock, followers and alerts, unlocks downloads and splits each artist's orders 95% artist / 5% platform (or 100% artist when that artist chooses self-hosted mode). It does not charge cards, hold or send money, handle shipping or tax, or issue refunds. Artist keys and fan tokens cannot be recovered if the browser loses them; **Forget profile** does not delete the server copy of a fan profile, and deleting `creators.json` or a release removes the stored creator data and files. An album ZIP must be under 4 GB. Draft cover images are visible only to their artist. Alert updates arrive by a 20-second poll or on focus, not by push.

## Troubleshooting

### The app does not start

If the desktop app cannot start its local server or load the page, it shows **Hyphae could not start.** with two buttons:

- **Copy details** copies a short report: the app version, the system and CPU type, the time, the error message, the log file path and the last lines of the log.
- **Close** exits the app. The same report is saved as `logs/startup-error.txt` in the app data folder.

The full server log is `logs/server.log` in the same folder:

| System | App data folder |
| --- | --- |
| Windows | `%APPDATA%\Hyphae` |
| macOS | `~/Library/Application Support/Hyphae` |
| Linux | `~/.config/Hyphae` |

Send the copied details with a bug report. If port 6596 is already in use, the app uses a free port by itself; the log shows the port it chose (`Hyphae listening on http://127.0.0.1:<port>`). `HYPHAE_PORT` sets the preferred port.

### Reset settings

Close the app first, then rename or delete the settings file `data/config.json` in the app data folder above (for example `~/.config/Hyphae/data/config.json` on Linux, `/data/config.json` in Docker, or `~/.hyphae/config.json` for a Node started from source). The next start makes a new file with default settings: log in with your ARL again, choose your music folder, and set the access password again. Your music files, download queue, playlists and ratings stay. To remove everything, delete the whole app data folder (or the Docker volume); the music in your own folder is not touched.

### A web download fails

Open **Web downloader** and choose **Update yt-dlp** when the page shows a newer version. If a site still fails, check that the link is public and opens in a browser. Only download videos you have the right to save.

## Where things go

- settings: `~/.hyphae/config.json`
- share links: `~/.hyphae/shares.json`
- ratings, favorites and plays: `~/.hyphae/library-state.json`
- smart mixes: `~/.hyphae/smart-playlists.json`
- Personal Cloud: `~/.hyphae/cloud.json` (local account name, paired devices, handoffs, sync revision, activity, WebDAV backup target and status; mode 0600)
- Music Communities: `~/.hyphae/communities.json` (member profiles with hashed tokens, circles, chat, listening sessions, playlists, album clubs, artist talks, visualizer looks, rare recordings and metadata edit history; mode 0600)
- Chat rooms and direct messages: `~/.hyphae/chat.json` (rooms, messages with their text effects, read marks and direct threads; mode 0600)
- Music Intelligence: `~/.hyphae/ai.json` (local AI mode, local server address and model name, cached audio features with file sizes, saved mixes; no API keys; mode 0600)
- Creator platform: `~/.hyphae/creators.json` (artist accounts with hashed artist keys, fan profiles with hashed fan tokens, releases, merch, concerts, orders, follows, notifications and the revenue mode; mode 0600) and `~/.hyphae/creator-files/<artistId>/` (uploaded audio, cover art, generated MP3 previews and cached FLAC copies)
- browser creator identities: local storage keys `hyphae.creator.fan` and `hyphae.creator.artist` (fan id/token and artist id/key; stay in that browser)
- browser community identity: local storage key `hyphae.community.identity` (member id and token; stays in that browser)
- adaptive stream copies: `~/.hyphae/stream-cache/` (cached MP3 copies at 96, 160 and 320 kbps; bounded to 120 files)
- browser offline data: IndexedDB `hyphae-offline` (audio blobs, covers, snapshot) and local storage keys `hyphae.sync-outbox.v1`, `hyphae.device.v1`, `hyphae.stream-quality`, `hyphae.offline-quality` (stay on each device)
- music network: `~/.hyphae/network.json` (node id, settings, public identity, saved peers, profile, friends, hubs, shared and synced playlists and licensed shares; mode 0600)
- universal library: `~/.hyphae/universal.json` (Jellyfin and Plex tokens, podcast feeds, shelf; mode 0600)
- download queue: `~/.hyphae/queue.json` (it comes back after a restart)
- temporary CD rips: `~/.hyphae/cd-rips/` (removed after conversion)
- downloads: `~/Music/Hyphae` (you can change it in Settings); web video and MP3 downloads go in the `Web` folder inside it
- updated yt-dlp: `~/.hyphae/bin/hyphae-ytdlp` (desktop: `data/bin/hyphae-ytdlp` in the app data folder; Docker: `/data/bin/hyphae-ytdlp`)
- logs, on the desktop app: the app data folder, under `logs/server.log`; a start failure is saved as `logs/startup-error.txt` in the same folder
- desktop app data folder: Windows `%APPDATA%\Hyphae`, macOS `~/Library/Application Support/Hyphae`, Linux `~/.config/Hyphae` (settings in `data/config.json`)

`HYPHAE_DATA_DIR` changes the settings folder. `HYPHAE_DOWNLOAD_DIR` sets the default music folder for a new node. `HYPHAE_DOWNLOADER_BIN` points Hyphae at another download engine. `HYPHAE_YTDLP_BIN` points Hyphae at another `yt-dlp` program. `HYPHAE_DOWNLOADER_CONFIG_DIR` changes the folder that holds the engine settings and the `.arl` file. `HYPHAE_UI_DIST` points the server at built interface files. `HYPHAE_ARCHIVE_BASE` changes the Internet Archive address used by the universal library.

Hyphae 2.5.0 and later do not copy settings from earlier brand folders. A new install starts with an empty Hyphae folder. If you need settings from an older install, copy the files into the Hyphae folder yourself before you start the app. For Docker or systemd installs, use the Hyphae volume, service user and folder names.

## Credits

Hyphae is made by **LUDUS LLC**. It is published by **Donovan Steitz of LUDUS Software LLC**.

The download engine is [deemix](https://gitlab.com/remixdev/deemix-py), which does the work with Deezer. Web video downloads use [yt-dlp](https://github.com/yt-dlp/yt-dlp). The visualizer uses [Butterchurn](https://github.com/jberg/butterchurn) and the MilkDrop preset pack. ffmpeg handles the audio files and turns recorded video studio files into MP4.

## License

Hyphae is proprietary, closed-source software of LUDUS Software LLC. All rights reserved. See [LICENSE](LICENSE). You may install and use official binary installers. You may not copy, modify, reverse engineer or redistribute the Hyphae source code.

Hyphae includes third-party components with their own licenses, including deemix (GPL-3.0-or-later) and FFmpeg (GPL/LGPL, depending on the build). See [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for their notices and source links. Those licenses apply to those components only.
