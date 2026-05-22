# sembli-mobile

The Sembli iOS app, built with Expo (React Native + TypeScript). Routing uses `react-navigation`; the web app lives in a separate repo (`sembli-v3`).

## Setup

```bash
npm install   # or: pnpm install / yarn install

cp .env.example .env
# fill in:
#   EXPO_PUBLIC_SUPABASE_URL
#   EXPO_PUBLIC_SUPABASE_ANON_KEY
#   EXPO_PUBLIC_API_BASE_URL  (default: http://localhost:3000)
#   EAS_PROJECT_ID            (set after eas init)
```

## Run

```bash
npm start           # Expo dev server (custom dev client)
npm run start:go    # Expo Go (limited — no native modules)
npm run ios         # build + open in iOS Simulator
```

## Build with EAS

```bash
eas build --profile development --platform ios   # simulator build
eas build --profile preview    --platform ios   # internal TestFlight
eas build --profile production --platform ios   # App Store
eas submit --profile production --platform ios
```

Each profile sets `APP_VARIANT`, giving you separate bundle IDs
(`com.sembli.app.dev` / `.preview` / `com.sembli.app`) so all three
install side-by-side on a device.

## Repo layout

```
├── App.tsx              # root component (fonts + theme + nav)
├── app.config.ts        # Expo config (bundle id, scheme, env wiring)
├── eas.json             # EAS build/submit profiles
├── assets/              # icons, splash images
└── src/
    ├── components/      # shared UI primitives
    ├── lib/
    │   ├── env.ts       # typed env via expo-constants
    │   ├── supabase.ts  # Supabase client (SecureStore adapter)
    │   └── api.ts       # authed fetch helper for the backend
    ├── navigation/      # React Navigation stacks + tabs
    ├── screens/         # one folder per flow (onboarding/, main/)
    └── theme/           # Shopify Restyle theme + tokens
```

## Conventions

- **No cookies.** Auth uses Bearer tokens via the Supabase JS client and `expo-secure-store`.
- **Use the helper.** All backend calls go through `src/lib/api.ts` so the access token is always attached.
- **Match the web palette.** Tokens in `src/theme/tokens.ts` mirror the web Tailwind palette.
