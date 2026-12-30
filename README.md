# Enfiestados 🎉

**Event-discovery mobile app for Costa Rica** — find concerts, parties, fairs and festivals near you, plan them with friends, and publish your own events.

[![Google Play](https://img.shields.io/badge/Google_Play-Download-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.enfiestados.app)
[![Website](https://img.shields.io/badge/Website-enfiestados.net-FF4F8B)](https://enfiestados.net/)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue)

> Available on Google Play. iOS version coming soon.

---

## Features

- **Discover events nearby** — filter by province, date, category, price or distance, with an interactive map.
- **Personalized feed** — based on your interests and the people you follow, with quick filters (today, this weekend, free).
- **My Plans** — save favorites, get countdowns, reminders and push notifications, and get directions.
- **Social** — follow people, share plans and chat in groups with photos.
- **For organizers** — publish events for free, save drafts and upload up to 3 photos per post.
- **Accounts & privacy** — email verification, Google Sign-In, PIN password reset, private profiles, blocking and full account deletion.
- **Multi-language** support (i18n).

## Tech stack

| Area | Technologies |
|---|---|
| Mobile | React Native, Expo (SDK 54), Expo Router, React Navigation, Reanimated |
| Backend | Firebase: Authentication, Cloud Firestore, Cloud Functions, Storage |
| Monitoring & ads | Firebase Crashlytics, Google Mobile Ads (AdMob) |
| Maps & location | React Native Maps, Expo Location |
| Other | i18next, Expo Notifications, EAS Build & Updates, ESLint |

> The first version used a Node.js/Express + MongoDB backend; the app was later migrated to Firebase.

## Project structure

```
src/          App screens, components and logic
functions/    Firebase Cloud Functions
web-src/      Landing page (enfiestados.net)
assets/       Images and icons
tests/rules/  Firestore security rules tests
```

## Getting started

```bash
# 1. Install dependencies
npm install

# 2. Create your environment file
cp .env.example .env   # then add your own API keys

# 3. Run the app
npx expo start
```

## Author

**David Barrantes** — IT Support & Mobile Developer, Costa Rica
[LinkedIn](https://www.linkedin.com/in/david-barrantes-3102aa251)
