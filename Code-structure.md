# Code structure

![](https://github.com/liweiyap/narradir-android/blob/main/assets-github/code-structure.jpg)

## Considerations

* `Activities` are pushed onto a stack when they are started/created, and popped from the same stack when they are finished/destroyed. We want to take advantage of this stack for the long-term ease of maintenance of the code.
  * When we navigate away from `SettingsHomeActivity` and the other individual Settings Activities, as well as `HelpActivity`, we want these to be popped, such that only the current Character Selection Activity remains on the stack (either `AvalonCharacterSelectionActivity` or `SecretHitlerCharacterSelectionActivity`).
  * The alternative to this would be to use [`intent.addFlags(Intent.FLAG_ACTIVITY_REORDER_TO_FRONT)`](https://stackoverflow.com/a/21571381/12367873) or [`intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)`](https://stackoverflow.com/a/10085298/12367873). However, this might create cycles of Activities / chains of events that are difficult to visualise or test.
* Both `AvalonCharacterSelectionActivity` and `SecretHitlerCharacterSelectionActivity` should share the same `SharedPreferences` object, from which preferences are loaded and to which preferences are saved.
* We have to name one of `AvalonCharacterSelectionActivity` and `SecretHitlerCharacterSelectionActivity` as the default (main) activity to be launched in [`AndroidManifest.xml`](https://github.com/liweiyap/narradir-android/blob/main/app/src/main/AndroidManifest.xml). By default, we launch `AvalonCharacterSelectionActivity`, but in the `onCreate()` method, if we know that the last active game was instead Secret Hitler, we should finish `AvalonCharacterSelectionActivity` and start `SecretHitlerCharacterSelectionActivity`.
  * Note that this arrangement makes it impractical to have a splash screen. However, in future, if we were to change the design of the code structure, then the notes for making a splash screen are found [elsewhere](https://github.com/liweiyap/narradir-android/wiki/Splash-screen) in this Wiki.