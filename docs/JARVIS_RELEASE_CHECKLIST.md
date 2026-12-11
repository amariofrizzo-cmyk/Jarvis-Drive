# Jarvis Drive: secure release and internal testing

## Current state
- APK builds in `.github/workflows/jarvis-build.yml` use `assembleNomapNonalyticsPlayDebug` and are **debug signed**.
- The workflow rewrites the application ID to `com.jarvisdrive.alpha02` at build time.
- `app/build.gradle` already supports release signing with `keystore.jks`, `KEYSTORE_PASSWORD`, `KEYSTORE_ALIAS`, and `KEYSTORE_ALIAS_PASSWORD` in CI. Do not commit any signing material.
- 0.3.4 excludes `NotificationListenerServiceImpl` in the Play manifest for diagnostic testing. Spotify MediaSession fallback may therefore be unavailable.

## Before publishing
1. Decide and freeze the production Android application ID. Do not use the temporary alpha02 ID without an explicit decision.
2. Create and secure a dedicated upload keystore **outside the repository**. Store backup and passwords in a secure password manager. Never post passwords, keys, or base64 keystores in chats or issues.
3. Create a Google Play Console developer account and configure Play App Signing. Choose the internal testing track; set up testers and required store/privacy declarations.
4. Store release signing secrets in restricted GitHub Actions secrets/environments if CI signing is needed. Ensure the workflow never prints them. Prefer manual approval for release jobs.
5. Create a dedicated, separately reviewed workflow that builds a **signed release Android App Bundle (AAB)**, not a debug APK. Do not reuse the diagnostic workflow for publishing.
6. Inspect the merged release manifest, dependency inventory, permissions, signing certificate, and Play Console policy requirements. Verify Bluetooth, background services, package visibility, notification access, and any Spotify integration.
7. Increment versionCode for each Play upload and test upgrades using the same application ID and signing lineage.
8. Upload to internal testing, install via Play Store, and verify Play Protect, BMW connectivity, media switching, and Spotify behavior.

## Security notes
- `.gitignore` excludes `*.jks`, `*.keystore`, `*.p12`, and `*.pfx`, but does not protect keys already committed in history. Audit history separately.
- A valid signature and matching checksum establish artifact integrity, not freedom from malicious or vulnerable code.
- Do not instruct users to disable Play Protect. Debug builds may be flagged due to developer reputation, permissions, or other factors; cause is not yet confirmed.
- Spotify App Remote requires its own authorized configuration and should not be assumed functional just because the icon is shown.
