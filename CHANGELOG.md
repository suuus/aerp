# Changelog

## 0.1.1 - 2026-12-13

- `aerp verify` always prints its per-artifact report. When an artifact no
  longer matches its recorded digest, the report shows which one, and the
  command still exits 2 with "artifact verification failed".

## Unreleased

- Position AERP as the durable Evidence record layer of the ISEE Framework.
- Document setup with ADRP as the complementary Intent record layer.
- Add the closed-loop Intent-to-Evidence agent and CI contract.
- Bind Evidence to exact ASRP Structure fingerprints.

## 0.1.0 - 2026-10-02

- Define AERP evidence record and bundle schemas.
- Add deterministic creation, validation, fingerprinting, ADRP binding, and
  artifact verification.
- Add a Git-Ape deployment-trace adapter.
- Add in-toto Statement and OSCAL Assessment Results exports.
- Add a GitHub Copilot agent and five focused skills.
- Document semantics, agent integration, interoperability, security, and the
  Git-Ape evidence workflow.
