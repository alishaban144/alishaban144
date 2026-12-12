# Why *Paddington* is in my *Interstellar* test

In a [regression test](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L44-L50), I gave *Paddington* a perfect rating, a million votes and the same genres as *Interstellar*. I even put Matthew McConaughey in the cast. The plot is still about a bear moving to London.

The model rejects the match. If all I know is that you liked *Interstellar*, those extra similarities tell me very little about whether you’ll like *Paddington*.

## What counts as a match?

For each title in [Aliflix](https://github.com/alishaban144/aliflix-android#readme), I compare its story and credits with those of individual films you liked or played. The [Kotlin model](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/main/java/com/aliflix/app/recommendation/MobileTasteModel.kt#L115-L139) first looks for a shared story concept, a specific keyword or a director. Genre and cast can strengthen a match once it has that evidence.

In the [test descriptions](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L12-L18), *The Martian* and *Interstellar* share themes of space travel and survival. Here’s what happens when I change the viewer’s library and leave both films alone.

| Your library | Label for *The Martian* |
| --- | --- |
| Played *Interstellar* | Related |
| Liked *Interstellar* | Good match |
| Liked *Interstellar*, *The Shining* and *Paddington* | Good match |

A play gets [45% of the weight of a like](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/main/java/com/aliflix/app/recommendation/MobileTasteModel.kt#L141-L154). I keep the strongest comparison so a new interest in horror doesn’t water down an existing taste for science fiction.

The [test for mixed interests](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L38-L43) checks the exact score as well as the label. That catches a regression even when the score drops too little to change the label.

[Watch history vs. likes](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L59-L65) · [Ranking across genres](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L80-L85) · [Match labels](https://github.com/alishaban144/aliflix-android/blob/v3.1.234/app/src/test/java/com/aliflix/app/recommendation/MobileTasteModelTest.kt#L92-L97)
