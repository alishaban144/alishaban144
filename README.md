# Ali Shaaban

I’m a software developer and web analyst in Dortmund. I created **[Aliflix](https://github.com/alishaban144/aliflix-android#readme)**, an Android streaming app with on-device recommendations, a live AI voice assistant and watch parties that work across different video sources.

[![Watch the 35-second Aliflix demo. Two Android screens show an episode of Dark and live film recommendations.](https://raw.githubusercontent.com/alishaban144/aliflix-android/v3.1.234/docs/readme/aliflix.webp)](https://cdn.jsdelivr.net/gh/alishaban144/aliflix-android@v3.1.234/docs/readme/aliflix.mp4)

<p align="center">
  <a href="https://github.com/alishaban144/aliflix-android/tree/v3.1.234">Source code</a> &nbsp;·&nbsp;
  <a href="https://github.com/alishaban144/aliflix-android/blob/v3.1.234/docs/ARCHITECTURE.md">Architecture</a> &nbsp;·&nbsp;
  <a href="https://github.com/alishaban144/aliflix-android/releases/latest">Latest release</a>
</p>

I design and build the app with Kotlin, Jetpack Compose and Media3. I run the TypeScript backend on Cloudflare Workers. Durable Objects let Talk [finish planning a double feature](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/androidTestMobile/java/com/aliflix/app/talk/TalkAgentGoalDeviceTest.kt#L13-L37) even after the voice session ends.

**Recommendations.** Liking *The Shining* shouldn’t make *The Martian* a worse match for someone who loves *Interstellar*. I designed the [matching model](https://github.com/alishaban144/alishaban144/blob/main/notes/personal-matching.md) to keep those interests separate.

**Talk.** When someone interrupts with “save the second one,” the app has to know which film they mean. I use [one catalogue ID](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/recommendation-worker/test/talk-grounding.test.ts#L23-L44) for the spoken recommendation, the poster and the follow-up action. During playback, Talk uses [frames, audio and earlier dialogue](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/player/PlayerSceneMemory.kt#L226-L254) to explain a scene.

**Audio and subtitles.** Aliflix can pair one release’s picture with another’s soundtrack. It [compares frames across the film](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/player/CompanionTracks.kt#L48-L83) to check that both use the same cut. The [subtitle engine](https://github.com/alishaban144/alishaban144/blob/main/notes/subtitle-sync.md) aligns subtitles to speech on the phone, even across languages.

**Watch Together.** Viewers share a clock and keep their own streams and subtitles. If you fall 900 ms behind, [playback speeds up to 1.03×](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/mobile/java/com/aliflix/app/party/WatchPartyClient.kt#L65-L72) to catch up without skipping dialogue.

<details>
<summary>How I test and release Aliflix</summary>

I use Codex to explore edge cases and write regression tests. For Talk, I check [which dialogue Gemini Live receives after a rewind](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/testMobile/java/com/aliflix/app/talk/TalkEpisodeMemoryTest.kt#L159-L165) and [whether repeating a voice command changes the result](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/testMobile/java/com/aliflix/app/talk/TalkNativeActionsTest.kt#L41-L60).

I check playback on a Pixel 7a. The [voice control tests](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/recommendation-worker/test/talk-orchestrator.test.ts#L14-L23) cover commands that depend on each other, like switching the dub before syncing subtitles. [GitHub Actions](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/.github/workflows/mobile-release.yml) runs the Android and Worker tests, builds the signed APK and verifies it before publication.

</details>

## Beyond Aliflix

For [**Park and Charge**](https://github.com/usmanrangrez/ParkandCharge), our team’s EV charging platform, I built the [user service](https://github.com/usmanrangrez/ParkandCharge/tree/main/user-service) with Node.js, Express and PostgreSQL. I also [added a recovery step](https://github.com/usmanrangrez/ParkandCharge/commit/7697287221c425a302c9a4bb28c79fd728efdd4f) to release a charging slot if the booking fails to save.

Since 2021, I’ve used Google Analytics to evaluate campaigns for *I Believe in Science*. At FH Dortmund, I’m studying Digital Transformation (MSc) and have conducted a systematic review of sustainability in project-based work.

[**Lift**](https://github.com/alishaban144/lift-android/blob/main/app/src/main/java/app/lift/audio/GainBezel.java#L169-L188) · Accessible Android audio controls in Java<br>
[**Yerba Vibe**](https://github.com/alishaban144/mate-new) · A café menu in Arabic, English and German with Vue and GraphQL
