# Installing MayiStore

Download installers only from the project's [releases page](https://github.com/joselor-com/mayistore-releases/releases), in the public repository `joselor-com/mayistore-releases`. The publisher is MayiLabs. That repository holds releases from 1.9.0 on; MayiStore's source repository is private.

From 1.9.0 a release can carry a **signed** macOS app: signed with MayiLabs' Apple Developer ID, notarized by Apple, and able to update itself. A release built before the signing credentials existed, and every release up to 1.8.2, carries an **unsigned** (ad-hoc signed) macOS app, which needs one extra step the first time you open it. The notes of each release say which one it is, and [Is my macOS build signed?](#is-my-macos-build-signed) shows how to check. The Windows and Linux installers are not signed with a publisher certificate in any release (ADR-0010).

| Build                       | First launch                                        | How updates arrive                                             |
| --------------------------- | --------------------------------------------------- | -------------------------------------------------------------- |
| macOS, signed and notarized | Opens like any downloaded app; one Keychain prompt  | Downloads in the background; **Restart to update** installs it |
| macOS, unsigned (ad-hoc)    | **Open Anyway** once, or remove the quarantine flag | A banner with the release page; you download the new DMG       |
| Windows (NSIS installer)    | SmartScreen: **More info → Run anyway**             | A banner with the release page; you run the new installer      |
| Linux AppImage              | `chmod +x`, then run                                | Downloads in the background; **Restart to update** installs it |
| Linux deb                   | `sudo apt install ./…deb`                           | A banner with the release page; you install the new deb        |

## Check your download

Every release from 1.9.0 has a `SHA256SUMS` file next to the installers, with the SHA-256 of each file of the release. Download it into the same folder as the installer and compare:

```sh
# macOS
shasum -a 256 -c SHA256SUMS --ignore-missing
# Linux
sha256sum -c SHA256SUMS --ignore-missing
```

```powershell
# Windows (PowerShell): compare the output with the line for the file in SHA256SUMS
Get-FileHash .\MayiStore-<version>-win-x64.exe -Algorithm SHA256
```

`OK` next to the file name means the file is the one the release workflow built. A mismatch means the download is damaged or is not the published file: delete it and download it again from the Releases page. The checksum shows that a file is intact; on macOS the signature and notarization of a signed build also show who built it.

## macOS (DMG or zip)

Pick the build that matches your Mac: `mac-arm64` for Apple silicon, `mac-x64` for Intel. Open the DMG and drag **MayiStore** to **Applications** (or unzip the zip and move `MayiStore.app` there). Run it from Applications, not from the DMG: an app that runs from the disk image cannot update itself.

### Signed build

Open MayiStore. macOS checks the notarization and shows the usual "downloaded from the Internet" question with **Open**; there is nothing to allow in System Settings and no terminal command to run.

**One Keychain prompt.** MayiStore encrypts the keys you give it (service-account keys, the Claude API key, Google tokens) with a key that macOS keeps in your Keychain under **MayiStore Safe Storage**. That entry belongs to the app's code signature. The first time you run a signed build after an unsigned one, the signature has changed, so macOS asks once whether MayiStore may use the entry: type your login password and choose **Always Allow**. Later signed versions carry the same signature and do not ask again. If you choose **Deny**, MayiStore cannot read the stored keys and asks you to add them again.

### Unsigned (ad-hoc) build

The app is ad-hoc signed: its bundle is sealed, so macOS can tell it has not been modified, but no Apple-registered developer vouches for it. This step is only for an unsigned build.

1. Open MayiStore. macOS says it cannot verify the developer. Click **Done** (or **Cancel**).
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to the MayiStore message. Confirm with your password.

If no **Open Anyway** button appears, remove the download quarantine from a terminal and open the app again:

```sh
xattr -dr com.apple.quarantine /Applications/MayiStore.app
```

Do not run this command on a signed build: it is not needed, and it switches off the check that notarization exists for.

### Is my macOS build signed?

```sh
spctl -a -vv /Applications/MayiStore.app
```

A signed build answers `accepted` with `source=Notarized Developer ID` and the MayiLabs developer name. An unsigned build answers `rejected`.

