# Releasing Hyphae

This guide covers a desktop release, the release checks, and the Hyphae Node image.

## 1. Set the version in one place, then check it

The version is typed in five files:

- `package.json`
- `apps/desktop/package.json`
- `apps/server/package.json`
- `apps/ui/package.json`
- `apps/server/src/version.ts` (`APP_VERSION`, used by the server User-Agent, the cloud backup names and the update check)

Change all five, then run:

```sh
pnpm version:check
```

The check also fails when a server source file has a fixed `Hyphae/x.y.z` string. CI runs the same check. The desktop installer workflow has a **Check the version in the tag** job. It compares the tag (`v2.5.0`) with the four `package.json` files and `apps/server/src/version.ts`, before any installer starts to build. A wrong tag stops the run in a few seconds.

## 2. Add the publish token

The workflow publishes to the public repository `donovansteitz-jpg/Hyphae-releases`. The default `GITHUB_TOKEN` cannot write there, so the private repository needs a secret named `RELEASES_TOKEN`.

1. On GitHub, open **Settings > Developer settings > Personal access tokens > Fine-grained tokens** and choose **Generate new token**.
2. Set **Resource owner** to `donovansteitz-jpg` and **Repository access** to **Only select repositories**: `Hyphae-releases`.
3. Under **Repository permissions**, set **Contents** to **Read and write**. Set nothing else.
4. Generate the token and copy it once.
5. Open the private Hyphae repository, then **Settings > Secrets and variables > Actions > New repository secret**. Name it `RELEASES_TOKEN` and paste the token.

Check that the secret is listed under **Repository secrets** before you push a tag. A tag push without it builds the ten installers and then fails at the publish step with `RELEASES_TOKEN is not set`.

## 3. Write the release notes in README.md

Add a section to `README.md` above the older release sections:

```markdown
## Hyphae 2.5.0

- **Short title.** What changed.
```

The publish step copies this section into the release body and adds a **Downloads** part with the SHA-256 checksum of each of the ten installers. If the section is missing, the release body uses a short generic summary. Keep the heading exactly `## Hyphae <version>`.

## 4. Build, smoke test and publish

```sh
git tag -a v2.5.0 -m "Hyphae 2.5.0"
git push origin v2.5.0
```

For a tag push or a manual build, the workflow does this:

1. **Preflight** checks the tag against the five version places.
2. Six primary build jobs make the installers. Three extra fallback jobs cover a macOS runner shortage:
   - Windows x64: `windows-latest`, builds `Hyphae-<version>-win-x64.exe`
   - Windows arm64: `windows-11-arm`, builds `Hyphae-<version>-win-arm64.exe`
   - macOS Intel: `macos-15-intel`, then `macos-26-intel` if the primary job does not succeed
   - macOS Apple silicon: `macos-26`, then `xcode-27`, then `macos-15` if the earlier jobs do not succeed
   - Linux x64: `ubuntu-24.04`, builds the x86_64 AppImage and the Debian and Chrome OS amd64 `.deb` files
   - Linux arm64: `ubuntu-24.04-arm`, builds the arm64 AppImage and the Debian and Chrome OS arm64 `.deb` files
3. Each job checks the bundled downloader, ffmpeg and ffprobe inside the installer, then starts the packaged app in smoke mode:
   - Windows: the installed `Hyphae.exe`
   - macOS: `Hyphae.app/Contents/MacOS/Hyphae` from the mounted image
   - Linux: `squashfs-root/hyphae` from the extracted AppImage under `xvfb-run`, and `hyphae` from the unpacked Debian `.deb`. The Chrome OS `.deb` must be a byte-identical copy of the Debian `.deb`.
   - Each OS runs it once on the normal port and once with port `6596` held by a test server. The second run must report `fallback: true` and must not use port `6596`.
   - The app opens its window, loads the page, checks that the root rendered and that `/api/access` answers 200, writes a report file and exits. `apps/desktop/scripts/smoke-app.mjs` fails the job when the report is missing or wrong.
   - A tag push or manual run saves each installer in the Actions cache for that run. A push to main or a pull request runs the same checks but saves nothing. The cache does not use the Actions artifact storage quota; a repository has 10 GB of cache storage.
