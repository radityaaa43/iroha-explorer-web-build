# iroha-explorer-web-build

Builds the Soramitsu Iroha block explorer web app (`soramitsu/iroha-block-explorer-web`, pinned commit in the workflow) with
its own `Dockerfile`, unchanged, and pushes a private image to `ghcr.io/radityaaa43/iroha-explorer-web`. The upstream repository
has no licence file: this repository holds only the workflow (the source is checked out from upstream at build time), and
the image stays private (KPID-poc/Rupiah-Digital-Eksplorasi #342). The repository is public only so the build runs on free
GitHub-hosted runners.
