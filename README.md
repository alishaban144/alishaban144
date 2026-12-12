# Ali Shaaban

I build Android apps and backend services. My main project is a media player you can ask about the scene you’re watching. I also work as a web analyst and study Digital Transformation (MSc) at FH Dortmund.

## [Aliflix](https://github.com/alishaban144/aliflix-android#readme)

I built the player with Kotlin, Jetpack Compose and Media3. Its TypeScript backend runs on Cloudflare Workers.

- **Voice assistant.** Rewind from 2:30 to 0:45 and ask Talk, “What caused this?” The [dialogue sent to Gemini](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/testMobile/java/com/aliflix/app/talk/TalkEpisodeMemoryTest.kt#L159-L165) stops at 0:45.
- **Subtitle sync.** Aliflix matches subtitles to speech detected on the phone. It [sets two scenes aside to verify large corrections](https://github.com/alishaban144/alishaban144/blob/main/notes/subtitle-sync.md).

I use Codex to explore fixes and write regression tests. I check playback on a Pixel 7a. [GitHub Actions](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/.github/workflows/mobile-release.yml) runs the tests, signs the app and publishes releases.

## Other projects

**[Park and Charge](https://github.com/usmanrangrez/ParkandCharge)** · I built the [user service](https://github.com/usmanrangrez/ParkandCharge/tree/main/user-service) for our team’s EV charging platform with Node.js, Express and PostgreSQL. I also [added a recovery step](https://github.com/usmanrangrez/ParkandCharge/commit/7697287221c425a302c9a4bb28c79fd728efdd4f) to release a reserved slot if the booking fails to save.

**[Lift](https://github.com/alishaban144/lift-android)** · A custom Android audio dial in Java that [screen reader users can adjust](https://github.com/alishaban144/lift-android/blob/main/app/src/main/java/app/lift/audio/GainBezel.java#L169-L188).

**[Yerba Vibe](https://github.com/alishaban144/mate-new)** · Switching to Arabic in my Vue café app changes the page direction and requests the Arabic menu over GraphQL.

## Data and research

Since 2021, I’ve analysed site traffic and campaign performance for *I Believe in Science*. I check unusual patterns in Google Analytics and turn the findings into recommendations for the team.

For a systematic review of sustainability and digital transformation in project-based work, I searched the literature, screened papers and synthesised the findings.
