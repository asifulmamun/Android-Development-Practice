# Project analysis

Analysed 2026-12-19 at commit `0b25982`.

## What it is

A beginner Android practice app by Al Mamun (asifulmamun). Created in Android Studio on 2022-11-26 (wrapper timestamp) and pushed on 2022-12-05 in 3 commits ("practice", "button added", "Create README.md"). Gradle root project name is `app1`, app label `app1`.

## Contents

- 7 Activities, 7 layouts, 1 custom drawable (`radius_btn3bl_0_tr_0.xml`, a rounded button background), Material DayNight theme.
- Practice topics: click listeners (3 styles), string resources vs. `setText()`, ScrollView, selectable text, nested LinearLayout weights, color blocks.
- Tests are the Android Studio templates (`ExampleUnitTest`, `ExampleInstrumentedTest`).

## Findings

- No secrets, keys or `local.properties` committed.
- `ButtonWithListener` is the launcher; the other screens open only with `adb shell am start` (all are `exported="true"`).
- `activity_main.xml` and `activity_linear_color_divide_try.xml` are identical copies.
- String `click_here_03` reads "Click Here 02" (label typo for button 3).
- `about_1` repeats the same paragraph many times (filler for the ScrollView demo).
- In `ButtonWithListener`, button 1 uses the anonymous listener, button 2 the `this` listener, button 3 the XML `xmlButton` method; the commented-out lines show the alternatives.
- Part of `.idea/` is committed (IDE settings); harmless.
- Old toolchain (AGP 7.3.1, SDK 32); newer Android Studio may offer an upgrade assistant.

No app code was changed during this analysis.
