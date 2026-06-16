## 2025-06-16 - Importance of .dockerignore for Build Context
**Learning:** In repositories containing Dockerfiles, the build context size is a critical performance factor. The `.git` directory and agent metadata folders (like `.jules` and `.Jules`) can unnecessarily bloat the context, increasing transfer time to the Docker daemon.
**Action:** Always implement a `.dockerignore` file to exclude version control metadata and agent-specific directories, ensuring a lean and efficient Docker build process.
