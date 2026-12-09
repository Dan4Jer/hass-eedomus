# Release Notes - Version 0.15.8 / Notes de version - Version 0.15.8

## English

### Bug Fixes

- **HACS install/update broken in v0.15.7 (issue #153, PR #154 by @MMMatth)** —
  the release archive did not contain `hacs.json`, so HACS refused to install
  or update the integration ("missing the hacs.json file required for
  installation"). `hacs.json` is restored at the repository root and is now
  copied into the release package, with a CI check that fails the build if it
  is missing from the archive.

### Technical

- Release pipeline: the notes file `docs/release_notes_<tag>.md` is attached
  to the GitHub release at build time (`body_path`).

---

## Français

### Corrections

- **Installation/mise à jour HACS cassée en v0.15.7 (issue #153, PR #154 par @MMMatth)**
  — l'archive de release ne contenait pas `hacs.json`, donc HACS refusait
  d'installer ou de mettre à jour l'intégration (« missing the hacs.json file
  required for installation »). `hacs.json` est restauré à la racine du dépôt
  et est désormais copié dans le paquet de release, avec une vérification CI
  qui fait échouer le build s'il manque dans l'archive.

### Technique

- Pipeline de release : le fichier de notes `docs/release_notes_<tag>.md` est
  joint à la release GitHub au moment du build (`body_path`).
