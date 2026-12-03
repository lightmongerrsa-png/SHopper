# Shopper for Android

The Shopper basket app as an Android app (Android 7.0 and newer). It has all 271 products with photos and prices, sorted into categories, with a running total, a basket that's remembered between uses, Copy list, and **Export PDF**.

Export PDF saves the list to your phone's **Downloads** folder (on Android 10 and newer) and opens the share sheet, so you can open it, print it, or send it on WhatsApp or by email.

## Get the APK: option A, GitHub (nothing to install)

1. Make a free account at github.com and create a new repository (it can be private).
2. On the repository page choose **Add file → Upload files**, drag in everything from this folder (including the hidden `.github` folder), then click **Commit changes**.
   * On some computers hidden folders don't show. If yours doesn't, create the file `.github/workflows/build-apk.yml` with **Add file → Create new file** and paste in that file's contents.
3. Open the **Actions** tab. The **Build APK** job starts on its own and takes about 3–5 minutes.
4. When it shows a green tick, open the **Releases** section on the right of the repository page and download `Shopper.apk`.

## Get the APK: option B, Android Studio

1. Install Android Studio from developer.android.com/studio.
2. Choose **File → Open** and select this folder. Wait for "Gradle sync" to finish.
3. Choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**, then click **locate** in the pop-up.

## Install it on your phone

Copy `Shopper.apk` to the phone and tap it. Android will ask you to allow installs from that app (Files, Chrome or WhatsApp): allow it, then tap **Install**.

This APK is signed with a development key. That's fine for installing it yourself, but you'll need your own signing key before putting it on the Google Play Store.

## Changing products or prices

All products, images and prices are inside `app/src/main/assets/index.html`. Replace that file and rebuild.
