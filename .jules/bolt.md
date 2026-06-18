# Bolt's Journal - Critical Learnings Only

## 2025-06-19 - Docker build context optimization
**Learning:** In Dockerfile-centric repositories, the absence of a `.dockerignore` file can lead to significantly larger build contexts, especially when the `.git` directory is present. In this repository, excluding `.git` and agent metadata reduced the context size from 122,880 to 10,240 bytes (~91.7% reduction).
**Action:** Always check for and implement a `.dockerignore` file to minimize build context transfer time and improve build performance.
