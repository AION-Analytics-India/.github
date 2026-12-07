# AION Prahari · India

**Prahari checks your Android phone, on the phone, and shows only what needs your attention.**

Status, as on the [product page](https://aionanalytics.in/models/prahari) (7 December 2026): pilot; Android; English. The app is downloaded by email from the page, and each feature there is labelled Live, In pilot or Planned. Subscriptions open after the pilot and are not on sale. It has not been tested against real spyware; how much spyware it finds is unmeasured. A match is a reason to look closely, not proof.

[Product page](https://aionanalytics.in/models/prahari) · [For organisations](https://aionanalytics.in/models/prahari/enterprise) · [Comparison and sources](COMPARISON.md) · [Diagrams](../DIAGRAMS.md) · [Publication status](../PUBLICATION_MANIFEST.md) · [Sargas (LT / EN)](../sargas/README.md)

## What individuals can use it for

- Review registered accessibility services and device administrators, particularly unfamiliar services with powerful access.
- Enable the optional local DNS filter to refuse listed domains and review local **blocked requests**. Keep or selectively allow an individual domain.
- Investigate an Android diagnostic report with available known spyware/security indicators and identify which checks were not possible.
- Follow explanations to Android settings and decide whether to change access or uninstall an app.

**Important:** a service's registration does not establish abuse. The DNS block log does not identify the requesting app. A negative diagnostic cannot rule out spyware. The comprehensive per-app contacts, messages, microphone, camera, files and location permission inventory is not yet validated.

## Why India needs more specific public guidance

CERT-In documented a March 17, 2026 campaign distributing fake RTO/e-Challan Android APKs, including malicious apps impersonating government notices. The campaign targeted sensitive financial information. The advisory recommends avoiding untrusted APKs, reviewing powerful permissions and enabling Google Play Protect. **There is no evidence in this documentation that Prahari detects the named malware.**

[Read CERT-In advisory](https://www.cert-in.org.in/s2cMainServlet?CACODE=CICA-2026-3492&pageid=PUBADV01).

Example: someone receives a purported challan APK in a messaging app. The workflow the advisory points to is to verify the challan through the official government service, avoid installing the file, keep Android updated, and examine access settings. Prahari's existing observations can supplement that workflow, **not replace it**.

## Why institutions might evaluate it

Organisations responsible for people at risk can request a pilot on the [organisations page](https://aionanalytics.in/models/prahari/enterprise), where each feature is labelled Available in pilot, In development or Design. Each person installs the app on their own Android phone; the institutional review dashboard and location integrity for check-ins are Design only, and nothing like a check-in is sent from any phone today. Prahari is not a mobile device management system. Any future organisation view must be scoped to necessary findings, with a lawful basis and safeguards for personal devices.

## Plans

No price is published here. The product page lists what is free, what the 30-day trial includes and what the Personal features are; subscriptions open after the pilot and are not on sale ([product page](https://aionanalytics.in/models/prahari)).

## Known constraints

Android's VPN permission is required for the optional filter; another VPN or specified Private DNS may block this mode. DNS-only blocking cannot inspect message contents or attribute a request to an app. Android does not allow ordinary apps to enforce root prevention. Detection sensitivity and false-positive rate against real spyware have not been measured.

[Compare with existing tools](COMPARISON.md) · [View diagrams](../DIAGRAMS.md) · [Download (by email)](https://aionanalytics.in/models/prahari) · [Organisation pilot request](https://aionanalytics.in/models/prahari/enterprise)
