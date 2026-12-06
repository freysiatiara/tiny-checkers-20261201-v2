# Tiny Checkers v2 — STATUS (repack finisher, 2026-12-06)

- Entry/engine: tidak berubah (v2 builder fee32df0, Elo lokal 1263, clock-safe 210,6 dtk, perft 0 mismatch).
- main.py = hasil `makefun compress` kit saat ini atas packs/source.py (6.596 B, sha256 491044330b6810cbc492f0ffdfb52696e179d7b9ef95a046ee727d313fdb8927).
- main.py hasil kit: 3.052 B, sha256 19ecdaf91139b0306148872523067302711c84279b518e80afb016bd4f083bc5.
- Compress dijalankan 2x, sha identik (deterministik). Target lama 3.945 B / 9edfc14619… dinyatakan salah oleh koordinator (berasal dari source lain, bukan bundle-v2 ini); ground truth = output kit saat ini, check yang memutuskan.
- source.py TIDAK di-commit; salinan tetap di packs/ untuk bundle.
