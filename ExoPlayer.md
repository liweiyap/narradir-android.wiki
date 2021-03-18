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

* [Documentation](https://exoplayer.dev/)
* https://stackoverflow.com/questions/59439625/how-to-implement-exoplayer-2-11-1-in-android
* https://stackoverflow.com/questions/55632550/exoplayer-not-playing-videos-from-raw-folder-in-kitkat
* https://github.com/google/ExoPlayer/issues/6589#issuecomment-549864783

## Update:

I have something like this:
```
final Iterator<Integer> iter = introSegmentArrayList.iterator();
ConcatenatingMediaSource introPlaylist = new ConcatenatingMediaSource();
RawResourceDataSource rawResourceDataSource = new RawResourceDataSource(this);
MediaSourceFactory mediaSourceFactory;
while (iter.hasNext())
{
    try
    {
        DataSpec dataSpec = new DataSpec(RawResourceDataSource.buildRawResourceUri(iter.next()));
        rawResourceDataSource.open(dataSpec);
        MediaItem mediaItem = MediaItem.fromUri(rawResourceDataSource.getUri());
        mediaSourceFactory = new DefaultMediaSourceFactory(this);
        ProgressiveMediaSource mediaSource = (ProgressiveMediaSource) mediaSourceFactory.createMediaSource(mediaItem);
        introPlaylist.addMediaSource(mediaSource);
        SilenceMediaSource silence = new SilenceMediaSource(mPauseDurationInMilliSecs * 1000);
        introPlaylist.addMediaSource(silence);
    }
    catch (RawResourceDataSource.RawResourceDataSourceException e)
    {
        e.printStackTrace();
    }
}

try
{
    DataSpec dataSpec = new DataSpec(RawResourceDataSource.buildRawResourceUri(R.raw.backgroundsoftrock));
    rawResourceDataSource.open(dataSpec);
}
catch (RawResourceDataSource.RawResourceDataSourceException e)
{
    e.printStackTrace();
}
MediaItem mediaItem = MediaItem.fromUri(rawResourceDataSource.getUri());
mediaSourceFactory = new DefaultMediaSourceFactory(this);
ProgressiveMediaSource mediaSource = (ProgressiveMediaSource) mediaSourceFactory.createMediaSource(mediaItem);

MergingMediaSource mergingMediaSource = new MergingMediaSource(true, true, mediaSource, introPlaylist);
SimpleExoPlayer exoPlayer = new SimpleExoPlayer.Builder(this).build();
exoPlayer.addMediaSource(mergingMediaSource);
exoPlayer.prepare();
exoPlayer.play();
```

but I keep getting an [MergingMediaSource.IllegalMergeException](https://exoplayer.dev/doc/reference/com/google/android/exoplayer2/source/MergingMediaSource.IllegalMergeException.html). And when, instead of creating a `MergingMediaSource`, I use two separate `ExoPlayer` instances, one for the `ConcatenatingMediaSource` and the other for the background music, I get the same problem as before.

Could also try `TrackSelector`

## Other alternatives

Android has other in-built classes: `SoundPool`, `AudioTrack`. For comparison: see [here](https://stackoverflow.com/questions/13527134/audiotrack-soundpool-or-mediaplayer-which-should-i-use).