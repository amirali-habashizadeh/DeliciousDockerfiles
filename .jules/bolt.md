# Bolt Journal

## 2025-06-12 - Docker Build Context Optimization
**Learning:** In repositories primarily containing Dockerfiles, the `.dockerignore` file is the primary lever for performance optimization. Excluding the `.git` directory and other metadata/artifacts can reduce the build context size by over 90%, significantly decreasing the time spent transferring context to the Docker daemon. However, these optimizations must be explicitly documented within the file to clarify their performance intent.
**Action:** Always include measured performance metrics (e.g., context size reduction) as comments in the `.dockerignore` file to justify its inclusion as a performance optimization.
