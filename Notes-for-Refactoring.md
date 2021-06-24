# Refactoring Considerations

See [here](https://github.com/liweiyap/narradir-android/blob/main/assets-github/refactoring-notes.pdf).

## Updates (23/06/2021)

* Managed to do major refactoring; see commits [41f10e6](https://github.com/liweiyap/narradir-android/commit/41f10e62c735042e270e1c28d7dd1b9aeee8098f) and [8407598](https://github.com/liweiyap/narradir-android/commit/840759837e5dc81b6b4527f550b0b074c7787211). The only function left unrefactored is `addSoundToPlayOnButtonClick()`.
* If we wish to refactor [`SettingsBackgroundActivity`](https://github.com/liweiyap/narradir-android/blob/main/app/src/main/java/com/liweiyap/narradir/SettingsBackgroundActivity.java), we should note the left and right panels must be in the same control group because the long click of the buttons in the left panel requires the value of the volume from the right panel. If the right panel is too simple to require refactoring, then we have to refactor the left panel alone, but it is impossible to do so as the left panel cannot be separated from the right panel.