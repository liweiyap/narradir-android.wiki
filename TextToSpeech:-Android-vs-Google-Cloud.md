# TextToSpeech

## Android

### Simple example of how to use Android Studio's built-in [`TextToSpeech`](https://developer.android.com/reference/android/speech/tts/TextToSpeech)

```
private TextToSpeech tts;

/* ... */

tts = new TextToSpeech(this, new TextToSpeech.OnInitListener() {
    @Override
    public void onInit(int status) {
        if (status == TextToSpeech.SUCCESS) {
            String text = "Hello world";
            tts.setLanguage(Locale.US);
            tts.speak(text, TextToSpeech.QUEUE_ADD, null, null);
        }
    }
});
```

### Customising the voice

#### Switching the gender

```
Set<String> features = new HashSet<>();
features.add("male");
Voice voice = new Voice("en-us-x-sfg#male_2-local", new Locale("en","US"), 400, 200, true, features);
tts.setVoice(voice);
```

#### Downloading more `TextToSpeech` data from Google

```
if (!isGoogleTTSInstalled()) {
    installGoogleTTS();
} else {
    openTTSSettingsToInstallUnsupportedLanguage();
}

createGoogleTTS();
```

with the function definitions below:
```
private boolean isGoogleTTSInstalled() {
    Intent ttsIntent = new Intent();
    ttsIntent.setAction(TextToSpeech.Engine.ACTION_CHECK_TTS_DATA);
    PackageManager pm = this.getPackageManager();
    List<ResolveInfo> listOfInstalledTTSInfo = pm.queryIntentActivities(ttsIntent, PackageManager.GET_META_DATA);
    for (ResolveInfo r : listOfInstalledTTSInfo) {
        String engineName = r.activityInfo.applicationInfo.packageName;
        if (engineName.equals("com.google.android.tts")) {
            return true;
        }
    }
    return false;
}

private void installGoogleTTS() {
    Intent goToMarket = new Intent(Intent.ACTION_VIEW).setData(Uri.parse("market://details?id=com.google.android.tts"));
    startActivity(goToMarket);
}

// use this if attempting to speak in foreign locale results in onError() being called by your UtteranceProgressListener.
private void openTTSSettingsToInstallUnsupportedLanguage() {
    Intent intent = new Intent();
    intent.setAction("com.android.settings.TTS_SETTINGS");
    intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
    startActivity(intent);
}

private void createGoogleTTS() {
    tts = new TextToSpeech(this, new TextToSpeech.OnInitListener() {
        @Override
        public void onInit(int status) {
            if (status == TextToSpeech.SUCCESS) {
                /* ... */
            }
        }
    }, "com.google.android.tts");
}
```

### Difficulties

#### Prior assumption: user of Android device is already using Google TextToSpeech

For example, in the settings (Language & Input > Text-to-Speech output) of my own Samsung phone, I'm actually using Samsung Text-to-speech. Trying to switch the gender like [above](#switching-the-gender) would not work.

Whilst in the app we could get the phone to install Text-to-Speech data, this poses the following difficulties:

* The app will not be completely self-contained.
* The user relies on Internet access to install Text-to-Speech data.

#### Checking if a voice is actually available on the Android device

```
Set<Voice> availableVoices = textToSpeechSystem.getVoices();
List<Locale> availableLocales = Arrays.asList(Locale.getAvailableLocales());

for (Voice voice : availableVoices) {
    if ( (voice.getLocale().getLanguage().equals(Locale.getDefault().getLanguage())) &&
         (availableLocales.contains(voice.getLocale())) &&
         (!voice.isNetworkConnectionRequired()) &&
         (tts.isLanguageAvailable(voice.getLocale()) != TextToSpeech.LANG_MISSING_DATA) &&
         (tts.isLanguageAvailable(voice.getLocale()) != TextToSpeech.LANG_NOT_SUPPORTED) &&
         (!voice.getFeatures().contains(TextToSpeech.Engine.KEY_FEATURE_NOT_INSTALLED)) ) {
        /* ... */
    }
}
```

