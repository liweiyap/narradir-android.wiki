# Logcat

## [Regex for Logcat filter](https://developer.android.com/reference/java/util/regex/Pattern)

* `^(?!MediaPlayer)` returns all Log messages except those containing `MediaPlayer`. _[(Source)](https://stackoverflow.com/a/30294961/12367873)_

## [Priority of types of Log messages](https://developer.android.com/studio/debug/am-logcat#WriteLogs)

`Log.e` > `Log.w` > `Log.i` > `Log.d` > `Log.v` ( > `assert`)

* You should never compile verbose logs into your app, except during development.
* Debug logs are compiled in but stripped at runtime.
* Error, warning, and info logs are always kept.