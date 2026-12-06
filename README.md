# Course Funnel Automation

An end-to-end automated sales and delivery funnel for a recorded online course
for English teachers (Claude for Teachers, by Comino Academy).
From the first ad click to daily lesson delivery, no manual steps are needed.

Built solo: I design the product logic and architecture, and build with AI coding tools.

## Funnel overview

```mermaid
flowchart TD
    A[Instagram / Meta Ads] --> B[Landing page<br/>claudecourse.cominoacademy.com]
    B --> C[WayForPay checkout]
    C -->|payment webhook| D[Own backend<br/>PHP + MySQL]
    D --> E[Meta Conversions API<br/>server-side Purchase event]
    D --> F[Google Sheets<br/>auto-filled student list]
    D --> G[Telegram bot<br/>Comino Academy]
    G --> H[Day 1 to Day 5 lessons<br/>one new video per day, 9:00]
    H --> I[Day 5: consultation offer<br/>booking form]
    H --> J[Telegram community<br/>promo codes, Q&A, support]
```

## How it works

1. **Acquisition.** Targeted Meta Ads (Instagram) drive cold traffic to a landing page (Ukrainian-language, for the Ukrainian-speaking teacher market).
2. **Payment.** WayForPay checkout, with the price shown in USD and converted automatically.
3. **Fulfilment.** A payment webhook hits my own PHP/MySQL backend, which records the buyer and unlocks access.
4. **Tracking.** The backend sends a server-side Purchase event to Meta (Conversions API), so ad optimisation does not depend on browser cookies.
5. **Delivery.** A Telegram bot sends one lesson per day at a fixed time, with forwarding protection on the videos.
6. **Upsell.** After the last lesson, the bot offers a paid 1-to-1 methodology consultation and links to a booking form.
7. **Retention.** Buyers join a Telegram community with a curator, promo codes and support topics.
8. **Back-office.** Student data is mirrored to a Google Sheet automatically, so there is no manual bookkeeping.

## Design decisions

- **Own server instead of no-code glue.** Early versions of my products used Make and SendPulse. I moved this funnel to a custom PHP/MySQL stack to cut subscription costs and gain control (the same approach as my other live product, Boostabulary).
- **Telegram as the delivery channel.** Teachers already use it daily, so completion rates are higher than with email.
- **Refund guarantee built into the flow.** A buyer who decides the course is not for them can ask for a refund before day 2 starts.

## Stack

PHP 8, MySQL, Telegram Bot API, WayForPay, Meta Ads and Conversions API, Google Sheets API, cPanel hosting.

## Other projects

- **Boostabulary** (https://boostabulary.com): spaced-repetition vocabulary platform with LLM-generated Cambridge-style exercises.
- **Comino ESL** (https://esl.cominoacademy.com): storefront for protected interactive lesson materials.
- **Zlatka Study Buddy** (https://aizlatka.com): AI Telegram bot for learning Bulgarian.

## Author

Mariia Bilous, EFL methodologist (DELTA, CELTA) and solo builder, based in Bulgaria.
