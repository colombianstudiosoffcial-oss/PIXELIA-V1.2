# Pixelia web app starter

- `index.html`: mobile-friendly web client, Supabase Auth, catalog, submission form, and game-launch iframe.
- Configure URL/key near the top of `index.html` (currently filled with the values provided by the owner).
- This client intentionally does **not** identify the supreme admin by a hard-coded email/password. Supabase roles and RLS must enforce admin actions server-side; the starter app currently supports catalog and developer submission, not privileged moderation UI.
- Game packages uploaded as ZIP are stored but aren't automatically extracted/hosted as playable websites. A developer must provide a hosted HTML5/WebGL URL, or deploy the package separately.

For web testing, host the folder using a static host. For APK packaging, Capacitor requires a build environment (typically a computer); see official docs: https://capacitorjs.com/docs/getting-started

This ZIP also contains a Capacitor configuration and a GitHub Actions workflow to produce a debug APK after pushing the project to a GitHub repository and running the workflow. Treat that APK as a development build, not a signed release build.
