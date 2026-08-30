# AdMob Configuration — RomaniReady

Internal reference document for AdMob app registration and ad unit IDs.  
**Do not share API keys or PATs. This file contains only public AdMob IDs.**

---

## App Registration

| Field | Value |
|---|---|
| AdMob App Name | RomaniReady |
| AdMob App ID | `ca-app-pub-1306237465756584~1704609653` |
| Bundle ID | `com.defnota.RomaniReady` |
| Platform | iOS |
| `GADApplicationIdentifier` in Info.plist | `ca-app-pub-1306237465756584~1704609653` |

Note: RomaniReady and MagyarReady share the same AdMob publisher account (`ca-app-pub-1306237465756584`). The app-suffix and unit-suffix IDs are distinct — do not swap them between apps.

---

## Production Ad Unit IDs

| Ad Type | Ad Unit ID |
|---|---|
| Banner | `ca-app-pub-1306237465756584/3616457125` |
| Interstitial | `ca-app-pub-1306237465756584/7364130440` |

### Ad Placement

- **Banner**: Anchored to the bottom safe area on all 4 tab root views (Home, Interview, Flash Cards, Profile). Hidden when `isPremium = true`.
- **Interstitial**: Shown on detail-view exits (flash card deck, interview category), with cooldown and frequency cap. Gated by `AdManager.shared`. Suppressed during Full Mock Interview. Hidden when `isPremium = true`.

---

## Test Ad Unit IDs

Used only during development when `AdConfig.useTestAds = true`.

| Ad Type | Test Ad Unit ID |
|---|---|
| Banner | `ca-app-pub-3940256099942544/2934735716` |
| Interstitial | `ca-app-pub-3940256099942544/4411468910` |

> **Production builds must have `AdConfig.useTestAds = false`.** This is enforced in the "Never Do This" rules in `CLAUDE.md`.

---

## Consent & Privacy (UMP)

**SDK:** `GoogleUserMessagingPlatform` (Swift Package Manager)  
**Implementation file:** `RomaniReady/Utilities/ConsentManager.swift`

### Consent Flow

1. `UMPConsentInformation.sharedInstance.requestConsentInfoUpdate(with:)` — fetches user's consent status
2. `UMPConsentForm.loadAndPresentIfRequired(from:)` — shows GDPR form if required (EEA users)
3. `ATTrackingManager.requestTrackingAuthorization()` — iOS ATT prompt for IDFA
4. `MobileAds.shared.start()` — starts ads only if `canRequestAds == true`

### Required: Configure UMP Form in AdMob Console

The consent form must be configured at:  
**AdMob Console → Privacy & Messaging → IDFA**  
for App ID `ca-app-pub-1306237465756584~1704609653`.

Until this is done, the app logs: `[Consent] no form(s) configured` — ads still serve using cached consent status.

### ATT Usage Description (in Info.plist)

```
NSUserTrackingUsageDescription = "RomaniReady uses the advertising identifier to show you 
relevant ads that help support the free version of the app. You can opt out at any time in 
iOS Settings → Privacy & Security → Tracking."
```

---

## Revenue Streams Summary

| Stream | Status | Notes |
|---|---|---|
| AdMob Banner | ✅ Active | Production IDs set, `useTestAds = false` in Release |
| AdMob Interstitial | ✅ Active | Frequency-capped, suppressed during mock interview |
| IAP Monthly $9.99 | ✅ Active | ID: `com.defnota.RomaniReady.premium.monthly` |
| IAP Lifetime $99.99 | ✅ Active | ID: `com.defnota.RomaniReady.premium.lifetime` |
| Amazon Affiliate | ✅ Active | Tag: `defnota-20` |
| UMP Consent Form | ⚠️ Needs Console Config | Configure in AdMob → Privacy & Messaging |
