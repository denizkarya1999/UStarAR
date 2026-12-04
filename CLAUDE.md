# CLAUDE.md

Guidance for Claude Code when working in this repository. There is no README, so this file
and the code are the reference.

## What this is

UStarAR is the augmented reality part of UStar, written in Java on ARCore. It is built as an
Android library, not as an app: the manifest declares `SharedCameraActivity` without a
launcher entry, so a host app has to start it. The activity reads a predicted distance and
compass orientation from a text file on the phone and draws them over the camera view as a
3D arrow and a direction panel. The code started from Google's ARCore shared camera sample,
and the history begins as XameraAR. The default branch is `master`.

- Namespace: `com.google.ar.core.examples.java.sharedcamera`
- SDK levels: min 21, target 35, compile 35
- Build: Gradle 8.6 (wrapper), Android Gradle Plugin 8.4.0, Java 17, ARCore 1.47.0

## Commands

```bash
./gradlew :app:assembleDebug   # builds the library as an AAR in app/build/outputs/aar/
```

The Android SDK location comes from `local.properties`, which is not committed. There are no
automated tests.

## Where things are

The project's own code is the `sharedcamera` package under
`app/src/main/java/com/xamera/ar/core/components/java/`: `SharedCameraActivity`,
`UStarPredictionReader` (the prediction file), `ArrowRenderer` and `DirectionTabletRenderer`.
The `common` package beside it comes from the sample.

## Things to know before changing code

- **It is a library.** `app/build.gradle` applies `com.android.library`, so there is no
  application ID and no APK. The history switches between application and library more than
  once. Do not make that switch unless asked.
- **An ARCore phone is needed.** The manifest marks ARCore and an AR camera as required.
- **The prediction file.** `UStarPredictionReader` reads `UStar_Cube_Prediction.txt` from the
  phone's public Documents folder on every ARCore frame. It expects a line such as
  `Distance: 4M | Orientation: Southwest`. The distance is limited to 1 to 4 meters and the
  orientation to the eight compass names; without a readable file it uses 1 meter and North.
- **All-files access.** The manifest asks for `MANAGE_EXTERNAL_STORAGE` to read that file. On
  Android 11 and later the activity opens the system's all-files-access screen when the
  access has not been granted.
- **`R` belongs to the namespace, not to the Java package.** `SharedCameraActivity` imports
  it from there, so change `namespace` in `app/build.gradle` and that import together.
- **Dangling submodule entry.** The tree has a gitlink named `UStarAR` at the root and no
  `.gitmodules` file, so `git submodule` commands fail and the folder is empty. Do not try to
  initialize it.
- **Sample files.** Most files from the ARCore sample carry Google's Apache License 2.0
  header; keep it. Of `app/src/main/assets/models/`, the code loads only `trigrid.png`.

## Writing style

Commit subjects start with a tag in angle brackets that holds a label and the date, followed
by a sentence in the past tense, for example
`<Update - December 5th 2025> Converted the application into library once again.`
Older commits use the author's initials as the label:
`<DKA - November 27th 2025> Saved the latest changes.`
