# ZiptoGit Android APK Project

Ready-to-build Android project wrapping the **ZiptoGit Clone** (`index.html`) inside a native Kotlin `WebView` with:
- Full file picker support (`onShowFileChooser` for selecting `.zip` files from Android storage)
- `domStorageEnabled = true` so your GitHub PAT and Dark Mode preference persist in `localStorage`
- **GitHub Actions cloud build** (`.github/workflows/build-apk.yml`) so you can compile the `.apk` directly on GitHub without a PC or Android Studio.

## Build the APK on GitHub (No PC Required)
1. Upload this project's files to a new GitHub repository (make sure `.github/workflows/build-apk.yml` is included).
2. Open the **Actions** tab in your GitHub repository.
3. Click **Build Android APK** → **Run workflow** (or it starts automatically on push).
4. Once the green checkmark finishes, open the run and download **`ZiptoGit-debug-apk`** under **Artifacts**.
5. Extract the downloaded artifact and tap `app-debug.apk` on your Android phone to install.
