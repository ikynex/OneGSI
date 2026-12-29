<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark-2x.png">
    <source media="(prefers-color-scheme: light)" srcset="images/banner-light-2x.png">
    <img src="images/banner-light-2x.png" width="100%" alt="OneGSI: another Android, next to One UI. Nothing flashed. Switch from an app, come back the same way. Supports all standard .img GSI builds.">
  </picture>
</p>

<p align="center">
  <img alt="Status: experimental" src="https://img.shields.io/badge/status-experimental-5B3FCB?style=flat-square&labelColor=2B3445">
  <img alt="Android 17" src="https://img.shields.io/badge/Android-17-1C5FD6?style=flat-square&labelColor=2B3445">
  <img alt="One UI 9" src="https://img.shields.io/badge/One%20UI-9-1C5FD6?style=flat-square&labelColor=2B3445">
  <img alt="Root: KernelSU" src="https://img.shields.io/badge/root-KernelSU-1C5FD6?style=flat-square&labelColor=2B3445">
 

**OneGSI** runs a second Android system next to One UI on a rooted Samsung Galaxy
and switches between the two without flashing anything—now with **full support for
all standard `.img` GSI builds**. One UI stays installed; your chosen GSI image
lives in a folder on the phone and starts on One UI's kernel as a container with
its own `zygote` and `system_server`. You switch from the OneGSI app and come
back with **Back to One UI** (inside the guest system) or by holding
**Volume Up + Volume Down** for 3 seconds.

OneGSI is a fork of [OneOS](https://github.com) by
fahadalijaved (originally based on
[OneLineage](https://github.com/WeWaffles/OneLineage) by WeWaffles), modified to
boot any standard `.img` Generic System Image directly without being restricted
to pre-packaged [MysticGSI](https://github.com/MysticGSI/mysticgsi) builds. See
[Credits](#credits).

> [!WARNING]
> **Experimental. It can break your phone's data. Do not try this unless you
> know what you are doing.** OneGSI replaces core parts of a running
