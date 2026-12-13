# NITEOWL TV 3.0.26 · Build 339

- **Guardian Pro 2.0** separates verified event status from playlist and guide matches. Fight Night shows **CHECK BROADCASTS** for manually inspectable feeds when coverage is unconfirmed. **WATCH PRELIMS** needs a current segment report. Automatic recovery excludes unconfirmed choices.
- Score updates share the schedule cache. Active scoreboards use shorter refresh intervals, with stale status checks and additional MLB and NHL sources. Live data availability varies by league.
- In fullscreen Live TV or Sports Channels, press **OK** or tap the video for pause, ten-second skips, a seek bar, **RESTART SHOW** and **GO LIVE**. The existing Floating Window action stays in the menu. The stream edge is separate from sports verification.
- **Settings → Player → Timeshift Pro** controls the rolling window. Choose 15, 30, 60 or 120 minutes, subject to storage. The default is 30 minutes. The Activity Center in the same menu shows recent Guardian actions.
- Temporary local buffering starts on tune for compatible continuous MPEG-TS streams. Seekable live manifests use the provider window. Restart needs an unambiguous guide start and either coverage in the window or eligible provider archive metadata. Partial history gives **REWIND TO EARLIEST AVAILABLE**. Archive servers can still deny individual requests.

## Verification

100 focused test executions passed across TV (75) and phone (25). Three static integration checks passed. Tests used Android simulation, local HTTP and sports fixtures, and a generated audio/video transport stream. No physical device, external live broadcast or provider archive was verified. Data coverage varies. Independent automatic score failover is implemented for MLB and NHL only. A local seek may need to wait for the next decodable video frame.
