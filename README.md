# Channel Autopilot — Android app

A standalone Android app for running BloodyGamer, Glimpse AI and GRWM. Everything
runs on your phone: the checklist, upload log, posting-time converter and the
automation guide all work offline. The **Create** tab calls an AI API directly
with your own key — that is the only part that needs internet, and the only part
that costs anything.

Nothing is sent anywhere except your AI requests. There is no account, no server
and no tracking. Your API key and all your data stay in the app's own storage on
the phone.

---

## Getting the APK

You have three options. Pick one.

### Option A — build it in the cloud, free, no PC needed

Best if you don't want to install anything.

1. Make a free account at **github.com** if you don't have one.
2. Create a new **private** repository.
3. Upload this whole folder to it (GitHub's web uploader accepts a drag-and-drop
   of the folder contents).
4. Open the **Actions** tab. The *Build APK* job starts on its own. It takes
   about 3–5 minutes.
5. When it finishes with a green tick, open the run and download
   **channel-autopilot-apk** from the Artifacts section at the bottom.
6. Unzip it, move the `.apk` to your phone, and tap it. Android will ask you to
   allow installing from this source — that's normal for an app that isn't from
   the Play Store.

### Option B — build it on a PC

1. Install **Android Studio**.
2. *File → Open* this folder. Let it sync; it will offer to add the Gradle
   wrapper, which you should accept.
3. *Build → Build Bundle(s) / APK(s) → Build APK(s)*.
4. The APK lands in `app/build/outputs/apk/release/`.

Command line instead, with the Android SDK already installed:

```
gradle assembleRelease
```

### Option C — skip the APK entirely

You don't actually need an installed app to get an icon on your home screen.
Open the web version in Chrome, tap the **⋮** menu, and choose **Add to Home
screen**. You get an icon that opens fullscreen with no browser bar, and the AI
works with no API key because it runs through your Claude account.

The real difference: the web version's AI is included with Claude, the APK's AI
costs you per request but works without signing in and keeps data on the phone.

---

## First run

Open the app, tap the **⚙** at the top right, and paste an Anthropic API key from
console.anthropic.com. Tap **Test key** to confirm it works.

Without a key the app still runs — you just can't use the Create tab.

Cost is small: Sonnet is roughly a fraction of a cent per generation. Set a
spending limit in the Anthropic console so it can never surprise you.

---

## What's in here

```
app/src/main/assets/index.html     the entire app — edit this to change anything
app/src/main/java/.../MainActivity.java   a WebView shell, about 100 lines
app/build.gradle                   build settings, app name, version
.github/workflows/build-apk.yml    the free cloud build
```

To change the checklist, the posting slots, the channel details or the AI
prompts, edit `index.html`. Everything is plain HTML and JavaScript near the
bottom of the file in clearly named blocks (`TASKS`, `PLANS`, `CH`,
`prompt_for`). Rebuild after editing.

---

## Notes

- **Signing.** The release build is signed with Android's debug key so it
  installs immediately. That's fine for your own phone. For the Play Store you'd
  generate a proper keystore and point `signingConfig` at it.
- **Minimum Android version** is 8.0 (API 26).
- **Updating.** Bump `versionCode` and `versionName` in `app/build.gradle`,
  rebuild, and install over the top. Your saved data survives.