### Sources

* https://stackoverflow.com/questions/9815245/android-text-to-speech-male-voice
* https://stackoverflow.com/questions/15052999/how-to-install-specific-tts-engine-programmatically-in-android
* https://stackoverflow.com/questions/17914297/changing-the-default-voice-of-androids-text-to-speech
* https://stackoverflow.com/questions/29715069/change-voice-style-by-using-setvoiceandroid-speech-tts-voice/48772141
* https://stackoverflow.com/questions/36681232/android-tts-male-voices
* https://stackoverflow.com/questions/53910128/how-can-i-use-japanese-google-tts-engine-in-my-android-app-without-change-any-de
* https://stackoverflow.com/questions/30828560/android-texttospeech-switching-between-male-and-female-voices
* https://stackoverflow.com/questions/45831947/custom-voice-for-texttospeech-android
* https://stackoverflow.com/questions/53700376/install-tts-voice-data-in-real-time-android

## Google Cloud

What if we use the Google Cloud synthesizers to pre-record an audio file with the text we want for playback? I believe this could improve the speed/performance of the app.

### Resources for Google Cloud

* [Available voices](https://cloud.google.com/text-to-speech/docs/voices)
* [Pricing](https://cloud.google.com/text-to-speech/pricing)
* [Installation of Google Cloud SDK](https://cloud.google.com/sdk/docs/install)
* [Usage of Google Cloud synthesizer on command line](https://cloud.google.com/text-to-speech/docs/quickstart-protocol)

### Sample code using Android Studio's built-in [`MediaPlayer`](https://developer.android.com/reference/android/media/MediaPlayer)

* https://stackoverflow.com/questions/5466882/play-mp3-file-from-raw-resource-on-click-of-a-textview

### Final texts used (note the punctuation, which we manipulate to create distinct pauses):

`introsegment0nooberon.mp3`:
> Everyone. Close your eyes, and extend your hand into a fist in front of you. Minions of Mordred. Open your eyes, and look around, so that you know all agents of Evil.

`introsegment0withoberon.mp3`:
> Everyone. Close your eyes, and extend your hand into a fist in front of you. Minions of Mordred. Except Oberon. Open your eyes, and look around, so that you know all agents of Evil.

`introsegment1nomordred.mp3`:
> Minions of Mordred. Close your eyes. Minions of Mordred. Keep your eyes closed, and extend your thumb, so that Merlin will know of you. Merlin. Open your eyes, and see the agents of Evil.

`introsegment1withmordred.mp3`:
> Minions of Mordred. Close your eyes. Minions of Mordred. Except Mordred himself. Keep your eyes closed, and extend your thumb, so that Merlin will know of you. Merlin. Open your eyes, and see the agents of Evil.

`introsegment2nopercival.mp3`:
> Minions of Mordred. Put your thumbs down, and re-form your hand into a fist. Merlin. Close your eyes. Everyone. Wake up.

`introsegment2withpercivalnomorgana.mp3`:
> Minions of Mordred. Put your thumbs down, and re-form your hand into a fist. Merlin. Close your eyes. Merlin. Keep your eyes closed, and extend your thumb, so that Percival will know of you. Percival. Open your eyes, and see Merlin.

`introsegment2withpercivalwithmorgana.mp3`
> Minions of Mordred. Put your thumbs down, and re-form your hand into a fist. Merlin. Close your eyes. Merlin and Morgana. Keep your eyes closed, and extend your thumb, so that Percival will know of you. Percival. Open your eyes, and see Merlin and Morgana.

`introsegment3withpercivalnomorgana.mp3`
> Merlin. Put your thumb down, and re-form your hand into a fist. Percival. Close your eyes. Everyone. Wake up.

`introsegment3withpercivalwithmorgana.mp3`
> Merlin and Morgana. Put your thumbs down, and re-form your hand into a fist. Percival. Close your eyes. Everyone. Wake up.