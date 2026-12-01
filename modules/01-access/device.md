# Permissions, no-internet screen and error reports

**Module:** Access. **Screen:** Permissions, no-internet screen and error reports. **Status:** Implemented.

## Navigation path

Shown automatically when needed.

## Purpose

Handles what the phone must provide.

## Controls, fields and permissions

- Android permissions used: internet, network state, camera, NFC, Bluetooth (printers), location, notifications, storage, USB (card readers).
- "No internet connection" screen asks you to check the connection and try again.
- An error report screen can be shown after an unexpected failure.

## Rules and workflow

- Camera: QR checkout, face registration and recognition, customer photos.
- NFC or a USB reader: card taps.

## Services and dependencies

Android 7.0 (API 24) or newer.

## Limitations

- Not verified: the no-internet and error report screens were not captured.
- Portrait orientation only. Light theme only; there is no dark theme.

## Last updated

2026-12-02
