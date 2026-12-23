<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="hale-lockup-dark.png">
    <img src="hale-lockup-light.png" alt="Hale" width="220">
  </picture>
</p>

<p align="center">
  <strong>Free, offline health apps for Android.</strong><br>
  Hale MTÜ is the Estonian non-profit association behind OpenVitals, OpenWatch and OpenBridge:
  no accounts, no ads, no analytics, no cloud. Your health data stays on your phone.
</p>

<p align="center">
  <a href="https://hale.ngo">hale.ngo</a> ·
  <a href="https://hale.ngo/en/openvitals/">OpenVitals</a> ·
  <a href="https://hale.ngo/en/openwatch/">OpenWatch</a> ·
  <a href="https://hale.ngo/en/openbridge/">OpenBridge</a> ·
  <a href="https://hale.ngo/docs/">Documentation</a> ·
  <a href="https://hale.ngo/blog/">Blog</a> ·
  <a href="https://hale.ngo/fdroid/">F-Droid repository</a> ·
  <a href="https://openvitals.zulipchat.com/">Community chat</a>
</p>

---

> Health data should be useful without becoming someone else's dataset.

## The apps

<table>
  <tr>
    <td width="120" align="center"><img src="openvitals-logo.png" alt="OpenVitals" width="96"></td>
    <td><strong><a href="https://github.com/Hale-MTU/OpenVitals">OpenVitals</a></strong> is the dashboard: it reads your Health Connect records and turns them into a daily view with a detail screen for each metric, imports the files you already have, records activities and workouts, logs the numbers only you know, computes insights on the phone, and builds a report your doctor can hold. The app declares no internet permission.<br>
    <a href="https://play.google.com/store/apps/details?id=tech.mmarca.openvitals">Google Play</a> · <a href="https://f-droid.org/en/packages/tech.mmarca.openvitals/">F-Droid</a> · <a href="https://hale.ngo/fdroid/">Hale's F-Droid repository</a> · <a href="https://github.com/Hale-MTU/OpenVitals/releases">GitHub releases</a> · <a href="https://hale.ngo/docs/openvitals/">Docs</a></td>
  </tr>
  <tr>
    <td width="120" align="center"><img src="openwatch-mark.png" alt="OpenWatch" width="96"></td>
    <td><strong><a href="https://github.com/Hale-MTU/OpenWatch">OpenWatch</a></strong> is the devices: a phone app and a Wear OS watch app that pair Garmin, Huawei and Wear OS watches, a Xiaomi scale, Omron blood pressure monitors and standard Bluetooth health devices, copy what they record into Health Connect, and manage them. No internet permission either; everything travels between the device and the phone.<br>
    <a href="https://play.google.com/store/apps/details?id=tech.mmarca.openwatch">Google Play</a> · <a href="https://f-droid.org/en/packages/tech.mmarca.openwatch/">F-Droid</a> · <a href="https://hale.ngo/fdroid/">Hale's F-Droid repository</a> · <a href="https://github.com/Hale-MTU/OpenWatch/releases">GitHub releases</a> · <a href="https://hale.ngo/docs/openwatch/">Docs</a></td>
  </tr>
  <tr>
    <td width="120" align="center"><img src="bridge-mark.png" alt="OpenBridge" width="96"></td>
    <td><strong><a href="https://github.com/Hale-MTU/OpenBridge">OpenBridge</a></strong> is the way out: a separate, optional app that reads the data you let OpenVitals share and can pass it on to online services. It also downloads offline maps and elevation tiles for OpenVitals. It is the only app in the family with internet access, and it is early stage; no online service is connected yet.<br>
    <a href="https://hale.ngo/fdroid/">Hale's F-Droid repository</a> · <a href="https://github.com/Hale-MTU/OpenBridge/releases">GitHub releases</a> · <a href="https://hale.ngo/docs/openbridge/">Docs</a></td>
  </tr>
</table>

