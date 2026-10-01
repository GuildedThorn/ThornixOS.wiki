# CI

GitHub Actions performs lock hygiene and evaluates every declared
configuration on pushes and pull requests (`.github/workflows/ci.yml`). Hydra
builds the `hydraJobs.production` and `hydraJobs.validation` sets. Forge checks
every production job independently, confirms all production closures in
Cachix, and then performs a fast-forward-only `production` branch update.
