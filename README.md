# Royal Rummy — Android APK Build Project

## Option 1: Build APK Automatically on GitHub (No Android Studio Needed)
1. Unzip this folder and push it to a new GitHub repository (`main` branch).
2. Open the **Actions** tab in your GitHub repository and wait ~2 minutes for **Build Android APK** to finish.
3. Download **`royal-rummy-apk`** (`app-debug.apk`) from the workflow run artifacts and install it on your Android phone.

## Option 2: Build Locally in Android Studio
1. Install Node.js (v18+) and Android Studio.
2. Run in this folder:
   ```bash
   npm install
   npx cap add android
   npx cap open android
   ```
3. In Android Studio, click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
