---
'@radix-ui/react-one-time-password-field': patch
'radix-ui': patch
---

Fixed a bug in `OneTimePasswordField` where pasting a code, or clearing it with the keyboard, changed the value of a `readOnly` field.
