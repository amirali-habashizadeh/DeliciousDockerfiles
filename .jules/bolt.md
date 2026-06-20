## 2026-06-20 - Docker build context optimization
**Learning:** The .git directory and agent metadata folders (.jules, .Jules) accounted for over 90% of the Docker build context size in this repository. Excluding them via .dockerignore significantly reduces the data transferred to the Docker daemon.
**Action:** Always include .git and agent metadata directories in .dockerignore in this repository to maintain a minimal build context.
