# Changes from the AI Studio export

Not compiled or run: the review environment had no Android SDK or Maven access. Every changed Kotlin
and Gradle file parses cleanly and every `libs.*` reference resolves to the version catalog, but please
do a normal build + smoke test.

## Bug fixes
1. **Share-sheet cold start used the wrong server.** `fetchVideoInfo()` read `preferences.value`, which is
   still the emulator default (`10.0.2.2:5000`) until the UI collects it, so the first fetch after sharing
   a link to a freshly launched app always went to the default address. Server URL is now read from
   DataStore (`TubeFetchViewModel.currentPreferences()`).
2. **Cancel showed a bogus error.** The repository caught `Exception`, which includes
   `CancellationException`, so Cancel (single or batch) ended as `Failed("StandaloneCoroutine was
   cancelled")` instead of stopping cleanly. `mapException` now rethrows it.
3. **Rotating the screen after a share re-ran the share** (re-fetched, and cancelled any running download).
   The intent is now only handled when `savedInstanceState == null`.
4. **Fetch could not be cancelled / Clear showed stale info.** The info-fetch coroutine wasn't tracked, so
   tapping Clear mid-fetch later repopulated the card. It is now tracked and Clear resets the spinner.
5. **"Open Server Settings" shown for unrelated errors.** Every `IOException` (disk full, stream reset…) was
   classified as a connection error. Only socket / unknown-host / timeout errors are now.
6. **One Wi-Fi blip failed a running download.** Progress polling now tolerates up to 3 consecutive
   connection failures before giving up.
7. **Snackbar could stall the UI work behind it.** `uiMessages` had no buffer, so `emit` suspended while a
   snackbar was showing (delaying e.g. the re-download spinner). Added `extraBufferCapacity = 8`.
8. **File copy couldn't be cancelled and left partial files.** The copy loops now check for cancellation,
   and the Android 9-and-below path deletes a half-written file on failure (Android 10+ already did).

## Release cleanup
- Removed unused Gemini/Firebase boilerplate: `secrets` + `google-services` plugins and config blocks,
  `.env.example`, `googleServices.missing.passthrough`, unused catalog entries, commented-out deps and the
  unused `logging-interceptor` dependency.
- Signing: the AI Studio `signingConfigs` are unchanged, but are only attached when the keystore file exists.
  Before, a local debug build failed unless you edited `build.gradle.kts` (README step 5).
- `allowBackup="false"` plus explicit exclude-all backup/transfer rules (the Library stores device-local
  `content://` URIs that are meaningless after a restore).
- Removed the redundant `usesCleartextTraffic` attribute; cleartext stays enabled in
  `network_security_config.xml` (documented there) because the server is a user-entered LAN address.
- `.gitignore`: `*.jks`, `*.keystore`, `keystore.properties`.
- README rewritten (architecture, server contract, run/release steps, known limitations).

## Deliberately left alone
- `metadata.json` (AI Studio-only), `applicationId` (`com.aistudio.tubefetch.kqmvxr`) and the
  `com.example` namespace, R8 minification (off), dependency versions.
