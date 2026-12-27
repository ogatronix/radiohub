# Indoor Antennas by UB3BFL

An offline Android app that helps radio amateurs build compact indoor antennas from simple, low-cost materials.

## Features
- Bands: 7, 14, 18, 21, 24 and 28 MHz
- Modes: FT8, FT4, FT2 (preset frequencies, or enter your own)
- Antennas: dipole, quarter-wave with counterpoises, magnetic loop, shortened helical
- Dimensions, wiring diagrams, formulas, materials and assembly tips
- The app interface is in Russian

## Build the APK
GitHub Actions runs `.github/workflows/build.yml`, which unpacks `antenna-ub3bfl.zip` and builds a debug APK. Download it from the `antenna-apk` artifact of the workflow run.

## Safety
All dimensions are approximate starting values: trim and check SWR. Start with 1–5 W. Magnetic loops and helical antennas carry high RF voltage, so never touch them while transmitting.

Check your national band plan before transmitting. FT2 calling frequencies differ between sources.

## Copyright
© 2026 UB3BFL. All rights reserved.
