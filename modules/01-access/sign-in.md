# Activation and sign in

**Module:** Access. **Screen:** Activation and sign in. **Status:** Implemented.

## Navigation path

App start (first run): purchase code, then login.

## Purpose

Connects the phone to one business and signs in an admin or staff member.

## Controls, fields and permissions

- Purchase code screen: the business's purchase code. A link opens the demo registration page in the browser.
- Login screen: user name and password. A mobile OTP login screen also exists.
- Side menu: **Logout**.

## Rules and workflow

- The purchase code identifies the business; its name and type load after verification.
- The login's role and permissions decide which home tiles and actions appear.
- If the password was changed elsewhere, the app shows "Session expired, Login again".
- Only the admin or a permitted staff member sees restricted sections.

## Services and dependencies

Needs an internet connection and the Smart Tap online service.

## Limitations

- Not verified in this pass: these screens were not captured, to avoid signing the test phone out.
- There is no offline sign in.

## Last updated

2026-12-02
