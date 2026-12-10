# Target visibility

A browser-only observability calculator. Pick an observatory and a night, list targets by name or J2000 coordinates, and see altitude and airmass through the night, with twilight and the Moon. A semester planner shows the dark hours above an airmass limit for each target, night by night.

Live page: https://astromike.github.io/visibility/

- Astronomy: [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19 (MIT), loaded from jsDelivr
- Name lookup: CDS Sesame (SIMBAD, then NED, then VizieR)
- Altitudes are geometric (no refraction); airmass follows Pickering (2002); target positions are precessed from J2000 to the date.

Everything runs in the browser; there is no server.
