Welcome to the zaq wiki!

### Gitflow

1 |==> feature branch -> Code review + Unit tests [merge into dev]
2 |==> dev -> Test suites with E2E + QA env. update (manual testing for now) [merge into main]
3 |==> main -> Automatic release management 
4 |==> auto release -> Docker image in ghcr + Update official docs