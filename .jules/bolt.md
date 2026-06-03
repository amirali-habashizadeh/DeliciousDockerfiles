## 2024-06-03 - Optimizing Docker build context
**Learning:** In repositories containing Dockerfiles, the `.git` directory can significantly bloat the Docker build context, leading to slower build times due to context transfer. Excluding `.git` and other metadata directories via `.dockerignore` is a critical performance baseline.
**Action:** Always check for and implement a `.dockerignore` file to exclude unnecessary directories like `.git`, `node_modules`, and agent-specific metadata (e.g., `.jules`, `.Jules`) from the Docker build context.
