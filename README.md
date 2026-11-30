# Spendly

Spendly is a mobile-first application repository with a separate API backend. The project is structured as an Expo React Native client and an Express backend.

## Architecture
- `mobile/` — Expo application using React Native and Expo Router
- `backend/` — Express API with a serverless PostgreSQL client and Upstash services

## Tech stack
**Mobile**
- React Native
- Expo
- Expo Router
- TypeScript
- Clerk authentication
- Expo SecureStore

**Backend**
- Node.js
- Express
- Neon serverless PostgreSQL
- Upstash Redis
- Upstash Rate Limit
- dotenv

## Requirements
- Node.js
- npm
- Expo development environment
- Neon database and Upstash configuration for the backend
- Clerk project configuration for authentication

## Getting started
### Backend
```bash
cd backend
npm install
```

Configure database and Upstash environment values using the names referenced by the backend source. Start the API with the development script defined in `backend/package.json`.

### Mobile app
```bash
cd mobile
npm install
npx expo start
```

Use the Expo CLI options to launch an Android emulator, iOS simulator or supported development client.

## Security
Keep database URLs, Upstash tokens and authentication secrets on the server. Do not commit environment files or expose private backend credentials in the mobile bundle.

## Project status
Check the source for the current transaction flows, authentication setup and API endpoints before deploying or connecting real financial data.
