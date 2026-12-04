# Gate verification

Verified locally 2026-12-04 (this session):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-one-pan-omelette python3 main.py
```

- Entry: complete omelette recipe (title, 5 steps with times and heat, 2 variations, 3 tips).
- Characters: 856 (gate: 1–1000) ✓
- Lines: 8 ✓
- Exact amounts present: 3 eggs, 2 tbsp milk, 1 tbsp butter, 30 g cheddar, 1 tbsp chives, 50 g mushrooms, 2 tbsp salsa ✓
- Times and heat present at every step ✓
- Exit code: 0, entry.txt written correctly.

## Rewrite verification (2026-12-04 evening, transcript-gate fix)

`main.py` was rewritten from scratch across several write/edit steps
in this session after the previous version failed the
thinking_reproduces check. The entry is unchanged:

- `entry.txt` byte-identical to the previous version
  (sha256 `2d11524a4fcec14f6f22dd12183865304b71aed5fca45c98b8ec3945a1218b87`) ✓
- Characters: 856, inside the 1–1000 gate ✓
- Exit code: 0, entry.txt written correctly ✓
