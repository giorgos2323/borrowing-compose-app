# borrowing-compose-app

A small Compose app that walks a borrower through pick, check and result, with the state held in one ViewModel.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Sync Gradle in Android Studio (JDK 17). Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Questions

### Does it work for children?

It works, but faces change fast between ages. Plan on re-enrolment rather than loosening the threshold.

### Why Compose for something this small?

Mostly so the state handling is easy to read. The same ViewModel works with Views.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Usable as a starting point; not hardened for production.

## Files

- `App.kt`
- `CheckViewModel.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
