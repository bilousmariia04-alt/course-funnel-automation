# Course Funnel Automation

An automated sales and delivery funnel for **«Claude для вчителів англійської: 5 днів практики»**, a recorded 5-day course for English teachers by **Comino Academy**.

**Live site:** [claudecourse.cominoacademy.com](https://claudecourse.cominoacademy.com)

Everything from the first ad click to the certificate runs without manual steps. A person sees an ad, pays, opens the Telegram bot and gets one lesson a day. After the course they take a short test, receive a PDF certificate and are asked for feedback. The course owner manages students, texts and lessons from a web admin panel.

Built solo by **Mariia Bilous** (EFL methodologist, DELTA/CELTA) with AI coding tools.

---

## Funnel at a glance

```mermaid
flowchart LR
    A[Meta / Instagram ads] --> B[Landing page<br/>claudecourse.cominoacademy.com]
    B -->|«Записатися»| C[WayForPay checkout]
    C -->|server webhook| D[(Course backend<br/>PHP + JSON store)]
    C -->|redirect| E[Thank-you page /dyakuyu]
    E -->|t.me/bot?start=code| F[Telegram bot]
    D --> F
    F -->|Day 1–5, 09:00 Kyiv| G[Daily lessons]
    G --> H[Consultation invite]
    H -->|+24 h| I[Final test<br/>10 questions, 70%]
    I -->|passed| J[PDF certificate]
    J --> K[Feedback form]
    F -.-> L[Closed Telegram community]
    F -.-> M[Curator questions & Help<br/>answered inside the bot]
```

## How it works, step by step

### 1. Traffic and landing page
- Meta (Instagram) ads lead to a PHP-rendered landing page in Ukrainian.
- All texts, prices, reviews (video + screenshots) and FAQ are edited in plain PHP data files, no CMS.
- A cookie banner asks for consent. The Meta Pixel loads only after the visitor accepts.

### 2. Payment
- The «Записатися» button opens a **WayForPay** payment button.
- WayForPay calls the backend webhook (`wfp-callback.php`). The backend checks the HMAC-MD5 signature and stores the order as a student record with status `Active`.
- Declined and expired payments are logged but do not create access.

### 3. Thank-you page and bot binding
- After payment WayForPay returns the buyer to `/dyakuyu`.
- The page builds a personal deep link `t.me/<bot>?start=<md5(orderReference)>` and opens Telegram automatically after a few seconds.
- When the buyer presses **Start**, the bot matches the code to the paid order and binds their Telegram chat. If the code is missing, the bot asks for the email used at checkout.
- If something fails, the buyer can write to support and access is activated manually from the admin panel.

### 4. Lesson delivery
- A **cron job runs every hour**. Lessons go out once a day at **09:00 Kyiv time**.
- Day 1 arrives the day after the buyer presses Start, then one day per lesson (5 days).
- Each lesson is a chain of messages: video, text, files (notes, worksheets) and inline buttons.
- Day 5 ends with a separate invitation to a 1-to-1 consultation.

### 5. Test and certificate
- 24 hours after the last lesson the bot offers a **final test**: 10 multiple-choice questions, pass mark 70%, up to 3 attempts. Correct answers are spread evenly across A–D.
- After passing, the bot asks for the name to print and sends a **PDF certificate**. It is generated on the server from the designer's blank (tFPDF + FPDI, Onest font).
- Then the bot sends the closing messages and a link to the **feedback form** (Fillout).

### 6. Support and community
- Persistent buttons under the chat: **Community**, **Help**, **Question to the curator**.
- «Question to the curator» works during the course and 14 days after it. «Help» works at any time.
- Messages are forwarded to the admins in the bot. Admins answer with Telegram **Reply**, and the student gets the answer from the bot. Personal contacts are never exposed.
- The community is a closed Telegram group (join by request) with promo codes for the materials shop.

### 7. Admin panel
- Password-protected web panel (`/admin/`).
- **Students:** status, lessons sent, Telegram binding, test results, certificates, filters, export.
- **Statistics:** payments, active students, test passed/failed, certificates issued, average score.
- **Courses:** lessons, bot texts, test questions, certificate and support period are edited in the browser. Each course has its own settings, so new courses can be added without code.
- **Roles:** owner and director accounts; a director can manage only her own courses.
- **Broadcasts:** `/rozsylka` command in the bot sends one message (with a button) to a chosen group of students.

### 8. Analytics
- **Meta Pixel** events, sent only after cookie consent:

| Event | When |
|---|---|
| `PageView` | Any page opened |
| `ViewContent` | Visitor scrolled to the price block |
| `InitiateCheckout` | Click on «Записатися» |
| `Purchase` | Thank-you page, **only for a payment confirmed by WayForPay**, once per order (`eventID` = order hash) |
| `Contact` | Click on email or Telegram contact |
| `ReviewVideoPlay` (custom) | Play on the video review |

- **Conversions API** is connected through **Meta's Conversions API Gateway**. It mirrors pixel events server-side; Meta deduplicates browser and server copies.

## Architecture

```mermaid
flowchart TB
    subgraph Browser
        L[Landing / Thank-you / Legal pages]
        PX[Meta Pixel after consent]
    end
    subgraph Hosting[cPanel shared hosting]
        WEB[index.php + app/views]
        WH[wfp-callback.php]
        BOT[tg-bot.php<br/>Telegram webhook]
        CRON[cron-lessons.php<br/>hourly]
        ADM[admin/]
        STORE[(Private JSON store<br/>outside webroot)]
        CERT[certificate.php<br/>tFPDF + FPDI]
    end
    WFP[WayForPay] --> WH --> STORE
    TG[Telegram Bot API] <--> BOT
    BOT <--> STORE
    CRON --> STORE
    CRON --> TG
    BOT --> CERT
    ADM <--> STORE
    L --> WEB
    PX --> GW[Meta CAPI Gateway] --> META[Meta Ads]
```

## Design decisions

- **Own PHP code instead of no-code tools.** Earlier products ran on Make and SendPulse. A small PHP app on ordinary shared hosting removed monthly subscriptions and gave full control over the logic.
- **No database server.** Data lives in JSON files in a private folder outside the web root, written with file locks. For a course with hundreds of students this is simpler to host and back up than MySQL.
- **Secrets stay out of code.** Tokens and payment keys are kept in a separate `secrets.php` outside the web root.
- **Telegram as the delivery channel.** Teachers already use it every day, and lessons arrive as normal messages with no app to install.
- **Everything editable without a developer.** Lessons, bot texts, test questions and landing texts are edited in the admin panel or plain data files.
- **Honest analytics.** `Purchase` fires only for confirmed payments, so ad optimisation learns from real buyers.
- **Clear refund rule.** Full refund if the buyer writes before Day 2 opens.
- **Versioned legal documents.** The public offer and privacy policy keep numbered archived editions.

## Stack

PHP 8 (no framework) · JSON file storage with `flock` · Telegram Bot API (webhook + cron) · WayForPay · Meta Pixel + Conversions API Gateway · tFPDF + FPDI for PDF certificates · Fillout (feedback form) · cPanel shared hosting

## Other projects

- **[Boostabulary](https://boostabulary.com)**: spaced-repetition vocabulary platform
- **[Comino ESL](https://esl.cominoacademy.com)**: storefront for interactive lesson materials
- **[Zlatka Study Buddy](https://aizlatka.com)**: Telegram bot for learning Bulgarian

## Author

**Mariia Bilous**, EFL methodologist and teacher trainer, Comino Academy.
