# মেসের মিল ম্যানেজার — Android APK Project

This project wraps `app/src/main/assets/index.html` inside a native Android WebView with:
- Persistent offline data saving (`domStorageEnabled = true`, `databaseEnabled = true`)
- App cache memory (`cacheMode = LOAD_DEFAULT`)
- JSON backup/restore file picker support
- Direct Google Sheets Webhook sync (when online)

## How to build the `.apk` for free (no PC required)
1. Create a new repository on **GitHub** (github.com).
2. Upload all files from this folder (including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab in your GitHub repo.
4. Click **Build Android APK** → **Run workflow** (it also runs automatically on push).
5. When it finishes (~2 minutes), download **MessMealManager-APK**, unzip it, and install `app-debug.apk` on your Android phone.
