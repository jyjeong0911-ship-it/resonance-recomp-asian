Asian source test, based on the user-supplied Resonance_Source.zip (manifest 0.4.0).
Changes: Game.APP_ID and native kProgramId = 0100B8A026F14000; existing Build ID warning is deliberately retained. Audio diagnostics only, no PCM processing changes.
No game data or APK binaries included. No device or Android display settings changed.
Build: use original GitHub build workflow (workflow_dispatch), or Linux/WSL with the SDK/NDK versions in README.md; bash tools/setup.sh; bash tools/build_apk.sh.
This is untested on device. Backup saves before replacing an APK with a different signing key.
