# Bolt Journal

## 2025-01-24 - Initializing Bolt Journal
**Learning:** In Dockerfile-centric repositories, minimizing build context size by excluding the '.git' directory and dependency stores via '.dockerignore' is a critical performance baseline to minimize build context transfer time.
**Action:** Always check for and implement an optimized '.dockerignore' in new Docker projects to ensure minimal build context.
