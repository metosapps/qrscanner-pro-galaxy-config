# QR Scanner Pro Galaxy Remote Config

Exclusive package: `com.qrpro.scanner.gx`.
Manifest AdMob App ID: `ca-app-pub-3289974964220873~1766489685`.
Current revision: 4. Mode: production. Ads enabled: true. Production approval: true.

On November 26, 2026 the owner confirmed Galaxy 1.0.4 (version code 5) is live
and explicitly authorized production advertising. Revision 4 enables App Open,
Interstitial, Native, Rewarded and Rewarded Interstitial, retaining the five real
units supplied in the owner's October 13, 2026 AdMob screenshot. Rewarded formats
are user-requested access offers, not automatic scan ads. IAP settings, links and
pacing are unchanged: four scans per interstitial opportunity, 120-second shared
automatic fullscreen cooldown, 300-second app-open cooldown and at least 30
seconds in the background before a warm app-open return.
The screenshot also lists banner `ca-app-pub-3289974964220873/2530287305`;
the app has no banner placement, so this unit is not configured.

Galaxy 1.0.4 (version code 5) is a non-debuggable Release build. It defaults to OFF
and rejects cached/remote test mode. Debug builds can never use production units.
Consent, Premium/trial/reward access, global/per-format switches and pacing still apply.
The first-install trial suppresses all ads, including test ads.

## Activation Checks

Publication and owner authorization were confirmed for revision 4. AdMob consent
setup and actual serving still need device/account verification:

1. Confirm app registration and Privacy & messaging in AdMob.
2. Reconfirm the five staged unit IDs belonging to publisher `3289974964220873`.
3. Set `ad_mode` to `production` and `production_ads_approved` to true.
4. Set `ads_enabled` true, enable desired per-format switches, and increment `config_revision`.
5. Reopen the app to fetch the new config, then verify SDK requests and impressions.

No APK update is needed for a mode/unit change with this release. The manifest App ID
cannot change remotely. Wrong packages, unknown modes, unapproved production mode,
demo/placeholder/other-publisher production units fail closed.

Rollback: set `ads_enabled` false or `ad_mode` off, then increment config_revision.
Valid config is cached; failed fetches/malformed payloads retain last-known-good data.
Edits apply after a successful fetch on app startup, not instantly to every running app.

Use debug builds for demo validation, not the archived 1.0.0 test-ad Release APK.
The archived Galaxy 1.0.1 hides purchases and rewarded offers. Galaxy 1.0.4 includes
Samsung IAP and optional rewarded offers. Only compiled placements can be enabled remotely.
Do not treat this configuration as store approval or production-serving evidence:
https://developers.google.com/admob/android/test-ads

The older `qrscanner-pro-config` repository remains unchanged for older/Play builds.
Support/website fields are metadata; only links already consumed by the Android app
are applied automatically. Store purchases require registered Samsung IAP products
and transaction/restore verification; ad activation does not prove purchase success.
