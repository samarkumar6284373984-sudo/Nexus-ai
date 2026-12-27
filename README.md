# NEXUS AI

NEXUS AI is an Android app project with a Kotlin/Jetpack Compose interface and a Cloudflare Worker backend.

## Important: this ZIP is source code, not an installable APK

The Android project must be built with Android Studio (JDK 17, Android SDK platform 35, and Gradle 8.9). This archive does not include a prebuilt APK or the Gradle wrapper JAR. A GitHub Actions workflow is included so the APK can be built in the cloud after the source is uploaded to a GitHub repository.

## Backend setup (free tiers may have limits)

1. Create a Cloudflare account and install Node.js on a computer.
2. In `server/`, deploy the Worker with `npx wrangler deploy`.
3. Set secrets:
   - `npx wrangler secret put GEMINI_API_KEY`
   - `npx wrangler secret put TAVILY_API_KEY`
   - `npx wrangler secret put ACCESS_CODE` (choose a long, unique password)
4. Copy the deployed HTTPS Worker URL.
5. In the app's Settings, enter the Worker URL and access code.

Never put API keys in the Android app. Keep them as Worker secrets. Do not share your access code.

## App build

Option A: Open this project in Android Studio with JDK 17 and Android SDK 35 installed, allow Gradle sync, then choose Build > Build APK(s).

Option B (cloud build): upload the contents of this project folder to a GitHub repository on the `main` branch. Open the repository Actions tab, select **Build NEXUS AI APK**, choose **Run workflow**, and wait for it to finish. Download the `NEXUS-AI-debug-apk` artifact from that workflow run. The APK is a debug build for personal testing.

For a local build, the APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Features in this source

- Hindi/English interface toggle
- Gemini-powered chat through your own Worker
- Optional Tavily web search
- Image upload for a single message
- Voice input and text-to-speech replies
- Local chat history and settings

## Known limits

- The app needs a deployed HTTPS Worker and valid API keys before AI chat can work.
- Free service quotas and model availability can change.
- One shared access code is intended only for personal use, not public distribution.
- Chat history is stored unencrypted in the app's private storage.
- An image is sent with one message only; it is not retained for follow-ups or history.
