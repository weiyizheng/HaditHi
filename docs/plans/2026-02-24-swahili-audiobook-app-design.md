# HaditHi — Swahili Audiobook App Design Document

**Date:** 2026-02-24
**Status:** Approved

---

## North Star

> *Every Swahili speaker can hear the stories of their world in their own language.*

**What HaditHi is:**
- Audiobooks in Swahili, for Swahili speakers, priced for Swahili markets
- Mobile-first, offline-first, M-Pesa native
- A cultural product, not just a tech product — rooted in East African storytelling tradition
- Accessible to anyone with a $50 Android phone

**What HaditHi is not:**
- A translation service or dubbing platform
- A podcast app or general audio platform
- A Western product localized for Africa (built for the market, not adapted to it)
- Premium-priced like Audible ($15/month is 3-4x what this market will pay)

**Differentiators:**

| Factor | Audible | Spotify | HaditHi |
|---|---|---|---|
| Swahili content | Near zero | Near zero | 100% focus |
| Offline support | Yes (premium) | Yes (premium) | Core feature, free tier |
| M-Pesa payment | No | No | Native |
| Price point | ~$15/month | ~$10/month | ~$2-4/month |
| Built for low-end Android | No | No | Yes |
| Cultural fit | Western | Western | East African |

The real differentiator isn't features — it's **focus**. Audible could enter this market tomorrow but won't, because 200M Swahili speakers isn't big enough for them. It's big enough for HaditHi.

---

## Problem & Vision

**Problem:** 200M Swahili speakers have essentially no access to professionally produced audiobooks in their language. Existing platforms (Audible, Spotify) ignore this market. Classic literature exists in public domain but is inaccessible as audio.

**Vision:** A mobile-first audiobook app for Swahili speakers, starting with copyright-expired classics, distributed via Android with M-Pesa payments — the Audible of East Africa.

**Success criteria for validation:**
- 1,000 paying subscribers within 6 months of launch
- Retention: 40%+ of subscribers renew month 2
- Cost to produce one audiobook under $200

---

## Product Design

**Platform:** Android app (iOS later). Mobile web as fallback for discovery/marketing only.

**Core features (MVP):**
- Library of 20-30 Swahili audiobooks at launch
- Offline download (critical for data-sensitive users)
- M-Pesa payment integration
- Basic playback controls (speed, sleep timer, bookmark)
- Simple user accounts (phone number OTP, no email required)

**Out of MVP scope:**
- User reviews, social features
- Podcasts or original content
- iOS app
- Web streaming
- Multiple languages

**Content at launch:** Mix of translated Western classics in public domain + original Swahili public domain literature (e.g. Shaaban Robert).

**Audio production — TTS first:**
- Use Google Cloud TTS or Microsoft Azure TTS for Swahili
- Zero production overhead, scales instantly, near-zero marginal cost per book
- If subscribers pay despite TTS quality → introduce human narrators as a "Premium" tier
- Human narration is a growth lever, not a launch requirement

---

## Business Model

**Monetization: Freemium + Subscription**

- **Free tier:** 3-5 books permanently free (acquisition tool)
- **Paid tier:** KES 300-500/month (~$2-4 USD) — unlocks full library
- **Payment:** M-Pesa via Safaricom Daraja API

*Note: Exact price point is an assumption to validate with the landing page test before launch.*

**Unit economics (rough):**
- TTS cost: ~$0.004 per 1,000 characters — full book under $2 to produce
- Hosting/storage: ~$5-10/month for full library
- M-Pesa transaction fee: ~1-2% per transaction
- At 1,000 subscribers × KES 400 = KES 400,000/month (~$3,000 USD)

**Revenue ceiling:** Kenya alone has 15M+ smartphone users. 0.1% conversion = 15,000 subscribers = ~$45,000/month.

**Not doing:** Advertising, one-time purchases.

---

## Tech Stack

**App:** React Native (Android-first, iOS-ready)

**Backend:** Supabase — auth (phone OTP), database, file storage

**Audio production pipeline:**
- Google Cloud TTS API (Swahili support, pay-per-use)
- Pre-generate all audio files offline, store as MP3
- Serve from Supabase Storage or AWS S3

**Payments:** Safaricom Daraja API (M-Pesa)

**Analytics:** PostHog

**Not building:** Custom CMS, streaming infrastructure, custom auth

**Estimated monthly infra cost at launch:** Under $50

---

## Go-to-Market

**Target early adopters:** Urban Kenyan smartphone users, 18-35, educated, already consuming mobile content.

**Channels:**
- TikTok/Instagram Reels — short Swahili audiobook excerpt clips
- Swahili Facebook groups — organic distribution, free
- University partnerships (Nairobi, Moi, Kenyatta) — free student access to seed users
- Kenyan book clubs — word of mouth among target demographic

**Pre-launch validation (before writing any code):**
1. Build a simple landing page: "Swahili audiobooks on your phone — join the waitlist"
2. Run ~KES 5,000 (~$40) Facebook ads targeting Kenya
3. If 200+ signups → demand validated, proceed to build
4. Offer waitlist "founding member" pricing to test price sensitivity

**Launch sequence:** Nairobi first → expand to Tanzania once Kenya is working.

---

## Key Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Swahili TTS quality too poor to retain users | Medium | Test with real users before building |
| Willingness to pay lower than expected | Medium | Validate with landing page before building |
| Public domain Swahili content is scarce | Medium | Audit available titles before committing to 20-30 book target |
| M-Pesa integration complexity | Low | Daraja API is well-documented |
| Competitor launches first | Low | No serious player in this space currently |
| No technical co-founder | High | Most critical risk — find a developer partner before anything else |
| No connection to Kenya/East Africa | High | Building from the outside makes user research, hiring, and trust harder — find a Kenyan co-founder or advisor early |
| No Swahili language knowledge | High | Landing page copy and product must feel culturally authentic — hire a Swahili-speaking cultural advisor before launch; do not rely on Google Translate |
| Swahili translations of classics may be copyrighted | High | Public domain covers original Western texts, not necessarily their Swahili translations — consult a lawyer before using any translated content |

---

## Immediate Next Steps

1. Check domain availability — hadithi.app, hadithi.co, hadithi.africa
2. Find a Kenyan co-founder or cultural advisor — this is a prerequisite for authentic product and go-to-market
3. Consult a lawyer on content licensing — clarify which Swahili translations are safe to use before committing to a content strategy
4. Audit available Swahili public domain titles (gut-check the 20-30 book target)
5. Test Google Cloud TTS Swahili quality — generate a sample chapter
6. Build landing page (with Swahili advisor reviewing copy) and run $40 Facebook ad test
7. Find a technical co-founder or developer partner
