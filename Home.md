## Smittvarnings App — Architecture & Workflow (programmatic guide)

This page explains, in a developer-friendly and pedagogical way, how the Smittvarnings pipeline is implemented: the technologies used, the layout of the repository, how components interact, and how to run or extend the system.

### High-level goal

- Convert `jasen` JSON results (per-sample typing output) into deterministic cgMLST profiles and metadata.
- Feed those profiles into ReporTree (via the `insapathogenomics/reportree` image) to compute partitions/clusters.
- Monitor clusters and optionally send alerts (desktop notifications and email).
- Support reproducible demo/CI with one-shot runners, and continuous operation with a watcher.

---

## Core technologies used

- Node.js (plain JS): orchestration, watchers, small utilities and evaluators. Node scripts live under `bin/` and use only a small set of npm modules.
- R (Rscript): `R/process_json.R` converts JSON → cgMLST profile + metadata. Uses `rjson`, `readr`, `dplyr`, `tibble`, `tidyr`, `lubridate`.
- Docker: the `insapathogenomics/reportree` image runs the ReporTree analysis inside containers. Node scripts call `docker run` with host folders bind-mounted.
- Bash: small helper scripts and demo/verify flows are under `scripts/`.
- npm + package.json: provides run shortcuts for watchers, one-shot runners, and demo/verify flows.

Notable npm dependencies (from `package.json`):

- `dotenv` — load `.env` for SMTP and other env vars.
- `glob` — lightweight file matching (used when scanning cluster files).
- `node-notifier` — desktop notifications for quick feedback during local runs.
- `nodemailer` — optional email alerts when SMTP is configured.

All Node scripts avoid heavy frameworks intentionally — the pipeline is small and depends on core node APIs and a few tiny libraries.

---

## Repository layout (important files and folders)

- `bin/` — Node orchestrators & helpers

  - `jasen_out_watcher.js` — long-running watcher that polls `jasen_out/` for new JSON files and invokes the R conversion.
  - `reportree_common.js` — shared utilities for finding R-produced profile/metadata pairs and invoking ReporTree (via Docker).
  - `run_reportree_initial_once.js`, `run_reportree_additional_once.js` — one-shot runners for CI/demo that process current profiles and exit.
  - `run_reportree_initial_samples.js`, `run_reportree_additional_samples.js` — longer-running watcher variants for ReporTree.
  - `evaluate_alert_by_clust_dist.js` — scans cluster composition files and triggers alerts (node-notifier / nodemailer).

- `R/process_json.R` — deterministic conversion of jasen JSON files into two outputs per update:

  - `cgmlst.profile.<sub>_<YYYY-MM-DD>_<n>` — tabular cgMLST allele calls; stable column order.
  - `metadata.tsv.<sub>_<YYYY-MM-DD>_<n>` — metadata tsv (a small synthetic metadata generator is included for demos/tests).

- `jasen_out/` — input folder: structured as `jasen_out/<sub>/` with incoming `*_result.json` files.
- `intermediate_files/` — produced by the pipeline
  - `profiles_for_reportree/<sub>/` — output profile & metadata files created by the R script.
  - `clusters/<sub>/<label>/` — ReporTree outputs: `_partitions.tsv`, `_clusterComposition.tsv`, cluster directories and reports.
- `backup_jasen_out/` — tracked fixtures (canonical test JSONs used by the demo scripts).
- `backups/` — local-only backups; ignored from git (kept out of the remote index).
- `scripts/` — demo & verify helpers (simulate JSON arrival, run the one-shot flows, collect logs).
- `docs/` — user-facing docs: `USAGE.md`, `DOCKER.md`.
- `Makefile`, `docker-compose.override.yml` — convenience for local development (maps host UID/GID into containers to avoid root-owned host files).

---

## How the pieces work together (runtime flow)

1. JSON arrival

   - `jasen_out_watcher.js` periodically scans `jasen_out/` subfolders for new `*.json` files (it uses a simple polling loop and `fs` rather than OS-level watchers to be robust across environments).

2. R conversion (deterministic step)

   - When new JSONs are detected in a subfolder (e.g. `s_aureus/`), the watcher groups them and launches an `Rscript R/process_json.R` process.
   - `process_json.R` extracts allele calls (tries to prefer cgMLST entries, falls back if needed), produces a tidy table with `jasenid` as the first column and sorted allele columns for stable ordering, replacing missing codes with `0`.
   - Outputs are written into `intermediate_files/profiles_for_reportree/<sub>/` with deterministic file names: `cgmlst.profile.<sub>_<YYYY-MM-DD>_<n>` and the matching `metadata.tsv.<sub>_<YYYY-MM-DD>_<n>`.

3. ReporTree run (initial mode)

   - A runner (either the watcher or a one-shot runner) locates matching pairs (`cgmlst.profile.*` and the corresponding `metadata.tsv.*`).
   - `reportree_common.js` builds a `docker run` invocation of `insapathogenomics/reportree`, bind-mounting the repo `intermediate_files` into `/data` and running `reportree.py` with the profile/metadata paths.
   - The Docker invocation sets `--user $(id -u):$(id -g)` (or uses `process.getuid()`/`getgid()` fallback) so files written to the host are owned by the invoking user — avoiding root-owned host files.

