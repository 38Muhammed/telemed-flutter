# Flutter example: telehealth patient check

Confirms the patient before a video visit starts. This is the Flutter version, written in Dart.

Patient takes a selfie in the waiting room. The clinician sees pass or fail, not the image.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Things to know

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Feel free to copy any of this into your own project.
