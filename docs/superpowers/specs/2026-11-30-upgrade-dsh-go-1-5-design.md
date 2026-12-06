# DSH-Go 1.5.0 upgrade design

## Intent
Upgrade the customized Android DSH-Go fork from upstream 1.4.1 to upstream v1.5.0 while preserving the user's requested native features and keeping future upstream syncs practical. Do not replace the installed app until the release APK and the Tavern database migration have been verified.

## Goals
- Base the fork on upstream tag `v1.5.0` (`f1e83213f41564decb1d544be84cc0ffd20db632`).
- Preserve the user's custom features: immersive three-tab navigation (bar hidden during touch/activity, shown after 3 seconds idle); wallpaper rotation pool and triggers; fill/whole-image choice; persistent blur/lighten/dim/darken/guard choices across rotation; three text-guard modes; double-tap next wallpaper; favorites and favorites-only rotation; Tavern per-chat background blur and tone controls.
- Keep unrelated fork changes unless the upstream merge demonstrably supersedes them; inspect conflicts per path rather than replacing whole directories.
- Build a release APK with the existing `dsh-go-build` workflow and verify `kernel_blob=0`, `lib/arm64-v8a/libapp.so >= 1`, package id, version, and monotonically increased versionCode.
- Preserve rollback paths: leave the currently installed APK and schema-16 Tavern backup intact until the new build is verified; make a schema-18 database backup before first launch of the 1.5.0 APK.

## Non-goals
- Do not install the APK automatically before presenting the verified artifact link.
- Do not port unrelated Soodok DSH Mobile features.
- Do not delete or rewrite existing Tavern data except through upstream forward migrations.
- Do not reintroduce the obsolete `raw` field; map its old behavior to 1.5.0's current wallpaper controls (`guard`, `contain`, `play`, etc.) after inspecting the exact v1.5.0 API.

## Approaches
- **Chosen — merge upstream into the existing customized fork.** Use GitHub's upstream merge operation or an equivalent merge from the exact tag, retain non-conflicting fork work, resolve only real conflicts, then compile the fork. This preserves one canonical fork and keeps future Sync fork updates possible.
- **Rejected — build a separate tree and copy only the requested UI changes.** This creates a second source of truth and silently drops unrelated fork changes, making later updates harder to reason about.

## Constraints and verified starting point
- Upstream release tag: `v1.5.0`, commit `f1e83213f41564decb1d544be84cc0ffd20db632`.
- The fork currently reports app version `1.4.1+1`; its latest commit is `f3542df`.
- The last installed custom APK is 1.4.1 (`versionCode=11272018`). The 1.5.0 source reports Tavern `schemaVersion=18`; the device's Tavern database was migrated from 17 to 16 to run 1.2.0 and is currently expected at schema 16. Upstream migration 16→18 must be inspected before any first launch.
- The independent build repository currently compiles its own source. Its workflow must be changed to checkout the customized fork at a pinned commit, rather than compiling the stale 1.2.0 source in `dsh-go-build`.
- The requested custom surface spans about 87 `app/lib` paths in the 1.4.1 fork comparison, including many unrelated fork changes. Preserve those through merge; do not treat the 87-path diff as a list to overwrite blindly.

## Proposed work and acceptance
1. Compare fork main with the exact upstream v1.5.0 tag; classify changes into upstream-only, fork-only, overlapping, and user-feature paths.
2. Merge upstream into the fork without resetting or replacing its tree. Resolve overlaps by porting each user feature against v1.5.0 APIs; inspect every conflict and run analysis/tests for affected modules.
3. Update the build workflow to checkout the fork's exact commit SHA and build its source with Flutter 3.47.7, JDK 17, NDK 28.2.13676358, and `tooling/build-apk.sh --release -f arm64 --no-companion` where required.
4. Produce the APK and verify release markers, package name, `versionName=1.5.0`, versionCode, and artifact hash. Provide the download link before installation.
5. Before any app launch that opens Tavern, back up the current schema-16 database; inspect and verify the upstream 16→18 migrations on a copy, then launch only after the migration is confirmed forward-only and data-preserving.

## Remaining decisions
- None about the requested feature scope. User has explicitly selected approach A (merge/sync upstream into the existing fork and preserve custom features).
- Build output remains a downloadable artifact first; the user decides whether to install it.
