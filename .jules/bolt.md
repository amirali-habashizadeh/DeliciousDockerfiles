## 2025-01-24 - Docker Build Context Optimization
**Learning:** Excluding the `.git` directory and other non-essential files (like dependency stores and build artifacts) via a `.dockerignore` file can significantly reduce the Docker build context size. This reduces the time spent transferring the context to the Docker daemon, especially in CI/CD environments or when working with large repositories.
**Action:** Always check for and implement a `.dockerignore` file in Docker-based projects to ensure optimal build performance by excluding unnecessary files from the build context.
