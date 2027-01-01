# Privacy Policy for Forest City

**Last updated:** January 1, 2027  
**App Name:** Forest City  
**Bundle Identifier:** `ca.forestcity.app`  
**Marketing URL:** https://doodaddude.github.io/ForestCity/  
**Support URL:** https://doodaddude.github.io/ForestCity/support.html  
**Privacy Policy URL:** https://doodaddude.github.io/ForestCityapp.privacy/  
**Contact Email:** [dudeofthedoodads@gmail.com](mailto:dudeofthedoodads@gmail.com)

---

## 1. Overview

This Privacy Policy describes how **Forest City** (`ca.forestcity.app` on iOS & Android, and `https://forestcity.doodaddude.ca` on Web), an independent community guide created for residents and visitors of London, Ontario, handles information. Forest City operates without user accounts or developer-owned cloud profiles.

**Independent Project Disclaimer:** Forest City is an independent community project and is not affiliated with, endorsed by, or sponsored by the City of London or the London Transit Commission (LTC).

---

## 2. Information We Do Not Collect & Banner Advertising

Forest City does not collect, store on developer-owned servers, sell, or share personal information, and has no user accounts or sign-ins.

- **Banner Advertising:** The iOS, Android, and Web apps may display a bottom banner ad powered by **Google AdMob** (mobile) or **Google AdSense** (web). Google may process standard device/network signals (such as IP address or advertising/device identifiers where permitted by your OS settings) to serve and measure banner ads.

---

## 3. Location Data

When you grant **While Using the App** location permission, your device GPS coordinates are used strictly on your device and in real-time queries for:

- Finding your City of London garbage collection zone, Z.-1 zoning classification, and ward.
- Displaying nearby London Transit stops, bus arrival predictions, and transit directions.
- Centering maps around you in the Transit, Property & Trees, and Trails tabs, and sorting trails by distance from your location.

Your location is never uploaded to developer-owned servers or shared for advertising. You may revoke location permission at any time in iOS or Android Settings and enter London addresses manually.

---

## 4. Local Notifications

If you enable Trash Day Notifications during onboarding or in Settings, reminders for upcoming collection days (with per-collection-type and timing options) are scheduled locally on your device via Apple `UNUserNotificationCenter` on iOS or local Android notification scheduling. No device push tokens or personal schedules are sent to external servers.

---

## 5. On-Device Storage and Trail Log Photos

All personal preferences and saved items remain locally on your iPhone, iPad, or Android device (`UserDefaults` / `SharedPreferences`, App Group storage, and the app's local Documents directory):

- Saved Home and Secondary addresses and waste zones.
- Onboarding completion state, active tab customization (synced to iOS Home Screen Quick Actions), startup tab, and selected app icon style.
- Saved transit routes, recent trip destinations, shop edits, and Community Events feed source toggles.
- **App Group Shared Storage (`group.ca.forestcity.app`):** Stores your waste zone, upcoming pickup dates, and iOS Home Screen Collection Widget display preferences (Garbage, Recycling, Green Bin, Yard Waste, 3-Container Exemption, and Zone Badge) locally on-device so the widget can render your schedule without remote tracking.
- **Temporary Property Cache:** Public municipal parcel records for recently viewed properties are cached locally in the app's `Caches` directory (`PropertyDetailsCache.json`, up to 24 hours) to speed up repeated lookups and reduce load on municipal servers.
- **Trail Log:** Favourite trails, visit notes, timestamps, and any photos selected with Apple's system `PhotosPicker` are saved locally inside the app's Documents folder and are never uploaded externally.

Uninstalling Forest City removes all locally stored preferences and Trail Log photos from your device.

---

## 6. Third-Party Public Open Data and Services

To load live public information, the app connects directly from your device to:

- **City of London GIS & Open Data** (`maps.london.ca`, `london.ca`, `service.london.ca`) for address geocoding, collection zones, parcel lines, zoning, 2026 aerial imagery, city tree inventory, Tree Protection By-law status, RoadWork road closure announcements, wards, by-laws, council contacts, local trail paths, and user-initiated forestry issue reporting links.
- **Community Events Public Feeds** (`londontourism.ca`, `ymcaswo.ca`, `bgclondon.ca`, `westernfairdistrict.com`) for direct, unauthenticated read-only requests to load local London event listings based on your enabled source toggles.
- **Recycle Coach API** (`ca-web.apigw.recyclecoach.com`, `cdn.recyclecoach.com`) for collection schedules and waste education blog articles.
- **London Transit Commission Open Data & Stateless Edge Relay** (`forest-city-ltc-proxy.dudeofthedoodads.workers.dev`, with automatic fallback to `gtfs.ltconline.ca`) for live bus positions and arrival predictions. The dedicated Cloudflare edge relay caches only public LTC feed responses for 10 to 25 seconds and does not collect or store personal data or device identifiers.
- **Apple MapKit** for map tiles, local search, and business metadata lookups.
- **City of London Trail Geometry & Open-Elevation** for preloaded overhead trail path vector icons and elevation profiles.
- **Website Favicons & Public Contact Links** to display shop icons and published `mailto:` contact links.

Opening external apps or websites (such as Apple Maps, Google Maps, Waze, Safari, X, or Facebook) is subject to those services' respective privacy policies.

---

## 7. Feedback and Support Emails

Choosing to submit feedback or a shop edit report opens your email client pre-addressed to `dudeofthedoodads@gmail.com`. Sending an email is voluntary, and any information you share is used only to improve Forest City or reply to your inquiry.

---

## 8. Children's Privacy

Forest City does not knowingly collect personal information from anyone, including children under 13, and contains no social feeds or targeted advertising.

---

## 9. Changes to This Policy

Updates to this Privacy Policy will be posted at this repository and website with an updated revision date.

---

## 10. Contact

Questions or privacy inquiries can be sent to:  
**Email:** [dudeofthedoodads@gmail.com](mailto:dudeofthedoodads@gmail.com)  
**Support & Help:** https://doodaddude.github.io/ForestCity/support.html  
**App Overview:** https://doodaddude.github.io/ForestCity/