4. **Release** restores the ten installers from the Actions cache and publishes them to `Hyphae-releases`. It creates the release with the README notes and checksums, or updates an existing release. The files are:
   - Windows x64 and arm64 `.exe`
   - macOS Intel and Apple silicon `.dmg`
   - Linux x86_64 and arm64 `.AppImage`
   - Debian amd64 and arm64 `.deb`
   - Chrome OS amd64 and arm64 `.deb` (the same package as the Debian `.deb`, with a Chrome OS file name)

The installers pass through the Actions cache, not artifact storage. If a cache restore step fails, check that all build jobs completed and that the repository is under its 10 GB cache limit. Each Linux job saves its AppImage cache entry and a second cache entry with its two `.deb` files.

A manual run with **artifact_run_id** and **release_tag** restores the ten files from the Actions cache of that earlier run and publishes them without building or smoke testing again. Run it from the same branch or tag as the earlier run, because a cache belongs to its ref.

### Build on a local Windows x64 machine

Run these commands from the repository root on a Windows x64 machine:

```sh
pnpm install --frozen-lockfile
pnpm --filter @hyphae/desktop dist:win
```

The installer is written to `apps/desktop/release/Hyphae-<version>-win-x64.exe`. PyInstaller cannot cross compile, so a Windows x64 machine builds only the Windows x64 installer. The macOS and Linux installers need macOS, Linux or the workflow runners. On Linux, `pnpm --filter @hyphae/desktop dist:linux` writes the AppImage, the Debian `.deb` and the Chrome OS `.deb` to `apps/desktop/release`.

- **Python archive.** `apps/desktop/scripts/build-runtime.mjs` unpacks the Python archive with `%SystemRoot%\System32\tar.exe`, the bsdtar copy in Windows 10 1803 and later. The script calls that file by its full path, so a GNU tar from Git Bash earlier in `PATH` does not break the unpack.
- **Long NSIS paths.** electron-builder gives the NSIS script the path of its template folder inside the pnpm virtual store. A deep checkout path plus a long pnpm folder name can pass the 260-character Windows path limit. NSIS then stops with `!include: could not open file ... StdUtils.nsh`. The root `.npmrc` sets `virtual-store-dir-max-length=60`, so pnpm shortens those folder names. If `node_modules` was made before this setting existed, run `pnpm install --frozen-lockfile` again to rewrite it with the short names. If the checkout path is still too deep, copy the checkout to a short path such as `C:\hb`, run `pnpm install --frozen-lockfile` in the copy, and build there.

### How the desktop app updates itself

The bundled server asks GitHub for the latest release and reports the installer name, download URL and SHA-256 digest from the GitHub release asset. The desktop app checks these values before it downloads. It keeps the verified file in the `updates` folder under its app data folder, prepares it, and installs it when the app quits or when the user chooses **Restart and install**:

- Windows: starts the NSIS installer with `--updated /S` (and `--force-run` for **Restart and install**).
- Linux AppImage: replaces the AppImage file with the staged file.
- macOS: copies the app from the mounted DMG into a temporary app bundle, then a small shell helper swaps it into place after the old app exits.

Debian and Chrome OS `.deb` installs do not update themselves. The app checks for a newer version and keeps the manual download link.

If the app is a development checkout, an unpacked AppImage, in a read-only folder, or the release has no valid SHA-256 digest, the banner and Settings keep the manual download link. An update needs no extra release asset: GitHub adds the `digest` field to each uploaded installer.

## 5. Retry a runner shortage

The macOS runners can be busy. The primary jobs use `macos-15-intel` (Intel) and `macos-26` (Apple silicon, arm64). If no hosted runner starts a queued job, GitHub cancels it after about 15 minutes with the message "The job was not acquired by Runner of type hosted even after multiple attempts".

