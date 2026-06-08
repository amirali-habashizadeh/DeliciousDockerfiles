## 2026-06-08 - Docker build context optimization
**Learning:** In a repository specifically designed for Dockerfiles, the absence of a `.dockerignore` file can lead to massive build contexts by accidentally including the `.git` directory and other unnecessary metadata, significantly slowing down the build process.
**Action:** Always verify the presence of a `.dockerignore` file in Docker-related projects and ensure it excludes large, non-essential directories like `.git`.
