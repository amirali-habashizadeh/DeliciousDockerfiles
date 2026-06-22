# Bolt Journal - Critical Learnings

## 2026-06-22 - Initial Profiling
**Learning:** In Dockerfile-centric repositories with minimal files, the .git directory can account for over 90% of the Docker build context size.
**Action:** Always implement a .dockerignore file early to exclude .git and other metadata directories to optimize build performance.
