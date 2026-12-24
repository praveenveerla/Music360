# Music360 Android MVP — v0.2

Music360 is an Android-first Flutter prototype with a Spotify-inspired but independently branded interface.

## Included
- Discover/home screen
- Search through Jamendo's track catalogue
- Stream playback using `just_audio`
- Full-screen Now Playing page with seek bar, previous/next, shuffle and repeat-one
- Liked tracks saved locally using SharedPreferences
- Create playlists and add tracks; playlist names and track IDs persist locally
- Jamendo source-page link for each track

## Music licensing / API
This prototype uses the Jamendo API. Check the licence of each individual track and the current API terms before use or redistribution. This is not a licence to stream arbitrary commercial recordings.
- Developer portal: https://devportal.jamendo.com/
- API documentation: https://developer.jamendo.com/v3.0
- API terms: https://devportal.jamendo.com/api_terms_of_use

Create a developer app and obtain your own Client ID. Keep credentials out of public repositories. Confirm current permitted use with Jamendo before publishing; do not assume free non-commercial API access permits commercial use.

## Build when a computer/cloud build environment is available
1. Install Flutter SDK and Android Studio.
2. From this folder run `flutter create . --platforms=android` if platform scaffolding is missing.
3. Run `flutter pub get`.
4. Run `flutter run --dart-define=JAMENDO_CLIENT_ID=YOUR_CLIENT_ID`.

## Current limitations
- This is source code, not an APK.
- No background/lock-screen playback yet; that needs Android media-session integration (for example `audio_service` / `just_audio_background`) and Android device testing.
- Local likes and playlists are stored on this device only; no login/cloud sync.
- Saved playlists store track IDs. If a track is no longer returned by the catalogue, its entry remains saved but its metadata cannot be displayed.
- No offline downloads, lyrics service, or commercial music catalogue.
