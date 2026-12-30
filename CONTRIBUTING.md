# Contributing

Contributions that improve physical realism, filter diagnostics, or catalog integration are welcome.

## Suggested Improvements
- Replace the heliocentric bearing shortcut with multi-star Hipparcos triangulation.
- Introduce solar gravitational dynamics and elliptical Keplerian orbits.
- Support uploading custom Fermi 3PC / Hipparcos CSV catalog subsets.
- Add automated Node.js unit tests for `js/math.js`, `js/ekf.js`, and `js/aiCore.js`.

## Workflow
1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Serve locally (`python3 -m http.server 8000`) and verify across desktop and mobile viewports.
3. Commit with clear messages and open a Pull Request.
