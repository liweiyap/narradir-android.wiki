# Splash screen

## New

Checked out the following in the [Android SplashScreen API](https://developer.android.com/develop/ui/views/launch/splash-screen) (>=31):
* `android:windowSplashScreenBackground` in XML; no drawable allowed, only a single opaque colour.
* `android:windowSplashScreenBrandingImage` in XML, _although the design guidelines recommend against using a branding image_.
* Exit animation; the default one feels a bit weird and unnecessary if the colour for `android:windowSplashScreenBackground` is `colorPrimary` rather than pitch-black.

**Conclusion: no plans to implement.**

## Old -- completely outdated

* https://medium.com/android-news/the-complete-android-splash-screen-guide-c7db82bce565