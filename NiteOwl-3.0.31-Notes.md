# NITEOWL TV 3.0.31 · Build 344

Choose **Shield** for Android TV, Google TV, Fire TV or NVIDIA Shield. Choose **Phone** for Android mobile. Install over your current app to retain your data. The ZIP contains both signed APKs.

## Playback and navigation

- Guardian Pro watches each active player separately. It uses frame counts, buffer health and dropped frames to distinguish stalls from brief interruptions and seeks. It can reduce the bitrate on adaptive streams, then restore the prior limit.
- Recovery checks the station, region and current program before switching. A cross-channel sports fallback needs a matching verified event. Provider limits and retry delays still apply.
- Live TV, MultiView and floating playback share the recovery safeguards. Timeshift Pro retains its rolling buffer, Restart Show and GO LIVE controls. The available rewind range still depends on the source and buffered history.
- Game Day and the guide do less repeated work when scores, focus and logos change. The dashboard uses a screen-aware artwork budget. On Demand avoids duplicate artwork requests and retains its separate NEXUS controls.

## Measured on an Android 11 emulator

| Measurement | 3.0.30 | 3.0.31 |
| --- | ---: | ---: |
| Cold start, median of 3 | 1,351 ms | 1,315 ms |
| Resume, median of 3 | 137 ms | 108 ms |
| Remote focus to draw, median of 6 | 11.5 ms | 10 ms |
| Buffering to first backup frame, one controlled HLS interruption | 7,779 ms | 2,783 ms |

Guardian flagged that stall after 938 ms. The device tests used a local fixture. Real streams depend on the provider, connection, hardware and available alternatives. Channel-change results were mixed, with an inconsistent timing split in one sample. Synthetic guide lookup, Timeshift write and MultiView monitor tests took longer than on 3.0.30. The 20,000-channel alternate search and sort were faster.

Both variants passed 287 combined release test cases. The original signing certificate and package ID are preserved. The SHA-256 file covers both APKs and the ZIP.
