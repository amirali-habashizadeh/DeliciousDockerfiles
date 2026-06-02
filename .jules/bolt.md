## 2025-06-02 - Baseline Docker Performance Optimization
**Learning:** In Dockerfile-centric repositories, minimizing the build context size by excluding the .git directory and dependency stores (like node_modules) via .dockerignore is a critical performance baseline to minimize build context transfer time, especially as the repository history grows.
**Action:** Always verify the presence and completeness of .dockerignore in any project using Docker to ensure efficient builds.
