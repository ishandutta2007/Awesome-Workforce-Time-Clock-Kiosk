# Awesome-Workforce-Time-Clock-Kiosk

# Top Workforce Time Clock Kiosk Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Shared-Device Punch Terminals, PIN Verification & Attendance Kiosks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Time Clock Kiosks**. These tools turn a tablet, phone, or computer into a shared punch station where employees clock in and out using PINs, badges, QR codes, or biometrics—ideal for break rooms, job sites, and front desks where individual mobile clock-ins are impractical.

**Examples** include Gusto Time Kiosk, Homebase, Deputy, When I Work, QuickBooks Time, Buddy Punch, Jibble, Connecteam, ClockShark, ADP Time Kiosk, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting kiosk-mode time tracking, transparent PIN/badge workflows, and privacy-respecting attendance terminals—ideal for small businesses, agencies, and developers building vendor-neutral kiosk systems without per-user SaaS pricing or device lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Gusto Time Kiosk](https://support.gusto.com/article/230223131618657/time-kiosk-for-time-tracking-for-admins)**  
  Turns any internet-connected tablet or computer into a shared punch station via `kiosk.gusto.com`; employees set a 4-digit PIN on first use, and the kiosk is available on Plus, Premium, or Time & Attendance add-on plans .

- **[Homebase](https://joinhomebase.webflow.io/time-clock)**  
  Free time clock that turns any device—tablet, phone, or POS—into a shared kiosk; supports PIN-based clock-in, photo capture, GPS verification, and offline mode for small businesses .

- **[Deputy](https://help.deputy.com/hc/en-au/articles/4621829103759-Using-Deputy-across-different-devices)**  
  Offers dedicated kiosk apps: Deputy iPad Kiosk and Android Time Clock app for shared tablets, with PIN login, photo capture, and touchless clock-in options; iPad kiosk requires iOS 15+ and a camera .

- **[When I Work](https://help.wheniwork.net/articles/setting-up-a-time-clock-terminal/)**  
  Time Clock Terminal mode locks a browser tab or uses dedicated iOS/Android apps; employees clock in via email or employee ID, and the terminal remains locked until a supervisor unlocks it .

- **[QuickBooks Time Kiosk](https://quickbooks.intuit.com/learn-support/en-ca/help-article/feature-preferences/get-started-quickbooks-time-kiosk/L8XIEnjlt_CA_en_CA)**  
  Installable kiosk add-on for tablets and computers with configurable PINs, photo requirement, location recording, and team member list visibility; available with QuickBooks Online and QuickBooks Time subscriptions .

- **[Buddy Punch](https://docs.buddypunch.com/en/articles/919262-how-to-use-buddy-punch-as-a-terminal-or-kiosk)**  
  Kiosk mode uses 4-digit PINs for fast punch-in/out on a shared device, with optional QR code scanning for touchless verification; designed for workplaces where many employees access the system in quick succession .

- **[Jibble](https://www.jibble.io/id/bantuan/menggunakan-mode-kios-di-aplikasi-desktop-jibble)**  
  Desktop kiosk mode turns Windows or Mac computers into shared time clocks; supports PIN verification, full-screen lock, and admin PIN to exit kiosk mode; settings are stored locally per device .

- **[Connecteam](https://help.connecteam.com/en/articles/4903952-customizing-how-your-employees-clock-in-and-out)**  
  Kiosk App for company devices with configurable clock-in restrictions; admins can set "Kiosk Only" mode to force all clock-ins through the shared device, with options for scheduled or unscheduled shifts .

- **[ClockShark](https://apps.appfollow.io/android/clockshark-mobile-time-clock/com.phonegap.clockshark?country=us)**  
  Turns a tablet or phone into a kiosk so multiple crew members can track time on a single device; includes GPS tracking, geofencing, job costing, and CrewClock for leader-managed time entry .

- **[ADP Time Kiosk](https://www.adp.ca/en/resources/articles-and-insights/articles/e/employee-time-clock.aspx)**  
  Virtual time clock with biometric verification (fingerprint/facial recognition with liveness detection), touchless clock-in for iOS, geofencing, offline data collection, and seamless ADP payroll integration .

## Open-Source GitHub Projects

- **[Kimai Kiosk Plugin (Barcode/RFID/NFC)](https://www.kimai.org/documentation/plugin-kiosk.html)**  
  Official Kimai plugin that turns a tablet into a shared punch station using barcode scanners, USB/Bluetooth RFID readers, or Web NFC; supports camera-based barcode scanning, external scanners, and keyboard input; requires a non-global activity for kiosk timesheets .

- **[TimeTrack (OpenDucks)](https://openducks.org/en/timetrack)**  
  PHP-based time tracking with a CodeClock plugin for PIN-based clock-in and a QRClock plugin for QR code scanning; supports LDAP/AD authentication and NFC login; self-hosted or managed hosting available .

- **[OrangeHRM TimeClock Lite](https://help.orangehrm.com/hc/en-us/articles/52854594386969-OrangeHRM-TimeClock-Lite)**  
  Standalone web-based punch terminal that syncs with OrangeHRM's Attendance module; employees enter their Employee ID and a 4-digit PIN to punch in/out and view daily history; no biometric hardware required .

- **[ioBroker.time-tracker](https://packages.ecosyste.ms/registries/npmjs.org/packages/iobroker.time-tracker?path=build)**  
  ioBroker adapter with a dedicated kiosk terminal supporting RFID/NFC badges or PIN on a shared tablet; includes a "who is at work" board, offline punch queuing, and all data stays on the local ioBroker host with no cloud dependency .

- **[Horilla HRMS](https://github.com/horilla/horilla-docs/blob/dcfcda5221075f2206f47a127d50ce541344b230/docs/hr/functional/v1.0/attendance.md)**  
  Open-source HR management system with attendance check-in/out, biometric device integration (ZKTeco, Anviz), geofencing and face detection add-ons, and REST API; Docker image available; the free self-hosted edition supports unlimited users .

### Additional Strong Open-Source Options

- **Klukka** — Simple open-source time tracking with browser-based project timing and Docker deployment; not kiosk-specific but self-hostable for small teams .
- **Anuko Time Tracker** — Self-hosted time tracking with punch in/out and project attribution; community Docker images available, though not actively maintained as of 2026 .
- **TimeTrex Community** — Open-source attendance, scheduling, and job costing with punch in/out; no official container, but viable for air-gapped deployments .

**Frameworks for building custom systems**: Combine **Kimai + Kiosk Plugin** for a mature time-tracking backend with RFID/NFC/barcode punch options, **OrangeHRM TimeClock Lite** for a lightweight PIN-only web terminal that syncs to HR records, or **ioBroker.time-tracker** for a privacy-first local-only kiosk with badge support. For a full HR suite with kiosk-adjacent attendance, **Horilla** provides biometric integration and a Docker image. Use **Docker Compose** for reproducible deployment of Kimai, Horilla, or Klukka.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Kiosk-mode time tracking on shared devices introduces "buddy punching" risk; PIN-only kiosks without photo or biometric verification are vulnerable unless paired with supervision or additional controls.
- Open-source kiosk solutions vary in maturity: **OrangeHRM TimeClock Lite** is web-based with no geofencing or biometrics in the free edition ; **Kimai Kiosk Plugin** requires a commercial plugin license for full functionality .
- SaaS kiosk features are often gated behind specific plan tiers (e.g., Gusto requires Plus/Premium, QuickBooks requires specific subscriptions); verify eligibility before planning deployment.
- Shared kiosk devices should be locked down with browser kiosk mode or dedicated apps to prevent unauthorized browsing or access to other applications.

---

**Made for small business owners, operations managers, HR administrators, and developers building transparent, self-hostable punch terminal systems.**  
Let's make workforce time clock kiosks more open, affordable, and user-controlled.
