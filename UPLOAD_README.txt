# Phase I deployment and rollback (V102–V104)
The final candidate is V104.0.0. Export your current save from the Pause menu and back up the existing publishing root. Extract the V104 WEB_UPLOAD ZIP into the publishing root with its relative assets folder and hidden .nojekyll file. Test on a private HTTP server first. V102 and V103 are separately tested intermediate builds; they are included for comparison and rollback, not cumulative patches.

Source: npm ci; npm test; npm run build; node scripts/verify-release.mjs dist. Keep the lockfile and original models. To recreate the preceding checkpoints, extract the exact V101 source archive (SHA-256 d61d32b70ec7f28679c8cda9fd251ceb81c85f74e53d1e6289c7feb92a56c716), overlay the corresponding v102 or v103 directory in the checkpoint source overlays package, then build. Both overlays were rebuilt and compared byte-for-byte with the checkpoint distributions (128 files each).

Browser QA: production build served locally on port 5402 for V102, 5403 for V103, and 5400 for V104. Scripts assume those ports. Before running tests, create the QA output folders shown in the scripts. Tests use deterministic scene setup, including teleport and simulated input, not a human playthrough.

Save keys, schema, gameplay and world footprint unchanged. Rollback to the prior exact build with backed-up save. No public deployment or GitHub push performed.
