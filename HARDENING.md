<!-- markdownlint-disable -->

# Hardening Report: cyberark--conjur-action/v3.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cyberark--conjur-action/v3.0.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points to a mutable image tag, not a SHA256 digest: `image: 'docker://cyberark/conjur-action:3.0.1'`. Whoever controls that tag can change the image the action runs without notice. Pin it to a digest instead, e.g. `docker://cyberark/conjur-action@sha256:<digest> # 3.0.1`.

Locations:

- `action.yml:46`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://cyberark/conjur-action:3.0.1@sha256:30e452c23049bd1a7ef12a820a863a93fcbc6bb21dbce421fb6cacaf1d79a88c, keeping the docker:// scheme and the tag inline. Docker args left unchanged.

