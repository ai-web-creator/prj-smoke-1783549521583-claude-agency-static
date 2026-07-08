# Claude Build Summary

Project ref: PRJ-SMOKE-1783549521583
Template key: agency-static
Run id: claude-prj-smoke-1783549521583-1

## Changed files

- `apps/web/src/routes/index.tsx`
  - Replaced `const BRAND = "Studio";` with `const BRAND = "PRJ-SMOKE-1783549521583";` so the header/footer brand mark reflects this project.
  - Replaced the hero heading `A landing page that feels made for you` with `A generated landing page for PRJ-SMOKE-1783549521583` to confirm the containerized build produced project-specific copy.

## Rationale

This is a smoke-test build run validating the containerized Claude Code build flow end-to-end (scaffold -> customize -> build -> deploy handoff). Edits were limited to the two explicit substitutions requested in `.it-builder/GOAL.md`, with no broader exploration or refactoring, no deployment, and no secrets read or printed.
