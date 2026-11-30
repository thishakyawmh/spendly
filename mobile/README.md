# Spendly — Mobile App

The Spendly mobile client is built with React Native and Expo, using Expo Router for file-based navigation.

## Stack
- React Native
- Expo
- Expo Router
- TypeScript
- Clerk Expo authentication
- Expo SecureStore

## Requirements
- Node.js
- npm
- Expo-compatible Android/iOS development environment

## Install and run
```bash
npm install
npx expo start
```

Use the Expo CLI to open the app in an Android emulator, iOS simulator or development client.

## Platform commands
```bash
npm run android
npm run ios
npm run web
npm run lint
```

## Configuration
Set the Clerk publishable key and any other client-side configuration required by the app. Never place private backend, database or provider secrets in the mobile application.

## Project structure
- `app/` — Expo Router screens and routes
- `assets/` — images, fonts and static assets
- `components/` — reusable UI
- `scripts/` — project utilities

The mobile app communicates with the Spendly backend; configure the API base URL for the target environment.
