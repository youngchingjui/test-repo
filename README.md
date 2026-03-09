# test-repo

This repository exists solely as a lightweight clone target for the [issue-to-pr](https://github.com/youngchingjui/issue-to-pr) integration test suite.

Tests that exercise Docker container setup (`createContainerizedWorkspace`) clone this repo inside ephemeral containers to verify:

- Repo cloning works inside a container (no host temp dir dependency)
- Concurrent clones for the same repo do not interfere with each other
- Git credentials are configured correctly inside the container

**Do not add significant content here.** The smaller this repo stays, the faster the tests run.
