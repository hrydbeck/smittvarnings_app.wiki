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
