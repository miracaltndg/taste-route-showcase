<p align="center">
  <img src="images/feature-graphic.jpg" alt="Taste Route feature graphic: world landmarks, a plane and merge items" width="100%">
</p>

<h1 align="center">
  <img src="images/app-icon.png" alt="Taste Route app icon" width="88"><br>
  Taste Route: Merge &amp; Travel
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white" alt="Unity 6">
  <img src="https://img.shields.io/badge/C%23-game%20code-512BD4" alt="C#">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/iOS-15%2B-000000?logo=apple&logoColor=white" alt="iOS 15+">
</p>

Taste Route is a portrait mobile merge game for Android and iOS, built with Unity 6 and C#. Players merge food items on a counter, serve customer orders, and spend the gold they earn travelling the world and painting a historic landmark in each of 53 countries. It is a one-person project, built with AI-assisted workflows, covering gameplay, UI, platform integrations and store submission.

This repository is a portfolio showcase. The game's source code is private.

## Trailer

<p align="center">
  <a href="https://youtu.be/6Zb-DpNLlbk">
    <img src="https://img.youtube.com/vi/6Zb-DpNLlbk/maxresdefault.jpg" alt="Watch the Taste Route gameplay trailer on YouTube" width="720">
  </a>
  <br>
  <a href="https://youtu.be/6Zb-DpNLlbk">▶ Watch the gameplay trailer on YouTube</a>
</p>

## Screenshots

<table>
  <tr>
    <td width="33%"><img src="images/phone-01-merge.jpg" alt="Merge board with food items and customers" width="100%"></td>
    <td width="33%"><img src="images/phone-02-orders.jpg" alt="Delivering a customer order for gold" width="100%"></td>
    <td width="33%"><img src="images/phone-03-world-map.jpg" alt="World map with country markers" width="100%"></td>
  </tr>
  <tr>
    <td width="33%"><img src="images/phone-04-paint-landmark.jpg" alt="Landmark painting at stage 4 of 6" width="100%"></td>
    <td width="33%"><img src="images/phone-05-quests.jpg" alt="Daily quests window" width="100%"></td>
    <td width="33%"><img src="images/phone-06-country-complete.jpg" alt="Country completion reward" width="100%"></td>
  </tr>
</table>

**On iPad**

<table>
  <tr>
    <td width="50%"><img src="images/ipad-01-merge.jpg" alt="Merge board on iPad" width="100%"></td>
    <td width="50%"><img src="images/ipad-02-postcards.jpg" alt="Postcard collection on iPad" width="100%"></td>
  </tr>
</table>

## Gameplay features

- **Merge board:** drag two identical items together to create the next level, and unlock extra cells with gold.
- **5 item chains, 60 items:** bakery, drinks, fruits, breakfast and desserts, with 12 levels each.
- **Producers:** each chain has its own producer that drops new items. More producers open as the journey progresses, and they can be upgraded.
- **Customer orders:** deliver the requested items for gold and XP. Special customers bring bigger orders and pay more.
- **Energy:** producers use energy, which refills over time.
- **53 countries to paint:** each landmark starts as a pencil sketch and is painted in 6 stages. The player picks the next stop on a world map and flies there by plane.
- **Postcards:** every finished country adds a postcard to the collection.
- **Quests and season pass:** daily and weekly quests, plus 28-day seasons with a free and an optional premium reward track.
- **Daily gifts and offers:** a gift calendar, a shop and a daily special offer.
- **10 languages:** English, Turkish, Spanish, Portuguese, German, French, Russian, Japanese, Korean and Simplified Chinese.

## Technical highlights

**Saving and cloud sync**

- **Resilient local saves:** save files are encrypted. Each new save is written to a temporary file, read back and verified before it replaces the current one, and the previous save is kept as a fallback. Older save formats are migrated.
- **Optional cloud saves:** Google Play Games Saved Games on Android, Game Center sign-in with CloudKit on iOS, both behind one shared interface.
- **Conflict handling:** if the cloud holds progress from another device, the player sees a summary of both saves and chooses. The local save is backed up before it is replaced, and purchases that exist only on the device are carried over.

**Monetization and privacy**

- **In-app purchases:** built on Unity IAP, with Google Play Billing on Android and StoreKit 2 on iOS. Purchases are validated on the device before anything is granted.
- **No lost or duplicate rewards:** a purchase is completed with the store only after its reward has been saved. Purchases interrupted by a crash or a closed app are picked up on the next launch, and already processed ones are not granted twice.
- **Rewarded ads:** Google AdMob, shown only when the player chooses to watch. The consent flow runs Google's User Messaging Platform (UMP) first, then Apple's App Tracking Transparency prompt on iOS.

**Platform integration**

- **Native iOS code:** Objective-C++ plugins for Game Center, CloudKit, StoreKit 2 transaction validation, the tracking prompt and haptics.
- **Local notifications:** energy full, daily gift and come-back reminders, with quiet hours at night and a daily limit. No push server is involved.
- **Offline first:** all gameplay works without a connection. Time-based systems use a dedicated game clock designed to tolerate changes to the device clock.

**Localization**

- **Translation pipeline:** table-based texts with plural and number formatting, plus an editor audit that finds missing translations and mismatched placeholders.
- **CJK fonts:** generated Japanese, Korean and Chinese font assets contain only the characters the game uses, and are loaded only when needed.

**Performance and size**

- **Smaller builds:** the Android App Bundle went from 204 MB to 183 MB between two consecutive release builds, through IL2CPP code generation settings, texture compression and build cleanup. Compression choices were compared using image quality measurements.
- **On-demand art:** full-screen landmark images are loaded when needed and released afterwards.
- **Adaptive UI:** layouts are checked across 7 screen configurations, from 4:3 tablets to 21:9 phones, including notches.

**Tooling and release automation**

- **Editor tools:** menu-driven Android and Xcode project builds, automated store screenshot capture in 10 languages, translation checks and font generation.
- **Store automation:** Python scripts use the Google Play Developer API and the App Store Connect API to upload products, prices, localized texts and screenshots, then read them back to verify the result.

## Development

Built with AI-assisted workflows: Claude Code for coding assistance and ChatGPT for art generation — game design, direction, testing and publishing by me.

- **Team:** one person
- **Engine and language:** Unity 6 (URP 2D, uGUI, TextMesh Pro) and C#
- **Supporting tools:** Python for asset preparation and store automation, Objective-C++ for iOS plugins
- **Version control:** Git, first commit on 24 September 2026, 329 commits as of 23 December 2026

## Availability

Coming soon on Google Play and the App Store.

## Contact

**Miraç Altındağ**

- LinkedIn: [linkedin.com/in/miracaltindag](https://www.linkedin.com/in/miracaltindag/)
- Email: [miracaltg0013@gmail.com](mailto:miracaltg0013@gmail.com)
- Web: [miracaltndg.github.io](https://miracaltndg.github.io)

---

© 2026 Miraç Altındağ (Mirac Games). All rights reserved. Source code is private; this repository only showcases the game.
