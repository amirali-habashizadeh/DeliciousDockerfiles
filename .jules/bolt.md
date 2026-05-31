## 2026-05-31 - [Optimizing the Build Context]
**Learning:** In repositories containing Dockerfiles, the size of the build context sent to the Docker daemon can significantly impact build performance. Even if the repo currently lacks source code, excluding metadata directories like `.git` and `.jules` via `.dockerignore` prevents unnecessary data transfer and improves build speed.
**Action:** Always include a `.dockerignore` file in Docker-related repositories to minimize build context and ensure only necessary files are processed by the Docker daemon.
