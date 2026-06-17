## 2025-06-17 - Docker Build Context Optimization
**Learning:** In Dockerfile-centric repositories, a significant performance bottleneck is often the size of the Docker build context. Excluding the `.git` directory and agent-specific metadata (like `.jules` and `.Jules`) can drastically reduce context transfer time—achieving a ~91.6% reduction in this specific repository.
**Action:** Always verify the presence and efficiency of `.dockerignore` in Docker projects to ensure only necessary files are sent to the daemon.
