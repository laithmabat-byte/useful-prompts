# Automated Flutter + FastAPI Google Play Store Launch Kit

End-to-end engineering brief for turning a Flutter + Python (FastAPI) mobile app into a Google Play Store production-ready release with automated compliance endpoints, native billing, upload signing, bilingual store graphics/screenshots, Data Safety CSV, and a single `androidpublisher` v3 CLI publisher.

---

## Prompt

```markdown
Automate the complete Google Play Store production readiness, policy compliance, signing, store assets, SKU provisioning, and deployment pipeline for this Flutter + FastAPI repository. Do not stop at advice — build, verify, sign, and test every piece end to end.

### 1. Public Google Play Compliance Endpoints & Self-Service Account Deletion
Google Play blocks releases unless a public Privacy Policy URL and a web-accessible Account Deletion URL (usable without reinstalling the app) exist, plus `app-ads.txt` if AdMob is enabled.
1. Add a public router (`GET /privacy`, `GET /terms`, `GET /delete-account`, `GET /app-ads.txt`) to the FastAPI backend:
   - `/privacy`: Bilingual (if the app is bilingual) HTML page covering collected data categories, third-party processors (AI APIs, Google Play Billing, AdMob), encryption in transit, retention, and any domain-required disclaimer (e.g., non-medical wellness disclaimer).
   - `/terms`: Terms of Service covering subscriptions, consumable credits, refund policy via Google Play, and acceptable use.
   - `/delete-account`: Working web self-service portal that authenticates the user (`POST /api/v1/auth/login`) and calls `DELETE /api/v1/auth/account` to permanently erase the user and cascade-delete owned records, with clear confirmation of what is deleted immediately vs. retained in accounting/security logs.
   - `/app-ads.txt`: Serves `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0` when an AdMob publisher ID is configured.
2. Wire **In-App Account Deletion** and **Privacy Policy / Terms links** in the Flutter Settings screen, with an explicit destructive confirmation dialog that calls `DELETE /api/v1/auth/account` and clears local credentials/cache.
3. Add backend integration tests for all four public routes and widget tests for the in-app deletion flow.

### 2. Native Google Play Billing (`in_app_purchase`) + Backend Verification
1. Wire Flutter's official `in_app_purchase` plugin into a dedicated billing service listening to `purchaseStream`:
   - Query product details from Google Play (`queryProductDetails`).
   - Use `buyConsumable(autoConsume: true)` for repeatable credit top-up packs and `buyNonConsumable` for subscriptions.
   - On `PurchaseStatus.purchased` / `restored`, send `productID` and `verificationData.serverVerificationData` (`purchaseToken`) to the backend verification endpoint (`POST /api/v1/billing/play/verify`) before calling `completePurchase`, so credits/entitlements are only granted after server-side receipt validation and replay protection.
2. Ensure graceful fallback when the store is unavailable in widget tests or emulators without Play Services.

### 3. Strict HTTPS Manifests, Git-Ignored Upload Keystore & Signed `.aab`
1. **Release Cleartext Hardening**:
   - Set `android:usesCleartextTraffic="false"` in `android/app/src/main/AndroidManifest.xml`.
   - Keep `android:usesCleartextTraffic="true"` only in `android/app/src/debug/AndroidManifest.xml` for local loopback development.
   - Inject external SDK IDs (such as AdMob `APPLICATION_ID`) via Gradle `manifestPlaceholders` with safe defaults for debug and `--dart-define` / gradle property overrides for production.
2. **Secret Hygiene First**:
   - Before generating keys, add `**/key.properties`, `**/*.jks`, `**/*.keystore`, `*service-account*.json`, `release/secrets/`, `*.aab`, and `*.apk` to `.gitignore` and verify with `git check-ignore -v`.
3. **Upload Keystore & Gradle Signing**:
   - Generate an RSA-2048 (10,000-day validity) upload keystore (`upload-keystore.jks`, `chmod 600`) and `key.properties` (`chmod 600`) with CSPRNG passwords.
   - Configure `android/app/build.gradle.kts` to load `key.properties` automatically for the `release` signingConfig (falling back to debug signing only when `key.properties` is absent in CI lint runs).
   - Export the public `upload_certificate.pem` and record `SHA-1` / `SHA-256` fingerprints in `release/play-store/SIGNING_FINGERPRINTS.txt` (for Google OAuth Android client registration and Play App Signing).
4. **Build & Verify**:
   - Build the production signed App Bundle (`flutter build appbundle --release ...`) and verify its certificate signature with `keytool -printcert -jarfile`.

### 4. Store Listing Pack, Data Safety CSV & Automated Real-Widget Screenshots
Create `release/play-store/` structured for automated upload:
1. **Metadata (`listings/<lang>/`)**:
   - `title.txt` (strictly `<= 30` chars), `short_description.txt` (`<= 80` chars), `full_description.txt` (`<= 4000` chars), and `release_notes.txt` (`<= 500` chars) for every supported locale.
2. **Graphics (`listings/<lang>/graphics/`)**:
   - `icon.png`: Exact `512x512` 32-bit PNG.
   - `featureGraphic.png`: Exact `1024x500` **24-bit RGB PNG (no alpha channel — `color_type=2`)**, required by Play Console.
   - `phoneScreenshots/`: Render **4 to 8 real `1080x1920` PNG screenshots per locale** programmatically using a Flutter widget test (`TestWidgetsFlutterBinding` + `RepaintBoundary` + `toImage(pixelRatio: ...)` with mocked providers and seeded demo state). Fix any RTL/LTR `RenderFlex` overflows exposed at real phone DPI.
3. **Data Safety CSV (`play_data_safety.csv`)**:
   - Generate a Google Play Console-compatible Data Safety CSV declaring collected/shared data types, encryption in transit, ephemeral processing, and account deletion URLs so the operator can import it in one click instead of answering dozens of form questions manually.

### 5. One-Command Google Play Publisher CLI (`scripts/publish_play.py`)
Write an idempotent Python CLI using `google-api-python-client` (`androidpublisher` v3) that supports:
- `--dry-run`: Offline preflight validator that checks character limits on every listing file, parses PNG `IHDR` headers to enforce exact pixel dimensions (`512x512` icon, `1024x500` RGB `color_type=2` feature graphic, `>= 2` valid phone screenshots per locale), verifies `play_data_safety.csv` and `upload_certificate.pem`, and checks `.aab` existence/size.
- `--sync-skus`: Provisions or updates one-time `inappproducts` and recurring `subscriptions` (with base plans and regional pricing) via `monetization.subscriptions` / `inappproducts`.
- `--upload --track internal|alpha|beta|production`: Opens an `edits` transaction, uploads the signed `.aab`, pushes localized listings, uploads icon + feature graphic + phone screenshots, assigns the track with localized release notes, and commits atomically.
- Document the exact 3 one-time manual Play Console bootstrap actions (developer verification, creating the initial empty app shell, and linking the GCP Service Account) in `release/play-store/README.md`.

### Traps to Avoid
- **Play Feature Graphic Alpha Rejection**: Google Play rejects `1024x500` PNGs with an RGBA alpha channel (`color_type=6`) in several upload flows; always flatten onto opaque RGB (`color_type=2`) and assert `color_type == 2` in `--dry-run`.
- **First-Ever AAB Bootstrap**: Google Play's `edits.bundles.upload` API requires the app shell (`package_name`) to exist in Play Console first; handle `404 applicationNotFound` with a clear, actionable message.
- **RTL Overflow at Real Phone Widths**: Widget tests default to `800x600` logical pixels, hiding `Row` overflows that appear on `360dp-432dp` phone screens (`1080x1920` @ `2.5x-3.0x` DPR). Always render screenshots at real phone logical widths in every supported language.
- **`HEAD` vs `GET` Probes on FastAPI HTML Routes**: `@router.get` returns `405 Method Not Allowed` to `curl -I` (`HEAD`); verify public compliance URLs with `GET` (or `@router.api_route(..., methods=["GET", "HEAD"])`).
```
