# Portfolio Evidence and Privacy Policy

The public portfolio is generated only from approved public evidence, not from raw private repository inventories.

## Publication gates

1. Repository or referenced artifact is verified public at the time of publication.
2. No private repository name, branch, API endpoint, architecture, asset, proposal, or competition-sensitive detail crosses into published content.
3. Assertions about results, qualifications, downloads, and performance have an independently checkable citation or are explicitly attributed and dated.
4. Engineering maturity is described accurately: concept, prototype, tested, published release, or independently qualified.
5. Awards and leaderboard positions use capture dates. Competition placements require official-results corroboration and contribution attribution.
6. Sanitization is not automatic declassification. Public cards are hand-reviewed or explicitly approved before release.
7. No secrets, private contact information, internal URLs, or telemetry identifiers are embedded.

## Public achievements data contract

Static portfolio generators consume only `achievements.public.json`. Every card contains a stable ID, display text, category, evidence URL, capture date, and verification state.

The private ledger is held separately, never distributed in this repository, GitHub Pages build assets, automated workflow logs, or front-end API payloads.

## Update flow

```text
Private source inventory -> verification / classification
  -> human-reviewed public claim -> achievements.public.json
  -> static build / preview -> tests for leaked identifiers
  -> review -> deploy
```

GitHub Actions can regenerate cards from public JSON on push. Webhooks and Discord bots are future optional inputs, not required for a static portfolio. Never configure an unaudited bot with access to private source or unrestricted publishing.

## Freeze boundaries

Existing Doc's Lab Azure deployment must remain unchanged while its pending funding review is unresolved. Publishing automation must not point at that deployment until separately authorized.
