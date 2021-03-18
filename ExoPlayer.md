# ExoPlayer

## Problems with Android's built-in MediaPlayer

Whilst it is possible to play multiple audio files with multiple `MediaPlayer` instances simultaneously (see commit [ace8314](https://github.com/liweiyap/narradir-android/commit/ace831468aefe7c7dc945dfdebac4dee0d845f56)), some devices have problems using multiple MediaPlayers at the same time. For example, the code up to commit [ace8314](https://github.com/liweiyap/narradir-android/commit/ace831468aefe7c7dc945dfdebac4dee0d845f56) works on my 64-bit phone (API 24) and my 64-bit emulator (API 30), but with my 32-bit emulator (API 30), every time `mIntroMediaPlayer::start()` is called, `mBackgroundMediaplayer` is temporarily disrupted until the end of the current segment of the introduction script being narrated. [Other people](https://stackoverflow.com/a/41363760/12367873) have faced this issue as well.

Thus, we could experiment with ExoPlayer and see if it helps solve this issue.

## General advantages of ExoPlayer

From [Google I/O 2017](https://www.youtube.com/watch?v=jAZn-J1I8Eg):

<p align="center">
  <img src="https://github.com/liweiyap/narradir-android/blob/main/assets-github/exoplayer-advantage1.png" width="600" />
  <br>
  <img src="https://github.com/liweiyap/narradir-android/blob/main/assets-github/exoplayer-advantage2.png" width="600" />
</p>

## Notes on using ExoPlayer

* https://stackoverflow.com/questions/59439625/how-to-implement-exoplayer-2-11-1-in-android
* https://stackoverflow.com/questions/55632550/exoplayer-not-playing-videos-from-raw-folder-in-kitkat