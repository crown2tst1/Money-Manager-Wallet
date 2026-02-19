# Mahfazati

## Overview

Mahfazati is a multilingual personal finance and daily deeds tracking mobile application built with Expo (React Native). It combines two main features:

1. **Wallet/Finance Tracker ("محفظتي")** - Track income and expenses across multiple accounts with different currencies, view transaction history, and generate reports.
2. **Daily Deeds Schedule ("جدول الأعمال")** - Track Islamic daily worship activities (prayers, Quran reading, charity, adhkar) with a gamified points and medals system.

The app supports three languages: Arabic, Persian (Farsi), and English, with full RTL layout support. It targets iOS, Android, and web platforms.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend (Expo/React Native)

- **Framework**: Expo SDK 54 with expo-router for file-based routing
- **Navigation**: File-based routing using `expo-router` with tab navigation and modal screens
  - `(tabs)/` - Main wallet tabs: Home, Transactions, Reports, Settings
  - `(schedule)/` - Deeds tracking tabs: Daily tracker, Stats
  - Modal screens: `add-transaction`, `add-account`, `select-account`
  - `welcome` screen for language selection and onboarding
- **State Management**: React Context API with two main providers:
  - `AppContext` - Manages language, theme, accounts, transactions, and currency settings. Persists data via `AsyncStorage`.
  - `DeedsContext` - Manages daily Islamic deeds tracking, points calculation, and streak/medal tracking. Also persists via `AsyncStorage`.
- **Data Persistence**: `@react-native-async-storage/async-storage` for all local data (no server-side database usage for app data currently)
- **Styling**: React Native StyleSheet with a comprehensive theme system (light/dark mode) defined in `constants/colors.ts`
- **Internationalization**: Custom i18n system in `lib/i18n.ts` supporting Arabic, English, and Persian with RTL detection. Uses Cairo Google Font for Arabic/Persian text.
- **Data Fetching**: `@tanstack/react-query` with a configured query client in `lib/query-client.ts`, though currently most data is local via AsyncStorage

### Backend (Express)

- **Framework**: Express 5 with TypeScript
- **Purpose**: Minimal server that primarily serves the static web build and provides CORS handling for Expo web development
- **Routes**: Defined in `server/routes.ts` - currently has placeholder structure with no active API endpoints
- **Storage**: `server/storage.ts` has an in-memory storage implementation (`MemStorage`) with a basic User model, but this isn't actively used by the app
- **Database Schema**: Drizzle ORM configured with PostgreSQL (`shared/schema.ts`) containing a `users` table. This is scaffolded but not actively integrated into the app's functionality yet - the app currently runs entirely on client-side AsyncStorage.

### Build & Deployment

- **Development**: Two processes run in parallel - Expo dev server for the mobile/web app and Express server for API
- **Production Build**: Custom build script (`scripts/build.js`) creates a static web export, which the Express server serves. Server is bundled with esbuild.
- **Database Migrations**: Drizzle Kit configured for PostgreSQL push-based migrations via `db:push` script

### Key Design Decisions

1. **Local-first architecture**: All user data (accounts, transactions, deeds) is stored client-side in AsyncStorage rather than a server database. This enables offline functionality but means data doesn't sync across devices.
2. **Dual-feature app**: The wallet and deeds tracker are independent features sharing the same app shell, connected via the welcome screen navigation.
3. **Gamification for deeds**: The deeds system uses a points-based system with medals (gold/silver/bronze cups) and streaks to encourage consistent daily tracking.
4. **Multi-currency support**: Accounts can use different currencies (AFN, USD, etc.) with locale-aware number formatting.

## External Dependencies

- **Database**: PostgreSQL via Drizzle ORM (configured but not actively used for app data - schema exists for users table)
- **Fonts**: `@expo-google-fonts/cairo` for Arabic/Persian typography
- **UI Libraries**: `expo-blur`, `expo-linear-gradient`, `expo-haptics`, `expo-glass-effect`, `react-native-reanimated`, `react-native-gesture-handler`
- **Storage**: `@react-native-async-storage/async-storage` for all client-side data persistence
- **HTTP Proxy**: `http-proxy-middleware` for development proxying between Expo and Express
- **Validation**: Zod with `drizzle-zod` for schema validation