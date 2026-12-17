# Speakout 3rd Edition B1 — Unit 1 Quick Quiz (Version A)

A zero-dependency, single-file offline exam web application designed for **in-class student-device testing** on phones, tablets, and laptops. Built specifically for **Speakout 3rd Edition B1 — Unit 1 Quick Quiz (Version A)**, it runs completely offline in any modern browser and guides students from timed assessment to verified Telegram group submission and interactive answer review.

---

## Key Features

### Assessment & Anti-Copying
- **25 Curriculum-Aligned Questions** across three diagnostic sections:
  - **Grammar** (10 items) — Present Simple vs. Continuous, verb patterns (`-ing` / `to`-infinitive), and modifiers.
  - **Vocabulary** (10 items) — Relationships, personality adjectives, jobs, and work collocations.
  - **How To** (5 items) — Everyday polite phrases and short two-speaker dialogues.
- **Unique Per-Device Shuffling:** Both the 25 questions and their A–D answer choices are independently shuffled via the Fisher-Yates algorithm on every attempt so neighboring students cannot copy answers.
- **15-Minute Countdown Timer:** Features visual warning states at 3 minutes and 1 minute remaining, plus automatic submission when time expires.
- **Lightweight Exam Proctoring:** Tracks tab switches and app focus losses (with debounced `visibilitychange` and `blur` listeners), displays a return warning toast, and disables text selection, right-click, copy/paste, and common inspect shortcuts during the active exam.

### Mobile-First Exam Experience
- **Interactive Gap-Fill & Dialogue Cards:** Selecting an option slots the word directly into the sentence blank or two-speaker exchange so students can read the full structure in context.
- **5×5 Question Navigator & Flagging:** Jump to any question, track answered/unanswered progress at a glance, and flag tricky items for review before submitting.
- **Accessibility & Classroom Polish:** Includes a persistent **Light / Dark mode** toggle and adjustable **Font Size (`A-` / `A+`)** controls (`14px`–`20px`).

### Verification, Telegram Gate & Post-Quiz Review
- **Offline SHA-256 Verification Receipt:** Generates a tamper-resistant 12-character verification code (`XXXX-XXXX-XXXX`) using a pure-JavaScript SHA-256 implementation (no HTTPS or Web Crypto API required, so it works reliably over `file://` and mobile storage).
- **Mandatory Telegram Group Sharing Gate:** Students must tap **Send Result to Telegram Group** (opening Telegram's group picker with their formatted score receipt pre-filled and silently copied to the clipboard as a backup) before unlocking the answer key.
- **Filterable Diagnostic Review:** Breaks scores down by **Grammar (`/10`)**, **Vocabulary (`/10`)**, and **How To (`/5`)**, and unlocks an answer review filterable by *All*, *Incorrect*, *Correct*, or section—complete with collapsible **Why?** grammar and usage explanations.

---

## How to Use in Class

### Option 1: Direct Offline File (No Internet Needed During Exam)
1. Download `speakout_b1_u1_quick_quiz_a.html`.
2. Share the single HTML file with students (via Telegram, AirDrop, classroom LMS, or local folder).
3. Students open the file in their mobile browser, enter their **Full Name** (and optional **Class / Group**), and tap **Start Quiz**.
4. After submitting, students tap **Send Result to Telegram Group** to post their verified receipt to the class group and unlock their answer explanations.

### Option 2: Host with GitHub Pages
1. Upload `speakout_b1_u1_quick_quiz_a.html` (or rename a copy to `index.html`) to this repository.
2. Go to **Settings → Pages**, select your main branch, and save.
3. Share the generated URL or QR code with your class.

---

## Sample Verification Receipt

```text
Speakout B1 — Unit 1 Quick Quiz (Version A)
----------------------------------
Student: Ali Rezaei
Class: B1 Evening
Total Score: 22/25 — 88%
Grammar 9/10 | Vocabulary 9/10 | How To 4/5
Time Taken: 08:42
Tab Switches / Warnings: 0
Verification Code: A4F2-9C1B-7E04
Teacher Hassani-Nejad
```

---

## Technical Overview

- **Stack:** Vanilla HTML5, CSS3 (CSS custom properties), and Vanilla ES6+ JavaScript.
- **Architecture:** Single self-contained file (`speakout_b1_u1_quick_quiz_a.html`) — zero frameworks, zero CDNs, zero external fonts.
- **Browser Compatibility:** Works on iOS Safari, Android Chrome/Samsung Internet, Desktop Chrome, Edge, Firefox, and Safari.

---

## Author & Attribution

Created for classroom use by **Teacher Hassani-Nejad**.  
*Quiz items based on Pearson Speakout 3rd Edition B1 — Unit 1 Quick Quiz (Version A) for educational classroom assessment.*