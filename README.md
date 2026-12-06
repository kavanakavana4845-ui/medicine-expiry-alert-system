# MediTrack — Cloud-Based Medicine Expiry Alert System

**Manage Medicines. Monitor Expiry. Stay Organized.**

MediTrack is a responsive React web app for individuals and small medical stores to manage medicine inventory and keep expiry dates visible. Firebase Authentication protects each account; Cloud Firestore stores user profiles, medicines, and in-app alerts.

## Problem and objectives

Medicine expiry dates are easy to overlook when inventory is spread across packages or handwritten notes. MediTrack provides one private, searchable list, calculates expiry status from date-only values, and surfaces medicines needing attention. The project demonstrates a practical cloud application using managed identity, a NoSQL database, security rules, and static hosting.

## Features

- Email/password registration, login, persistent Firebase session, and logout.
- Per-user medicine creation, editing, deletion, live inventory updates, search, status filtering, and expiry-date sorting.
- Status categories: Expired (before today), Expiring soon (today through 7 days), Within 30 days (8–30 days), and Safe (over 30 days). Expiry status is computed at render time, never stored.
- Dashboard totals, expiry distribution, recent items, attention list, and removable demo medicines for presentations.
- Daily dose tracking with Taken/Skipped confirmation, stock deduction only after confirmation, and configurable low-stock restock alerts.
- Responsive desktop and mobile layout, with data ownership enforced by Firestore Rules.

## Technology and architecture

- React 18, Vite, JavaScript, CSS; Recharts and Lucide icons.
- Firebase Authentication and Cloud Firestore Web SDK.
- Firebase Hosting serves the Vite production build. Firestore rules are included.

The browser authenticates directly with Firebase, then reads and writes records through Firestore. Rules compare every record's `userId` to the signed-in Firebase UID. No separate application server or service-account credential is used.

## Folder guide

| Path | Purpose |
| --- | --- |
| `src/App.jsx` | Authenticated application, dashboard, inventory views, forms, and alerts |
| `src/main.jsx`, `src/index.css` | React entry point and responsive visual system |
| `src/firebase/firebase.js` | Firebase app, Authentication, and Firestore initialization |
| `src/services/auth.js` | Registration, login, profile creation, and logout |
| `src/services/medicines.js` | Reusable medicine CRUD and realtime subscription |
| `src/services/notifications.js` | In-app notification subscription and active-session reminder creation |
| `functions/index.js` | Daily scheduled reminders and SMTP email delivery |
| `src/utils/expiry.js` | Date-only expiry calculations and formatting |
| `firestore.rules` | User ownership and field validation rules |
| `firestore.indexes.json` | Firestore composite index configuration (Firestore may prompt for an index when queries change) |
| `firebase.json` | Hosting rewrites and Firestore deployment configuration |
| `.env.example` | Public Firebase web config variable names (copy to `.env`) |

## Firestore structure

- `users/{uid}` — `name`, `email`, `createdAt`.
- `medicines/{medicineId}` — `userId`, `medicineName`, `category`, `quantity`, `purchaseDate`, `expiryDate`, `description`, `createdAt`, `updatedAt`.
- `notifications/{notificationId}` — `userId`, `medicineId`, `medicineName`, `message`, `type`, `isRead`, `createdAt`.

Date fields entered by the user are ISO date-only strings (`YYYY-MM-DD`) so comparisons do not shift with local time zones. Creation and update timestamps use Firestore server timestamps.

## Firebase setup

1. In Firebase Console, create or select your own project. This repository does not create or select a project for you.
2. Register a Firebase Web app and copy its config values into a local `.env` based on `.env.example`.
3. In **Authentication → Sign-in method**, enable **Email/Password**.
4. Create a Cloud Firestore database, then publish `firestore.rules` (Firebase CLI deployment below also publishes it).
5. For production, add your Hosting domain under Authentication authorized domains.

Firebase web config is intended for client use; access is protected by Authentication and Firestore rules. Never put service-account JSON or private admin credentials in `.env` or client code. `.gitignore` excludes local environment files and service-account files.

## Run locally

```sh
npm install
cp .env.example .env
# Fill .env with the Firebase Web app config
npm run dev
```

For PowerShell, copy with `Copy-Item .env.example .env`. If Firebase configuration is absent, the app shows a setup guide rather than fake data. In Firebase Authentication, create a test account and use the UI to create records; no sample records are seeded.

## Notifications and limitations

The app creates in-app alerts while the user is signed in with MediTrack open. The optional Cloud Function in `functions/index.js` runs daily at 9:00 AM India time, creates server-side in-app alerts, and emails when a medicine first enters the next-seven-day or expired category, and when its quantity reaches the configured low-stock threshold. A low-stock reminder can repeat after the medicine is restocked above its threshold and later falls low again. It requires a billing-enabled Firebase project and SMTP credentials from an email provider. The email credentials are stored as Firebase Secret Manager secrets and are never placed in the web app.

Before deploying the function, install its dependencies from `functions/` with `npm install`, then set these secrets from the project root using the Firebase CLI: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `SMTP_FROM`. Use an SMTP account and a sender address accepted by your email provider. Deploy with `npx firebase-tools deploy --only functions`. Scheduled function deployment uses Cloud Scheduler and can incur charges; check Firebase pricing and usage before enabling it. Without these setup steps, only active-session in-app reminders are available.

## Build and Firebase Hosting deployment

```sh
npm run build
npx firebase-tools login
npx firebase-tools use <your-existing-firebase-project-id>
npx firebase-tools deploy --only firestore:rules,hosting,functions
```

Use only a Firebase project you own and intend to deploy to. Review the selected project and rules before deployment. Hosting and Firestore use may be subject to Firebase pricing and quotas; check the current plan and usage in Firebase Console. No project, billing plan, or deployment is configured by this source tree. After deployment, Firebase CLI prints the Hosting URL; open it and verify sign-in and database access.

## Validation

Build with `npm run build`. To manually check date categories, create records expiring yesterday, today, 7 days from today, 8 days from today, 30 days from today, and 31 days from today. Verify dashboard counts, search, filters, edit/delete, and account isolation using two test accounts. The repository does not contain Firebase credentials or an emulator configuration, so actual authentication, Firestore persistence, rules behavior, and deployed hosting require your Firebase project. Do not treat source inspection as a live Firebase integration test.

## Screenshots

Add dashboard, inventory, and mobile screenshots here after configuring Firebase and running the app.

## Future enhancements

- Scheduled Cloud Functions reminders and optional server-side email delivery.
- Firebase Emulator Suite tests for authentication flows and security rules.
- CSV export, multi-location inventory, barcode scanning, and audit history.
