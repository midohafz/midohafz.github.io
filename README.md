# Pi Lingo Bridge

**Bite-sized Arabic language learning hub and interactive AI Arabic Tutor built for the Pi Network ecosystem.**

- **Live App URL:** https://midohafz.github.io
- **Privacy Policy:** https://midohafz.github.io/privacy.html
- **Developer:** `@midohafz` / `@midohafez55`

---

## Overview

**Pi Lingo Bridge** makes learning essential Arabic accessible, structured, and interactive for Pioneers worldwide. Built with **Pi SDK v2**, the application combines step-by-step Arabic lessons (with full diacritics, phonetic transliteration, and English meanings), a real-time interactive AI Arabic Tutor, and a transparent dual-mode Pi payment workflow.

---

## Key Features

- **Seamless Pi SDK v2 Authentication:**
  - Supports **Sign in with Pi** (`username` and `payments` scopes) inside Pi Browser.
  - Includes a smart **6-second timeout fallback** to a Demo Session so external reviewers and testers can explore the entire experience smoothly without UI hangs.
- **Structured Bite-Sized Arabic Lessons:**
  - **Lesson 1:** Greetings & Introduction
  - **Lesson 2:** Introductions, Well-being & Gratitude
  - **Lesson 3:** Essential Numbers & Everyday Phrases
  - Each phrase displays vocalized Arabic script (with diacritics), transliteration, and English translation.
- **Interactive AI Arabic Tutor:**
  - Responds in real time to greetings, introductions, well-being questions, thanks, and number prompts in both English and Arabic.
  - Includes one-tap quick practice chips for immediate learner engagement.
- **Dual-Mode Pi Payment Flow (`0.01 Pi` Test):**
  - **Demo Simulation Mode:** Visualizes the complete 3-step Pi payment lifecycle (*Create Payment → Server Approval → Server Completion*) on static hosting.
  - **Live SDK Flow:** Calls `Pi.createPayment` directly inside Pi Browser and documents backend `/approve` and `/complete` integration points.

---

## Project Structure

```text
├── index.html          # Main Pi Lingo Bridge web app & Pi SDK v2 integration
├── privacy.html        # Dedicated Privacy Policy page
├── validation-key.txt  # Pi domain ownership verification file
└── README.md           # Project documentation
