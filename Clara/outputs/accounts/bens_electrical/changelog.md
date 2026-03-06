# Changelog: Ben's Electrical Solutions

## [v2.0] - 2026-03-06
### Added
- **Primary Routing Number**: Integrated `403-870-8494` for all daytime and emergency transfers.
- **Pricing Structure**: Added a standard visit fee of `$115` (covering the first 30 minutes) and tiered labor rates of `$49` per additional half-hour.
- **Multi-Channel Notifications**: Enabled SMS alerts to Ben's mobile and email notifications to `info@benselectricsolutionsteam.com` for every new call.
- **Key Contact**: Identified **Shelley Manley** as the primary point of contact and account manager.

### Changed
- **After-Hours Logic**: Updated from a general emergency flow to a restricted policy where only **Shelley / G&M Pressure Washing** receives priority after-hours routing.
- **Business Hours**: Confirmed operational hours as **8:00 AM - 5:00 PM MST**.
- **Job Creation**: Set `create_servicetrade_job` to `true` to automate record-keeping upon call completion.

### Resolved Unknowns from v1
- [x] Confirmed business hours and timezone.
- [x] Captured primary and emergency transfer phone numbers.
- [x] Defined specific ServiceTrade integration requirements.
- [x] Finalized after-hours routing fallback (Clara info gathering + SMS notification).

---
## [v1.0] - 2026-03-06
### Initial Draft (Demo Call Extraction)
- Extracted basic business profile: Electrical Service Provider.
- Identified core services: Residential, Commercial, and Service Calls.
- Listed initial emergency triggers: Power loss, burning smells, sparking panels.
- Flagged missing operational data (hours, numbers, and pricing) for the Onboarding stage.