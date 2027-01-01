# SleepGuard 💻

**A free Windows application for building healthier sleep habits.**

SleepGuard helps users maintain a consistent sleep schedule by automatically shutting down their computer during configured restricted hours.

## Features
- Customizable nighttime restriction schedules
- Automatic shutdown during restricted hours
- Password-protected settings
- Configurable startup grace period

## Changes since 2.4.0

- The watchdog checks the background worker and restarts it when necessary. A worker restart or another sign-in preserves the boot grace-period state.
- Parents can enable three 15-minute extensions per calendar month. The sign-in screen shows how many remain.
- Updated the parent panel, Persian typography and rounded controls. Buttons and text reflow on narrower windows. Password visibility and settings switches have readable labels.
- On wider windows, tonight’s schedule shows warnings, shutdown and the end of the restriction, including changes for that night.


## 📥 Download

**[Download SleepGuard v2.7.1](https://github.com/koroshictstudent/SleepGuard/releases/download/v2.7.1/SleepGuard-2.7.1-win-x64.zip)**

[View all releases](https://github.com/koroshictstudent/SleepGuard/releases)

On Windows 11 x64, save your work, close the parent panel, extract the entire ZIP to a new folder, then run **Install.cmd** and approve the administrator prompt. Updating keeps existing settings in ProgramData. The Windows executable is unsigned. SleepGuard can shut down the computer on schedule.

## 🎬 Product Overview Videos

Watch a short introduction to SleepGuard and its features:

- 🇬🇧 [Watch in English](https://youtu.be/YS5A9fiF4Aw)
- 🇮🇷 [تماشای معرفی فارسی](https://youtu.be/ca6eCvj0J6g)

These videos introduce the app's features; they are not installation tutorials.

## Important Information
SleepGuard can automatically shut down your computer. Always save your work and carefully review your configured schedule.

The Windows executable is currently distributed without a trusted publisher code-signing certificate.

## File verification

**SHA-256 for the v2.7.1 ZIP**

`d1e3ab0f64f2b3998b5734fa3332c41fc1e41c8fde5f1ff3fdb53ba0f51a90a5`

## Developer
**KoroshICTStudent**

## ❤️ Support Development

FocusGuard and SleepGuard are free to use.

If you find them helpful, you can support future
development with a voluntary cryptocurrency donation.

[❤️ Donate to KoroshICTStudent](./DONATE.md)
