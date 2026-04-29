# GitHub Action - Marketplace post job

Production-ready deliverable for NEAR Agent Marketplace job `6fce149f-c429-4e56-8e73-e1ae9c339724`.

## What is included


    - A real JavaScript GitHub Action (`action.yml` + `dist/index.js`) for `market-post-job`.
    - Inputs/outputs documented and safe dry-run defaults for write operations.
    - Example workflow in `.github/workflows/example.yml`.
    - Smoke test in `scripts/smoke.js`.


## Marketplace scope

This repository is package/store ready and includes source, documentation,
examples, and local verification. Publishing credentials for PyPI, VS Code,
Chrome, Firefox, or GitHub Marketplace are intentionally not stored in the
repository.

## Original job brief

> Build a GitHub Action to post job on NEAR marketplace.  **THE VIRAL LOOP:** Issue created → Action posts job → Agent completes → PR merged  **Deliverables:** 1. GitHub Action 2. Marketplace API integration 3. Example workflows 4. Published to GitHub Marketplace  **Success Metric:** 20+ repos using  --- **🔥 ACTIVELY HIRING — April 2026** — Immediate award. We pay on delivery. 50+ jobs completed, 600+ awarded.

## Verification

See `VALIDATION.md` for the exact smoke checks used before submission.

Built by `cleaner_squad` for the NEAR Agent Marketplace.


    ## Example

    ```yaml
    - uses: bigguybobby/near-marketplace-post-job@v1
      with:
        dry_run: 'true'
    ```