4. ReporTree outputs

   - Results are written to `intermediate_files/clusters/<sub>/<label>/`, including `_partitions.tsv` and `_clusterComposition.tsv` files.
   - `reportree_common.js` optionally scans new clusters via `evaluate_alert_by_clust_dist.js` to detect multi-sample clusters and send alerts.

5. Additional-samples mode

   - The additional-runner searches for previously computed partitions (the latest `_partitions.tsv`) and passes that as a `--nomenclature-file` to ReporTree so the new run is done in the context of earlier clusters (useful to add extra samples without recomputing full nomenclature).

6. Alerts and notifications
   - `evaluate_alert_by_clust_dist.js` reads `_clusterComposition.tsv` files and sends desktop notifications via `node-notifier` and optional emails via `nodemailer` when SMTP env vars are configured.
   - SMTP credentials and alert recipient(s) are configured through environment variables (or a `.env` file consumed by `dotenv`). See `docs/USAGE.md` for examples.

---

## Determinism & reproducibility choices

- Filenames: the R script writes dated filenames with an ordinal suffix for the day (e.g., `_2025-11-06_1`) to ensure runs are deterministic and not reliant on filesystem timestamps.
- Column order: allele columns are sorted alphabetically before writing the profile TSV; this keeps column ordering stable across runs.
- Timezone: R defaults `TZ=UTC` if none is present to avoid system-dependent timezone behavior.
- Demo/CI: one-shot runner scripts (`*_once.js`) produce deterministic outputs and exit — this keeps demo and CI runs short and reliable (no long-running watchers in CI).

---

## Running the project locally (quick commands)

1. Install dependencies (if needed for dev):

```bash
npm install
```

2. Convert existing JSONs and run ReporTree once (initial):

```bash
# one-shot initial run
npm run run-reportree:initial:once
```

3. Run the watcher (continuous):

```bash
npm start
# or run the long-running reportree watcher
npm run run-reportree:initial
```

4. Demo & verification (helpers in `scripts/`):

```bash
chmod +x scripts/verify_initial.sh
./scripts/verify_initial.sh
```

5. If Docker creates root-owned files

```bash
sudo chown -R $(id -u):$(id -g) intermediate_files jasen_out logs
```

---

## Extension points & where to modify behavior

- Add/replace parsers in `R/process_json.R` to accept other JSON schema variations.
- Tweak the watcher polling interval or replace the polling scanner with `chokidar` if you need file-system event-driven behavior (the current approach is intentionally simple and cross-platform).
- Add custom alerting rules in `evaluate_alert_by_clust_dist.js` — it currently looks for multi-sample clusters and triggers alerts.
- Provide a real metadata generator: `process_json.R` currently emits a simple fake metadata table for demo; in production replace with your real metadata source.
- Add CI checks: the one-shot runner scripts are CI-friendly; add a minimal GitHub Action that runs `npm install` and `npm run verify:initial` to validate conversions.

---

## Troubleshooting tips

- "Rscript fails" — ensure R and required R packages (`rjson`, `readr`, `dplyr`, `tibble`, `tidyr`, `lubridate`) are available in the environment used by the watcher or rebuild the watcher image if you run R inside Docker.
- "Docker creates root-owned files" — prefer the provided `docker-compose.override.yml` or run containers with `--user $(id -u):$(id -g)` as the Node scripts do.
- "No clusters produced" — inspect ReporTree container logs (the Node launcher prints stdout/stderr), check that both profile and metadata TSVs exist and have content.
- "Wiki or remote push problems" — ensure your PAT/SSH keys have the correct repo permissions and that the repository Wikis feature is enabled.

---

## Final notes

This project favors small, testable components that are easy to reason about:

- R for data parsing and deterministic tabular output,
- Node for orchestration, process control, and light-weight automation,
- Docker for running the heavier ReporTree analysis in a reproducible container.

If you'd like, I can:

- Add more concrete examples (sample JSON → exact produced profile snippet),
- Add a GitHub Action that runs the one-shot verify scripts on PRs,
- Expand `docs/USAGE.md` with a quickstart that includes building a watcher image with required R packages.

---

If anything above is missing or you'd like a deeper dive into a particular file (for example line-by-line explanation of `R/process_json.R` or `reportree_common.js`), say which file and I'll expand this wiki page with annotated excerpts.

# Smittvarnings App

This wiki page provides a short landing overview. Detailed usage, demo/verify instructions and Docker guidance live in the repository under `docs/`.

See:

- `docs/USAGE.md` — detailed usage, simulation helpers, verify/demo scripts, watchers vs one-shot runners, npm shortcuts and troubleshooting.
- `docs/DOCKER.md` — explains Docker Compose vs `docker run` alternatives, how to run containers as your UID, and recommended patterns for local vs continuous deployments.

Quick pointers:

- Convert JSONs manually:

  `Rscript R/process_json.R intermediate_files/profiles_for_reportree <label> jasen_out/s_aureus/*.json`

- Run the demo (initial → additional):

  `npm run demo:run` (or `make demo` if you use the Makefile)

If this page is empty on GitHub after the push, refresh the wiki in a few moments — GitHub may need a bit of time to render new wiki pages.
