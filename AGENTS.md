# AGENTS.md

## Fast Start

- `bunnysplit` is a static PyScript + MicroPython app with no backend or bundler. Write app logic in Python. Reserve JavaScript for browser entry points with no PyScript equivalent. Keep `sw.js` limited to caching.
- Start with `.github/workflows/{ci,test,deploy}.yml`, `tests/`, `scripts/stage-assets.sh`, `pyscript.toml`, and `infra/__main__.py`. Treat dated reviews and `docs/superpowers/specs/` as historical snapshots.
- If code, tests, workflows, or deployment configuration contradict the instructions, update the nearest applicable `AGENTS.md` in the same change.

## Application Boundaries

- Keep `main.py` limited to `ui.start(storage.load(), storage)`. Browser code belongs in `ui.py` and `storage.py`.
- Keep `splitcore/` importable under both CPython and MicroPython. Use integer cents throughout and conserve every penny. See `splitcore/AGENTS.md` for calculation and model rules.
- Build the DOM with `createElement` and `textContent`. Never put user input in `innerHTML`. Track render-time event proxies in `_render_proxies` so rerenders can release them.
- Add runtime Python modules to `pyscript.toml` so MicroPython can import them. Add all new browser assets, including those modules, to the explicit manifest in `scripts/stage-assets.sh` and extend `tests/test_stage_assets.py`.

## Saved Bills and Backups

- Recover from storage errors and corrupt JSON in `storage.load()`. Preserve bad payloads under the `bunnysplit:corrupt` key prefix. Probe `storage.writable()` at startup and show save failures in text on mobile and desktop.
- Treat backups as untrusted. Bound reads with `Blob.slice()` because JS sizes can wrap in MicroPython. In `storage.parse_backup()`, check decoded UTF-8 size, JSON structure, numbers, and Unicode escapes before `json.loads()`. Check raw collection shapes and counts before `AppState.from_dict()`.
- Keep UI and import limits aligned so every new bill can be restored. Run `storage.check_restorable()` on the parsed bill to check text lengths and the exact UTF-8 export size. Older bills that exceed newer limits must still load and accept additions. Warn on export.
- Confirm before replacing a non-empty bill. Show the failure message before saving, swap `ui._state` only after success, and end the file-read promise chain with `.catch`. JS exceptions can bypass Python’s `except` and `finally`. See `tests/test_storage_ui.py`.
- Check performance on the pinned MicroPython runtime. Bound untrusted dicts and sets, avoid unbounded regex repetition on input, and spell out counted repetitions. See `storage.py` for runtime-specific constraints.

## Offline Support and Deployment

- Keep the CSP meta tag first in `<head>`. Avoid inline scripts, inline styles, style attributes, and `eval`. In Python, use `element.style`. When upgrading PyScript, update both CDN paths and `PYSCRIPT_MICROPYTHON` in `tests/test_csp.py`, then check the browser console for CSP violations.
- Cache the PyScript runtime with a CORS fetch. Install the required shell atomically and finish cache writes within the fetch event lifetime. Updated Python files can run against cached HTML, so `ui.start()` must tolerate missing elements.
- Generate `dist/` only with `./scripts/stage-assets.sh`. Ship only listed assets. Staging derives `CACHE_VERSION` from the staged shell for both local and CI builds. Never add a CI-only stamp.
- Deploy only with `pulumi up` from `infra/`. It uploads `../dist` to a Cloudflare assets-only Worker. See `infra/AGENTS.md`.

## Validation

- Run `python -m unittest discover -s tests` for app or core changes.
- Check Python syntax with `python -m py_compile main.py ui.py storage.py splitcore/*.py` and `python -m py_compile infra/__main__.py`.
- Check service-worker and staging changes with `node --check sw.js`, `node --test tests/test_sw.mjs`, and `bash -n scripts/stage-assets.sh`.
- Serve locally with `python3 -m http.server` for browser checks.
- Run `./scripts/stage-assets.sh` before any deploy or deploy-related verification.

## Review Guidance

- Trust maintained release tags from official and reputable publishers such as `actions/*`, `docker/*`, and `pulumi/actions`, and the pinned PyScript runtime from `pyscript.net`. Flag these only with independent evidence of concrete risk. Scrutinize unfamiliar publishers and suspicious provenance.
