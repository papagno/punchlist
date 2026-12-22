# CLAUDE.md

Punchlist: a macOS GitHub issues client (SwiftPM, over the `gh` CLI). `README.md` has the build, demo mode and releasing.

- To run the app for the user, build the bundle (`./bundle.sh`) and launch it with `open -n build/Punchlist.app`: `-n` because the installed copy, with the same bundle ID, is usually running. A raw `swift build` binary launched in the background gets no keyboard focus, so its text fields don't take typing; use it only for headless checks and screenshots (`--demo`).
