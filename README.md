# gen5w-releases

Signed builds of the Gen5W head unit apps (Hold the Door, Winter Is Coming; Drive Mode Link).
This repository holds only the finished files and `version.json`, so the head unit can check for updates and fetch them.
It contains no source code and no signing keys.

- `HoldTheDoor.apk`, `DriveModeLink.apk`: the app files.
- `HoldTheDoor-package.zip`, `DriveModeLink-package.zip`: the same packages a USB install uses (app + service script).
  The app fetches its package, checks size, SHA-256, package id and the signing certificate of the APK inside, and only after a
  second press asks its root service to install it.
- `version.json`: latest version of each app with the size and SHA-256 of its files.
