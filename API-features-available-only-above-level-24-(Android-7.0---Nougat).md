# API features available only above API 24

## API 26 (Android 8.0 Oreo)

* [Autosizing `TextView`s](https://developer.android.com/guide/topics/ui/look-and-feel/autosizing-textview) (use [`app:autoSizeTextType`](https://developer.android.com/guide/topics/ui/look-and-feel/autosizing-textview#using-support-library) from support library instead)
* Justifying `TextView`s using `android:justificationMode="inter_word"`
* [Adaptive icons](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive)
* Energy profiler in [Profiler](https://developer.android.com/studio/profile/android-profiler)
* A lot of convenience functions in the [Color](https://developer.android.com/reference/android/graphics/Color.html#color-instances) class
* [Year.now.getValue()](https://developer.android.com/reference/java/time/Year), ported directly from Java 1.8 as an improvement over [Calendar](https://stackoverflow.com/a/46566610/12367873)
  * [Do I have to update copyright year annually?](https://www.reddit.com/r/Entrepreneur/comments/7n5igv/comment/drzlk85/?utm_source=share&utm_medium=web2x&context=3) Better from a UX perspective? But it would be harder to automate the update of the copyright year (range) in the GitHub README than in the app.

## API 29 (Android 10 Q)

* [`ID_NULL`](https://developer.android.com/reference/android/content/res/Resources#ID_NULL) (use `ResourcesCompat.ID_NULL` instead)

# `minSdkVersion` of dependencies

Your app’s `minSdkVersion` must be at least as high as your dependencies’ `minSdkVersion`! _[(Source)](https://medium.com/androiddevelopers/picking-your-compilesdkversion-minsdkversion-targetsdkversion-a098a0341ebd)_

As of Dec 2025:
* Material: [API 23 (Android 6 Marshmallow)](https://github.com/material-components/material-components-android/blob/master/build.gradle)
* Media3: [API 23 (Android 6 Marshmallow)](https://github.com/androidx/media/blob/release/constants.gradle)
* LeakCanary: [API 14 (Android 4.0 Ice Cream Sandwich)](https://github.com/square/leakcanary/blob/main/gradle/libs.versions.toml)

As of Aug 2024:
* Material: [API 21 (Android 5.0 Lollipop)](https://github.com/material-components/material-components-android/blob/master/build.gradle)
* Media3: [API 19 (Android 4.4 KitKat)](https://github.com/androidx/media/blob/release/constants.gradle)
* LeakCanary: [API 14 (Android 4.0 Ice Cream Sandwich)](https://github.com/square/leakcanary/blob/main/build.gradle)

As of Jan 2023:
* Material: [API 14 (Android 4.0 Ice Cream Sandwich)](https://github.com/material-components/material-components-android/blob/master/build.gradle)
* ExoPlayer: [API 16 (Android 4.1 Jelly Bean)](https://github.com/google/ExoPlayer/blob/release-v2/constants.gradle)
* Open Source Software Licenses: [not applicable](https://github.com/google/play-services-plugins/blob/master/oss-licenses-plugin/build.gradle)
* LeakCanary: [API 14 (Android 4.0 Ice Cream Sandwich)](https://github.com/square/leakcanary/blob/main/build.gradle)

# Android distribution chart

## Dec 2025

![](https://github.com/liweiyap/narradir-android/blob/main/assets-github/android-distribution-chart-2025-12.png)

## Aug 2024

![](https://github.com/liweiyap/narradir-android/blob/main/assets-github/android-distribution-chart-2024-08.png)

## Aug 2022

![](https://github.com/liweiyap/narradir-android/blob/main/assets-github/android-distribution-chart-2022-08.png)

## [Nov 2021](https://www.androidpolice.com/googles-latest-android-version-distribution-numbers-show-11-in-dead-heat-with-10/)

![](https://github.com/liweiyap/narradir-android/blob/main/assets-github/android-distribution-chart-2021-11.png)

_(To download, open Android Studio > 'Create New Project' Wizard > choose any Activity > Help me choose minimum SDK.)_