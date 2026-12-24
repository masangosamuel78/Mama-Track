# Mama-Track

A web application prototype for maternal and child health follow-up workflows.

> **Project status:** Prototype / under development. This repository is not a clinically validated product. Do not use it to make medical decisions or store real patient information.

## Overview

Mama-Track explores how a digital platform could help authorized care teams organize maternal and child follow-up activities. The current codebase includes:

- Firebase Authentication sign-in and account-profile flows.
- Dashboard, patient list, registration, and patient-detail pages.
- Reminder and notification interfaces.
- An AI-assisted assessment prototype exposed through an Express endpoint.
- A React and TypeScript single-page application built with Vite.

This list reflects the repository structure; it does not mean every workflow has been fully tested or is ready for deployment.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| UI | Tailwind CSS, Motion, Lucide |
| Server | Node.js, Express, TypeScript |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| AI prototype | Google GenAI SDK (Gemini) |
| Build and checks | Vite, TypeScript |

## Getting Started

### Prerequisites

- A supported Node.js LTS release.
- npm.
- A Firebase project configured for Authentication and Cloud Firestore.
- A Gemini API key for the server-side AI prototype.

### Install

1. Clone the repository:

   ```bash
   git clone https://github.com/masangosamuel78/Mama-Track.git
   cd Mama-Track
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env` and add your server-side Gemini API key.

4. Review `firebase-applet-config.json` and configure it for your own Firebase project. Firebase web configuration is client-side configuration and is not a substitute for secure database rules.

5. Start the development server:

   ```bash
   npm run dev
   ```

The Express/Vite development server defaults to port 3000. Check the terminal output if your environment assigns a different port.

### Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create the production frontend build |
| `npm run preview` | Preview the Vite build |
| `npm run lint` | Run the TypeScript compiler check |
| `npm start` | Start the Express server |

## Configuration

The `.env.example` file documents:

- `GEMINI_API_KEY` — server-side Gemini API key.
- `APP_URL` — application URL for the hosting environment.

Keep real environment files, private service-account credentials, passwords, and tokens out of source control.

## Security and Responsible Use

This project concerns workflows that may involve sensitive health information. The current Firestore rules allow any signed-in user to read or write several patient-related collections. The AI assessment endpoint also needs server-side authentication and authorization.

Before any real deployment:

1. Restrict patient records to their owner and explicitly assigned, authorized care staff.
2. Enforce roles in Firestore rules and on the server. A frontend route guard is not an authorization boundary.
3. Verify Firebase ID tokens on protected server endpoints, validate request data, and add rate limiting.
4. Do not send identifiable health information to an external AI service without an approved privacy, legal, and clinical process.
5. Treat AI output as experimental information, not a diagnosis or treatment recommendation. Require qualified human review.
6. Test security rules with the Firebase Emulator Suite and add automated application tests.

See [SECURITY_REVIEW.md](SECURITY_REVIEW.md) for the initial static review.

## Development Status

This project is a work in progress. Verify configuration, access rules, error handling, and build behavior in your own environment before relying on the application.

## Author

**Masango Samuel**  
[GitHub](https://github.com/masangosamuel78) · [LinkedIn](https://www.linkedin.com/in/masango-samuel-5b9baa2a2/) · [Email](mailto:contact.samtechs@gmail.com)
