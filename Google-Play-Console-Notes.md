# Google Play Console

## Use custom peer groups for Android vitals

1. Go to the Google Play Console page for the developer, not for the app.
2. On the left hand side, go to Setup > Benchmarking.
3. Check the box.

_Note: To prevent developers from opting-in and out only to get other’s data without playing fair by sharing theirs, Google makes the data available for the entire month whenever you opt-in. [(Source)](https://phiture.com/asostack/new-play-console-features-at-google-i-o-2019-custom-peer-groups-new-rating-custom-store-listing-c6267c733ec5/)_

## No. of installs and updates per version of app

Left hand side > Production > Select version under the heading "Release dashboard" > Scroll all the way down.

## Uninstalls after install

See [above](#no-of-installs-and-updates-per-version-of-app).

## App signing key certificate & Upload key certificate

See instructions [here](https://support.google.com/googleplay/android-developer/answer/9842756#create&zippy=), especially the sections called **Create an upload key and update keystores** and **Lost or compromised upload key?**

## App Content - Ads

See [here](https://support.google.com/googleplay/android-developer/answer/9859455?visit_id=638150023738029343-2744699836&rd=1#ads):

You should answer "no" to having ads for purposes of the "Contains ads" label if you only cross-promote your other apps in the following ways:
* The app displays a More Apps* section in the main menu leading a user to your other apps
* The More Apps* option does not interfere with gameplay
* The More Apps* option does not confuse the user by embedding itself within the gameplay

*Other acceptable substitutions for More Apps include _More Games_, _More to Explore_, _Full Version_, _More_, _About Us_, or your Developer Icon.

## Total Store Listing Acquisitions

As of late 2025, it has become significantly more difficult to navigate to/locate this metric.

Left hand side > Grow Users > Store Performance > Listing Conversion Analysis > Configure by acquisitions, view by store listing, export report

## Target age

Left hand side > Monitor and improve > Policy and programmes > App content > Target audience and content

## Age signals

Go to https://play.google.com/console/u/1/developers/<YOUR_DEVELOPER_ID>/app/<YOUR_APP_ID>/age-signals

On 181126, entered minimal age as 13. Can change again in 1 year.

I set only 1 minimal age.
* A 0 to 12 year old will return `ageLower = 0` and `ageUpper = 12`.
* A 13+ year old will return `ageLower = 13`.
