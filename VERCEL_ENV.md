# Vercel Firebase environment variables

Add these variables in Vercel at Project Settings > Environment Variables for Production, Preview, and Development as needed.

Public Firebase web app config:

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID`

Firebase Admin service account config:

- `FIREBASE_ADMIN_PROJECT_ID`
- `FIREBASE_ADMIN_CLIENT_EMAIL`
- `FIREBASE_ADMIN_PRIVATE_KEY`

For `FIREBASE_ADMIN_PRIVATE_KEY`, paste the service account private key with newline characters escaped as `\n`. The server initializer converts those escaped newlines back before Firebase Admin uses the key.

Local development can use `.env` or `.env.local`. Keep real values out of git; `.gitignore` already ignores `.env*`.
