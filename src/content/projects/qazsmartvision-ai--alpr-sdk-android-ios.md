---
title: "QazSmartVision-AI/ALPR-SDK-Android-iOS"
owner: "QazSmartVision-AI"
name: "ALPR-SDK-Android-iOS"
fullName: "QazSmartVision-AI/ALPR-SDK-Android-iOS"
description: "Vehicle Recognition SDK, License Plate Recognition(ALPR/ANPR) SDK for Android, iOS, Flutter, React-Native, .NET-MAUI, Ionic-Cordova"
sourceUrl: "https://github.com/QazSmartVision-AI/ALPR-SDK-Android-iOS"
stars: 265
forks: 261
language: "未知"
topics: ["alpr", "alpr-library", "alpr-sdk", "android", "android-sdk", "anpr", "automatic-license-plate-recognition", "computer-vision"]
license: "未标注"
homepage: "https://qazsmartvision.com/vehicle-recognition-sdk"
defaultBranch: "main"
snapshotDate: "2026-12-20"
pushedAt: "2026-12-20T00:43:17Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Vehicle Recognition SDK — Android, iOS

**Vehicle and license plate recognition for Android and iOS.**
Detects vehicles and plates, reads the plate text, and can add vehicle colour, make and model, body style and plate country.
Everything runs on the device, with no network connection.

*图片：Android 7.0+*
*图片：iOS 16+*
*图片：ABI*
*图片：On-device*

Sample app screenshots and video · What's here · Options · Requirements · Android · iOS · Licenses


## Sample app screenshots and video


  


The sample app has the same interface across all platforms and can read license plates from a live camera feed or a photo. The gallery example below shows three detected vehicles and one recognized plate.


  
  
  
  


## What's here

| Path | Contents |
| --- | --- |
| `alprsdk-release.aar` | Vehicle Recognition SDK for Android: arm64-v8a, armeabi-v7a, x86_64 and x86 native libraries, the models and the labels |
| `ALPRSDK.xcframework` | Vehicle Recognition SDK for iOS: device (arm64) and simulator (arm64 and x86_64) slices, the models and the labels |
| `ALPR-Demo-Android` | Android sample app |
| `ALPR-Demo-iOS` | iOS sample app |

## Options

Detection and plate reading always run. These options add more work:

| Option | Adds | When off |
| --- | --- | --- |
| `color` | Vehicle paint colour, with its score | `null` |
| `makeModel` | Vehicle make and model, with the score | `null` |
| `bodyStyle` | Vehicle body style (sedan, SUV, …), with the score | `null` |
| `country` | Plate country and region, with the score | `null` |
| `plateScope` | `any` (default): every plate in the frame. `inVehicle`: only plates whose centre is inside a detected vehicle | — |

Thresholds are an `AlprThresholds` object. Pass your own to change them. If you pass none, the defaults below apply:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `score` | 0.5 | Minimum detection score (0 to 1). Higher finds fewer objects. |
| `iou` | 0.5 | Overlap threshold for duplicate boxes (0 to 1). |
| `minRecognitionScore` | 0.1 | Plates whose reading score is lower are dropped (0 to 1). |

Each value must be between 0 and 1. Otherwise the call throws (`IllegalArgumentException` on Android, `ALPRError.invalidThreshold` on iOS).

The plate reader reads Latin-alphabet plates.

## Requirements

**Android**

- Android Studio with JDK 17 and Android SDK 34 (NDK 27 if you build the native code yourself)
- An Android 7.0 (API 24) or later device or emulator. The library has arm64-v8a, armeabi-v7a, x86_64 and x86 builds,
  and runs on 16 KB page-size devices.

**iOS**

- Xcode 15 or later
- An iPhone or iPad with iOS 16 or later. The simulator slice runs in the iOS Simulator.

## Get started on Android

1. Copy `alprsdk-release.aar` into your app, for example into `libs/`, and add it as a dependency. The AAR needs no
   other libraries:

   ```groovy
   dependencies {
       implementation files('libs/alprsdk-release.aar')
   }
   ```

2. Create one `Alpr`, reuse it, and call it off the main thread:

   ```kotlin
   val alpr = Alpr.create(context, license)              // checks the license, then loads the models

   val result = alpr.recognize(bitmap, options = AlprOptions(
       color = true,
       makeModel = true,
       plateScope = PlateScope.IN_VEHICLE,
   ))

   for (plate in result.plates) {
       println("${plate.text} ${plate.country ?: "-"}")
   }
   alpr.close()
   ```

   `Alpr.create` throws `AlprLicenseException` when the license is missing, invalid for the app's package name, or
   expired. To change the thresholds, pass an `AlprThresholds` to `recognize`:

   ```kotlin
   val result = alpr.recognize(bitmap, thresholds = AlprThresholds(score = 0.6f, minRecognitionScore = 0.2))
   ```

## Get started on iOS

1. Drag `ALPRSDK.xcframework` into your app target and choose **Embed & Sign**. It needs no other libraries.

2. Create one `ALPR`, reuse it, and call it off the main thread:

   ```swift
   import ALPRSDK

   let alpr = try ALPR(license: license)                  // checks the license, then loads the models

   let result = try alpr.recognize(photo, options: AlprOptions(
       color: true,
       makeModel: true,
       plateScope: .inVehicle))                           // default thresholds

   // To change them:
   let strict = try alpr.recognize(photo, thresholds: AlprThresholds(score: 0.6, minRecognitionScore: 0.2))

   for plate in result.plates {
       print(plate.text, plate.country ?? "-")
   }
   ```

   `ALPR(license:)` throws `ALPRError.license` when the license is missing, invalid for the bundle identifier, or
   expired. `recognize` takes a `UIImage` or a `CGImage`.

## Licenses

The SDK needs a license for the `lpr` product (Vehicle Recognition SDK). Pass it to `Alpr.create(context, license)` on Android or
`ALPR(license:)` on iOS, as a string that starts with `QSVL1.`. Each license covers one platform, and one or more
application IDs (Android) or bundle identifiers (iOS). The sample apps include development licenses so they run as soon
as you build them, but those licenses don't unlock your own app.

### Get a license

Licenses are per platform. If you ship on both Android and iOS, get one license for each.

**Free 30-day trial (self-service).** Sign up at [lic.qazsmartvision.com](https://lic.qazsmartvision.com/)
with your company name and work email. The sign-in code arrives by email. Then:

1. Choose **ALPR SDK**, and **Android** or **iOS**.
2. Enter your application ID or bundle identifier, for example `com.yourcompany.yourapp`. You can
   enter several, one per line or separated by commas, or a prefix ending in `.*` to cover every
   ID under it.
3. Click **Generate trial license**. The key appears in a dialog. Copy it, and it stays under
   **License history**. Download the `.txt` file if you prefer.

**Perpetual license (paid).** For a license with no expiry date, or for longer terms, email
info@qazsmartvision.com with your company, the platforms you need, and your application
IDs or bundle identifiers. Our team issues the license after payment.

Android application IDs use only letters, digits and underscores, and each part starts with a letter, so a hyphen is
rejected. iOS bundle identifiers use letters, digits, hyphens and dots, and must not contain underscores. Use the IDs
from your project's Android application ID and iOS bundle identifier.

## Support

Questions about the SDK, licenses or the samples: info@qazsmartvision.com.
