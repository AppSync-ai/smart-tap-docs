# Receipt printing and Sound Box

**Module:** Make Entry. **Screen:** Receipt printing and Sound Box. **Status:** Implemented.

## Navigation path

After an entry or bill. Configured in Settings > More Settings.

## Purpose

Confirms payments with a printout and a spoken amount.

## Controls, fields and permissions

- Print options: business name and address, checkout QR code, separator lines, extra blank lines; Bluetooth or USB printer; printer size; auto cutter.
- Sound Box: voice (4 choices), speed, pitch, announce business name, test announcement.

## Rules and workflow

- Sound Box plays a chime and says the amount after a successful entry, replacing the normal success sound. Off by default.
- Retail and Hourly announcements have their own switches.

## Services and dependencies

Thermal printer (Bluetooth or USB); bundled voice recordings.

## Limitations

Not verified: printing and audio need hardware or listening and were not tested or captured.

## Last updated

2026-12-02
