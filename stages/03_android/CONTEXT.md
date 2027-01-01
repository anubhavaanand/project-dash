# 03_android — the Android entry

One job: expose the four `AndroidApp.h` entry points and carry Blood's C23
`ANativeActivity` host, so the model runs on a phone.

## Inputs

- `../01_model/` — the `app` package (the model and screens)
- `../../pkg/ui/android/` — the Android surface; `host/` is copied here unchanged
- `../02_desktop/` — same model, different entry; do not mix the two

## Process

1. `main.blood` — `blood_android_open` boxes `Surface` + `State` behind a handle;
   `blood_android_event` routes one wire event into it; `close` and `snapshot`
   follow the ABI in `android/AndroidApp.h`
2. `package.blood` lists the six C host sources and the four exports
3. Build:

```sh
ANDROID_NDK_HOME=~/Android/Sdk/ndk/28.2.13676358 \
  blood build stages/03_android/android_app.android_open \
  --emit cdylib --target android-arm64 -o libpapers.so
```

4. The APK is assembled by hand from that `.so` — see `../../PLAN.md`

## Writes

- `libpapers.so` (arm64-v8a), then `../../_shared/build/papers.apk`

## Check

```sh
blood check stages/03_android
```

Known limit: the list does not load and writes do not persist on Android — the
host never hands `activity->internalDataPath` to the app, so there is no
writable database path.
