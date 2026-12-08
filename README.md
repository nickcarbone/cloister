# Cloister

Single-focus radio for deep work, reading and the edge of sleep. 39 live streams in five rooms: Chant, Early & Baroque, Stillness, Traditions, Quiet Jazz.

Each room lists its stations in three groups:

- **On air**: real stations that also broadcast on FM, DAB+ or satellite (Piraeus, Cairo, Makkah, Bengaluru, Turkey, Seoul, and, on DAB+, Polish Radio Chopin, NRK Klassisk and NRK Jazz).
- **Online channel from a broadcaster**: web-only channels run by France Musique, Concertzender, GBH, Radio Espérance, and the Golden Temple's live relay.
- **Made for the internet**: purpose-built streams (Radio Art, Just Jazz, Whisperings, Ancient FM and others).

**On air only** (O) hides everything that isn't broadcast.

- **Wordless** (W) hides anything sung or recited.
- **Sleep** timer: 15 / 30 / 60 / 90 minutes, fading over the last minute (iOS stops without the fade, because Safari won't let a page set volume).
- **Ambient** view (A): full-screen clock and slow visual, keeps the screen awake. For an always-on tablet.
- A stream that doesn't answer within 14 seconds, or stalls for 20, is retried on its fallback route, then skipped to the next station in the room.
- Lock-screen and headphone controls through the Media Session API.

Keys: Space play/pause · ←/→ station · ↑/↓ volume · 1–6 rooms · O on air · W wordless · S sleep · A ambient · Esc.

Files: `index.html` (everything), `icon.png` (home-screen icon). HLS stations load hls.js from jsDelivr on non-Safari browsers.

Streams last checked 2 December 2026, from an https page. NRK Klassisk and NRK Jazz added 7 December 2026.
