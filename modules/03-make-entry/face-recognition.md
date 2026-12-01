# Face recognition

**Module:** Make Entry. **Screen:** Face recognition. **Status:** Implemented.

## Navigation path

Make Entry > **Face Recognition**. Registration: Manage Users > add or edit customer > **Face data**.

## Purpose

Identifies a registered customer with the phone camera instead of a card.

![Face recognition screen (emulator camera)](../../screenshots/make-entry/face-recognition.jpg)

## Controls, fields and permissions

- Camera view, front or rear camera switch, **Cancel**.
- Settings: Face Recognition on or off, Blink Detection, Match Threshold, Real Face Confidence (More Settings).

## Rules and workflow

- Recognition happens on the phone. Only face measurements (numbers) are stored, never photos, and they are stored encrypted.
- With Blink Detection on, the person blinks once to continue; off, a 3-2-1 countdown continues by itself.
- A photo or screen is rejected ("A live face is needed").
- A face already registered for another customer is refused.
- Registration asks the person to look straight and turn the head slightly.

## Services and dependencies

Camera; on-device face models; Android 7.0 or newer.

## Limitations

- No fixed maximum number of registered faces was found in the app or service.
- Not verified: recognition with a real face (the emulator camera is blank).

## Last updated

2026-12-02
