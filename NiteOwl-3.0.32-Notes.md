## NITEOWL TV 3.0.32

Choose **Shield** for NVIDIA Shield, Android TV, Google TV or Fire TV. Choose **Phone** for Android mobile. The ZIP contains both installers. Build 345 uses the existing package and signing certificate. Install the matching APK over the previous version to retain settings.

### Playback and sports

- **Timeshift Pro has been removed.** Local rolling recording, rewind controls, related settings and diagnostics are gone. The upgrade cleans up obsolete temporary files. GO LIVE remains available. Restart Show requires a usable provider archive or a seekable window that contains the beginning of the verified program. On Demand seeking and ordinary recording are unchanged.
- Guardian Pro keeps its rapid recovery and uses playback pressure to defer optional work. Ranked games and event switching check the current matchup. Sports Director uses the shared score feed without opening an extra video stream for reminders.
- Open **Ranked MultiView** for automatic layouts up to 12 panes. The app prioritizes followed teams and checks device and playlist limits. Use **Other live games** to replace a pane. One selected game opens fullscreen.
- With fullscreen controls hidden, press **Up** on a Sports Director alert, move with **Left/Right** and press **OK**. **Back** dismisses it. WATCH NOW switches to the featured matchup. Find **RETURN TO GAME** in fullscreen controls or Quick Switch.
- Break reminders default to **Followed Teams Only**. Other modes are Currently Watching, All Live Games and Off. Alerts depend on confirmed break and resumption information.
- Open a confirmed game from **Today's Events**. With controls hidden, Left and Right cycle eligible games in the active filter. Back restores the last event on Home.
- Game Day shows the available schedule while other leagues load. Active games and events near kickoff target seven-second checks. Scores and live indicators depend on fresh provider evidence.
- Home and On Demand artwork have lighter overlays. Video still follows the decoder and display color path. NEXUS work is restricted to On Demand.

### Verification and limitations

Both APKs passed the original signing certificate and package checks. The ZIP contains exactly those two APKs. All 353 automated TV and Phone test executions passed. Android 11 emulator tests covered the upgrade, removal of old buffer files, Red Zone switching and return, remote navigation, Phone touch actions and a six-game ranked selection. A five-stream test limit correctly produced five pictures in six panes, with one audio owner.

| Emulator measurement | 3.0.31 | 3.0.32 |
| --- | ---: | ---: |
| Median cold start | 1,547 ms | 1,556 ms |
| Median hot resume | 143 ms | 148 ms |
| Median remote focus draw | 11.5 ms | 9.5 ms |
| Guardian warning after observed buffering | 909 ms | 923 ms |
| Backup picture in one controlled HLS stall | 2,787 ms | 2,796 ms |
| Median cached Game Day rows across four paired runs | 499 ms | 549 ms |
| Median playback process PSS | 105,079 KiB | 105,624 KiB |
| Median playback CPU relative to one core | 68.3% | 67.2% |
| Median process writes in a short playback sample | 225,280 bytes | 8,192 bytes |
| Local rolling file size | 213,380 bytes | 0 bytes |

Cold launch and Game Day missed their targets on this emulator. The follow-up playback test measured six dropped frames in 12 short samples versus two on 3.0.31. Two samples on each version had drops. Five of the six drops in the new version happened in one sample. These results do not establish long-session stability, actual Shield speed or HDR color accuracy. Live source availability, network conditions and provider limits still apply.
