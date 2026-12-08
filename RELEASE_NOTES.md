## Playback finish time and tagline

Keep the estimated finish time visible while the Emby player is paused. It updates as the clock advances while the remaining playback time stays fixed. The tagline now uses the same font size and line height as the year.

**Upgrade:** update through the Home Assistant Marketplace, restart Home Assistant and reload your dashboard.

## Image setup fix

Fix startup when the selected Emby client is idle and has no current item. Image and cast entities now initialize safely and become available when playback begins.

**Upgrade:** update from the Home Assistant Marketplace, restart Home Assistant and reload your dashboard.

## Card typography, title artwork and cast

The tagline is slightly larger. The year, total runtime, estimated finish time, elapsed playback time and remaining playback time use the same font size. The rating is unchanged.

Title artwork is limited to 33.3% of the card width.

The cast now includes all people supplied by Emby in one horizontally scrollable row. Six thumbnails fit on wide cards and three on small cards. Home Assistant creates image entities for additional cast members as needed.

**Upgrade:** update from the Home Assistant Marketplace, restart Home Assistant and reload your dashboard.
