# Contributing to ARA 2881 · Archaeologist · Legends

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first**: `index.html` works offline, with no account, tracking, or required network calls; notes stay on the device.
- **Do no harm**: never encourage digging, artefact removal, trespass, or publishing sensitive site coordinates. Report finds to heritage authorities.
- **i18n parity**: every string and document section exists in EN, PT, and ES with equal meaning and uncertainty.

## Before you submit
1. Open `index.html` locally and check all three languages.
2. Run:

   ```bash
   node tests/run.mjs
   ```

3. Update READMEs (EN/PT/ES), `docs/guide.md`, and `CHANGELOG.md` together when adding files.
4. Keep commits small, specific, and imperative.
