# AGENTS.md

Keep this layer browser-free and compatible with CPython and MicroPython. Use plain classes in `model.py`. Leave formatting to `ui.py`.

## Calculations

- Use integer cents. For every item with participants, shares must sum exactly to `amount_cents`. Preserve participant order for tie-breaking and fall back to equal shares when no weight is positive.
- In `parse_cents()`, bound digit counts before calling `int()`. Checking `MAX_CENTS` afterward cannot prevent oversized conversions.
- Keep the weight cap in `split_item()` even for directly constructed items. Treat negative weights as zero during calculation.

## Saved State and Imports

- Normalize untrusted data through `AppState.from_dict()`. Direct constructors do not validate references. Handle malformed collections in `model.py` and keep the persisted `MODE_EQUAL` and `MODE_UNEVEN` strings stable.
- Require unique person and item IDs. Deduplicate participants in order. Use `_normalize_id()` for IDs and references so all are non-empty, bounded, and free of NUL. MicroPython truncates strings at NUL when passing them to JavaScript.
- In `Item.from_dict()`, clamp amounts to `[0, MAX_CENTS]`. Keep only the split mode and, for uneven splits, finite numeric weights for that item’s participants. Exclude booleans and clamp weights to `[-MAX_WEIGHT, MAX_WEIGHT]`.
- Never call `str()` on untrusted JSON containers. Deep nesting can overflow the browser stack. If a name is a list or object, skip the person. If a description is a list or object, clear it and keep the item.
- Report repairs or defaults affecting money or the roster, including a missing amount. Identify the record and pass `kept=True` to `_report_issue()` for fixes. Reserve `skipped` for discarded records.
- Report weight caps once per item only when backup import passes `report_caps=True`. Ordinary loads must accept older bills without marking them corrupt.

## Validation

Run `python -m unittest discover -s tests` and `python -m py_compile splitcore/*.py`. See `tests/test_calc.py` for split and model behavior and `tests/test_storage_ui.py` for backup compatibility.
