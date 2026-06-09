## 2025-05-15 - Docker build context optimization
**Learning:** In minimal repositories, the `.git` directory often constitutes the majority of the build context. Excluding it via `.dockerignore` provides a significant percentage reduction in context size.
**Action:** Always check for `.dockerignore` and ensure `.git`, `.jules`, and `.Jules` are excluded as a baseline optimization.
