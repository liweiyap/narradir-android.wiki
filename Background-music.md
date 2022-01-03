# Royalty-free background music

## Sources

### YouTube Audio Library

To access, go to YouTube, and on the left hand side, click on `Your videos`.

The Terms of Service state:
> You're free to use this audio track in any of your videos, including videos that you monetise. No attribution is required.
> YouTube may credit the artist and link the Audio Library from your video.
> You may not make available, distribute or perform the music files from this library separately from videos and other content into which you have incorporated these music files (e.g. standalone distribution of these files is not permitted).

Furthermore, the [Terms and Conditions](https://www.youtube.com/channel/UCBjfXxHdjTdSOZ3fGqt_i-w/about) state:
> Music from this library is intended solely for use by you in videos and other content that you create.

### AudioJungle by Envato

#### [Licences](https://audiojungle.net/licenses/sound_effects?license=audio_sfx_media_single)

* [SFX (Single-Use) Licence](https://audiojungle.net/licenses/terms/audio_sfx_media_single)
* [SFX (Multi-Use) Licence](https://audiojungle.net/licenses/terms/audio_sfx_media_multi)

Both types of licences state:
> You can’t re-distribute the Item as a sound effect, as stock, in a tool or template, or with source files. You can’t do this with an Item either on its own or bundled with other items, even if you modify the Item. You also can’t re-distribute the Item as-is or with superficial modifications.

### [MikS Music](https://www.miksmusic.com/about/)

Just FYI. This source has more to do with music than with sound effects (although there are sound effects indeed). However, I can't seem to find any war-themed music in the mould of _Two Steps From Hell_. It's also a little expensive.

The [licensing agreement](https://www.miksmusic.com/royalty-free-music-license/) states:
> The license expressly forbids resale, re-licensing, or other distribution of my music, either as is, or any modification thereof.

### [EpidemicSound](https://www.epidemicsound.com/)

This source came up in my original search on Google, but unfortunately seems to be quite limited.

### [SoundBible](https://soundbible.com/about.php)

All free!! (The section on open-source considerations does not apply.) Use mobile phone rather than laptop to download.

## Open-Source considerations

The fact that distribution of royalty-free music/sound effects is largely illegal/forbidden is problematic, because this repository is open-sourced. There are two ways to get around this issue:

1. Make the repository private.
2. Put the royalty-free music/sound effects in the `.gitignore` file. This means that anybody who clones this repository will definitely **not** be able to build it without first removing all ID references to the royalty-free music/sound effects. We would have to tell people so in the README.

## Audio samples that might be of interest

### Wolves howling

* [AudioJungle](https://audiojungle.net/item/wolf-howl-bay/27486361): US$3 for single-use licence, US$6 for multi-use licence.
* [SoundBible - many wolves](https://soundbible.com/278-Many-Wolves-Howling.html)
* [SoundBible - several wolves](https://soundbible.com/277-Medium-Pack-Of-Wolves-Howling.html)

### Crickets

* [AudioJungle](https://audiojungle.net/item/crickets/30924369): US$3 for single-use licence, US$9 for multi-use licence.
* [SoundBible](https://soundbible.com/2083-Crickets-Chirping-At-Night.html)

### Cards

* YouTube: search for `Card Dealing`
* [AudioJungle](https://audiojungle.net/item/cards-flips/30291848): US$1 for single-use licence, US$4 for multi-use licence.

### Upbeat

* YouTube: search for `Vacation Song` (genre: Country and Folk; mood: Happy; Artist: Reed Mathis; Duration: 2:36)

### Disco

* YouTube: search for `Outlaw's Farewell (part II)` (genre: Country and Folk; mood: Calm; Artist: Reed Mathis; Duration: 2:37)

### Rock

* YouTube: search for `Valley of Spies` (genre: Rock; mood: Dark; Artist: The Whole Other; Duration: 3:43)

### Pop

* YouTube: search for `Easy Lemon 30 Second` (genre: Pop; mood: Bright; Artist: Kevin MacLeod; Duration: 0:31; **Attribution Req'd**)
* YouTube: search for `Atlantean Twilight` (genre: Pop; mood: Calm; Artist: Kevin MacLeod; Duration: 2:51; **Attribution Req'd**)

### Dramatic

* YouTube: search for `Mechanolith` (genre: Cinematic; mood: Dramatic; Artist: Kevin MacLeod; Duration: 0:55; **Attribution Req'd**)
* YouTube: search for `TV Drama Version 1` (genre: Rock; mood: Dramatic; Artist: Audionautix; Duration: 0:55; **Attribution Req'd**)
* YouTube: search for `Away` (genre: Ambient; mood: Dark; Artist: Patrick Patrikios; Duration: 2:34)

### Fantasy

* YouTube: search for `Yonder Hill and Dale` (genre: Cinematic; mood: Dramatic; Artist: Aaron Kenny; Duration: 1:51)
* YouTube: search for `Saving the World` (genre: Cinematic; mood: Inspirational; Artist: Aaron Kenny; Duration: 1:57)
* YouTube: search for `When Gods Pontificate` (genre: Cinematic; mood: Dark; Artist: Dan Bodan; Duration: 2:12)
* YouTube: search for `Échappé` (genre: Cinematic; mood: Dramatic; Artist: Dan Bodan; Duration: 2:40)

### Horror

* YouTube: search for `Classic Horror 1 - Dark World` (genre: Cinematic; mood: Dark; Artist: Kevin MacLeod; Duration: 1:30; **Attribution Req'd**)

### Spaghetti

* YouTube: search for `Shine Your Little Light` (genre: Jazz and Blues; mood: Bright; Artist: Mini Vandals; Duration: 1:40)

### Tense

* YouTube: search for `A Singular Perversion - Darkness` (genre: Ambient; mood: Dark; Artist: Kevin MacLeod; Duration: 0:56; **Attribution Req'd**)

### Southern Rock

* YouTube: search for `Willy's Sunny Side` (genre: Country and Folk; mood: Inspirational; Artist: The Whole Other; Duration: 2:15)

## Usage in code

### Notes from StackOverflow

* https://stackoverflow.com/questions/26379441/playing-multiple-songs-with-mediaplayer-at-the-same-time-only-one-is-really-pla
* https://stackoverflow.com/questions/11025515/play-two-mp3-song-at-the-same-time
* https://stackoverflow.com/questions/5215459/android-mediaplayer-setvolume-function
* https://stackoverflow.com/questions/17917994/how-to-play-audio-continuously-while-orientation-changes-in-android
* https://stackoverflow.com/a/23856215/12367873
* https://medium.com/androiddevelopers/deep-dive-mediaplayer-best-practices-feb4d15a66f5
* https://stackoverflow.com/a/20111291/12367873

## Update: final sounds

After taking into consideration our [conclusions](https://github.com/liweiyap/narradir-android/wiki/ExoPlayer#breakthrough) with `ExoPlayer`, below are the sounds we intend to use for our app:

* Cards _(YouTube Audio Library)_; trimmed to 10 s
* Wolves _[(SoundBible)](https://soundbible.com/277-Medium-Pack-Of-Wolves-Howling.html)_: Public Domain, from fws.gov; trimmed to 8 s
* Crickets _[(SoundBible)](https://soundbible.com/295-Summer-Crickets-Chirping.html)_: Personal Use Only, from Unknown; trimmed to 10 s
* Rain _[(SoundBible)](https://soundbible.com/2065-Rain-Inside-House.html)_: Attribution 3.0, from Mark DiAngelo; trimmed to 19 s
* Rainforest _[(SoundBible)](https://soundbible.com/1818-Rainforest-Ambience.html)_: Public Domain, from glorysunz; trimmed to 18 s
* Rainstorm _[(SoundBible)](https://soundbible.com/907-Distant-Thunder.html)_:  Attribution 3.0, from Mike Koenig; trimmed to 16 s
* Fireplace _[(SoundBible)](https://soundbible.com/2178-Crackling-Fireplace.html)_:  Attribution 3.0, from Daniel Simion; trimmed to 13 s

The [Creative Commons Attribution 3.0 License](https://html5up.net/license#:~:text=All%20of%20the%20site%20templates,Change%20them%20however%20you%20like) means that I can use a given file for personal stuff as well as for commercial stuff, and even change it however I like, but I need to give the owner credit.

Note: It seems that the 32-bit emulator still has problems with the Rain and Rainforest sounds. I'm prepared to let this issue be (and not fix it).