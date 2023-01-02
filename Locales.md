# Locales

## Literals in string resources

```kotlin
object LocaleHelper {
    // Taken from: https://stackoverflow.com/questions/9475589/how-to-get-string-from-different-locales-in-android
    //
    // Probably no need to set android.bundle.language.enableSplit to false in app/build.gradle? (https://developer.android.com/guide/app-bundle/configure-base#disable_config_apks)
    // Because if you try to use the locale for which there are no corresponding resources
    // (either within the app or system), then the default string resources (res/values/strings.xml) of the app will be utilized.
    // (https://stackoverflow.com/a/40986218/12367873)
    @JvmStatic
    fun getLocalizedResources(context: Context, desiredLocale: Locale): Resources {
        val customConfig = Configuration(context.resources.configuration)
        customConfig.setLocale(desiredLocale)
        return context.createConfigurationContext(customConfig).resources
    }

    @JvmStatic
    fun getLocalizedResources(context: Context): Resources {
        return getLocalizedResources(context, Locale.US)
    }
}
```

Usage:
```kotlin
mCurrentDisplayedIntroSegmentTextView.setText(LocaleHelper.getLocalizedResources(requireContext()).getQuantityString(R.plurals.pauseduration_text, (int) (viewModel.getPauseDurationInMilliSecs()/1000), viewModel.getPauseDurationInMilliSecs()/1000));
```

Links:
* https://stackoverflow.com/questions/9475589/how-to-get-string-from-different-locales-in-android
* https://developer.android.com/guide/app-bundle/configure-base#disable_config_apks _(App bundle)_
* https://stackoverflow.com/a/40986218/12367873

## Adding German to the app

See the following resources as well:
* https://developer.android.com/guide/app-bundle/configure-base#handling_language_changes _(App bundle)_
* https://developer.android.com/guide/playcore/feature-delivery/on-demand#lang_resources _(App bundle)_
* https://developer.android.com/guide/topics/resources/app-languages