[Hale's own F-Droid repository](https://hale.ngo/fdroid/) carries all three apps, with the same signed APKs as the GitHub releases, and has separate repositories for Wear OS watches and nightly builds.

## Privacy by design

|  |  |
|---|---|
| 🚫 **No internet permission** | OpenVitals and OpenWatch do not request network access. |
| 👤 **No account** | There is no cloud account and no server. |
| 📊 **No ads or analytics** | The apps contain no tracking SDKs. |
| 🩺 **Health Connect is the source of truth** | Your data stays in Android's own health store. |

Each app has its own privacy policy: [OpenVitals](https://hale.ngo/docs/openvitals/app/privacy/) · [OpenWatch](https://hale.ngo/docs/openwatch/privacy/) · [OpenBridge](https://hale.ngo/docs/openbridge/privacy/).

## Repositories

| Repository | What it is |
|---|---|
| [**OpenVitals**](https://github.com/Hale-MTU/OpenVitals) | The OpenVitals Android app (Kotlin, Jetpack Compose, Health Connect). |
| [**OpenWatch**](https://github.com/Hale-MTU/OpenWatch) | The OpenWatch phone and Wear OS apps. |
| [**OpenBridge**](https://github.com/Hale-MTU/OpenBridge) | The OpenBridge app. Early stage. |
| [**OpenLink**](https://github.com/Hale-MTU/OpenLink) | The on-device link between OpenVitals and OpenWatch: [specification](https://hale.ngo/docs/openlink/) and Android libraries. |
| [**health-calculations**](https://github.com/Hale-MTU/health-calculations) | The health formulas OpenVitals and OpenWatch share, in plain Kotlin, with their sources. |
| [**fdroid**](https://github.com/Hale-MTU/fdroid) | Source for Hale's F-Droid repositories at [hale.ngo/fdroid](https://hale.ngo/fdroid/). |
| [**docs**](https://github.com/Hale-MTU/docs) | Source for [hale.ngo/docs](https://hale.ngo/docs/). |
| [**Hale-MTU.github.io**](https://github.com/Hale-MTU/Hale-MTU.github.io) | Source for [hale.ngo](https://hale.ngo), in 14 languages. |
| [**blog**](https://github.com/Hale-MTU/blog) | Source for [hale.ngo/blog](https://hale.ngo/blog/). |
| [**design-system**](https://github.com/Hale-MTU/design-system) | The Hale brand, and Material 3 design tokens, components and UI kits. |
| [**finances**](https://github.com/Hale-MTU/finances) | The association's finances, in the open. |

The apps and the libraries they share are free software under the **AGPL-3.0-or-later** license.

## Get involved

- 🐛 **Report a bug or request a feature:** [OpenVitals](https://github.com/Hale-MTU/OpenVitals/issues) · [OpenWatch](https://github.com/Hale-MTU/OpenWatch/issues) · [OpenBridge](https://github.com/Hale-MTU/OpenBridge/issues) · [docs](https://github.com/Hale-MTU/docs/issues) · [website](https://github.com/Hale-MTU/Hale-MTU.github.io/issues)
- 🌍 **Translate OpenVitals:** [Codeberg Translate](https://translate.codeberg.org/projects/openvitals/mobile-app/)
- 🛠️ **Contribute code:** [build instructions](https://hale.ngo/docs/openvitals/developers/build/) · [contributing guide](https://hale.ngo/docs/openvitals/developers/contributing/)
- 💬 **Chat:** [Zulip](https://openvitals.zulipchat.com/)
- ❤️ **Support the project:** <a href="https://liberapay.com/hale.mtu/donate"><img src="https://liberapay.com/assets/widgets/donate.svg" alt="Donate using Liberapay" align="center"></a> Where the money goes is in the [public accounts](https://github.com/Hale-MTU/finances).

## About Hale

Hale is the old word for healthy, as in "hale and hearty". Hale MTÜ (*mittetulundusühing*, a non-profit association registered in Estonia, registry code 80677610) publishes the apps; the MTU in this organisation's name is that legal form. Contact: [hello@hale.ngo](mailto:hello@hale.ngo).
