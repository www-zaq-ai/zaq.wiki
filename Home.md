Welcome to the zaq wiki!

### Gitflow

1. |==> feature branch -> Code review + Unit tests [merge into dev]
2. |==> dev -> Test suites with E2E + QA env. update (manual testing for now) [Triggers release please]
3. |==> release please -> Automatic release management [merges into dev and trigger automated flow]

auto release -> merge dev into main (only if all verifications pass in dev) + Docker image in ghcr + Update official docs + tag main