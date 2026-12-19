# Android-Development-Practice

A small Android Studio practice project (Java) for learning basic Android UI: TextViews, string resources, ScrollView, LinearLayout weights, color blocks and three ways of handling button clicks. Each lesson is a separate Activity in one app module.

- **Author:** Al Mamun ([@asifulmamun](https://github.com/asifulmamun))
- **Made:** project generated in Android Studio on 2022-11-26 (Gradle wrapper timestamp); committed to GitHub on 2022-12-05 (3 commits).
- **Status:** learning/practice code, not a production app.

## Screens (Activities)

| Activity | What it practises |
|---|---|
| `ButtonWithListener` (launcher) | Click handling: anonymous `OnClickListener`, `implements View.OnClickListener`, and `android:onClick` in XML; a click counter |
| `TextViewFromStringandJavaFile` | Text from `strings.xml` vs. `setText()` from Java |
| `TextViewCopyandHighlited` | Selectable / highlighted TextView text |
| `ScrollViewText` | Long text inside a `ScrollView` |
| `LinearRelativeLayoutTextViewWeightSum` | Nested `LinearLayout`s with `layout_weight` / `weightSum` (no RelativeLayout despite the name) |
| `LinearColorDivideTry` | Dividing the screen into color blocks with weights |
| `MainActivity` | Same color-block layout as `LinearColorDivideTry` |

## Tech

- Java 8 source level, Android Gradle Plugin 7.3.1, Gradle 7.4 (wrapper)
- `compileSdk` / `targetSdk` 32, `minSdk` 21
- AndroidX AppCompat, Material Components, ConstraintLayout
- Package / application ID: `info.asifulmamun.app1`

## Open and run

1. Install [Android Studio](https://developer.android.com/studio) (any version that supports AGP 7.3; JDK 11 or 17 as the Gradle JDK).
2. Clone the repo:
   ```bash
   git clone https://github.com/asifulmamun/Android-Development-Practice.git
   ```
3. In Android Studio choose **File > Open** and select the cloned folder. Let Gradle sync finish (it downloads Gradle 7.4 and the dependencies). If asked, install Android SDK Platform 32.
4. Start an emulator (API 21 or newer) or connect a phone with USB debugging on.
5. Press **Run** (green triangle). The app opens on the `ButtonWithListener` screen.

From the command line instead:

```bash
./gradlew assembleDebug          # build app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug           # install on the running emulator/device
```

Open another practice screen (all activities are exported):

```bash
adb shell am start -n info.asifulmamun.app1/.ScrollViewText
adb shell am start -n info.asifulmamun.app1/.MainActivity
```

Or move the `MAIN`/`LAUNCHER` intent filter in `app/src/main/AndroidManifest.xml` to the activity you want.

## Docs

- [Project analysis](docs/analysis.md)
- [Architecture](docs/architecture.md)
- [File structure](docs/structure.md)
- Agent guide: [AGENTS.md](AGENTS.md)