The earlier fallback condition used `!cancelled()` and was skipped when GitHub cancelled the queued primary jobs. The fallback jobs now use `always()`, so they start when a primary job does not succeed: a build failure, a cancellation or a skip. A real macOS build failure also starts the fallback chain, so a broken build can use up to three macOS builds to fail. The Intel fallback uses `macos-26-intel`. The Apple silicon fallbacks use `xcode-27`, then `macos-15` if both earlier jobs fail or are cancelled. Each fallback saves the same cache entry, and the release job accepts a success from any job in that chain.

A side effect of `always()` is that a fallback can also start if a person cancels the run while the primary job is queued. If the other targets already succeeded, the release job can then publish the ten files after that cancel. Check the run before you cancel it during a release. Every fallback job must also be listed in the `needs` list and the success condition of the release job.

If all labels for an architecture are unavailable, wait and use **Re-run failed jobs** on the workflow run. Do not publish an installer from a run whose macOS build did not finish.

Linux runners are `ubuntu-24.04` and `ubuntu-24.04-arm`. Check that these labels are still offered before a release; GitHub changes runner images from time to time.

## 6. Check the Apple silicon image on a real Mac

CI builds the arm64 image and starts it on an arm64 macOS runner. Before a public release, also check the shipped file on a real M-series Mac:

1. Open the downloaded `.dmg` and drag **Hyphae** to **Applications**.
2. Open the app with Control-click > **Open** (the build is not signed).
3. Log in with your ARL and play a local track.
4. Open **Web downloader** and check that the yt-dlp version shows.
5. Make a download from YouTube as video and as MP3.
6. Choose **Settings > Updates** and press **Check for updates**; it must show the current version or a newer one without an error.
7. To check automatic updates, install the previous release first. After the next release is public, start the old app and wait for the download to finish. Choose **Restart and install** once, and on another machine quit and open the app again. Both runs must show the new version in **Settings > Updates**.
8. Quit and open the app again. It must keep the settings and start on port 6596, or on a free port when another program holds 6596.
9. Record the Mac model and macOS version in the release checklist.

The workflow cannot test a physical M-series Mac; this manual pass is the only check of the Apple silicon image on real hardware.

## 7. Update the notes of an existing release

If the release body has only the old short sentence, edit the release in `Hyphae-releases` (or use the GitHub API) and paste the `## Hyphae <version>` notes from `README.md` plus the checksum block. `gh release edit <tag> -R donovansteitz-jpg/Hyphae-releases --notes-file <file>` does the same.

## 8. Hyphae Node image

The **Hyphae Node image** workflow (`.github/workflows/node-image.yml`) builds `Dockerfile` for `linux/amd64` and `linux/arm64` and pushes it to GitHub Container Registry:

- `ghcr.io/<owner>/hyphae-node:latest`
- `ghcr.io/<owner>/hyphae-node:<version>`

It runs on a `v*` tag and from **Run workflow** on the Actions page. It uses the built-in `GITHUB_TOKEN` with `packages: write`, so it needs no extra secret.

After the first push, open the package page on GitHub (**Packages > hyphae-node > Package settings**) and change **Change visibility** to **Public**. A private repository creates the package as private; users who are not logged in cannot pull it until it is public.

Check after a publish:

```sh
docker pull ghcr.io/donovansteitz-jpg/hyphae-node:latest
docker run --rm --entrypoint sh ghcr.io/donovansteitz-jpg/hyphae-node:latest -c "hyphae-ytdlp --version && hyphae-downloader --help >/dev/null && node --version && ffmpeg -version | head -n 1"
```

The workflow compiles nothing locally in this repository; run the build through GitHub Actions. The image is not signed and has no image attestation.

## 9. Licenses and bundled tools

The closed-source installers bundle deemix (GPL-3.0-or-later) and ffmpeg (GPL/LGPL, depending on the build). `THIRD_PARTY_NOTICES` lists the components with source links and license texts. The project owner should ask a lawyer to confirm that the notices and source links meet the license duties before a public release. This guide is not legal advice.

## 10. Start failures

When a packaged app cannot start, it writes the details to `logs/startup-error.txt` in the app data folder and shows a dialog with **Copy details** and **Close**. Ask users for the copied details or that file. The server log is `logs/server.log` beside it.
