# WheelPal

Add any app — YouTube, Netflix, and more — to Apple CarPlay and Android Auto, without their default restrictions.

WheelPal is a CarBridge alternative supporting both CarPlay (iOS) and Android Auto (Android). It ships as a native iOS app plus an installable PWA for Android.

🌐 [wheelpal.app](https://wheelpal.app) · [Android](https://wheelpal.app/android) · [Installation Guide](https://apps.wheelpal.app/installation-guide/)

---

## ⚠️ Before you write a single word of docs here

**There is an unresolved internal contradiction about how this app works, and it needs to be settled before this README (or any public doc) is finalized:**

- `wheelpal.app` (current, live) markets WheelPal as **no-jailbreak required**.
- `blog.carplayhacks.com` (also a company property, recently updated) describes WheelPal as **jailbreak-required**, built on the **NGXPlay** tweak, installed via Cydia Impactor / AltStore.

These cannot both be accurate for the current build. Confirm which is true — or whether "no jailbreak" refers to a newer version/rewrite that coexists with an older jailbreak-based method — and correct whichever property is wrong. Do not publish install instructions in this repo until that's resolved; shipping the wrong mechanism (or contradicting your own blog) is a support-ticket generator and a credibility risk.

**Separately:** there is an unrelated App Store app called "Wheel Pal — Smart Car Control" (different developer, OBD/expense-tracking app, no relation to this project) and a third-party GitHub repo (`epeth0mus/WheelPal`) documenting a jailbreak-based install flow under the same name. Neither is affiliated with Knovik/Autopal. Worth a trademark/naming-collision note if this repo goes public, so contributors and users don't confuse the three.

## Features

- Add restricted apps (YouTube, Netflix, and others) to the CarPlay/Android Auto screen
- Cross-platform: native iOS app + installable Android PWA
- Full-phone screen mirroring option
- Support for current and prior iOS/Android versions (verify exact version matrix — third-party sources report conflicting compatibility claims, see note above)
- Step-by-step in-app installation guidance

## Requirements

| Platform | Install method | Notes |
|---|---|---|
| iOS | App Store *(or sideload — confirm which, per contradiction above)* | Version support: **TBD — verify against current build, not marketing copy** |
| Android | Installable PWA via `wheelpal.app/android` | "Add to Home Screen" flow |

## Installation

*(Do not finalize this section until the jailbreak/no-jailbreak question above is resolved — the correct steps differ substantially depending on the answer.)*

1. Visit [wheelpal.app](https://wheelpal.app) (iOS) or [wheelpal.app/android](https://wheelpal.app/android) (Android)
2. Follow the platform-specific install flow
3. Connect to CarPlay or Android Auto
4. Add supported apps per the in-app guide

## Safety & legal notice

WheelPal unlocks app categories (streaming/video) that CarPlay and Android Auto restrict by default for driver-safety reasons. Use is intended for passengers or stationary/parked use only. Users are responsible for compliance with local laws regarding driver distraction and for the legality of content accessed through unlocked apps.

## Known open items

- [ ] Resolve jailbreak vs. no-jailbreak discrepancy between `wheelpal.app` and `blog.carplayhacks.com` (see warning above)
- [ ] Confirm actual supported iOS/Android version range against the current build — third-party sources report a wide and inconsistent range (iOS 9–26 claimed in some places)
- [ ] Confirm this repo's relationship, if any, to `github.com/epeth0mus/WheelPal` (unaffiliated third party using the same name)
- [ ] License — unspecified, same open item as CarMovie

## Support

- Issues / bugs: use this repository's [Issues](../../issues) tab
- Installation help: [apps.wheelpal.app/installation-guide](https://apps.wheelpal.app/installation-guide/)

## License
