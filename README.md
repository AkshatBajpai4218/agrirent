# AgriRent - Equipment Rental Web App

A single-page farm equipment rental application built with HTML, CSS, and vanilla JavaScript.

The app lets users browse equipment, sign up/login, make bookings, pay using UPI/Card simulation, and manage returns - all in one file.

## Project Overview

AgriRent is designed as a lightweight app/prototype for an agriculture equipment rental platform with:

- Modern responsive UI
- Equipment catalog with live availability badges
- Firebase Authentication (Email/Password)
- Cloud Firestore database for users and bookings
- Booking workflow with fare calculation
- Simulated payment confirmation
- My Bookings dashboard with return flow

## Features

- Multi-section SPA navigation (Home, Browse Equipment, My Bookings, About)
- Equipment filtering by price category and availability
- Authentication modals:
  - Login
  - Signup
- Booking modal flow:
  - Date and location selection
  - Dynamic fare calculation (daily rate + 18% GST + refundable deposit)
  - Payment method selection (UPI/QR or Card)
- Booking persistence per user in Cloud Firestore
- Availability sync based on active bookings
- Return equipment action to mark bookings as completed
- Toast notifications for user feedback

## Tech Stack

- HTML5
- CSS3 (custom properties, animations, responsive design)
- Vanilla JavaScript (no framework)
- External CDN libraries:
  - qrcodejs (QR generation)
  - jsQR (QR scanner parsing)
  - Firebase Web SDK (Auth + Firestore, compat)
  - Google Fonts

## File Structure

- Agri_Equipment_Rental.html - Complete app (UI, styles, logic)

## Getting Started

### Option 1: Open directly

1. Open `Agri_Equipment_Rental.html` in a browser.

### Option 2: Use local server (recommended)

Some browser features and stricter policies work better via local server.

1. From the project folder, start any static server.
2. Open the served URL in your browser.

Example with Python:

```bash
python -m http.server 5500
```

Then visit:

```text
http://localhost:5500/Agri_Equipment_Rental.html
```

## Firebase Setup (Required)

1. Create a Firebase project from Firebase Console.
2. Enable Authentication:
   - Go to Authentication > Sign-in method.
   - Enable Email/Password.
3. Create Cloud Firestore in production mode (or test mode for quick demo).
4. Open your app file and update FIREBASE_CONFIG in Agri_Equipment_Rental.html.

Example config shape:

```js
const FIREBASE_CONFIG = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT_ID.firebasestorage.app',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  appId: 'YOUR_APP_ID'
};
```

## Firestore Data Model

- users/{uid}
  - name
  - email
  - phone
  - createdAt
  - updatedAt

- bookings/{docId}
  - bookingCode
  - userId
  - userEmail
  - userName
  - equipment (object)
  - pickup
  - ret
  - loc
  - days
  - total
  - status (active|upcoming|completed)
  - paymentMethod
  - paidAt
  - returnedAt
  - createdAt
  - updatedAt

## Firestore Security Rules (Starter)

Use rules like these so users can only access their own bookings/profile:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /bookings/{bookingId} {
      allow create: if request.auth != null
        && request.resource.data.userId == request.auth.uid;

      allow read, update, delete: if request.auth != null
        && resource.data.userId == request.auth.uid;
    }
  }
}
```

## Required Firestore Index

The app queries bookings by:

- userId (==)
- createdAt (orderBy desc)

If Firestore prompts for an index, create the suggested composite index from the console link.

## Data Storage

This app stores user and booking data in Cloud Firestore.

- Authentication state is managed by Firebase Auth.

## Notes

- This is a frontend-heavy implementation intended for demo/prototype use.
- Payment flow is simulated and does not perform real payment gateway transactions.
- The page references a local QR image named `WhatsApp Image 2026-03-31 at 12.07.57 PM.jpeg`.
  - Keep this file in the same directory if you want that image to display.

## Future Improvements

- Add backend API and database
- Add Cloud Functions for trusted server-side validation/business logic
- Integrate real payment gateway APIs
- Add admin panel and equipment management
- Add unit/integration tests

## License

Add your preferred license here (for example, MIT).
