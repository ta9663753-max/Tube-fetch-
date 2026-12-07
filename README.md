# TubeFetch

Android app (Kotlin, Jetpack Compose) that talks to **your own** Flask + yt-dlp server: paste or share a
YouTube link, pick video/audio and quality, and the finished file is streamed from the server onto the
phone (`Downloads/TubeFetch`). Only download content you own, that is public-domain / Creative Commons,
or that you otherwise have permission to save.

## How it works

```
share sheet / paste ─▶ UrlValidator ─▶ POST /api/info ─▶ pick mode + quality
                                                             │
                     Library (Room) ◀─ save to Downloads ◀─ GET /api/file/<job> ◀─ poll /api/progress/<job> ◀─ POST /api/download
```

| Layer | File | Responsibility |
|---|---|---|
| UI | `MainActivity`, `ui/screens/*` | Nav bar/rail, Fetch · Library · Server screens, handles `ACTION_SEND` text shares |
| State | `ui/TubeFetchViewModel` | Single-download and batch-queue state machines, 700 ms progress polling, library actions |
| Data | `data/TubeFetchRepository` | Retrofit/OkHttp calls, error mapping into `ApiOutcome` |
| | `data/MediaFileSaver` | MediaStore (Android 10+) or app-specific storage + `FileProvider` (Android 9 and below) |
| | `data/DownloadDatabase` | Room table of saved downloads (Library) |
| | `data/SettingsStore` | DataStore: server URL, default mode, default quality |
| Network | `network/*` | `TubeFetchApi`, JSON models, `UrlValidator` (YouTube host allow-list, formatting helpers) |

## Server contract

The app expects these endpoints on the configured base URL. Errors should be non-2xx with `{"error": "..."}`.

| Call | Request | Response |
|---|---|---|
| `GET /` | – | any 2xx (used by *Test Connection*) |
| `POST /api/info` | `{"url"}` | `{"title","uploader","duration"(s),"thumbnail","heights":[int],"ffmpeg":bool}` |
| `POST /api/download` | `{"url","mode":"video"\|"audio","height":int?}` | `{"job":"<id>"}` |
| `GET /api/progress/<job>` | – | `{"state":"starting"\|"downloading"\|"processing"\|"done"\|"error","percent","speed"(B/s),"eta"(s),"filename","error"}`; `404` if the job is unknown |
| `GET /api/file/<job>` | – | the file bytes; `404` once the server's cache has expired it |

## Run it

1. Open the project in Android Studio and run the `app` configuration.
2. Start your Flask server. On the **Server** tab enter its address:
   emulator → `http://10.0.2.2:5000`; physical phone on Wi-Fi → `http://<your-computer-LAN-IP>:5000`
   (run Flask with `host="0.0.0.0"`).
3. Debug builds are signed with `debug.keystore` in the project root if it exists, otherwise with the
   standard Android debug key.

## Release build

- Put your upload keystore at `my-upload-key.jks` (or point `KEYSTORE_PATH` at it) and export
  `STORE_PASSWORD` and `KEY_PASSWORD`. The key alias is `upload`. If the keystore file is missing the
  release APK is simply left unsigned. Keystores are git-ignored.
- Change `applicationId` in `app/build.gradle.kts` (currently `com.aistudio.tubefetch.kqmvxr`) before
  publishing anywhere; it can't be changed later without making a new app.
- `./gradlew assembleRelease` (or `bundleRelease`). R8 minification is currently **off**; turn on
  `isMinifyEnabled` only after testing a minified build on a device.

## Known limitations

- The file transfer to the phone runs inside the app process (no foreground service / WorkManager), so
  leaving the app for long can interrupt it. The server job keeps going and *Re-download* in the Library
  can pick it up while the server cache lasts.
- *Cancel* stops the phone side only; the app has no endpoint to stop the server-side job.
- Android 9 and below save into the app's own external storage (visible via *Open / Share / Save Copy*),
  not the public Downloads folder.
- Cleartext HTTP is allowed app-wide because the server is a user-entered LAN address; use HTTPS (e.g. a
  reverse proxy) if you expose the server beyond your own network.
