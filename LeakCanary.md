# Known third-party library leaks detected by LeakCanary

## `SemEmergencyManager` _(Samsung)_

* Observed on: Android 7, Samsung.
* `SemEmergencyManager` is a static singleton that leaks a `DecorContext`.
* [Issue](https://github.com/square/leakcanary/issues/762)
* [Fix](https://gist.github.com/jankovd/a210460b814c04d500eb12025902d60d)

## `core.java.android.animation.AnimationHandler.mAnimatorRequestors` _(Google)_

* Observed on: Android 13.
* `AnimationHandler` is a singleton holding an activity `ViewRootImpl` requestor after the activity has been destroyed.
* [Issue](https://github.com/square/leakcanary/issues/2438)
* [Issue Tracker](https://issuetracker.google.com/issues/258534826)