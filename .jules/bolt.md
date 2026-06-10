## 2026-06-10 - .dockerignore for Build Performance
**Learning:** In Docker-centric repositories, the absence of a `.dockerignore` file can lead to massive build context transfers, especially when including the `.git` directory or local development artifacts like `node_modules`. This increases build times and resource consumption unnecessarily.
**Action:** Always ensure a `.dockerignore` file is present in any repository used for Docker builds, explicitly excluding `.git` and other non-essential directories.
