# Bolt's Performance Journal

## 2025-06-14 - Initializing .dockerignore for build context optimization
**Learning:** In Dockerfile-centric repositories, the `.git` directory often accounts for the majority of the build context size. Excluding it via `.dockerignore` significantly reduces the time and resources required to send the context to the Docker daemon.
**Action:** Always check for a `.dockerignore` file and ensure it excludes large, unnecessary directories like `.git`, metadata folders, and build artifacts.
