# NITEOWL TV 3.0.24

Build 337 for Shield, Android TV, Google TV, Fire TV and Android phones. Install the matching APK over your current installation to retain your settings and data.

## What changed

- Select a live game in Today’s Events to open fullscreen. Back returns to that Home card. Upcoming games show schedule and broadcaster information with reminder options when the time is confirmed.
- Sports Channels, Game Day, Fight Night and Sports Highlights share the Sports Categories panel. Game Day retains its score, league and date controls.
- Fight Night offers Watch Now for matched coverage, including early prelims and undercards. Choose a feed by its channel, segment and available language or quality information. Guardian Pro checks event identity again before switching.
- When leaving fullscreen in Live TV or Sports, choose Floating window. Move right from the channel list to the preview and right again to reach Close. Use the controls to expand, mute or switch audio. On a phone, tap the floating video. Back dismisses the controls. A second stream requires an available provider connection.

## Coverage limits

Broadcast matching uses the active playlist, current guide and event information. A network name alone does not qualify. A channel may be absent if its listing is missing, generic or contradictory. The app does not open every candidate in the background to test it. Channel labels and listings cannot guarantee that a provider is delivering the advertised picture or commentary.

## Verification

- All 246 Android unit and simulation test executions passed across the two variants. They include 84 focused TV tests, 24 focused phone tests and 69 integrated tests per variant. Fifteen JavaScript navigation checks and three static integration checks also passed.
- Simulated games and fight listings covered event selection, Home focus, alternate feeds and early prelims. Android view tests covered remote and touch Close, audio ownership and connection reservations. A local test server supplied a Game Day media segment.
- No actual IPTV broadcasts, physical devices, provider disconnect timing or install-over upgrades were tested. The previous source did not contain a separate in-app floating overlay. This version uses the active player in a lower-right 16:9 window.
