<div align="center">

# Pushbox — ZIP2GIT for Android

**ZIP → GitHub, straight from your phone.**

Send a ZIP, an entire folder, or selected files to a GitHub repository. Review every change before it becomes a commit — no terminal, desktop Git client, or separate upload server required.

<p>
  <a href="https://github.com/HackerXMindset/ZIP2GIT/releases/latest/download/app-release.apk">
    <img src="https://img.shields.io/badge/⬇%20Download-Latest%20Android%20APK-188A54?style=for-the-badge&logo=android&logoColor=white" alt="Download the latest Pushbox APK">
  </a>
  <a href="https://github.com/HackerXMindset/ZIP2GIT/releases/latest">
    <img src="https://img.shields.io/badge/View-Release%20notes-30363D?style=for-the-badge&logo=github&logoColor=white" alt="View latest release">
  </a>
</p>

[![Build APK](https://github.com/HackerXMindset/ZIP2GIT/actions/workflows/build-apk.yml/badge.svg?branch=main)](https://github.com/HackerXMindset/ZIP2GIT/actions/workflows/build-apk.yml)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Java 17](https://img.shields.io/badge/Java-17-orange?logo=openjdk&logoColor=white)
![Gradle 8.9](https://img.shields.io/badge/Gradle-8.9-02303A?logo=gradle&logoColor=white)
![APK downloads](https://img.shields.io/github/downloads/HackerXMindset/ZIP2GIT/latest/total?label=APK%20downloads&logo=android)

**App name:** Pushbox · **Repository:** ZIP2GIT · **Minimum Android:** 8.0 (API 26)

</div>

---

## What is Pushbox?

Pushbox turns files on your phone into a GitHub commit.

Choose a repository, give Pushbox a GitHub Personal Access Token, select the files you want to upload, inspect the proposed changes, and push. Pushbox talks to the GitHub REST API directly and builds the commit remotely — you do not need Git installed.

It is designed for the practical job of getting a project from a phone into GitHub without first moving it to a computer.

## The three-step workflow

| Step | Do this | Pushbox does this |
| --- | --- | --- |
| **1 · Repository** | Connect your GitHub token and choose a repository and branch. | Checks access, loads your repositories and reads the target branch. |
| **2 · Files** | Pick a ZIP, folder or files. Optionally choose a destination subfolder. | Reads the source and compares it with the remote repository. |
| **3 · Review & push** | Inspect the file list, choose what to include, then tap **Push**. | Uploads the selected content and creates a commit on GitHub. |

The review screen is deliberate: you can search, filter, expand folders, inspect text diffs, select or deselect files, and see what will be added, changed or deleted before committing anything.

## Features

### Get files into the app

- **ZIP upload** — choose a ZIP and Pushbox extracts its files for comparison.
- **Folder upload** — use Android's native folder picker to select a project directory.
- **Multiple files** — select individual files when you only need to send a few.
- **Share to Pushbox** — send a ZIP or files to Pushbox from another Android app using the Share menu.
- **Destination subfolder** — optionally place the upload inside a path such as `docs/site`, instead of the repository root.
- **Smart file filter** — enabled by default; skips common generated folders, build output, `.gradle`, `.idea`, caches and operating-system junk. Folder import also skips `.git` and `node_modules`.

### Review before committing

- **Accurate comparison** — identifies added, changed, unchanged and (when mirror sync is enabled) deleted files.
- **Folder-grouped review** — keeps large projects navigable instead of dumping every file into one long list.
- **Search and filters** — find paths and filter by All, Added, Changed, Deleted or Line endings.
- **Text diffs** — inspect line-level changes in supported text files.
- **Unchanged files** — see which files already match the repository.
- **Line-ending detection** — changes that are only line-ending differences are identified separately and left unselected by default.
- **Bulk selection** — select or deselect all files currently shown in the review.

### Push reliably

- **Automatic commit messages** — leave the message blank and Pushbox creates one from the number of added, updated and deleted files.
- **Large-project handling** — builds Git trees a folder at a time and reduces batch size when GitHub times out.
- **Retry-friendly uploads** — files already uploaded during a failed attempt are remembered for the retry, avoiding unnecessary re-uploads.
- **Progress feedback** — see upload and commit progress; the Android app can keep the screen awake while a push is running.
- **New-branch workflow** — push to a separate branch and get a GitHub comparison link from which you can open a pull request.
- **Recent push history and Undo** — review recent pushes on the device and undo a push when the target branch has not changed since that push.

### Remember your setup

- Save repository settings per repository.
- Optionally remember your GitHub token on the device.
- On Android, the saved token is encrypted with the Android Keystore.
- Optionally require the device screen lock before the saved token can be used.
- Switch between light and dark appearance.
- Pushbox can notify you when a newer APK is available.

## Important: understand Mirror sync

**Mirror sync is off by default.** When enabled, Pushbox treats the selected upload as the desired contents of the target path and proposes deleting remote files that are missing from the upload.

This is useful when you want an exact mirror of a local folder, but it can remove files from GitHub. Review the **Deleted** section carefully before pushing.

The **Preserve metadata** option is enabled by default. It protects repository essentials such as `README.md`, `LICENSE`, `.github/` and `.gitignore` from mirror-sync deletion when those items are not present in the upload.

> [!WARNING]
> Always inspect the deletion list before using Mirror sync. A backup or a separate branch is a good idea before a large replacement.

## Download and install

<div align="center">

### Get Pushbox

<a href="https://github.com/HackerXMindset/ZIP2GIT/releases/latest/download/app-release.apk">
  <img src="https://img.shields.io/badge/Download%20Pushbox-app--release.apk-188A54?style=for-the-badge&logo=android&logoColor=white" alt="Download app-release.apk">
</a>

[Browse all releases](https://github.com/HackerXMindset/ZIP2GIT/releases) · [See build status](https://github.com/HackerXMindset/ZIP2GIT/actions/workflows/build-apk.yml)

</div>

1. Download the APK using the button above.
2. Open the downloaded `app-release.apk`.
3. When Android asks, allow your browser or file manager to install apps from that source.
4. Finish installation and open **Pushbox**.
5. Create a GitHub token, then connect your repository.

The download URL always points to the APK attached to the repository's latest GitHub Release.

### Create a GitHub token

Pushbox needs permission to write to the repository you choose.

1. Open [GitHub token settings](https://github.com/settings/tokens).
2. Create either:
   - a **fine-grained personal access token** with access to the intended repository and **Contents: Read and write**, or
   - a **classic personal access token** with the `repo` scope.
3. Copy the token into Pushbox.
4. Use **Test token and load my repos** to check access.

Prefer a fine-grained token limited to the repository you intend to update. Treat the token like a password: do not paste it into a commit, issue, screenshot or shared file.

## Safety and privacy

- **No Pushbox upload backend.** Repository reads, file uploads and commit operations go directly from the app to `api.github.com`.
- **You choose what gets sent.** Pushbox inspects files and prepares a review; the selected changes are uploaded when you press Push.
- **Token storage is protected on Android.** When you choose to remember the token, the Android side encrypts it with AES-GCM using a key held by the Android Keystore. You can additionally require the phone's screen lock before using it.
- **Secret-pattern checks.** Pushbox looks for common credential patterns and sensitive files, including GitHub tokens, AWS and Google keys, private keys, `.env` files, credential files and several popular service-token formats. Candidates are left unselected by default for public repositories.
- **The scan is not a guarantee.** Pattern matching can miss secrets or flag harmless text. Review the file list and diffs yourself; never rely on an automated scan as your only protection.
- **Local preferences.** Theme, repository settings and recent push history are kept on the device.

The interface loads fonts from Google Fonts and can load JSZip from cdnjs; a copy of JSZip is also bundled in the app as a fallback. These are interface dependencies, not a Pushbox file-upload server.

## Limits and behaviour to know

- **Android 8.0 or newer** is required (minimum API 26).
- Files larger than **100 MB each** are blocked by the uploader.
- The token must have write access to the selected repository and branch.
- Pushbox creates GitHub commits; it is not a full Git client and does not provide local cloning, merging or conflict resolution.
- **Open pull request** is a GitHub comparison link. Pushbox creates the branch and prepares the link; you review and open the pull request on GitHub.
- Undo is guarded: if the branch has received another commit since the Pushbox push, Pushbox will refuse to move it backwards. For a newly created branch, Undo removes that branch if it still points to the push being undone.

## How builds and updates work

The **Build APK** GitHub Actions workflow:

- builds on pushes to `main`;
- builds pull requests and makes the APK available as a workflow artifact;
- can also be started manually with **Run workflow**;
- publishes the APK as `app-release.apk` on the `latest` GitHub Release for non-PR builds.

[Open the Build APK workflow](https://github.com/HackerXMindset/ZIP2GIT/actions/workflows/build-apk.yml) to see build logs and downloadable pull-request artifacts.

### Keep APK updates installable

The release workflow uses the signing key at `app/pushbox-release.jks`. To sign builds with the same key so they install over an existing Pushbox installation, configure this repository secret:

| Secret name | Purpose |
| --- | --- |
| `KEYSTORE_PASSWORD` | Password for the saved Pushbox signing key. |

Add it under **Settings → Secrets and variables → Actions**.

If the secret is missing or incorrect, the workflow still builds an APK using a temporary signing key and prints a warning. Android will not install that APK as an update over an installation signed with the saved key; uninstall the old app before installing the temporary-key build.

## Build from source

The project uses Java 17, Gradle 8.9 in CI and Android SDK 34.

A local development build can be produced with Gradle:

```bash
gradle assembleRelease --no-daemon
```

Without the release-signing environment configured, the Gradle build uses the debug signing configuration. For distributable updates, use the repository's GitHub Actions workflow with the saved signing key configured as described above.

## Project layout

| Path | Purpose |
| --- | --- |
| `.github/workflows/build-apk.yml` | Builds the Android APK and publishes the latest release. |
| `app/src/main/assets/index.html` | Pushbox interface, GitHub API logic, comparison and upload workflow. |
| `app/src/main/assets/jszip.min.js` | Bundled ZIP library fallback. |
| `app/src/main/java/app/pushbox/MainActivity.java` | Android WebView wrapper, file and folder pickers, Share intents and screen-awake bridge. |
| `app/src/main/java/app/pushbox/TokenStore.java` | Encrypted GitHub token storage using Android Keystore. |
| `app/build.gradle` | Android application configuration and dependencies. |

## Troubleshooting

| Problem | What to check |
| --- | --- |
| **Pushbox cannot load my repositories** | Check the token, its expiry and its repository access. For a fine-grained token, confirm the intended repository is selected. |
| **The repository is visible but Push is denied** | The token may have read access but not write access. Grant Contents read/write (fine-grained) or use the required `repo` scope (classic). |
| **Android will not install the APK as an update** | The APK may have been signed with a temporary key. Check the Actions log for the signing warning; uninstall the old app before installing a differently signed build. |
| **A folder upload misses files** | Check whether Smart file filter is enabled and whether the files are inside excluded generated folders. |
| **Push fails during a large upload** | Inspect the error and retry. Pushbox retains knowledge of files already uploaded during the attempt so it can avoid uploading them again. |
| **Mirror sync shows deletions** | That is expected when Mirror sync is enabled. Turn it off to avoid deleting remote-only files, or review each deletion before pushing. |

## Contributing and issues

Bug reports, feature requests and suggestions are welcome in [GitHub Issues](https://github.com/HackerXMindset/ZIP2GIT/issues). When reporting a problem, include the Android version, the type of source you selected (ZIP, folder or files), the step where it failed and the relevant error message. **Never include your GitHub token or private project contents.**

---

<div align="center">

**Pushbox · ZIP2GIT**

Made for moving project files from Android to GitHub without the desktop detour.

[Download APK](https://github.com/HackerXMindset/ZIP2GIT/releases/latest/download/app-release.apk) · [Latest release](https://github.com/HackerXMindset/ZIP2GIT/releases/latest) · [Source code](https://github.com/HackerXMindset/ZIP2GIT)

</div>
