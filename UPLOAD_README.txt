# LAND OF LANDS V110.0.0 — production candidate deployment

## Candidate, not gold master
The archive is an original game candidate. It has not been deployed to the live GitHub Pages site or other public host. Physical devices/controllers, uninterrupted tower playthrough, and independent third-party licence attestation remain mandatory acceptance gates.

## Stage / rollback
1. Back up the current deployed directory and retain the V107 web archive. Export important in-game checkpoints using the existing pause menu. Browser storage depends on origin; avoid moving users to a different origin without export/import.
2. Extract WEB_UPLOAD into a clean staging directory on a static host. Preserve index.html, release.json, .nojekyll, assets/ and all included files; serve over HTTP(S), not file://. Use the same path prefix that will be used in production.
3. Confirm release.json version 110.0.0 and manifest hash; verify load and correct MIME types (.js, .css, .json, .mp3 and GLB gzip). Do not apply a second gzip layer to .glb.gz. Ensure missing paths return HTTP errors rather than an index.html fallback.
4. Run the staged acceptance matrix and a clean-profile plus V107-save upgrade on desktop and mobile. Confirm Isk's matte hair, camera controls, battle, controller pause and audio. Use private staging until third-party asset attribution/licensing is signed off.
5. Publish only after approval. Swap the entire directory together (hashed bundles are version-specific); cache index.html/release.json with revalidation, immutable hashed JS/CSS where supported. Retain old files until rollback is no longer required. No service worker added.
6. Rollback: replace the entire V110 directory with V107's verified archive. Save schema remains v1; export current and previous checkpoints before switching.

Source: npm ci; npm test; npm run build; npm run verify:release; node scripts/v1100-release-audit.mjs. The source package contains QA documentation and actual tests. Prior phase checkpoints are independent source overlays relative to exact V107 source, not sequential patches.
