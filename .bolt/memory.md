# Project memory

## Product intent & audience

- Memorial printing web app (repo: paul124592-art/memorialprint): users create/print memorial keepsakes (e.g., funeral/memorial prints with 76 memorial design elements).
- Audience: people creating memorial tribute prints, likely non-technical users.

## Brand personality & voice

- Implied: respectful, calm, commemorative tone fitting memorial content.

## Visual design & UX direction

- Contains 76 memorial-themed design elements users can place on prints.
- Built with Vite + React.

## Decisions, constraints & rationale

- Project is synced to match the GitHub repo exactly; user wants no feature/content changes beyond syncing.
- Source of truth is the GitHub repo; sync done by downloading and applying files file-by-file (no direct GitHub integration in this environment).
- `.env` must be preserved during syncs; it contains Supabase (URL, key) and a Stripe payment link — keep references only, never store the values in memory.

## Open questions & assumptions

- Exact scope of the 76 elements (types, editing capabilities) not yet confirmed.
- Supabase and Stripe usage specifics (auth? payments flow? print ordering?) inferred but unverified.