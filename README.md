# ZiptoGit Android APK Project (v1.1)

Updated with background upload protection and faster uploads:
- **Foreground Service + WakeLock (`UploadKeepAliveService.kt`)**: Keeps uploads running with a live progress notification even if you switch apps or lock your screen.
- **`FLAG_KEEP_SCREEN_ON`**: Keeps the screen awake automatically while an upload is active.
- **Batched Parallel Uploads (5x)**: Uploads 5 files concurrently instead of 1-by-1.
- **Auto URL Normalizer**: Automatically strips `https://github.com/` and `.git` if you paste a full repository URL.
- All previous features preserved: Dark Mode, device PAT saving (`localStorage`), root-folder stripping, file preview checkboxes, and client-side secret scanning.
