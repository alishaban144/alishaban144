# When should a player leave subtitles alone?

Suppose a film is missing eight seconds of footage halfway through. Moving every subtitle eight seconds earlier would fix the ending and break the opening.

In [Aliflix](https://github.com/alishaban144/aliflix-android#readme), I compare the timing of speech and silence with the start and end of subtitle cues. The pauses give me a way to line up English dialogue with Arabic subtitles without translating either one.

## Checking the fit

When the player [widens the search](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/player/NativePlayerActivity.kt#L3261-L3280), it needs at least five usable audio samples spanning 90 seconds or more. It [sets aside the first and last samples](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/player/SubtitleAudioSyncEngine.kt#L177-L189). From the rest, it estimates both the initial offset and how much the timing drifts over the film.

The player tests that estimate on the two samples it held back. [Both must agree](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/player/SubtitleAudioSyncEngine.kt#L1237-L1249). If either fails, the player discards that correction.

## A test you can run

The [regression test](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/testMobile/java/com/aliflix/app/player/SubtitleAudioSyncEngineTest.kt#L73-L88) uses six [synthetic speech samples](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/testMobile/java/com/aliflix/app/player/SubtitleAudioSyncEngineTest.kt#L17-L56), each 22 seconds long. It runs the same checks with offsets of −57.35 and +44.65 seconds.

| Input | Expected result |
| --- | --- |
| All six samples share one offset | Recover it within 150 ms |
| Only the last sample shifts by another 8 seconds | No correction |
| Only four samples are available | No correction |

In the second case, the four samples used to fit the timing haven’t changed at all. The mismatch only shows up when the player checks the final scene.

With the [Android build tools installed](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/docs/DEVELOPMENT.md#android), run this in PowerShell from the root of [Aliflix v3.1.234](https://github.com/alishaban144/aliflix-android/tree/v3.1.234).

```powershell
.\gradlew.bat `
  :app:testMobileDebugUnitTest `
  --tests '*aLargeOffsetNeeds*'
```
