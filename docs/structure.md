# File structure

```
.
├── AGENTS.md / CLAUDE.md / README.md
├── build.gradle                 root plugins (AGP 7.3.1)
├── settings.gradle              repos, rootProject "app1", include ':app'
├── gradle.properties            JVM args, AndroidX flags
├── gradlew, gradlew.bat, gradle/wrapper/   Gradle 7.4 wrapper
├── .idea/                       partial Android Studio settings
├── app/
│   ├── build.gradle             SDK 32/21, dependencies
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml          7 activities, launcher ButtonWithListener
│       │   ├── java/info/asifulmamun/app1/
│       │   │   ├── ButtonWithListener.java
│       │   │   ├── LinearColorDivideTry.java
│       │   │   ├── LinearRelativeLayoutTextViewWeightSum.java
│       │   │   ├── MainActivity.java
│       │   │   ├── ScrollViewText.java
│       │   │   ├── TextViewCopyandHighlited.java
│       │   │   └── TextViewFromStringandJavaFile.java
│       │   └── res/
│       │       ├── layout/        activity_*.xml (one per activity)
│       │       ├── drawable/      radius_btn3bl_0_tr_0.xml, launcher background
│       │       ├── drawable-v24/  launcher foreground
│       │       ├── mipmap-*/      launcher icons
│       │       ├── values/        strings, colors, themes
│       │       ├── values-night/  dark theme
│       │       └── xml/           backup and data extraction rules
│       ├── test/          ExampleUnitTest.java (template)
│       └── androidTest/   ExampleInstrumentedTest.java (template)
├── docs/
│   ├── analysis.md, architecture.md, structure.md
│   ├── plans/             (empty)
│   ├── tasks/index.md     (no tasks yet)
│   └── logs/index.md      work logs
└── skills/task-log-manage/SKILL.md
```
