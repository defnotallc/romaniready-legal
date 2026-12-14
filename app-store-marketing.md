# App Store Marketing — RomaniReady

App Store Connect listing copy and submission reference.  
**Last updated:** August 29, 2026 (v1.0 build 7)

---

## App Identity

| Field | Value |
|---|---|
| App Name | RomaniReady |
| Subtitle | Romanian Citizenship Prep |
| Bundle ID | `com.defnota.RomaniReady` |
| Version | 1.0 (build 7) |
| Primary Category | Education |
| Secondary Category | Reference |
| Age Rating | 4+ |
| Base Price | Free |

---

## Promotional Text

*(170 chars max — can be updated without a new review)*

```
Prepare for Romanian citizenship: 394 flash cards, 170 interview questions, and personalized guidance for Art. 8, Art. 10, and Art. 11 pathways.
```

Character count: 144

---

## Description

*(4,000 chars max)*

```
RomaniReady is the complete preparation guide for Romanian citizenship — whether you're pursuing descent reacquisition (Art. 10/11), naturalization (Art. 8), or planning residency.

STUDY & LANGUAGE
• 394 flash cards across 25 categories, with spaced repetition (SM-2)
• B1 CEFR exam trainer for the Law 14/2025 certificate requirement
• Text-to-speech with native Romanian voice (Ioana)
• 9 guided conversations for real-world practice
• Translation tool with ro-RO ↔ en-US support

INTERVIEW PREPARATION
• 170 interview questions covering every ANC examination topic
• Answers personalized to your background, family history, and residence
• Full mock interview with voice playback and word-by-word highlighting
• Mock exam mode with PASSED/FAILED scoring (70% threshold)

PATHWAY GUIDANCE
• Detailed guidance for Art. 8 (naturalization), Art. 10, and Art. 11 (descent)
• Eligibility scanner — enter your profile, get ranked pathway results
• Side-by-side pathway comparison
• 6-step ANC application process tracker
• Study plan with countdown to your interview date

LEGAL & CONSULAR RESOURCES
• 69 legal document definitions (apostille, cazier, legalizare, and more)
• 34 Romanian consulates worldwide with contact details
• Consulate locator using your current location
• Document validity tracker with 30-day expiry reminders
• Appointment tracker for ANC filings, biometrics, and oath

All content is verified against primary Romanian legal sources: Law 21/1991 as amended by Law 14/2025 and OUG 16/2026. Content audit completed August 2026.

ROMANIREADY PREMIUM
Unlock the full experience:
• Monthly: $9.99/month — cancel anytime
• Lifetime: $99.99 — one-time purchase, no recurring charges

Subscription automatically renews unless cancelled at least 24 hours before the end of the current period. Manage or cancel in your Apple ID settings.
```

---

## Keywords

*(100 chars max — no spaces after commas)*

```
Romanian citizenship,ANC,dual citizenship,B1 exam,repatriation,cetățenie,ancestry,flash cards
```

Character count: 94

---

## What's New (v1.0)

```
Initial release.
```

---

## URLs

| Field | URL |
|---|---|
| Support URL | https://github.com/defnotallc/romaniready-legal/blob/main/support.md |
| Privacy Policy URL | https://github.com/defnotallc/romaniready-legal/blob/main/privacy-policy.md |
| Marketing URL | *(leave blank)* |

---

## In-App Purchases

### Product 1 — Auto-Renewable Subscription

| Field | Value |
|---|---|
| Reference Name | RomaniReady Premium Monthly |
| Product ID | `com.defnota.RomaniReady.premium.monthly` |
| Subscription Group | RomaniReady Premium |
| Duration | 1 Month |
| Price | $9.99 USD |
| Display Name | RomaniReady Premium |
| Description | Unlock all flash cards, mock interview, pathway guides, and eligibility tools. Cancel anytime. |

### Product 2 — Non-Consumable

| Field | Value |
|---|---|
| Reference Name | RomaniReady Premium Lifetime |
| Product ID | `com.defnota.RomaniReady.premium.lifetime` |
| Type | Non-Consumable |
| Price | $99.99 USD |
| Display Name | RomaniReady Lifetime |
| Description | Everything in RomaniReady, forever. One-time purchase. |

---

## App Review Notes

```
RomaniReady is an educational reference app for Romanian citizenship applicants. No account or login is required.

IN-APP PURCHASES
Both products can be tested with a Sandbox Apple ID:
- RomaniReady Premium Monthly ($9.99/month) — Product ID: com.defnota.RomaniReady.premium.monthly
- RomaniReady Lifetime ($99.99) — Product ID: com.defnota.RomaniReady.premium.lifetime

Sandbox account credentials: provided in App Store Connect review notes (not stored in this repository).

PERMISSIONS
- Location: Requested only when the user opens the Consulate Locator section. Not requested at launch.
- Notifications: Requested only when the user enables study reminders in Settings. Not requested at launch.

ADVERTISING
The app displays banner and interstitial ads to free users via Google AdMob. Test ad units are active in the review build; production units activate in Release builds only.

CONTENT
All Romanian statutory law referenced in the app is from publicly available primary sources (Law 21/1991 and amendments). The app contains no user-generated content.
```

---

## Screenshots Guide

**Required:** 6.9" iPhone (iPhone 16 Pro Max — 2868 × 1320 px @3x). Minimum 3, maximum 10.

| # | Screen | What to show |
|---|---|---|
| 1 | Home tab | Pathway card, upcoming appointment widget, study streak |
| 2 | Flash Card session | Romanian card front/back with SM-2 buttons |
| 3 | Interview Prep | Question with personalized Romanian answer |
| 4 | Pathway detail | Art. 10 or Art. 8 — document checklist expanded |
| 5 | Eligibility Scanner | Ranked pathway results card |
| 6 | B1 Exam Trainer | Listening/reading practice screen *(optional)* |

Capture screenshots in Release configuration or with `AdConfig.screenshotMode = true` to hide ads in screenshots.
