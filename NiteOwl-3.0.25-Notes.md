# NITEOWL TV 3.0.25 · Build 338

- In fullscreen Live TV or Sports Channels, press OK and select **Floating Window**. On a phone, tap the picture and select the same button. The existing Back prompt remains available.
- Fight Night reads dated PPV channel names and converts the listed time zone to Pacific time. The picker puts current segments first and labels earlier and scheduled segments. Separate feeds for the same event remain separate.
- For boxing cards with no confirmed time, **Watch Live** opens matching event channels. **Check feed** identifies a listing whose live status is unknown. Only a feed you choose can be checked. Guardian Pro skips these unconfirmed listings during automatic recovery.
- Regional affiliates need supporting network and program evidence. A generic PPV label or an unrelated fight does not qualify.

The listings come from your active playlist. A scheduled segment may start late or remain on standby. A channel label cannot verify the picture.

## Verification

All 52 focused Android test executions passed (39 TV and 13 phone). Three static integration checks passed. The UI tests used Robolectric and synthetic playlists, including channel names and times transcribed from device photos. They tested the OK and touch actions, the nine-feed UFC picker, the boxing feed check and event boundaries. No physical-device playback or provider stream was tested.
