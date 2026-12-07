FOREST PLAY - Firebase starter

This is a starter, not a finished online social gaming app.

1. Open firebase-config.js and replace each PASTE_... placeholder with the matching value from Firebase Console > Project settings > Your apps > FOREST PLAY WEB > Config.
2. Keep Email/Password Authentication enabled.
3. In Firestore > Rules, publish the contents of firestore.rules.
4. Host these files on a static web host that supports ES modules (for example Firebase Hosting). Do not open index.html as a local file and expect Firebase imports to work.

The page provides basic email/password sign-up and login, then reads the user's profile document. It initializes a profile with 1000 free demo coins. It does not implement live audio, chat, friends, gifts, games, moderation, or multiplayer.

Security notes:
- These rules are a starter only, not a production security design.
- Client-side coin balances are not trustworthy. Daily rewards and coin changes must be handled by trusted server-side code with anti-abuse checks.
- Do not add cash-out, betting, or real-money features.
- Never share passwords, OTPs, private keys, or service-account JSON.
