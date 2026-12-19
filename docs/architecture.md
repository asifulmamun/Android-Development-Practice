# Architecture

Single Gradle module `:app`, no layers beyond the Android defaults.

```
AndroidManifest.xml
  └─ <activity> x7  ──►  info.asifulmamun.app1.<Activity>.java
                              └─ setContentView(R.layout.activity_<name>)
                                     └─ res/layout/activity_<name>.xml
                                            ├─ @string/*   (values/strings.xml)
                                            ├─ @drawable/* (drawable/)
                                            └─ theme Theme.App1 (values/, values-night/)
```

- Every screen is an `AppCompatActivity` with no shared base class, no ViewModel, no data storage, no network.
- Navigation: none in code. The launcher is `ButtonWithListener`; other screens are started by changing the manifest launcher or with `adb shell am start`.
- State: only `ButtonWithListener` keeps an in-memory click `count` (lost on rotation).
- Build: root `build.gradle` declares AGP 7.3.1; `settings.gradle` pulls from Google and Maven Central; `app/build.gradle` sets SDK levels and AndroidX deps.
