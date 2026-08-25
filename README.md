# Android Deep Link Intent Redirection Demo

A minimal Android security demonstration of an **intent redirection** issue caused by forwarding an untrusted deep-link `Intent` without validation.

> **Educational use only.** This project is a deliberately vulnerable, self-contained demo. It does not connect to a bank, process payments, or interact with real user data.

## Overview

The app registers the custom deep link below:

```text
mybank://transfer?to=EvilHacker&amount=5000
```

Android resolves the link to `TransferActivity`. That activity reads the `to` and `amount` parameters, then deliberately forwards the original incoming `Intent` to `ConfirmTransferActivity` without validating its data or origin. The confirmation screen displays the attacker-controlled values.

```text
Deep link
  -> TransferActivity (deep-link entry point)
  -> forwards original Intent without validation
  -> ConfirmTransferActivity displays transfer details
```

## Project Structure

```text
app/
  src/main/
    AndroidManifest.xml                         Deep-link intent filter
    java/com/example/deeplinkredirectdemo/
      TransferActivity.java                     Vulnerable entry activity
      ConfirmTransferActivity.java              Displays forwarded data
build/manual/apk/
  DeepLinkIntentRedirectDemo.apk                Signed demo APK
build/videos/
  attack_end_to_end.mp4                         Attack-flow walkthrough
  bytecode_walkthrough.mp4                      DEX bytecode walkthrough
build/manual/inspect/
  classes-dexdump.txt                           Decompiled DEX output
```

## Vulnerable Code Path

`TransferActivity` receives the external `VIEW` intent and extracts the query parameters. The vulnerability is the following intentional forwarding behavior:

```java
incomingIntent.setClass(this, ConfirmTransferActivity.class);
startActivity(incomingIntent);
```

Because the original external intent is reused, `ConfirmTransferActivity` receives attacker-controlled deep-link data.

## Android Configuration

The deep link is declared in `AndroidManifest.xml` with:

- Action: `android.intent.action.VIEW`
- Categories: `DEFAULT` and `BROWSABLE`
- Scheme: `mybank`
- Host: `transfer`

`ConfirmTransferActivity` is not exported, but it can still be reached indirectly because the exported `TransferActivity` explicitly forwards the untrusted intent to it.

## Run the Demonstration

1. Open this project in Android Studio and build/install the app on an emulator or test device. Alternatively, install the included APK from `build/manual/apk/DeepLinkIntentRedirectDemo.apk`.
2. Trigger the deep link through Android Debug Bridge:

```bash
adb shell am start \
  -a android.intent.action.VIEW \
  -c android.intent.category.BROWSABLE \
  -d "mybank://transfer?to=EvilHacker&amount=5000"
```

3. Observe that `ConfirmTransferActivity` displays `EvilHacker` and `5000`, demonstrating that untrusted data reached the internal confirmation screen.

## Evidence and Demo Materials

- [Signed demo APK](build/manual/apk/DeepLinkIntentRedirectDemo.apk)
- [End-to-end attack demonstration](build/videos/attack_end_to_end.mp4)
- [Bytecode walkthrough](build/videos/bytecode_walkthrough.mp4)
- [DEX bytecode inspection output](build/manual/inspect/classes-dexdump.txt)

The DEX output shows the core redirection sequence: `getIntent()`, `getData()`, `Intent.setClass(...)`, and `startActivity(...)`.

## Mitigation

In a production application, do not forward an external intent wholesale. Instead, validate the deep-link scheme, host, path, parameters, and caller context; then create a new explicit intent containing only approved, type-checked data. Sensitive operations should also require authentication and an explicit user confirmation step.

