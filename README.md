# DriveVault - Vehicle Fuel & Service

A clean, offline-first Android app by **speedu app lab** to track vehicle fuel fill-ups, itemized maintenance services, odometer logs, and smart service reminders—complete with Android Auto support.

## Screenshots

| Dashboard | Service Reminders | Reports & Analytics | Region & Units |
| :---: | :---: | :---: | :---: |
<img width="155" alt="home" src="https://github.com/user-attachments/assets/4ef6d070-2a98-4e3d-8862-c22c4e35baa2" /> 
<img width="155" alt="service" src="https://github.com/user-attachments/assets/467424f3-59f5-403b-93bf-3950752712c2" />
<img width="155" alt="reports" src="https://github.com/user-attachments/assets/a7563b8f-cf8d-4be7-8abf-dafa83a72816" />
<img width="155" alt="settings" src="https://github.com/user-attachments/assets/390d71ba-6ae4-4055-85c3-7ef95acd91f1" />


## Features
- **Multi-Vehicle Management:** Track multiple cars or bikes with independent odometer histories, fuel efficiency (`km/L` or `mi/gal`), and expense breakdowns.
- **Global Country/Region & Unit Presets:** Grouped, searchable country/region selector covering Gulf & Middle East, South Asia, Southeast & East Asia, Europe, Americas, Africa, Oceania, and Custom setups—with seamless unit conversion (`km/L` ↔ `mi/gal`) that keeps underlying metric records intact.
- **Official Custom Vector Currency Glyphs:** Dedicated vector symbols for Saudi Riyal (`SAR` / `⃁`), UAE Dirham (`AED` / `⃃`), and Omani Rial (`OMR` / `⃄`), alongside global currencies.
- **Localized Vehicle Terminology:** Automatically adapts compliance and registration labels by region or locale—including `(Fahas / MVPI)` & `(Istimara)` for Saudi Arabia/Gulf or Arabic locale, `(PUC / Fitness)` for India, and `(MOT)` for the UK.
- **Itemized Multi-Service Logging:** Pick multiple services from 31 built-in alphabetical automotive categories (or create your own custom service types) with **Split Costs** auto-sum or **Single Total** entry.
- **Smart Maintenance Reminders:** Track due intervals by both odometer (`km`/`mi`) and calendar time (days/months) using **Last Done Date + Odometer**, live next-due previews, and automatic smart reminder prompts right after logging periodic services.
- **Global `dd/MM/yyyy` Date Formatting:** Consistent `dd/MM/yyyy` dates across displays, charts, Material 3 date pickers, CSV exports, and the **Drivvo Web History Importer**.
- **Android Auto Companion:** View vehicle stats and active units directly on your car's head unit (`androidx.car.app`).
- **Offline Backup & Export:** Versioned JSON backup/restore (backward-compatible with v1 backups) and CSV export—your data stays 100% on your device.

## Download & Installation
1. Visit the **[Releases](../../releases/latest)** page.
2. Download **`DriveVault-v1.1.0-release.apk`**.
3. Open the APK on your Android device and allow installation from your browser or file manager if prompted.

## Tech Stack
- **Language & UI:** Kotlin, Jetpack Compose, Material 3
- **Database & Background Tasks:** Room DB (with safe schema migrations), WorkManager
- **In-Car Experience:** Android for Cars App Library (`androidx.car.app`)

---
Built by **speedu app lab**
![Uploading home.jpeg…]()
