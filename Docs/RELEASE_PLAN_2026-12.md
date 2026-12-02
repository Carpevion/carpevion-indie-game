# Carpevion Indie Game — Initial Release Plan

Date: 2026-12-02. Proposed product name: Carpevion Mini Games. Proposed Android application ID: in.carpevion.indiegame (verify existing PlayerSettings and Play Console before changing). Proposed public version: 0.1.0-preview.1; internal milestone labels V1.10–V1.25 are not evidence of shipped versions. Verify existing tags and version codes before tagging.

## Baseline
All 82 branch refs (42 unique heads including main) were verified as ancestors of main at c0b4ec4fa17d34e0ca39fb5419883e1d17d2819a. Develop was fast-forwarded to that SHA. Existing source checks passed; no Unity compile or Android binary is certified by those checks. Keep historical branches until retention policy is agreed.

## Target schedule (conditional)
- Dec 2–4: freeze scope; reconcile README and PlayerSettings; open Unity 6000.0.79f1; resolve compilation, scene and package issues. Resolve case-sensitive Docs/docs naming on Windows with a reviewed migration.
- Dec 5–8: test all ten games, tutorial, scoring, pause/resume, retry, save/load, safe area, audio, accessibility and offline mode. Disable unfinished network, advertising and purchase providers in preview.
- Dec 9–11: configure licensed Unity CI, Edit/Play Mode tests, Android APK/AAB build, signing secrets, checksum and artifact retention. Test on low/mid/high-tier physical Android devices.
- Dec 12–15: publish GitHub prerelease only after gates pass; Google Play internal testing with signed AAB, store assets, privacy policy, data safety and content rating. Closed testing and production promotion are conditional on account eligibility, required testing and review.

## Release gates
- [ ] Clean Unity compile, zero blocking errors
- [ ] All ten games pass documented regression matrix
- [ ] No P0/P1 open defects; verify restart, offline, upgrade and interrupted session recovery
- [ ] Real-device performance, thermal and memory checks; target smooth 60 FPS where supported, stable 30 FPS fallback
- [ ] Signed AAB and installable APK tested; verify package ID and monotonically increasing versionCode
- [ ] Privacy, licensing, consent and store compliance review; no secrets in Git
- [ ] Tag exact tested SHA; publish checksums, changelog, known issues and test evidence
- [ ] Verify backend security and sandbox transactions before enabling online services or monetization

## Proposed workflow
Feature PR -> main validation -> Unity compile/tests -> Android build -> device QA -> protected manual release approval -> version tag -> GitHub prerelease artifacts -> Play internal -> closed testing -> staged production. Keep main and develop synchronized; do not auto-publish on every push. Use GitHub Actions artifacts for CI and release assets only for approved versions. Keep signing credentials in protected secrets. Pin actions and Unity version.

## Version roadmap
0.1.0-preview.1: offline ten-game preview; 0.1.0-alpha: polish and local progression; 0.2.0-beta: complete device QA and optional verified online functionality; 1.0.0: production after all acceptance and store gates. Dates and names are proposals, not release commitments.

## Rollback
Halt promotion, retain previous signed artifact, fix forward with higher Android versionCode, retest, and resume staged rollout. Monitor crash/ANR, startup, game completion and backend anomalies. See RELEASE_RUNBOOK.md, QA_REGRESSION_MATRIX.md and V1_10_V1_25_COMPLETION_PACK.md.