## Windows (NSIS installer)

1. Run `MayiStore-<version>-win-x64.exe`.
2. Microsoft Defender SmartScreen shows **Windows protected your PC**. Click **More info**, then **Run anyway**.
3. Follow the installer. It installs for the current user and lets you choose the folder.

What has been checked on Windows: from v1.1, CI builds MayiStore and runs its end-to-end suite on Windows Server 2025 (GitHub's `windows-2025` runner) for every change, launching the built app against the Firestore and Auth emulators. A CI server is not a desktop user's machine: the installer, SmartScreen and an ordinary user profile are not part of that run.

## Linux

**AppImage**

```sh
chmod +x MayiStore-<version>-linux-x86_64.AppImage
./MayiStore-<version>-linux-x86_64.AppImage
```

AppImages need FUSE 2 (`libfuse2` on Ubuntu 22.04 and later: `sudo apt install libfuse2t64` on 24.04). Keep the AppImage in a folder you can write to (for example `~/Applications`): an update replaces the file in place.

**deb (Debian, Ubuntu)**

```sh
sudo apt install ./MayiStore-<version>-linux-amd64.deb   # or -arm64.deb
```

## Updates

From 1.9.0 MayiStore looks for a newer **published** release on GitHub when it starts and every six hours while it runs. The request goes to github.com and carries nothing about you, your install or your projects; there is no setting to turn it off in 1.9. Versions before 1.9.0 never check: install 1.9.0 or later by hand once.

- **Signed macOS build and Linux AppImage.** The new version downloads in the background and is checked against the release's checksum (and, on macOS, the code signature). A strip at the top of the window then offers **Restart to update**. MayiStore never restarts by itself, and the button waits while an AI turn, an import, a batch, a Storage transfer or a synthetic data job is running. If you dismiss the strip, the update installs the next time you quit and start the app.
- **Unsigned macOS build, Windows, Linux deb.** The strip says a new version is available and **Open the release page** opens it in your browser. Download and install it as you did the first time (on macOS, replace the app in Applications); your projects, keys and settings stay.
- **About MayiStore** shows the update state and has **Check for updates**. From 1.10 it is in the menu: **MayiStore → About MayiStore** and **MayiStore → Check for Updates…** on macOS, **Help → About MayiStore** and **Help → Check for Updates…** on Windows and Linux; **Settings → About and updates** opens it too. In 1.9.0 open it from the command palette (Cmd/Ctrl+K, "About MayiStore"): the menu item there shows only the system's About panel.
- A pre-release version (for example `1.10.0-beta.1`) is offered only to people who already run a pre-release.
- A failed check (for example when you are offline) is written to the console log and tried again at the next check.

## Uninstalling and local data

Removing the app does not remove what it stored for you: the registered projects, tabs and settings, the encrypted keys, the query history and saved queries, the data dictionaries, the saved AI conversations and the AI scratch folder stay in the per-user data folder so a reinstall finds them. To start clean, delete that folder too. Deleting it (or the vault key below) makes the stored service-account and Claude API keys unrecoverable: you add them again.

**macOS.** Move `MayiStore.app` to the Trash, then:

```sh
rm -rf ~/Library/Application\ Support/MayiStore          # config.json, secrets/, history/, knowledge/, ai-sessions/, ai-scratch/, caches
rm -rf ~/Library/Saved\ Application\ State/com.mayistore.app.savedState
rm -rf ~/Library/Caches/com.mayistore.app ~/Library/Preferences/com.mayistore.app.plist   # if present
security delete-generic-password -s "MayiStore Safe Storage"   # the Keychain key that encrypts secrets/
```

**Windows.** Uninstall MayiStore from **Settings → Apps** (the installer registered it), then delete `%APPDATA%\MayiStore`. The encryption key is your Windows account's DPAPI key; nothing else to remove.

**Linux.** Delete the AppImage, or `sudo apt remove mayistore` for the deb, then `rm -rf ~/.config/MayiStore`. When the keys were encrypted with the desktop keyring (GNOME Keyring, KWallet), remove the entry named **MayiStore Safe Storage** from it; when MayiStore reported weak storage and you allowed it, there is no keyring entry.

What the data folder holds (`<h>` is the first 16 hexadecimal characters of a SHA-256 hash, so no file name shows a project id):

- `config.json`: the projects (from v1.2 with their extra databases, color tag and map tiles opt-in), the tabs (from v1.2 with their database, columns, view and paging), the settings (from v1.2 with the map tile server), the AI settings and consents, and from v1.1 the Google OAuth client id and the emails of signed-in Google accounts. Never a key or token.
- `secrets/*.bin`: service-account keys, the Claude API key and, from v1.1, Google refresh tokens and the Google OAuth client secret, encrypted with the OS key above. Sign out of Google in **Settings** before deleting the folder so the tokens are also revoked at Google, or revoke MayiStore's access later in your Google account's security settings.
- `history/` (from v1.2): one file per project, `<h>.json`, with the query history and saved queries of all its databases, including the filter values you ran. Readable only by your user account, not encrypted. Removing the project deletes the file, removing one of its databases deletes that database's entries, and **Clear history** in the history panel deletes the runs you did not save.
- `knowledge/` (from v1.2): the data dictionary of each project and database, one file each, `<h>.json` (the hash covers the project id, and the database id for a database other than `(default)`). Readable only by your user account, not encrypted. It holds your descriptions, terms, constraints, relationships, glossary and notes, and entries accepted from the AI; allowed values, ranges and entries marked "Contains data values" can hold values taken from documents. **Clear…** in the dictionary deletes one file, and removing a database or the project deletes its files.
- `ai-sessions/` (from v1.1): the saved AI conversations. From v1.2 each project has a folder, `ai-sessions/<h>/`, holding `index.json` (the list of its conversations: titles, groups, databases, dates and the current one) and one `<conversation id>.json` per conversation with messages: your messages, the answers, the tool timeline, the cards and the usage, as the panel showed them, never a key, a provider transcript or the documents the tools read (an answer can quote sampled values). Readable only by your user account, not encrypted. The single file 1.1 kept per project, `ai-sessions/<h>.json`, is moved into the folder the first time 1.2 opens that project's conversations. Nothing is saved for a project at the Structure only level. Deleting a conversation in the AI panel deletes its file; switching a project to Structure only or removing it deletes its folder; turning off **Keep each project's conversation after a restart** in AI settings deletes every project's folder.
- `ai-scratch/`: the empty working directory handed to Claude Code.
- The browser-engine caches, which can also hold map tiles of the projects you opted in to map tiles.

A history or dictionary file that cannot be read is set aside as `<h>.json.invalid` and the app starts that history or dictionary empty; delete such files when you no longer need them.

## Optional: AI providers

The AI panel (Ask the AI in the user guide) needs one of three providers, chosen in **AI settings** inside the app. Nothing is installed with MayiStore for it.

- **Claude API key**: create a key at [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) and paste it in AI settings. It is encrypted on this machine in the same vault as service-account keys, never shown again, and billed per token to the key's owner.
- **Claude Agent**: needs Claude Code (version 2.1.293 or later) installed and signed in on this machine: run `claude`, then `/login`, and sign in with your Claude subscription or Console account. Runs Claude Code on this machine with the login you made there (Claude subscription or Console). MayiStore never sees that login; usage is billed to your own Claude plan under Anthropic's terms. There is no sign-in inside MayiStore.
- **Ollama**: needs a local Ollama server with a model that supports tools. Install [Ollama](https://ollama.com), start it (`ollama serve`) and pull a model such as `ollama pull granite4.1:8b`; the default server URL is `http://127.0.0.1:11434`. No credential and no cost; a model without tool support is refused.

## Building it yourself

`pnpm dist:mac:adhoc` produces the same ad-hoc signed macOS artifacts as a release built without the signing credentials. Plain `pnpm dist:mac` without credentials leaves the bundle linker-signed only; that build runs on the Mac that built it, but a downloaded copy is reported as "damaged" and cannot be opened. A build you make yourself is never marked as self-updating (that mark is set by the release workflow when it signs and notarizes); it shows the release-page notification instead. How the release workflow signs is in `OPERATIONS.md`.
