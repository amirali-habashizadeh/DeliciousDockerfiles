## 2026-06-15 - Docker Build Context Optimization
**Learning:** In repositories primarily consisting of Dockerfiles, the `.git` directory often accounts for the vast majority of the Docker build context. Excluding it via `.dockerignore` can significantly reduce context transfer time during builds. In this repository, excluding `.git` and agent metadata reduced the build context from 112,640 bytes to 10,240 bytes (~91% reduction).
**Action:** Always check for and implement a `.dockerignore` file in Docker-heavy repositories to ensure minimal build context and faster deployments.
