## 2025-06-06 - Baseline Docker Optimization
**Learning:** In Dockerfile-centric repositories, minimizing build context size by excluding the '.git' directory and dependency stores via '.dockerignore' is a critical performance baseline to minimize build context transfer time.
**Action:** Always verify '.dockerignore' exists and excludes large metadata/dependency directories in any project intended for Dockerization.
