# Career Compass

A guided website that helps students use AI for career development, from "who am I professionally" to "I'm ready for the interview."

This is a side project, built under the guidance of Alejandro Fernandez. Live site: https://career.uhcompass.org/

## What it does

Students work through four parts in order. Each step gives a ready-made prompt to paste into the AI tool they already use (ChatGPT, Gemini or Claude), then explains what to do with the result.

1. **Identity**: a uniqueness report from reflection questions, a resume redo, LinkedIn optimization, and profile photo and banner guidance.
2. **Direction**: role exploration and a resume that fits a target job.
3. **Opportunity**: networking messages, applying, and tracking everything.
4. **Readiness**: interview prep and a mock interview, plus what to do after the offer.

A short feedback form at the end goes to the author.

## Screenshots

| Home | Identity, step 1.1 | Readiness, step 4.2 |
|---|---|---|
| ![Career Compass home page with the four parts](screenshots/home.jpg) | ![Step 1.1 Discover: generating the uniqueness report](screenshots/identity-step.jpg) | ![Step 4.2 After the offer: salary negotiation prep](screenshots/readiness-step.jpg) |

## How it is built

- A single static page (`index.html`): plain HTML, CSS and JavaScript, no build step.
- Optional sign-in with [Supabase](https://supabase.com) so a student can save progress and come back later. It uses Supabase's publishable key, which is designed to be public and is protected by row-level security. The site works without signing in.

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Not in this repo

The reference images, the job-search tracker template and the student feedback log are left out on purpose (third-party material and personal data), so some images and the tracker download will be missing when you run a fresh copy.

## Author

Mohith Dodapaneni Balaraju
