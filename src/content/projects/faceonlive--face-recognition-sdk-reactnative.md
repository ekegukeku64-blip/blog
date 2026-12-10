---
title: "FaceOnLive/Face-Recognition-SDK-ReactNative"
owner: "FaceOnLive"
name: "Face-Recognition-SDK-ReactNative"
fullName: "FaceOnLive/Face-Recognition-SDK-ReactNative"
description: "React Native module for on-device face recognition and passive liveness detection on Android and iOS. Offline, no cloud. FaceOnLive."
sourceUrl: "https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative"
stars: 258
forks: 0
language: "TypeScript"
topics: ["android", "anti-spoofing", "biometrics", "cross-platform", "ekyc", "face-identification", "face-liveness-detection", "face-matching"]
license: "MIT"
homepage: "https://solutions.faceonlive.si"
defaultBranch: "main"
snapshotDate: "2026-12-10"
pushedAt: "2026-12-09T11:04:21Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

&nbsp;
&nbsp;


&ensp;
&ensp;
&ensp;
&ensp;


&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.


React Native module for on-device face recognition and passive liveness detection on Android and iOS. Offline, no cloud. FaceOnLive.

> Part of the [FaceOnLive](https://faceonlive.com) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si) · Face-Recognition-SDK-ReactNative on GitHub


# FaceOnLive Face Recognition & Liveness Detection SDK for React Native — Android & iOS, On-Device

Jump: Quick start · Features · Get the runtimes · Run the demo · SDK License · Setup on your own app · About SDK

## Quick start

- [ ] Open the `FaceRecognition-LivenessDetection-ReactNative` folder
- [ ] Place the native runtimes — Get the runtimes
- [ ] `python run_android.py` (or `python run_ios.py` on macOS) with a **physical** phone plugged in
- [ ] The demo ships with license keys for `com.facesdk.facerecognitionsdk` (Android) and `com.facesdk.facerecognition.app` (iOS)

That is the whole setup. The scripts do the rest: the yarn workspace install, the JS bundle, `pod
install` on macOS, the build, and the install onto the phone. They need Node 18+ and JDK 17 (plus
Xcode 15+ on macOS) on PATH, and stop with a named hint if anything is missing.

## Features

The repository contains the React Native module (`face-recognition-sdk`), its Android and iOS bridges, and an example app built on that module.

| Feature | API |
| ------- | --- |
| **1:N identification** on a live camera feed | `startVideoWorker` · `syncVideoWorkerDatabase` · `addVideoWorkerFrame` |
| Face detection (bounding box, landmarks, pose, attributes) | `faceDetection` |
| Passive liveness (anti-spoofing) | `faceDetection` with liveness, live `VideoWorker` events |
| Face image quality | `quality` |
| Face template extraction and similarity | `templateExtraction` · `similarity` · `similarityMany` |
| Face crop for enrollment | `cropFace` |
| License and engine lifecycle | `getMachineCode` · `setActivation` · `init` · `getLicenseStatus` |

## Before you start

| Step | What you need |
| ---- | ------------- |
| 1 | Node 18+, Yarn, and a React Native toolchain (Android Studio, and Xcode 15+ on macOS) |
| 2 | The Android AAR and the iOS frameworks — see Get the runtimes |
| 3 | A **physical** phone. Emulators and the simulator have no usable camera for liveness |
| 4 | A license key for your ids (see How to get a key). The demo already has keys for the ids above |

### System requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| Android | `minSdk 24`, `arm64-v8a` | Android 10 or newer |
| iOS | 15.0, arm64 device | iPhone 11 or newer |
| Node | 18 | 20 |
| RAM (device) | 4 GB | 6 GB or more |

## Get the runtimes

This copy already contains the runtimes under `ios/Frameworks/` and `example/android/libfacesdk/`. If you start without them, take the Android AAR and the iOS frameworks from the same FaceOnLive release — both platforms use the same engine.

### Android — `facerecognitionsdk.aar`

| Where | Path |
| ----- | ---- |
| The plugin | `android/libs/facerecognitionsdk.aar` |
| The example app | `example/android/libfacesdk/facerecognitionsdk.aar` |

### iOS — frameworks

Place them in `ios/Frameworks/`, device arm64 only:

```text
ios/Frameworks/
├── facerecognitionsdk.framework
├── FaceSDKCoreXX.xcframework
├── FaceSDKKit.xcframework
└── FaceDetect.xcframework
```

Then run `pod install` in `example/ios`.

> Enrolled people are stored **locally** by the example app. The release holds the native runtime only, never a person gallery.

## Run the demo

```bash
python run_android.py     # downloads Releases assets if missing; or: python run_ios.py on macOS
```

The runner installs the yarn workspace, builds the JS bundle, runs `pod install` on macOS, and
deploys. By hand:

```bash
yarn
cd example && yarn
yarn android                       # or, on macOS:
cd ios && pod install && cd ..
yarn ios --device
```

Keep the demo ids so the included license activates: Android `applicationId` `com.facesdk.facerecognitionsdk`, iOS bundle id `com.facesdk.facerecognition.app`.

The example app has five tabs:

| Tab | What it shows |
| --- | ------------- |
| **Identify** | Live 1:N against everyone enrolled, with liveness, then a ranked result |
| **People** | Enroll from photos or the capture coach, search, edit, delete |
| **Attribute** | Every face in a photo: liveness, quality, pose, expression, age, gender, landmarks |
| **Liveness** | Live anti-spoofing check on the camera feed |
| **Settings** | Match, liveness, and pose thresholds; license status |

## SDK License

The demo runs as it is: a FaceOnLive key for `com.facesdk.facerecognitionsdk` (Android) and `com.facesdk.facerecognition.app` (iOS) is already in the code. Licenses are **offline** — once activated, nothing phones home — and each one is bound to your `applicationId` and bundle identifier, so your own app needs its own key.

### Set your SDK license

| What | File | What to find |
| ---- | ---- | ------------ |
| The keys | `example/src/license.ts` | `ANDROID_LICENSE`, `IOS_LICENSE` |
| Where they are used | `example/src/engine.ts` | `setActivation(demoLicense())` |
| The ids they are bound to | `example/src/license.ts` | `ANDROID_APPLICATION_ID`, `IOS_BUNDLE_ID` |

Find this, and put your key in place of the demo one:

```ts
const ANDROID_LICENSE =
  'RlBMMQMAAQDvWwHDs9KbjWmFyskXAgAA…';
```

Rebuild the native app — a JavaScript reload is not enough, because activation happens once at start-up. `demoLicense()` picks the Android or iOS key at runtime, so set both.

### How to get a key

Request a key for the id you will ship from FaceOnLive. If we ask for a machine code, `getMachineCode()` returns it. After activation, `getLicenseStatus()` reports what the key unlocks.

### License capabilities (Recognition + Liveness)

| Capability | Meaning |
| ---------- | ------- |
| **Recognition** | Detection, attributes, quality, templates, 1:1 similarity, and 1:N identification |
| **Liveness** | Passive anti-spoofing on camera frames and stills |

## Setup on your own app

You integrate from **this repository** — there is no npm package to install, and no package-server dependency to add.

1. Place this repository next to your app (for example `../FaceRecognition-LivenessDetection-ReactNative`).

2. Add the local plugin to your app's `package.json`, pointing at that folder:

   ```json
   {
     "dependencies": {
       "face-recognition-sdk": "file:../FaceRecognition-LivenessDetection-ReactNative"
     }
   }
   ```

   Then `yarn install` (or `npm install`).

3. Copy the native runtimes into the plugin folder — Get the runtimes:

   - Android AAR → `/android/libs/facerecognitionsdk.aar`
   - iOS frameworks → `/ios/Frameworks/`, then `pod install` in your app's `ios/`

4. Set **your** `applicationId` / bundle id, and request a license for those ids.
5. Add camera and photo permissions (see the example's `AndroidManifest.xml` and `Info.plist`).
6. For the capture coach (`FaceCapture`), also install the peers `react-native-vision-camera` and `react-native-svg`.

You do **not** need the `example/` app. Full wiring and result JSON: see the Android and iOS SDK READMEs.

## About SDK

Activate once at start-up, then call the engine. `SDK_SUCCESS` (`0`) means success.

**1. Activate and initialize**

```ts
import {
  getMachineCode,
  setActivation,
  init,
  getLicenseStatus,
  lastLicenseError,
  SDK_SUCCESS,
} from 'face-recognition-sdk';

const machine = await getMachineCode();          // send this when you request a key
const code = await setActivation('…');       // bound to your applicationId / bundle id
if (code !== SDK_SUCCESS) throw new Error(await lastLicenseError());
await init();
const status = await getLicenseStatus();
```

**2. Read a face, and enroll it**

```ts
import { faceDetection, templateExtraction, cropFace, similarity } from 'face-recognition-sdk';

const faces = await faceDetection(imagePath);
if (faces.length === 1) {
  const template = await templateExtraction(imagePath, faces[0]);
  const crop = await cropFace(imagePath, faces[0]);
  // store the template and the crop in YOUR database
}

const score = await similarity(templateA, templateB);   // 1:1
```

**3. Live 1:N identification**

```ts
import {
  startVideoWorker,
  syncVideoWorkerDatabase,
  addVideoWorkerFrame,
  stopVideoWorker,
  subscribeVideoWorker,
} from 'face-recognition-sdk';

await startVideoWorker({ matchThreshold: 0.67 });
await syncVideoWorkerDatabase(templates);
const off = subscribeVideoWorker(event => { /* match, liveness, tracking */ });
// feed camera frames with addVideoWorkerFrame(...)
await stopVideoWorker();
```

**4. Status codes**

| Code | Constant | Meaning |
| ---- | -------- | ------- |
| 0 | `SDK_SUCCESS` | Activate / init OK |
| 1 | `SDK_LICENSE_INVALID` | Invalid license |
| 2 | `SDK_LICENSE_EXPIRED` | Expired license |
| 3 | `SDK_NOT_ACTIVATED` | Not activated |

Thresholds (match, liveness, pose, eye-close) are parameters you pass from JavaScript, so you can tune them for your product. The example's Settings tab shows the defaults the native apps use.


---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | Android · iOS · Flutter · Linux · Windows · .NET |
| **Face Liveness Detection (anti-spoofing)** | Android · iOS · Linux |
| **ID Card, Passport & Driver License** | Android · iOS · Flutter · Linux · Windows |
| **ID Document Liveness** | Linux |
| **DeepFake Detection** | Linux |
| **AI agents & MCP** | IDV-Agent · [solutions.faceonlive.si](https://solutions.faceonlive.si) |

**Website** [faceonlive.com](https://faceonlive.com) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** contact@faceonlive.com · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
