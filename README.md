# Shelter Clone (personal build)

Personal GitHub Actions build of [Shelter](https://github.com/PeterCxy/Shelter)
(GPL-3.0) by PeterCxy, an Android Work Profile app cloner/isolation tool.
Source is under `android/`, with the SetupWizardLibrary submodule vendored
under `android/libs/SetupWizardLibrary/` (from PeterCxy/SetupWizardLibrary,
commit ae5ee4b4a0fb380c99e05f53b753cc86b212f1dd).

Only change vs upstream master (0afac87b): versionCode/versionName pinned to
445 / 1.9.1 in android/app/build.gradle because the git-derived version does
not work outside the upstream repo. Debug-signed personal build, not for
redistribution as an official Shelter release.
