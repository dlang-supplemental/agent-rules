# Org deprecation overlay (dlang-supplemental)

Shared retirement facts live in **dev-centr/agent-rules** `catalogs/deprecations/` (skill `deprecation-db`).

This folder is the **org layer**: add `*.sdl` entries here only for dlang-supplemental-specific tokens or stricter replacements. Merge order is shared → this overlay → personal.

Do not duplicate shared GitHub Actions runner retirements unless this org needs a different `replacement_*` or an earlier drop date.
